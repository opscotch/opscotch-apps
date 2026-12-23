# opscotch-metric-ingest-sqs

## 0.1.4

Repackage from main after the confidentiality-false packaging merge.

## 0.1.3

Rebuild as a public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

## 0.1.2

Public app release (private source). Public app release (private source). Publish via builder `app-release.yml` to `opscotch/opscotch-apps`.

Signed SQS metric ingest processor for agent `3.1.8.6` (#465 / #460).

## 0.1.1

- republish as normal `/workflow-package` (0.1.0 assets were still Fast Boot); Fast Boot remains only on host `aws-lambda` (#475)

## 0.1.0

- first cut for deploymentId `metric-ingest-sqs`
- normal `/workflow-package` (not Fast Boot) — only the Lambda host's `aws-lambda` package needs Fast Boot for Runtime API TTFC
- carrier exposes `/apps/opscotch-metric-ingest-sqs.oapp` for the ingest Lambda host
- reuses key-store IDs `opscotch-omad-app` / `opscotch-omad-identity` until dedicated ingest keys are loaded

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-metric-ingest-sqs-0.1.4/opscotch-metric-ingest-sqs.oapp",
  "packaging": {
    "packageId": "opscotch-metric-ingest-sqs",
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-metric-ingest-sqs-0.1.4
- Docker Image: `ghcr.io/opscotch/opscotch-metric-ingest-sqs:0.1.4`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-metric-ingest-sqs/0.1.4/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-metric-ingest-sqs:0.1.4 AS opscotch-metric-ingest-sqs
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-metric-ingest-sqs /apps/opscotch-metric-ingest-sqs.oapp /apps/opscotch-metric-ingest-sqs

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

Download `opscotch-metric-ingest-sqs.oapp`, `opscotch-metric-ingest-sqs.oapp.sig`, and `opscotch-metric-ingest-sqs.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-metric-ingest-sqs.oapp.sig \
  --certificate opscotch-metric-ingest-sqs.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-metric-ingest-sqs.oapp
```
