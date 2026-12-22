# opscotch-omad-prometheus-exporter

## 0.1.0

Initial release. Returns the latest stored OMAD sample per series for the community Prometheus exporter. The sample source reads `metric-fragments` `getWindowRows`.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-omad-prometheus-exporter-0.1.0/opscotch-omad-prometheus-exporter.oapp",
  "packaging": {
    "packageId": "opscotch-omad-prometheus-exporter",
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-omad-prometheus-exporter-0.1.0
- Docker Image: `ghcr.io/opscotch/opscotch-omad-prometheus-exporter:0.1.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-omad-prometheus-exporter/0.1.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-omad-prometheus-exporter:0.1.0 AS opscotch-omad-prometheus-exporter
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-omad-prometheus-exporter /apps/opscotch-omad-prometheus-exporter.oapp /apps/opscotch-omad-prometheus-exporter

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

Download `opscotch-omad-prometheus-exporter.oapp`, `opscotch-omad-prometheus-exporter.oapp.sig`, and `opscotch-omad-prometheus-exporter.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-omad-prometheus-exporter.oapp.sig \
  --certificate opscotch-omad-prometheus-exporter.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-omad-prometheus-exporter.oapp
```
