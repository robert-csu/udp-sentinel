# UDP Sentinel

A C-based UDP packet filtering and fault-tolerance project combining network state management, heartbeat monitoring, adversarial testing, and passive standby recovery.

The system demonstrates failure detection, stale or spoofed heartbeat rejection, checkpoint-based state preservation, and automated standby takeover.

## Overview

UDP Sentinel contains three executable components:

- **Sentinel:** filters UDP packets, applies blacklist rules, tracks activity, sends heartbeats, and maintains checkpoints.
- **Monitor:** validates heartbeats, detects missed heartbeats, and starts a standby process.
- **Client:** sends test packets and queries or updates Sentinel state.

## Implemented features

- IPv4 blacklist loading and dynamic block, unblock, and query operations
- Filtering based on the real UDP sender address
- Per-IP hit tracking and automatic blocking after 20 packets in one second
- Rejection of malformed, oversized, NUL-containing, and invalid-IP datagrams
- Heartbeats every 500 ms
- Validation using process ID, sequence number, and epoch
- Passive standby recovery from checkpointed state
- Controlled crash timing with reproducible random seeds
- C unit tests and shell-based integration tests
- Replay, spoofed-heartbeat, stale-epoch, and false-failover test scripts

## Architecture

```text
UDP Client
    |
    | packets and control
    v
UDP Sentinel -- heartbeats --> Monitor
    |                            |
    | checkpoints                +-- starts standby
    v                            |
Checkpoint state                 v
                            Standby Sentinel
```

The primary periodically writes runtime state to checkpoint files. When the Monitor detects a missing heartbeat, it starts a standby with the next epoch. The standby restores the latest valid checkpoint, takes over the listening port, and continues with the preserved blacklist and hit counts.

Protocol formats are documented in [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Fault and security testing

The test suite covers:

- Replayed and stale heartbeat sequences
- Unexpected process IDs
- Unauthorized epoch changes
- Primary process crashes
- Standby state restoration
- Poison-pill packets
- Oversized and malformed datagrams
- Auto-ban thresholds and blacklist bounds

The adversarial scripts are intended for controlled loopback testing. They demonstrate selected replay and identity weaknesses rather than providing a general-purpose security tool.

## Build

Linux with GCC and POSIX threading support is required.

```sh
make
```

This builds `bin/sentinel`, `bin/monitor`, and `bin/client`.

| Command | Purpose |
|---|---|
| `make` | Build the executables |
| `make tests` | Build C unit tests |
| `make test` | Build and run all C and shell tests |
| `make clean` | Remove build and binary directories |
| `make distclean` | Remove build artifacts and generated logs |

## Run locally

Start the Monitor:

```sh
make run-monitor
```

Start the Sentinel:

```sh
make run-sentinel
```

Start the Client:

```sh
make run-client
```

For a repeatable failover demonstration:

```sh
bin/sentinel --seed 1 --crash-min-ms 3000 --crash-max-ms 6000
```

## Testing status

The C and shell tests cover packet parsing, state tracking, checkpoint validity, heartbeat epochs, failover, poison-pill handling, auto-banning, and malformed input.

One integration assertion remains unresolved in `scripts/test_control.sh`: replies are not always reported from the expected listening port.

## Repository layout

```text
src/       Sentinel, Monitor, Client, state, and checkpoint implementations
tests/     C unit tests
scripts/   Integration tests and adversarial demonstrations
docs/      Protocol documentation
config/    Blacklist configuration
```

## Scope and limitations

This project demonstrates systems and networking concepts in a controlled local environment. It is not a production-ready firewall or intrusion-prevention system.

- The UDP protocol does not provide cryptographic authentication or encryption.
- Heartbeat validation reduces selected spoofing and replay cases but is not a complete authentication system.
- Failover is implemented for a local POSIX process environment.
- Crash timing and adversarial scenarios are intentional test features.

## Team

UDP Sentinel was developed as a team project. Individual contributions are documented in [CONTRIBUTIONS.md](CONTRIBUTIONS.md).
