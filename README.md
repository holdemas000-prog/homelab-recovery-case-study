# Recovering a Failed Docker Service on Debian

In an October 2026 homelab recovery drill, a systemd watchdog restarted a deliberately stopped file service after two failed checks. The service answered HTTP requests again, and the other five containers kept their original start times.

## The problem

A Debian laptop ran six services in Docker Compose. Docker's restart policies covered container crashes, but a container could remain running while its application stopped responding. The file service also lacked a Docker health check, so the watchdog needed to check its HTTP endpoint directly.

## The recovery design

A systemd timer runs the watchdog about once a minute. The watchdog checks container state and configured health signals. After two failed observations, it verifies that the container belongs to the expected Compose project and recovers only that service.

```mermaid
flowchart LR
    A[systemd timer] --> B[Watchdog]
    B --> C[Docker state and HTTP checks]
    C --> D{Two failed observations?}
    D -->|No| E[Wait for the next scan]
    D -->|Yes| F[Verify ownership and apply recovery limits]
    F --> G[Recover the affected service]
```

The watchdog allows three minutes for startup, recovers at most one service per scan, and waits ten minutes before trying to recover the same service again. A maintenance marker pauses recovery during planned work. If a container is missing, the watchdog uses the existing pinned local image.

## What the drill verified

| Step | Observed result |
| --- | --- |
| Stop the file service on purpose | The watchdog recorded the failure. |
| First failed check | The service stayed stopped. |
| Second failed check | The watchdog restarted the service. |
| Check application recovery | The file service's HTTP endpoint responded. |
| Check for collateral restarts | The other five containers retained their start times and stayed healthy. |

Eight isolated checks also passed. They covered healthy containers, repeated failures, cooldown, maintenance, project ownership, startup grace, HTTP-only failure, and recreation using the local image. Shell syntax, systemd unit verification, and Compose validation passed.

## Limits

This design covers selected service failures while the host and Docker are available. Power loss, hardware failure, and network outages can still interrupt a single-host homelab.
