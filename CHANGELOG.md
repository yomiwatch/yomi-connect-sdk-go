# Changelog

What changed in each release of yomi-connect-sdk-go, for developers who use it. New entries go
under [Unreleased]; when you tag a release, rename [Unreleased] to [X.Y.Z] - date and start a new
empty [Unreleased].

## [Unreleased]

## [0.1.0] - 2026-12-02

First release, moved out of yomi-connect under MPL-2.0. No dependencies outside the Go standard
library.

### New Features

- **`protocol` package.** The request and response types and error codes shared by the Connect
  service and its clients, Ed25519 request signing and verification (`SignRequest`,
  `VerifyRequest`, `SignProof`, `VerifyProof`), and validation of addresses and pairing codes
  (`NormalizeCode`, `FormatCode`, `ValidCustomURL`, …).
- **`protocol.TVCodes`.** The Connect error codes a TV shows to its user while it pairs with a
  code.
- **`client` package.** The HTTP client a server uses to talk to Connect (`client.New`):
  `Register`, addresses, challenges, `ClaimPairing`, `CheckReachability` and `Config`. Every
  request except `Register` is signed with the server's key.
