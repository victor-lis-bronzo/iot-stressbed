# ADR-0007: mTLS (client certificate) on the secure broker

[Versão original em português](0007-mtls-on-secure-broker.md)

## Status
Accepted.

## Context
Phase 0.5 set up the secure broker with TLS (transport encryption) and username and
password authentication. When reviewing that delivery, the user decided that the control
group should also require a valid client certificate (mTLS), and not only a password, to
authenticate on `mosquitto-secure`.

## Decision
`mosquitto-secure` requires **mTLS**: besides the standard TLS handshake (which already
encrypts the transport and authenticates the server), the client must present a
certificate signed by the same local CA that signed the broker's certificate.
Connections with a certificate that is missing, expired or not signed by this CA are
refused in the TLS handshake, before the MQTT CONNECT. Username and password
authentication (already implemented) stays as a second layer. mTLS does not replace it.

## Rejected alternatives
- **TLS and password only (the original Phase 0.5 decision):** enough to show encryption
  and basic authentication, but the user preferred to also require cryptographic proof
  that the client holds a certificate. This makes a stricter control group, closer to a
  real hardened MQTTS deployment.
- **mTLS only, without a password:** the password layer was already implemented and
  working (Phase 0.5), and adding mTLS is no reason to remove it. Two independent
  authentication layers (certificate and credential) make the control stronger, with no
  relevant extra cost.

## Consequences
- `scripts/gen-certs.sh` must generate, besides the server certificate, one or more
  client certificates signed by the same local CA. They are used by `capture` (secure
  adapter) and by any test tool that needs to connect to the secure broker.
- `infra/mosquitto/secure/mosquitto.conf` needs `require_certificate true` (and usually
  `use_identity_as_username` or an equivalent, up to whoever implements it, as long as
  the password check still applies on top).
- Every client that connects to `mosquitto-secure`, including the `capture` adapter and
  the manual tests of the experiment protocol, must present the client certificate and
  not only username and password. `docs/specs/capture-module.md` and the experiment
  protocol must reflect this when they are written or reviewed.
- The Track A acceptance criterion "a subscriber without a valid certificate/credential
  is refused at CONNECT" (already in `docs/spec.md`) is now also checked at the TLS layer
  (handshake refused before CONNECT), and not only at the application layer.
