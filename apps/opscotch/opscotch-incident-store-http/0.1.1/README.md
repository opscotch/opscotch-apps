# opscotch-incident-store-http

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-incident-store-http-0.1.1/opscotch-incident-store-http.oapp",
  "packaging": {
    "packageId": "opscotch-incident-store-http",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-incident-store-app"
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
      "id": "opscotch-incident-store-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "5EE239F5B2F52063BAF3E67DD0CC237C190B4D4FAD453A905B74ECA04B128599"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-incident-store-http-0.1.1
- Docker Image: `ghcr.io/opscotch/opscotch-incident-store-http:0.1.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-incident-store-http/0.1.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-incident-store-http:0.1.1 AS opscotch-incident-store-http
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-incident-store-http /apps/opscotch-incident-store-http.oapp /apps/opscotch-incident-store-http

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-incident-store-app` | `5EE239F5B2F52063BAF3E67DD0CC237C190B4D4FAD453A905B74ECA04B128599` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-incident-store-http.oapp`, `opscotch-incident-store-http.oapp.sig`, and `opscotch-incident-store-http.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-incident-store-http.oapp.sig \
  --certificate opscotch-incident-store-http.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-incident-store-http.oapp
```
