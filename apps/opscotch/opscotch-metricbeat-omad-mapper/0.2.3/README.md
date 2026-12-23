# opscotch-metricbeat-omad-mapper

## 0.2.3

Repackage from main after the confidentiality-false packaging merge.

## 0.2.2

Rebuild as a public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

## 0.2.1

Fix community `@opscotch-include` path for vendored `libs/bootstrap-data.js` so packager resolves includes from community resources.

## 0.2.0

Publish as a public community-sourced app.

- Source moved to `opscotch-community` (`apps/opscotch-metricbeat-omad-mapper`, `resources/apps/opscotch-metricbeat-omad-mapper`).
- Vendors `libs/bootstrap-data.js` (no `omad/shared` packaging dependency).

## 0.1.0

Initial release.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-metricbeat-omad-mapper-0.2.3/opscotch-metricbeat-omad-mapper.oapp",
  "packaging": {
    "packageId": "opscotch-metricbeat-omad-mapper",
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-metricbeat-omad-mapper-0.2.3
- Docker Image: `ghcr.io/opscotch/opscotch-metricbeat-omad-mapper:0.2.3`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-metricbeat-omad-mapper/0.2.3/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-metricbeat-omad-mapper:0.2.3 AS opscotch-metricbeat-omad-mapper
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-metricbeat-omad-mapper /apps/opscotch-metricbeat-omad-mapper.oapp /apps/opscotch-metricbeat-omad-mapper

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

Download `opscotch-metricbeat-omad-mapper.oapp`, `opscotch-metricbeat-omad-mapper.oapp.sig`, and `opscotch-metricbeat-omad-mapper.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-metricbeat-omad-mapper.oapp.sig \
  --certificate opscotch-metricbeat-omad-mapper.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-metricbeat-omad-mapper.oapp
```
