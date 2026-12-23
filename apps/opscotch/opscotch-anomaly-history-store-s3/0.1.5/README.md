# opscotch-anomaly-history-store-s3

## 0.1.5

Repackage from main after the confidentiality-false packaging merge.

## 0.1.4

Accept read calls from `omad-ad-api` on `anomaly-history-store-ad-api-call`, the same receive grant the file history store already uses. `0.1.3` was published before this grant.

## 0.1.3

Rebuild as a public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

## 0.1.2

Public app release (private source). Public app release (private source). Publish via builder `app-release.yml` to `opscotch/opscotch-apps`.

OMAD component for agent `3.1.8.10` (#458 / #336).

## 0.1.1 (packaging)

- Fast Boot is reserved for `aws-lambda` on the Lambda host only

## 0.1.0

- first Fast Boot cut for deploymentId `anomaly-history-store`
- packages via `/fast-boot-package` with `OPSCOTCH_APPS_FASTBOOT_LICENSE_PROD`
- carrier image exposes `/apps/opscotch-anomaly-history-store-s3.oapp` for the OMAD Fast Boot Lambda host

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-anomaly-history-store-s3-0.1.5/opscotch-anomaly-history-store-s3.oapp",
  "packaging": {
    "packageId": "opscotch-anomaly-history-store-s3",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-anomaly-history-store-s3-app"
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
      "id": "opscotch-anomaly-history-store-s3-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "F2682B89C7E7F6A603B159EF07DABE7B0744647A7F020A80C5CB0CBE0BC385D1"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-anomaly-history-store-s3-0.1.5
- Docker Image: `ghcr.io/opscotch/opscotch-anomaly-history-store-s3:0.1.5`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-anomaly-history-store-s3/0.1.5/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-anomaly-history-store-s3:0.1.5 AS opscotch-anomaly-history-store-s3
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-anomaly-history-store-s3 /apps/opscotch-anomaly-history-store-s3.oapp /apps/opscotch-anomaly-history-store-s3

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-anomaly-history-store-s3-app` | `F2682B89C7E7F6A603B159EF07DABE7B0744647A7F020A80C5CB0CBE0BC385D1` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-anomaly-history-store-s3.oapp`, `opscotch-anomaly-history-store-s3.oapp.sig`, and `opscotch-anomaly-history-store-s3.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-anomaly-history-store-s3.oapp.sig \
  --certificate opscotch-anomaly-history-store-s3.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-anomaly-history-store-s3.oapp
```
