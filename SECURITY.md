# Security Policy

## About This Repository

This repository (`Gamerz32/Dashboard_EERO-HA`) is a community fork of Enrico Flammini's [Dashboard_EERO](https://github.com/EnricoFlammini/Dashboard_EERO), maintained to provide Home Assistant OS add-on packaging, Home Assistant ingress/sidebar support, and related Home Assistant integrations.

## Supported Versions

Security fixes are applied only to the latest version on the `main` branch.

| Version | Supported |
| ------- | --------- |
| `1.7.x` (latest on `main`) | Yes |
| `< 1.7.0` | No |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Because this project is a fork, where you report depends on where the issue lives:

### 1. Issues specific to this Home Assistant fork
For vulnerabilities in Home Assistant-specific code—such as `homeassistant_app/`, ingress access restrictions (`HA_INGRESS_ONLY` / `X-Ingress-Path`), the add-on launcher, or fork-specific Amazon sign-in changes:

- Use **GitHub Private Vulnerability Reporting** on this repository:
  https://github.com/Gamerz32/Dashboard_EERO-HA/security/advisories/new

Please include a clear description of the issue, steps to reproduce, and any affected files or configuration options.

### 2. Issues in the upstream dashboard
For vulnerabilities in the core eero dashboard application shared with the original project:

- Report them directly to the upstream repository:
  https://github.com/EnricoFlammini/Dashboard_EERO/security

Once an upstream fix is released, this fork will merge and publish the update. If an upstream issue poses an immediate risk to Home Assistant add-on users, you may also notify this repository privately via the advisory link above.

## Security Model Notes (Home Assistant Add-on)

- The add-on runs behind **Home Assistant Ingress** (`HA_INGRESS_ONLY=true`) and does not expose a direct host port; access is authenticated by Home Assistant.
- An optional second login layer (`require_local_auth`) is available in the add-on configuration.
- Amazon sign-in uses OAuth2/PKCE so Amazon credentials are entered only on Amazon's sign-in page, and the resulting eero session is stored in the add-on's persistent `/data` directory.
