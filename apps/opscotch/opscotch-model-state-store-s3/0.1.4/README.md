# opscotch-model-state-store-s3

## 0.1.4

Repackage from main after the confidentiality-false packaging merge.

## 0.1.3

Rebuild as a public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

## 0.1.2

Public app release (private source). Public app release (private source). Publish via builder `app-release.yml` to `opscotch/opscotch-apps`.

OMAD component for agent `3.1.8.10` (#458 / #336).

## 0.1.1 (packaging)

- Fast Boot is reserved for `aws-lambda` on the Lambda host only

## 0.1.0

- first Fast Boot cut for deploymentId `model-state-store`
- packages via `/fast-boot-package` with `OPSCOTCH_APPS_FASTBOOT_LICENSE_PROD`
- carrier image exposes `/apps/opscotch-model-state-store-s3.oapp` for the OMAD Fast Boot Lambda host

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-model-state-store-s3-0.1.4/opscotch-model-state-store-s3.oapp",
  "packaging": {
    "packageId": "opscotch-model-state-store-s3",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-model-state-store-s3-app"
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
      "id": "opscotch-model-state-store-s3-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "2F266794AE0D415D7829873F95FFBC073FFE322315720E2BEB199AC340CC2B98"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-model-state-store-s3-0.1.4
- Docker Image: `ghcr.io/opscotch/opscotch-model-state-store-s3:0.1.4`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-model-state-store-s3/0.1.4/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-model-state-store-s3:0.1.4 AS opscotch-model-state-store-s3
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-model-state-store-s3 /apps/opscotch-model-state-store-s3.oapp /apps/opscotch-model-state-store-s3

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-model-state-store-s3-app` | `2F266794AE0D415D7829873F95FFBC073FFE322315720E2BEB199AC340CC2B98` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-model-state-store-s3.oapp`, `opscotch-model-state-store-s3.oapp.sig`, and `opscotch-model-state-store-s3.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-model-state-store-s3.oapp.sig \
  --certificate opscotch-model-state-store-s3.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-model-state-store-s3.oapp
```
