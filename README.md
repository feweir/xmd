# XMD: XLab Manufacturing Design

Design and simulation for engineers, on your own GPU: implicit modelling and lattices, CFD with conjugate heat transfer, linear static FEA and topology optimisation, in one desktop app. STEP in; STEP, STL and 3MF out. A Python package and an MCP server let agents (Claude Code, Codex, Cursor) build, check and simulate parts.

**Free for personal use.** Companies need a licence (see [LICENSE.md](LICENSE.md)).

Website, docs and examples: **https://labs.getfactor.dev/xmd**

This repository holds **releases only** (installers, checksums and signatures). The source code is not public.

## Install

The first release is coming soon. When it is out:

- **macOS (Apple Silicon):** download the `.dmg` from [Releases](https://github.com/feweir/xmd/releases/latest), or

  ```bash
  brew install --cask feweir/tap/xmd
  ```

- **Python package and command line:** see [the installation page](https://labs.getfactor.dev/xmd/docs/installation).

Windows and Linux (NVIDIA CUDA) builds will follow.

## Verify a download

Every release has `checksums.txt`, signed with [Sigstore](https://www.sigstore.dev/) by the release workflow. With [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) installed, in the folder with your downloads:

```bash
cosign verify-blob checksums.txt --certificate checksums.txt.pem --signature checksums.txt.sig \
  --certificate-identity-regexp 'https://github.com/feweir/XLab-Manufacturing-Design/.github/workflows/release.yml@refs/tags/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
shasum -a 256 --check --ignore-missing checksums.txt
```

The macOS app is also signed with an Apple Developer ID and notarised by Apple.

## Updates and privacy

The app and the `xmd` command check for updates once a day (you can turn this off). A check sends only the platform and the XMD version; no IP address is stored. Details: https://labs.getfactor.dev/legal/privacy#xmd

## Problems

Open an [issue](https://github.com/feweir/xmd/issues) with your macOS version, Mac model and XMD version.
