# EZPacket Panel

This repository candidate contains a readable snapshot associated with the Cloudflare Worker `75zdbdehuhos`.

## Contents

- `src/worker-body.js` — recovered Worker function body from the deployed snapshot; this file is not a standalone Worker entrypoint.
- `src/ui-admin.html`, `src/ui-user.html` — extracted Persian RTL admin and user-facing templates.
- `assets/ezpacket-logo.webp` — panel logo asset.
- `docs/AUTOMATION_API_FA.md` — Persian automation API notes.
- `docs/INSTALL_FA.md` — preliminary Persian setup notes.
- `LICENSE` — full GNU General Public License v3.0 text.

The code was recovered from a deployed Worker rather than its original version-control history. The candidate has no original build configuration, Wrangler file, test suite, or reproducible build, and it is not ready to deploy as-is. The relay-download and donation service hostnames have been replaced with reserved `.example` placeholders; configure only services you own or are authorized to use.

The recovered Worker body retains an encoded legacy notice asserting proprietary ZEUS origin and forbidding changes. That notice is still present in the source and should be reviewed against the repository license before redistribution.

## License

Licensed under the GNU General Public License v3.0 only (SPDX: `GPL-3.0-only`; commonly referred to as GPL-3.0). See [`LICENSE`](LICENSE).
