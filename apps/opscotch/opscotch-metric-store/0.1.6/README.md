# opscotch-metric-store

## 0.1.6

Repackage from main after the confidentiality-false packaging merge.

## 0.1.4

Rebuild as a public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

## 0.1.3

Public app release (private source). Public app release (private source). Publish via builder `app-release.yml` to `opscotch/opscotch-apps`.

OMAD component for agent `3.1.8.10` (#458 / #336).

## 0.1.2 (packaging)

- Fast Boot is reserved for `aws-lambda` on the Lambda host only

## 0.1.1

- Athena/Glue-compatible day Parquet layout (`metrics/year=/month=/day=/part-*.parquet`)
- Zip-compatible `series_id` (sha256 of metric_name + identity)
- columns: `ts`, `metric_name`, `value`, `metadata`, `series_id`

## 0.1.0

- first Fast Boot cut for deploymentId `metric-store`
- packages via `/fast-boot-package` with `OPSCOTCH_APPS_FASTBOOT_LICENSE_PROD`
- carrier image exposes `/apps/opscotch-metric-store.oapp` for the OMAD Fast Boot Lambda host

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-metric-store-0.1.6/opscotch-metric-store.oapp",
  "packaging": {
    "packageId": "opscotch-metric-store",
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-metric-store-0.1.6
- Docker Image: `ghcr.io/opscotch/opscotch-metric-store:0.1.6`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-metric-store/0.1.6/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-metric-store:0.1.6 AS opscotch-metric-store
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-metric-store /apps/opscotch-metric-store.oapp /apps/opscotch-metric-store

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

Download `opscotch-metric-store.oapp`, `opscotch-metric-store.oapp.sig`, and `opscotch-metric-store.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-metric-store.oapp.sig \
  --certificate opscotch-metric-store.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-metric-store.oapp
```
