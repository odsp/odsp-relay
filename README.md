# ODSP Relay

The proposed discovery and coordination services for ODSP. Relays help clients and operators exchange signed announcements and locate services; they are a network service, not the media source or the final authority on whether a provider is trustworthy.

## Intended responsibilities

- Accept, validate, and distribute protocol-defined discovery messages.
- Support queries for operators or services matching client requirements.
- Apply documented retention, rate-limit, and availability policies.
- Expose interfaces that clients and the explorer can consume.

The protocol should remain usable with multiple independently operated relays. Message formats and validation rules should follow the `odsp` specifications and shared primitives from `odsp-core`. No relay implementation or API is present in this directory yet.
