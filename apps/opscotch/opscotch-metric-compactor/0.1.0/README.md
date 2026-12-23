# opscotch-metric-compactor

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent. Compacts small metric-store Parquet fragments through `metric-objects` and `metric-store`.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-metric-compactor-0.1.0/opscotch-metric-compactor.oapp",
  "packaging": {
    "packageId": "opscotch-metric-compactor",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-metric-compactor-app"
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
      "id": "opscotch-metric-compactor-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "B0EBC71CB42DF62C2FEBA4B99426CFA8B1A7067406064A054C044561AFC596E8"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-metric-compactor-0.1.0
- Docker Image: `ghcr.io/opscotch/opscotch-metric-compactor:0.1.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-metric-compactor/0.1.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-metric-compactor:0.1.0 AS opscotch-metric-compactor
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-metric-compactor /apps/opscotch-metric-compactor.oapp /apps/opscotch-metric-compactor

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-metric-compactor-app` | `B0EBC71CB42DF62C2FEBA4B99426CFA8B1A7067406064A054C044561AFC596E8` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-metric-compactor.oapp`, `opscotch-metric-compactor.oapp.sig`, and `opscotch-metric-compactor.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-metric-compactor.oapp.sig \
  --certificate opscotch-metric-compactor.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-metric-compactor.oapp
```
