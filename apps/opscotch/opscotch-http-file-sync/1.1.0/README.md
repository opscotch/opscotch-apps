# Opscotch HTTP File Sync

## 1.1.0

- Rebuild from opscotch-community `3.1.8` so the package follows HTTP redirects, including GitHub release `302` responses to `release-assets.githubusercontent.com`.
- Map each absolute redirect host in bootstrap `data.redirectHosts`, and allow-list the redirect path on that host.

## 1.0.0

- First public package from opscotch-community `3.1.8` (`apps/http-file-sync`).
- Publish as a public package (`confidentiality: false`) with the 1.x signing lock.

## Purpose

Download a remote zip onto a local file path. A consumer such as `opscotch-omad-ui-http` can serve that same zip through `httpFile`.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-http-file-sync-1.1.0/opscotch-http-file-sync.oapp",
  "packaging": {
    "packageId": "opscotch-http-file-sync",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-http-file-sync-app"
      },
      {
        "id": "opscotch-http-file-sync-1.x"
      }
    ]
  },
  "keys": [
    {
      "id": "opscotch-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874"
    },
    {
      "id": "opscotch-http-file-sync-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "E37F4CE8A109382AC87BF0331E01935D938C5ABF4B3D0282B267CADA436F9E48"
    },
    {
      "id": "opscotch-http-file-sync-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "096504F418EFDCFCCE6660140A26313DB898DE69B7C7249FE85A0AAF8748BEAF"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-http-file-sync-1.1.0
- Docker Image: `ghcr.io/opscotch/opscotch-http-file-sync:1.1.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-http-file-sync/1.1.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-http-file-sync:1.1.0 AS opscotch-http-file-sync
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-http-file-sync /apps/opscotch-http-file-sync.oapp /apps/opscotch-http-file-sync

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-http-file-sync-app` | `E37F4CE8A109382AC87BF0331E01935D938C5ABF4B3D0282B267CADA436F9E48` |
| `opscotch-http-file-sync-1.x` | `096504F418EFDCFCCE6660140A26313DB898DE69B7C7249FE85A0AAF8748BEAF` |

## Verify Artifact

Download `opscotch-http-file-sync.oapp`, `opscotch-http-file-sync.oapp.sig`, and `opscotch-http-file-sync.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-http-file-sync.oapp.sig \
  --certificate opscotch-http-file-sync.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-http-file-sync.oapp
```
