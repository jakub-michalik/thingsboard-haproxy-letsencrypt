# Automatic Let's Encrypt cert renewal for ThingsBoard (tb-haproxy)

ThingsBoard ships its TLS termination via the `tb-haproxy` package. The bundled
HAProxy loads certificates from `/usr/share/tb-haproxy/certs.d/<domain>.pem`,
**not** from `/etc/letsencrypt/live/`. Certbot will happily renew certs in
`/etc/letsencrypt/live/`, but unless you explicitly tell it to, it will never
copy the new cert to the location HAProxy actually reads — so HAProxy keeps
serving the old (eventually expired) cert until manually intervened.

This runbook closes that gap with a `certbot` deploy hook.

## Symptoms when this is broken

- Browser shows `NET::ERR_CERT_DATE_INVALID` / `curl: (60) certificate has expired`.
- `openssl x509 -in /usr/share/tb-haproxy/certs.d/<domain>.pem -noout -dates`
  shows an expired `notAfter`.
- `openssl x509 -in /etc/letsencrypt/live/<domain>/cert.pem -noout -dates`
  shows a **valid, recent** `notAfter` (cert was renewed, just not deployed).
- `certbot renew` exits 0 with "Certificate not yet due for renewal".
- `/etc/letsencrypt/renewal-hooks/deploy/` is empty.

## Prerequisites

- Debian/Ubuntu with `systemd` (so `certbot.timer` runs).
- `certbot` >= 2.0 and a DNS plugin (this guide uses `python3-certbot-dns-ovh`,
  any DNS-01 plugin works the same way).
- A working ThingsBoard install with `tb-haproxy` listening on `:443`.
- An existing certbot certificate for your domain. If you don't have one yet:

  ```sh
  certbot certonly \
      --dns-ovh \
      --dns-ovh-credentials /etc/letsencrypt/ovh.ini \
      --key-type ecdsa \
      -d example.com -d '*.example.com'
  ```

  (Adjust `--dns-*` flags to your DNS provider.)

## Why DNS-01, not HTTP-01

`tb-haproxy` binds `:443` and usually leaves `:80` either closed or proxied.
Reliable HTTP-01 challenges require an unobstructed `:80`. DNS-01 sidesteps
that entirely and works for wildcard certs, which ThingsBoard installs often
need.

## The deploy hook

Save as `/etc/letsencrypt/renewal-hooks/deploy/tb-haproxy.sh`:

```sh
#!/bin/sh
set -eu

DOMAIN="example.com"
DST="/usr/share/tb-haproxy/certs.d/${DOMAIN}.pem"

# Only act on this domain's lineage — other certs on the box stay untouched.
case "${RENEWED_LINEAGE:-}" in
    */${DOMAIN}) ;;
    *) exit 0 ;;
esac

# Atomic write: build the combined pem in a tmp file, then rename.
# This prevents HAProxy from ever reading a half-written file.
umask 077
TMP="$(mktemp "${DST}.XXXXXX")"
trap 'rm -f "$TMP"' EXIT
cat "${RENEWED_LINEAGE}/fullchain.pem" "${RENEWED_LINEAGE}/privkey.pem" > "$TMP"
chown haproxy:haproxy "$TMP"
chmod 600 "$TMP"
mv -f "$TMP" "$DST"
trap - EXIT

# Refuse to reload a broken config — better to keep serving the old cert
# than to take HAProxy down on bad config.
if ! haproxy -c -f /etc/haproxy/haproxy.cfg >/dev/null 2>&1; then
    echo "haproxy config check failed, NOT reloading" >&2
    exit 1
fi
systemctl reload haproxy
```

Replace `example.com` with your domain. If you serve multiple domains via
`tb-haproxy`, drop the `case` filter and loop over `RENEWED_DOMAINS` instead,
or create one hook per domain.

Make it executable:

```sh
chmod 755 /etc/letsencrypt/renewal-hooks/deploy/tb-haproxy.sh
```

### Why these specific choices

- **`RENEWED_LINEAGE` filter.** `certbot` calls every script in
  `renewal-hooks/deploy/` for every renewed cert. Without the filter, the
  hook would clobber the wrong file the moment you add a second cert.
- **`mktemp` + `mv`.** `cat ... > $DST` would leave HAProxy reading a
  half-written pem if the renewal happens during a reload window.
  `mv` on the same filesystem is atomic.
- **`haproxy -c` before reload.** A bad cert (e.g. mismatched key) would
  brick HAProxy on reload. The check fails the hook loudly instead.
- **`chown haproxy:haproxy` + `chmod 600`.** Matches what `tb-haproxy`
  expects; the private key is not world-readable.

## Verification

Two tests, in order:

### Test 1 — hook itself works

Invoke the hook directly with the same env vars certbot would set:

```sh
RENEWED_LINEAGE=/etc/letsencrypt/live/example.com \
RENEWED_DOMAINS=example.com \
    /etc/letsencrypt/renewal-hooks/deploy/tb-haproxy.sh
echo "exit=$?"

# Confirm the deployed pem matches the live cert
openssl x509 -in /usr/share/tb-haproxy/certs.d/example.com.pem -noout -dates
stat -c 'mtime=%y owner=%U:%G mode=%a' \
    /usr/share/tb-haproxy/certs.d/example.com.pem

# Confirm HAProxy is now serving it
echo | openssl s_client -servername example.com -connect example.com:443 2>/dev/null \
    | openssl x509 -noout -dates -subject

# End-to-end HTTPS check
curl -sS -o /dev/null -w 'http=%{http_code} ssl_verify=%{ssl_verify_result}\n' \
    https://example.com
```

Expected: `exit=0`, the pem mtime updates to "now", served cert matches the
live cert, `http=200 ssl_verify=0`.

### Test 2 — certbot will actually call the hook on real renewals

```sh
certbot renew --dry-run --run-deploy-hooks --no-random-sleep-on-renew
```

`--run-deploy-hooks` (certbot 2.9+) tells certbot to execute deploy hooks
during a `--dry-run`, so you can prove the integration without burning a
real renewal against the Let's Encrypt rate limit. Confirm the pem mtime
moved again after this command — that's certbot calling your hook through
its own machinery.

## What happens on a real renewal

1. `certbot.timer` fires twice a day.
2. `certbot renew` checks each cert; renews any within 30 days of expiry.
3. After a successful renewal, certbot runs every executable in
   `/etc/letsencrypt/renewal-hooks/deploy/` with these env vars set:
   - `RENEWED_LINEAGE=/etc/letsencrypt/live/<domain>`
   - `RENEWED_DOMAINS="<domain> [more domains...]"`
4. Our hook copies the new `fullchain.pem`+`privkey.pem` into
   `/usr/share/tb-haproxy/certs.d/<domain>.pem` and reloads HAProxy.
5. New cert is live with no manual intervention.

To watch real renewals after the fact:

```sh
journalctl -u certbot.service --since '1 day ago'
tail /var/log/letsencrypt/letsencrypt.log
```

## Common pitfalls (the ways this breaks silently)

- **Hook lives in a directory you forgot about.** Only scripts directly in
  `renewal-hooks/{pre,deploy,post}/` are picked up. Subdirectories are
  ignored.
- **Hook isn't executable.** Certbot silently skips non-executable files.
  Always `chmod 755`.
- **Hook isn't `#!/bin/sh` or `#!/bin/bash`.** No shebang means it won't
  run at all in some certbot versions.
- **`renew_hook =` in the renewal config conflicts.** If
  `/etc/letsencrypt/renewal/<domain>.conf` has its own `renew_hook` line
  from an old `--deploy-hook` flag, *both* run. Prefer the directory-based
  hook for clarity, and remove the inline one if it's stale.
- **No alerting on cert expiry.** A monitor on
  `/usr/share/tb-haproxy/certs.d/<domain>.pem` `notAfter` (not the live/
  one!) catches the case where the hook silently stops working. The
  asymmetry between "what certbot manages" and "what HAProxy serves" is
  exactly where this stack fails.
