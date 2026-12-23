# opscotch-omad-schedule-host

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-omad-schedule-host-0.1.1/opscotch-omad-schedule-host.oapp",
  "packaging": {
    "packageId": "opscotch-omad-schedule-host",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-omad-schedule-host-app"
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
      "id": "opscotch-omad-schedule-host-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "1F7031670FFAE7B8A3ACBA1E29405A7882CB55018168D572A080328E0894E455"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-omad-schedule-host-0.1.1
- Docker Image: `ghcr.io/opscotch/opscotch-omad-schedule-host:0.1.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-omad-schedule-host/0.1.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-omad-schedule-host:0.1.1 AS opscotch-omad-schedule-host
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-omad-schedule-host /apps/opscotch-omad-schedule-host.oapp /apps/opscotch-omad-schedule-host

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-omad-schedule-host-app` | `1F7031670FFAE7B8A3ACBA1E29405A7882CB55018168D572A080328E0894E455` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-omad-schedule-host.oapp`, `opscotch-omad-schedule-host.oapp.sig`, and `opscotch-omad-schedule-host.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-omad-schedule-host.oapp.sig \
  --certificate opscotch-omad-schedule-host.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-omad-schedule-host.oapp
```
