# opscotch-omad-ui

## 0.1.0

- first public static UI release
- production `dist/` is published as `opscotch-omad-ui.zip`
- zip entries stay at the archive root so Opscotch `httpFile` can serve `/index.html`, `/runtime-config.js`, and `/assets/...`
- first browser load asks for API and WebSocket URLs when `runtime-config.js` is empty

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-omad-ui-0.1.0
- Static zip: https://github.com/opscotch/opscotch-apps/releases/download/opscotch-omad-ui-0.1.0/opscotch-omad-ui.zip
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-omad-ui/0.1.0/README.md

## Verify Artifact

Download `opscotch-omad-ui.zip`, `opscotch-omad-ui.zip.sig`, and `opscotch-omad-ui.zip.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-omad-ui.zip.sig \
  --certificate opscotch-omad-ui.zip.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-omad-ui.zip
```
