
install docker

================================================================================

To run Docker as a non-privileged user, consider setting up the
Docker daemon in rootless mode for your user:

    dockerd-rootless-setuptool.sh install

Visit https://docs.docker.com/go/rootless/ to learn about rootless mode.


To run the Docker daemon as a fully privileged service, but granting non-root
users access, refer to https://docs.docker.com/go/daemon-access/

WARNING: Access to the remote API on a privileged Docker daemon is equivalent
         to root access on the host. Refer to the 'Docker daemon attack surface'
         documentation for details: https://docs.docker.com/go/attack-surface/

================================================================================

https://openclaw.ai/
https://docs.openclaw.ai/install/docker


After it finishes:

- Open `http://127.0.0.1:18789/` in your browser.
- Paste the token into the Control UI (Settings → token).
- Need the URL again? Run `docker compose run --rm openclaw-cli dashboard --no-open`.


🦞 OpenClaw 2026.3.14 (040c43a) — One CLI to rule them all, and one more restart because you changed the port.

Dashboard URL: http://127.0.0.1:18789/#token=b0c5655fa530adbf7a417c143dbdcdf7d3b66bca2794ed1ca87638b0cbcd8fcc
Copy to clipboard unavailable.
No GUI detected. Open from your computer:
ssh -N -L 18789:127.0.0.1:18789 abilash@192.168.0.64
Then open:
http://localhost:18789/
http://localhost:18789/#token=b0c5655fa530adbf7a417c143dbdcdf7d3b66bca2794ed1ca87638b0cbcd8fcc
Docs:
https://docs.openclaw.ai/gateway/remote
https://docs.openclaw.ai/web/control-ui

FAQ: https://docs.openclaw.ai/start/faq



## Reference
- https://docs.openclaw.ai/
- Git repo - https://github.com/openclaw/openclaw