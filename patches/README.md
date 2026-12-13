# Patched crates

`iroh-1.7.0/` is iroh 1.7.0 exactly as published on crates.io (`.crate`
sha256 `1a77268a1eee8cc08d4379f5ec1fb141ed801e8d3b002cd2eaa339505dcb0359`,
the checksum in `Cargo.lock` before the patch), with `iroh-qad-cache.diff`
applied. `Cargo.toml`'s `[patch.crates-io]` points `iroh` at it.

## Why

iroh runs a net report every 20–26 s. Incremental reports are meant to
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

iroh 1.6.0 and 1.7.0 did not fix it: their `src/net_report.rs` is
byte-identical to 1.5.0's, so the same diff applies unchanged. (1.5.0 was
carried the same way from azula-cli 0.4.5 and iroh-kmp 0.2.4, 1.6.0 from
azula-cli 0.4.7 and iroh-kmp 0.2.5.)

## Checking it

Unpack the crate and compare. Only `src/net_report.rs` differs:

```sh
mkdir -p /tmp/iroh-check && tar -xzf ~/.cargo/registry/cache/index.crates.io-*/iroh-1.7.0.crate -C /tmp/iroh-check
diff -r /tmp/iroh-check/iroh-1.7.0 patches/iroh-1.7.0
```

## Dropping it

Once an iroh release fixes #4715, delete this directory and the
`[patch.crates-io]` entry, and bump `iroh`.
