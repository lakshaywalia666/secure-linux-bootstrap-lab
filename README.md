# Secure Server Bootstrap

**Status: lab provisioning script; deployment requires review on a disposable VM.** A Bash script covering package setup, development tools, Docker, K3s, monitoring, firewall rules and backups.

[Portfolio source exercise](https://lakshaywalia.com/demos/browser/?project=secure-server-bootstrap)

![Overview of the lab bootstrap components](image.png)

## Inspect the source without provisioning a machine

```bash
docker build -f Dockerfile.demo -t bootstrap-walkthrough .
docker run --rm -p 127.0.0.1:8080:80 bootstrap-walkthrough
```

Open <http://127.0.0.1:8080>. The container serves a source walkthrough only; it does not execute `bootstrap.sh`.

## Scope and validation

The script makes root-level changes to packages, services, firewall, Kubernetes configuration and scheduled backups. It is a lab example rather than a production hardening baseline. Review the downloaded installers, credential permissions and network exposure for your own environment before running it.

Publication validation covers Bash syntax and the static walkthrough build. A full host provisioning run has not been verified in this review. Personal hardware details and private author email addresses were removed from the published history.

![The static source walkthrough, without executing provisioning](docs/source-walkthrough.jpg)
