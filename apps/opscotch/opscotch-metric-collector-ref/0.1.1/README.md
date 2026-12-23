# opscotch-metric-collector-ref

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-metric-collector-ref-0.1.1/opscotch-metric-collector-ref.oapp",
  "packaging": {
    "packageId": "opscotch-metric-collector-ref",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-metric-collector-ref-app"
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
      "id": "opscotch-metric-collector-ref-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "47308C099610EB0242A2C2954C6D3C37413FEA8A561C15F556BBC9F62597EB5C"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-metric-collector-ref-0.1.1
- Docker Image: `ghcr.io/opscotch/opscotch-metric-collector-ref:0.1.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-metric-collector-ref/0.1.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-metric-collector-ref:0.1.1 AS opscotch-metric-collector-ref
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-metric-collector-ref /apps/opscotch-metric-collector-ref.oapp /apps/opscotch-metric-collector-ref

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-metric-collector-ref-app` | `47308C099610EB0242A2C2954C6D3C37413FEA8A561C15F556BBC9F62597EB5C` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-metric-collector-ref.oapp`, `opscotch-metric-collector-ref.oapp.sig`, and `opscotch-metric-collector-ref.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-metric-collector-ref.oapp.sig \
  --certificate opscotch-metric-collector-ref.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-metric-collector-ref.oapp
```
