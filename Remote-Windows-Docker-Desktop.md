## Prerequisites

### Install

* [Docker Desktop](https://docs.docker.com/desktop/windows/install/)

### Setup

On the remote Windows machine:

1. In Docker, `Settings` → `General`:
    * Check `Expose daemon on tcp://localhost:2375 without TLS`
    * Click `Apply & Restart`

--- 

## Using ssh

### Prerequisites

* local machine has an installed SSH key
  ```shell
  ssh-add -l
  ``` 

### Configure

On the remote Windows machine, in Administrator PowerShell:

1. Enable SSH:
   ```shell=powershell
   Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0 ; Get-Service sshd | Set-Service -StartupType Automatic
   ```
2. Start SSH Service:
   ```shell=powershell
   Start-Service sshd
   ```

On local machine, in terminal:

1. Install local key on remote host:
   ```
   ssh-copy-id <user>@<windows-host>
   ```
2. Test connection:
   ```
   docker -H ssh://<user>@<windows-host> info
   ```
3. Set `DOCKER_HOST`:
   ```shell=zsh
   export DOCKER_HOST=ssh://<user>@<windows-host>
   ```
4. Retest connection:
   ```
   docker info
   ```


---

## Using ngrok

### Prerequisite

* [ngrok](https://ngrok.com/)
    * install via [chocolatey][chocolatey]: `choco install ngrok`
    * [configure](https://dashboard.ngrok.com/get-started/setup)

[chocolatey]: https://chocolatey.org/

### Tunnel

On the remote Windows machine:

1. In PowerShell,
    * `ngrok tcp 2375`
