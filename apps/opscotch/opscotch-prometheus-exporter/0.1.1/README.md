# opscotch-prometheus-exporter

## 0.1.1

First full release. Package from current main with community, hopscotch, and agent `3.1.8`, and omit the public packager identity key.

## 0.1.0

Initial public release. `GET /_metrics` renders samples returned by a configured sample source. Built from community `3.1.8`, including browser CORS for metric polls.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-prometheus-exporter-0.1.1/opscotch-prometheus-exporter.oapp",
  "packaging": {
    "packageId": "opscotch-prometheus-exporter",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-prometheus-exporter-app"
      },
      {
        "id": "opscotch-prometheus-exporter-1.x"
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
      "id": "opscotch-prometheus-exporter-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "CABBC1180FF49F7FEE0AE9AE8AF16C501A290D871ED5EB6C6F5F6FE145DA3D4E"
    },
    {
      "id": "opscotch-prometheus-exporter-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "A77850BD0CBB5ABC1619361B8B95EA017CC70015E6A65A3C10D84132B9FABDC8"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-prometheus-exporter-0.1.1
- Docker Image: `ghcr.io/opscotch/opscotch-prometheus-exporter:0.1.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-prometheus-exporter/0.1.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-prometheus-exporter:0.1.1 AS opscotch-prometheus-exporter
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-prometheus-exporter /apps/opscotch-prometheus-exporter.oapp /apps/opscotch-prometheus-exporter

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-prometheus-exporter-app` | `CABBC1180FF49F7FEE0AE9AE8AF16C501A290D871ED5EB6C6F5F6FE145DA3D4E` |
| `opscotch-prometheus-exporter-1.x` | `A77850BD0CBB5ABC1619361B8B95EA017CC70015E6A65A3C10D84132B9FABDC8` |

## Verify Artifact

Download `opscotch-prometheus-exporter.oapp`, `opscotch-prometheus-exporter.oapp.sig`, and `opscotch-prometheus-exporter.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-prometheus-exporter.oapp.sig \
  --certificate opscotch-prometheus-exporter.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-prometheus-exporter.oapp
```
