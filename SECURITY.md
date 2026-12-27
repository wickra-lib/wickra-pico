# Security Policy

`wickra-pico` is firmware and the signal code inside it: it runs a price feed that is
compiled in through an EMA cross and switches an LED. It holds no secret, has no
network and no filesystem, and takes no input from outside. The two things worth
attacking are the firmware image on its way to your board and the signal code where
somebody else builds on it. See [THREAT_MODEL.md](THREAT_MODEL.md).

## Supported versions

Security fixes land on `main` and ship in the next release. `0.1.4` is the current
one, and the only one that is supported.

| Version | Supported |
|---------|-----------|
| 0.1.4 (latest) | ✅ |

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for security
problems.** Report privately through either channel:

- GitHub → the repository's **Security** tab → **Report a vulnerability**
  (private advisory), or
- email **support@wickra.org**.

Include a description, affected version/commit, target, reproduction steps and
impact.

We acknowledge a report within 5 working days, agree a disclosure timeline, and credit
reporters who wish to be named once a fix ships.

## Scope

In scope: any price that makes the signal code panic (on a microcontroller a panic is
a halt), a signal sequence that differs from the golden one, and a flaw in how the
`.uf2` is built and published. Out of scope: the indicator arithmetic itself, which
is [wickra-embed](https://github.com/wickra-lib/wickra-embed)'s, and advisories in
third-party crates already tracked and triaged.

## Checking the firmware before you flash it

```bash
gh attestation verify wickra-pico-rp2040.uf2 --repo wickra-lib/wickra-pico
```

[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain) shows
what a good answer looks like, how to check the signed tag, and how dependencies are
chosen and audited.

## Vulnerability disclosure (VEX)

This repository ships a machine-readable VEX record in
[`osv-scanner.toml`](osv-scanner.toml), kept in lock-step with the cargo-deny
advisory ignore list in [`deny.toml`](deny.toml). Any advisory assessed as not
affecting `wickra-pico` is documented there with a reason.
