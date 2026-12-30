# Linux Operations Lab

A hands-on lab for diagnosing service failures, collecting system evidence and verifying recovery with Linux and Bash.

[Try the browser simulation](https://gabbyb-cloud.github.io/gabbyb-portfolio-2027/demos/linux-operations.html?mode=try) · [Engineering reference](ENGINEERING_REFERENCE.md)

## What it demonstrates

- Methodical troubleshooting across services, logs, processes, ports, permissions and networking.
- Bash automation for repeatable first-pass health checks.
- Evidence collection before making a targeted change, followed by recovery verification.

## Engineering evidence

Documented local Linux exercises cover controlled service outage recovery, permission failures and process, port and HTTP checks. The health script collects host and service information. These are operational lab outcomes, not production uptime or performance measurements.

**Stack:** Ubuntu/WSL2 · Linux · Bash · systemd · networking tools.

## Run locally

On a Linux environment, run `bash scripts/system-health.sh`. The example systemd unit reflects the original lab; read the [setup and troubleshooting instructions](ENGINEERING_REFERENCE.md#quick-start) before installing it on another machine.

## Scope

The browser simulation does not run system commands. The local lab is not a production monitoring system. Existing repository license terms remain unchanged.
