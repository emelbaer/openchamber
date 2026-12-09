<div align="center">

# OpenChamber (Home Assistant App/Add-on)

### OpenChamber Web UI for Home Assistant

[![License][license-shield]][license]
[![Maintenance][maintenance-shield]][github]

**Run [OpenChamber](https://github.com/openchamber/openchamber) inside Home Assistant (Ingress) with an OpenCode-powered backend.**

</div>

> **Status:** Experimental starting base / fork-in-progress. This repository is being adapted to provide an OpenChamber-focused Home Assistant add-on.

## Attribution / Upstream

- **This repository was copied from / based on:** [magnusoverli/opencode](https://github.com/magnusoverli/opencode) (Home Assistant add-on for OpenCode). The original project is released under **The Unlicense** (public domain). Thank you to Magnus Overli and contributors for the foundation.
- **OpenChamber:** [openchamber/openchamber](https://github.com/openchamber/openchamber) — "OpenChamber uses OpenCode to run coding agents. We chose it because it is open source, has a solid API, and is easy to extend."
- **OpenCode (backend/runtime used by OpenChamber):** [anomalyco/opencode](https://github.com/anomalyco/opencode) / https://opencode.ai/

This is an independent project and is **not affiliated with or endorsed by** OpenChamber, OpenCode, Magnus Overli, or Home Assistant.

## Goal

Provide a Home Assistant add-on repository that can be added by URL in Home Assistant and installs an **OpenChamber** app (Ingress/web UI), with supervisor-managed updates over time.

## Install (Add-on Repository)

1. In Home Assistant, go to **Settings → Add-ons → Add-on Store → ⋮ → Repositories**.
2. Add this repository URL:
   - `https://github.com/emelbaer/openchamber`
3. Install **OpenChamber** from the store.

> Note: This is currently a starting base. Image/build/update workflow may still need adjustment for supervisor-managed prebuilt image updates.

## What this add-on is

- Runs OpenChamber as the primary web UI (Ingress) inside Home Assistant.
- Uses OpenCode as the underlying agent/runtime (as OpenChamber is designed to do).
- Keeps the HA-focused features/integration foundation inherited from the upstream add-on base (MCP/HA access/options) where applicable.

## Credits

- Upstream add-on base: [magnusoverli/opencode](https://github.com/magnusoverli/opencode)
- OpenChamber: [openchamber/openchamber](https://github.com/openchamber/openchamber)
- OpenCode: [anomalyco/opencode](https://github.com/anomalyco/opencode)
- Home Assistant community

## License

This repository is based on an upstream project released under [The Unlicense](UNLICENSE). Third-party software and notices remain in [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md) where applicable.

<!-- Badges/links -->
[license]: UNLICENSE
[github]: https://github.com/emelbaer/openchamber
[license-shield]: https://img.shields.io/github/license/emelbaer/openchamber.svg?style=for-the-badge
[maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg?style=for-the-badge
