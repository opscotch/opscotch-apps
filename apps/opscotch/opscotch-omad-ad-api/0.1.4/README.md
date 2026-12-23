# opscotch-omad-ad-api

## 0.1.4

- Accept a 30 minute history bucket so the 24 hour chart can request half as many points.

## 0.1.3

- Package `metric-text` with the API resources and mount only those resources plus `omad/resources`, so the packager can resolve every include.

## 0.1.2

- Serve bucketed metric history from `metric-fragments` `getWindowRows`.
- Include `metric-text` in the API resource tree so packaging stays within two resource mounts.

## 0.1.1

- Release was not published; packaging needed a third resource mount the packager does not provide.

## 0.1.0

- first public package for deploymentId `omad-ad-api`
- packager mounts the API resources and `omad/resources`; `bootstrap-data` ships with the API resources
- read-only `GET /omad-ad/v1/anomalies` and `GET /omad-ad/v1/incidents` on `127.0.0.1:8794`
- calls `incident-store` and `anomaly-history-store` with `listByPrefix` and `get` only

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-omad-ad-api-0.1.4/opscotch-omad-ad-api.oapp",
  "packaging": {
    "packageId": "opscotch-omad-ad-api",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-omad-ad-api-app"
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
      "id": "opscotch-omad-ad-api-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "8625CDAD3A2CD2A00B13882CFBBD45CA200C7066F2B36C7477688131294272A2"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-omad-ad-api-0.1.4
- Docker Image: `ghcr.io/opscotch/opscotch-omad-ad-api:0.1.4`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-omad-ad-api/0.1.4/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-omad-ad-api:0.1.4 AS opscotch-omad-ad-api
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-omad-ad-api /apps/opscotch-omad-ad-api.oapp /apps/opscotch-omad-ad-api

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-omad-ad-api-app` | `8625CDAD3A2CD2A00B13882CFBBD45CA200C7066F2B36C7477688131294272A2` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-omad-ad-api.oapp`, `opscotch-omad-ad-api.oapp.sig`, and `opscotch-omad-ad-api.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-omad-ad-api.oapp.sig \
  --certificate opscotch-omad-ad-api.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-omad-ad-api.oapp
```
