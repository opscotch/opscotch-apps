# opscotch-notify-delivery-http

## 0.1.2

First full release. Package from current main with community, hopscotch, and agent `3.1.8`, and omit the public packager identity key.

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-notify-delivery-http-0.1.2/opscotch-notify-delivery-http.oapp",
  "packaging": {
    "packageId": "opscotch-notify-delivery-http",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-notify-delivery-app"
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
      "id": "opscotch-notify-delivery-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "38E9C9292C8D79F901325D5BF6804FE881BB4989668AAB76B44DA048FCE7796E"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-notify-delivery-http-0.1.2
- Docker Image: `ghcr.io/opscotch/opscotch-notify-delivery-http:0.1.2`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-notify-delivery-http/0.1.2/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-notify-delivery-http:0.1.2 AS opscotch-notify-delivery-http
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-notify-delivery-http /apps/opscotch-notify-delivery-http.oapp /apps/opscotch-notify-delivery-http

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-notify-delivery-app` | `38E9C9292C8D79F901325D5BF6804FE881BB4989668AAB76B44DA048FCE7796E` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-notify-delivery-http.oapp`, `opscotch-notify-delivery-http.oapp.sig`, and `opscotch-notify-delivery-http.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-notify-delivery-http.oapp.sig \
  --certificate opscotch-notify-delivery-http.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-notify-delivery-http.oapp
```
