# opscotch-notify-delivery-sns

## 0.1.5

First full release. Package from current main with community, hopscotch, and agent `3.1.8`, and omit the public packager identity key.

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

- first Fast Boot cut for deploymentId `notify-delivery`
- packages via `/fast-boot-package` with `OPSCOTCH_APPS_FASTBOOT_LICENSE_PROD`
- carrier image exposes `/apps/opscotch-notify-delivery-sns.oapp` for the OMAD Fast Boot Lambda host

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-notify-delivery-sns-0.1.5/opscotch-notify-delivery-sns.oapp",
  "packaging": {
    "packageId": "opscotch-notify-delivery-sns",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-notify-delivery-sns-app"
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
      "id": "opscotch-notify-delivery-sns-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "99F2976E43355BA168CBED0D6077A9AE8DA3991D4E717F705AA94DEA74E36532"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-notify-delivery-sns-0.1.5
- Docker Image: `ghcr.io/opscotch/opscotch-notify-delivery-sns:0.1.5`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-notify-delivery-sns/0.1.5/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-notify-delivery-sns:0.1.5 AS opscotch-notify-delivery-sns
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-notify-delivery-sns /apps/opscotch-notify-delivery-sns.oapp /apps/opscotch-notify-delivery-sns

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-notify-delivery-sns-app` | `99F2976E43355BA168CBED0D6077A9AE8DA3991D4E717F705AA94DEA74E36532` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-notify-delivery-sns.oapp`, `opscotch-notify-delivery-sns.oapp.sig`, and `opscotch-notify-delivery-sns.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-notify-delivery-sns.oapp.sig \
  --certificate opscotch-notify-delivery-sns.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-notify-delivery-sns.oapp
```
