# opscotch-omad-http

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-omad-http-0.1.1/opscotch-omad-http.oapp",
  "packaging": {
    "packageId": "opscotch-omad-http",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-omad-app"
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
      "id": "opscotch-omad-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "E19081A0F06D828A51040E60946EF51CA2160833A896FBB7859DBBDE8334649C"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-omad-http-0.1.1
- Docker Image: `ghcr.io/opscotch/opscotch-omad-http:0.1.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-omad-http/0.1.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-omad-http:0.1.1 AS opscotch-omad-http
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-omad-http /apps/opscotch-omad-http.oapp /apps/opscotch-omad-http

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-omad-app` | `E19081A0F06D828A51040E60946EF51CA2160833A896FBB7859DBBDE8334649C` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-omad-http.oapp`, `opscotch-omad-http.oapp.sig`, and `opscotch-omad-http.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-omad-http.oapp.sig \
  --certificate opscotch-omad-http.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-omad-http.oapp
```
