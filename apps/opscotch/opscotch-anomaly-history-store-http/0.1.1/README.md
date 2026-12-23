# opscotch-anomaly-history-store-http

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-anomaly-history-store-http-0.1.1/opscotch-anomaly-history-store-http.oapp",
  "packaging": {
    "packageId": "opscotch-anomaly-history-store-http",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-anomaly-history-store-app"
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
      "id": "opscotch-anomaly-history-store-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "B6583D991EBE0833ED401E522535F22BFD37E0D661C88B5FF51A0B26F60A37F9"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-anomaly-history-store-http-0.1.1
- Docker Image: `ghcr.io/opscotch/opscotch-anomaly-history-store-http:0.1.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-anomaly-history-store-http/0.1.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-anomaly-history-store-http:0.1.1 AS opscotch-anomaly-history-store-http
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-anomaly-history-store-http /apps/opscotch-anomaly-history-store-http.oapp /apps/opscotch-anomaly-history-store-http

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-anomaly-history-store-app` | `B6583D991EBE0833ED401E522535F22BFD37E0D661C88B5FF51A0B26F60A37F9` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-anomaly-history-store-http.oapp`, `opscotch-anomaly-history-store-http.oapp.sig`, and `opscotch-anomaly-history-store-http.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-anomaly-history-store-http.oapp.sig \
  --certificate opscotch-anomaly-history-store-http.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-anomaly-history-store-http.oapp
```
