# opscotch-prometheus-omad-mapper

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-prometheus-omad-mapper-0.1.1/opscotch-prometheus-omad-mapper.oapp",
  "packaging": {
    "packageId": "opscotch-prometheus-omad-mapper",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-prometheus-omad-mapper-app"
      },
      {
        "id": "opscotch-omad-1.x"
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
      "id": "opscotch-prometheus-omad-mapper-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "EF6BE2A97D4CE1079C869AFA22A63F7C69F25E0DFCE56C30DEC72FD5E9CFB6D4"
    },
    {
      "id": "opscotch-omad-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-prometheus-omad-mapper-0.1.1
- Docker Image: `ghcr.io/opscotch/opscotch-prometheus-omad-mapper:0.1.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-prometheus-omad-mapper/0.1.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-prometheus-omad-mapper:0.1.1 AS opscotch-prometheus-omad-mapper
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-prometheus-omad-mapper /apps/opscotch-prometheus-omad-mapper.oapp /apps/opscotch-prometheus-omad-mapper

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-prometheus-omad-mapper-app` | `EF6BE2A97D4CE1079C869AFA22A63F7C69F25E0DFCE56C30DEC72FD5E9CFB6D4` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-prometheus-omad-mapper.oapp`, `opscotch-prometheus-omad-mapper.oapp.sig`, and `opscotch-prometheus-omad-mapper.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-prometheus-omad-mapper.oapp.sig \
  --certificate opscotch-prometheus-omad-mapper.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-prometheus-omad-mapper.oapp
```
