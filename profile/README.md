# Vouch

**Open-source credential broker for hardware-backed developer credentials.**

Touch your key. Get credentials for everything.

## What is Vouch?

Vouch issues short-lived SSH keys, AWS sessions, GitHub tokens, and Kubernetes configs — all backed by FIDO2 hardware verification. Instead of managing long-lived secrets scattered across tools, developers authenticate once with a YubiKey tap and receive scoped, temporary credentials that work natively with existing tools.

## Features

- **Short-lived credentials** — SSH certificates, AWS STS sessions, GitHub tokens, Kubernetes configs, Docker registries, Cargo registries
- **Hardware presence verification** — FIDO2/YubiKey tap for every credential issuance, phishing-resistant by design
- **Native tool integration** — Works with git, ssh, aws, kubectl, and docker without wrappers or custom CLIs
- **Agent credential delegation** — Scoped, auditable credentials for AI agents with instant revocation
- **OpenID Certified** — Standards-compliant OIDC provider

## Getting Started

- [Documentation](https://docs.vouch.sh)
- [Getting Started Guide](https://vouch.sh/docs/getting-started/)
- [Main Repository](https://github.com/vouch-sh/vouch)

## Repositories

| Repository | Description |
|---|---|
| [vouch](https://github.com/vouch-sh/vouch) | Monorepo: CLI, Agent, Server, and shared libraries |
| [examples](https://github.com/vouch-sh/examples) | Integration examples |
| [homebrew-tap](https://github.com/vouch-sh/homebrew-tap) | Homebrew formula for macOS installation |
| [packages](https://github.com/vouch-sh/packages) | Package distribution |

## License

- **CLI, Agent, Common** — Apache-2.0 OR MIT
- **Server** — Business Source License 1.1 (converts to Apache-2.0 after 2 years)

## Links

- [vouch.sh](https://vouch.sh)
- [Documentation](https://docs.vouch.sh)
- [GitHub](https://github.com/vouch-sh)
