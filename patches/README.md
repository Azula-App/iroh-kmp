# Patched crates

`iroh-1.5.0/` is iroh 1.5.0 exactly as published on crates.io (`.crate`
sha256 `40ac5d8330439176254581b6db4bc6f1d947d7cc741fda4e04b96d758addf1db`,
the checksum in `Cargo.lock` before the patch), with `iroh-qad-cache.diff`
applied. `Cargo.toml`'s `[patch.crates-io]` points `iroh` at it.

## Why

iroh 1.5.0 runs a net report every 20–26 s. Incremental reports are meant to
be answered by the QUIC address discovery (QAD) connections it keeps to the
relays, but that cache never fills: `run_probe_v4`/`run_probe_v6` start the
kept connection's observer as `None`, and the task that would fill it is
cancelled once three probes have answered. So every report opens a fresh
QUIC + TLS connection to each relay, on IPv4 and IPv6
([n0-computer/iroh#4715](https://github.com/n0-computer/iroh/issues/4715)).

The diff changes four lines in `src/net_report.rs`. It seeds the observer
with the first report, and runs its task under the shutdown token instead of
the probe-set token.

On a Pixel 10a hosting compute with the screen off, patching both of
azula-app's endpoints cut the app's traffic from 8.96 to 2.25 packets/s
(5.7 to 0.8 KB/s). Details: the `iroh-idle-traffic` change in azula-docs.

## Checking it

Unpack the crate and compare. Only `src/net_report.rs` differs:

```sh
mkdir -p /tmp/iroh-check && tar -xzf ~/.cargo/registry/cache/index.crates.io-*/iroh-1.5.0.crate -C /tmp/iroh-check
diff -r /tmp/iroh-check/iroh-1.5.0 patches/iroh-1.5.0
```

## Dropping it

Once an iroh release fixes #4715, delete this directory and the
`[patch.crates-io]` entry, and bump `iroh`.
