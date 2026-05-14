# thingsboard-haproxy-letsencrypt
Automatic Let's Encrypt cert renewal for ThingsBoard installs using the bundled tb-haproxy. Includes a deploy hook that bridges the gap between certbot's live/ directory and tb-haproxy's certs.d/ directory, plus verification steps.
