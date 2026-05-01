# Gossip

Gossip is a deliberation room for decisions that benefit from more than one
agent perspective.

This public repository is for releases, product documentation, security
guidance, and issue tracking. It intentionally does not contain the product
source code.

## Repository Scope

Use this repository for:

- Public release notes and changelog entries.
- User-facing setup and product documentation.
- Public bug reports and feature requests.
- Security reporting guidance.

Do not use this repository for:

- Source code.
- Internal planning or strategy.
- Private customer, pricing, roadmap, or credential material.
- Development traces, logs, local databases, or agent session notes.

## Releases

Public release artifacts will be attached to GitHub Releases when they are
available. Until then, this repository is the public home for product updates
and issue tracking.

See [CHANGELOG.md](CHANGELOG.md) for public release history.

## Landing Page

The public landing page is a static site in [site](site). It is intentionally
kept separate from the private product source.

Cloudflare Pages settings:

- Build command: leave blank
- Build output directory: `site`
- Root directory: repository root

## Issues

Use GitHub Issues for public, non-sensitive bug reports and feature requests.
Please do not include secrets, private workspace content, customer data, or
unpublished internal plans in issues.

## License

Gossip is proprietary software. This repository is not open source. See
[LICENSE](LICENSE).
