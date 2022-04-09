## ngrok

### Prerequisite

* [Docker Desktop](https://docs.docker.com/desktop/windows/install/)
* [ngrok](https://ngrok.com/)
    * install via [chocolatey][chocolatey]: `choco install ngrok`
    * [configure](https://dashboard.ngrok.com/get-started/setup)


[chocolatey]: https://chocolatey.org/

### Tunnel

On the remote Windows machine:

1. In Docker, `Settings` → `General`:
    * Check `Expose daemon on tcp://localhost:2375 without TLS`
    * Click `Apply & Restart`
2. In PowerShell,
    * `ngrok tcp 2375`