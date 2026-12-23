# opscotch-metric-store-s3

## 0.1.8

Repackage from main after the confidentiality-false packaging merge. The package mounts the S3 resources and the shared libraries only, and includes `metric-store.js` in the S3 resources so the packager can resolve it.

## 0.1.5

Rebuild as a public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

## 0.1.4

Public app release (private source). Public app release (private source). Publish via builder `app-release.yml` to `opscotch/opscotch-apps`.

## 0.1.2

- Include S3 error body in PutObject failure messages (#476).


Signed OMAD S3 metric-store binder for agent `3.1.8.6` (#464 / #460).

## 0.1.1

- republish as normal `/workflow-package` (0.1.0 assets were still Fast Boot); Fast Boot remains only on host `aws-lambda` (#475)

## 0.1.0

- first cut for deploymentId `metric-store` (S3 Athena Parquet writer)
- normal `/workflow-package` (not Fast Boot) — only the Lambda host's `aws-lambda` package needs Fast Boot for Runtime API TTFC
- carrier exposes `/apps/opscotch-metric-store-s3.oapp` for the ingest Lambda host
- reuses key-store IDs `opscotch-metric-store-app` / `opscotch-metric-store-identity` (same deploymentId)

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-metric-store-s3-0.1.8/opscotch-metric-store-s3.oapp",
  "packaging": {
    "packageId": "opscotch-metric-store-s3",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-metric-store-app"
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
      "id": "opscotch-metric-store-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "187CE4BB38A76498DC1FF91801A540A7D05C69834AA61C6D856B9DB8AAE9F768"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-metric-store-s3-0.1.8
- Docker Image: `ghcr.io/opscotch/opscotch-metric-store-s3:0.1.8`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-metric-store-s3/0.1.8/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-metric-store-s3:0.1.8 AS opscotch-metric-store-s3
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-metric-store-s3 /apps/opscotch-metric-store-s3.oapp /apps/opscotch-metric-store-s3

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-metric-store-app` | `187CE4BB38A76498DC1FF91801A540A7D05C69834AA61C6D856B9DB8AAE9F768` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-metric-store-s3.oapp`, `opscotch-metric-store-s3.oapp.sig`, and `opscotch-metric-store-s3.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-metric-store-s3.oapp.sig \
  --certificate opscotch-metric-store-s3.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-metric-store-s3.oapp
```
