# opscotch-incident-store-dynamodb

## 0.1.5

Repackage from main after the confidentiality-false packaging merge.

## 0.1.4

Accept read calls from `omad-ad-api` on `incident-store-ad-api-call`, the same receive grant the file incident store already uses. `0.1.3` was published before this grant.

## 0.1.3

Rebuild as a public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

## 0.1.2

Public app release (private source). Public app release (private source). Publish via builder `app-release.yml` to `opscotch/opscotch-apps`.

OMAD component for agent `3.1.8.10` (#458 / #336).

## 0.1.1 (packaging)

- Fast Boot is reserved for `aws-lambda` on the Lambda host only

## 0.1.0

- first Fast Boot cut for deploymentId `incident-store`
- packages via `/fast-boot-package` with `OPSCOTCH_APPS_FASTBOOT_LICENSE_PROD`
- carrier image exposes `/apps/opscotch-incident-store-dynamodb.oapp` for the OMAD Fast Boot Lambda host

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-incident-store-dynamodb-0.1.5/opscotch-incident-store-dynamodb.oapp",
  "packaging": {
    "packageId": "opscotch-incident-store-dynamodb",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-incident-store-dynamodb-app"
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
      "id": "opscotch-incident-store-dynamodb-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "95B4D71D744E54F0EF2B9AFF85FCF277E89B66DF25AC3A271B03051A9CEDB118"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-incident-store-dynamodb-0.1.5
- Docker Image: `ghcr.io/opscotch/opscotch-incident-store-dynamodb:0.1.5`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-incident-store-dynamodb/0.1.5/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-incident-store-dynamodb:0.1.5 AS opscotch-incident-store-dynamodb
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-incident-store-dynamodb /apps/opscotch-incident-store-dynamodb.oapp /apps/opscotch-incident-store-dynamodb

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-incident-store-dynamodb-app` | `95B4D71D744E54F0EF2B9AFF85FCF277E89B66DF25AC3A271B03051A9CEDB118` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-incident-store-dynamodb.oapp`, `opscotch-incident-store-dynamodb.oapp.sig`, and `opscotch-incident-store-dynamodb.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-incident-store-dynamodb.oapp.sig \
  --certificate opscotch-incident-store-dynamodb.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-incident-store-dynamodb.oapp
```
