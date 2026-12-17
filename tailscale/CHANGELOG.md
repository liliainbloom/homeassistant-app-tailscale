# Changelog

## 0.29.12

- Update Tailscale from `1.106.5` to `1.106.6` and pin the SHA-256 checksums
  for both official Linux archives.
- Include the upstream fix for a spurious MagicSock error on IPv4-only
  networks.

## 0.29.11

- Update Tailscale from `1.106.4` to `1.106.5` and pin the SHA-256 checksums
  for both official Linux archives.
- Include the upstream fix for Tailnet Lock signature checks on connectors.
  The new `LastProtocol` field in `tailscale status --json` records the most
  recent peer connection protocol.
- Refresh the Alpine nginx pin from `1.30.8-r1` to `1.30.9-r0` so new
  installations can build from the current package index.
- Start Serve and Funnel after the initial MagicDNS proxy restart to avoid
  interrupting DNS lookups during HTTPS certificate checks.

## 0.29.10

- Update Tailscale from `1.104.7` to `1.106.4` with pinned SHA-256 checksums
  for the official Linux stable archives.
- Include upstream hybrid post-quantum handshakes between compatible peers,
  Linux throughput improvements, and startup status fixes.
- Refresh the unavailable Alpine `nginx` package pin from `1.30.6-r0` to
  `1.30.8-r1`.

## 0.29.9

- Update Tailscale from `1.104.5` to `1.104.7` with pinned SHA-256 checksums.
- Include upstream TLS compatibility and dormant-connection fixes.
- Replace deprecated Bashio aliases with the supported app functions.
- Migrate the S6 user bundle and conditional service pruning to the supported
  bundle directory, preserving the service dependency graph.
- Add synthetic startup regression coverage and exclude local diagnostics
  from Git and Docker build contexts.

## 0.29.8

- Update Tailscale from `1.104.4` to `1.104.5` with pinned SHA-256 checksums
  for the official Linux stable archives.
- Include upstream fixes for SSH/Serve connection stalls on lossy networks,
  SSH check-approval expiry, and SSH restart/background-task handling.

## 0.29.7

- Update Tailscale from `1.104.2` to `1.104.4` with pinned SHA-256 checksums
  for the official Linux stable archives.
- Include upstream fixes for SSH Unix-socket forwarding and session-memory
  exhaustion, plus Serve Unix-socket access and HTTP/2 capability isolation
  ([TS-2026-014 through TS-2026-017](https://tailscale.com/security-bulletins)).

## 0.29.6

- Update Tailscale from `1.104.1` to `1.104.2` with pinned SHA-256 checksums
  for the official Linux stable archives.
- Include the upstream Go `1.27.3` security update that distrusts compromised
  TLS intermediate certificates, as described in
  [TS-2026-013](https://tailscale.com/security-bulletins#ts-2026-013).
- Refresh unavailable Alpine package pins: `bind-tools` from `9.20.29-r0`
  to `9.20.30-r0`, and `nginx` from `1.30.4-r1` to `1.30.6-r0`.

## 0.29.5

- Update Tailscale from `1.102.5` to `1.104.1`.
- Download the Linux binaries from the official stable archives and verify
  their pinned SHA-256 checksums during the build.
- Update the Alpine `bind-tools` package pin from `9.20.27-r0` to `9.20.29-r0`.

## 0.29.4

- Update Tailscale from `1.102.4` to `1.102.5` using the official container
  image, because the stable binary archives have not been published for this
  container-only release.

## 0.29.3

- Update Tailscale from `1.102.3` to `1.102.4`.
- Update the Alpine `bind-tools` package pin from `9.20.26-r0` to `9.20.27-r0`.

## 0.29.2

- Update Tailscale from `1.102.2` to `1.102.3`.

## 0.29.1

- Stop permanent Serve and Funnel validation failures from producing an S6
  restart storm.
- Report the actual Home Assistant HTTP status and provide actionable guidance
  when Home Assistant rejects the reverse-proxy test.
- Document the Home Assistant 2026.8 pending HTTP configuration confirmation,
  including its five-minute deadline.
- Add regression coverage for HTTP, HTTPS, unavailable, and rejected Home
  Assistant backends.

## 0.29.0

- Publish the first installable release of liliainbloom's Fork.
- Update Tailscale to `1.102.2`.
- Include the compatible upstream `main` changes and reviewed pull-request
  integrations documented in the
  [fork notes](https://github.com/liliainbloom/homeassistant-app-tailscale/blob/main/FORK_NOTES.md).
