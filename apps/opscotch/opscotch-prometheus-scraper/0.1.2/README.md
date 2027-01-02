# opscotch-prometheus-scraper

## 0.1.2

First full release. Package from current main with community, hopscotch, and agent `3.1.8`, and omit the public packager identity key.

## 0.1.1

Repackage from main after the confidentiality-false packaging merge.

## 0.1.0

First public package (`confidentiality: false`, encoding v5) for the 3.1.8 agent.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-prometheus-scraper-0.1.2/opscotch-prometheus-scraper.oapp",
  "packaging": {
    "packageId": "opscotch-prometheus-scraper",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-prometheus-scraper-app"
      },
      {
        "id": "opscotch-omad-2.x"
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
      "id": "opscotch-prometheus-scraper-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "8E7993AA927BFF7F3AFE62C0899B96E5A78CAB3653BC73E89375DCEF6E30A070"
    },
    {
      "id": "opscotch-omad-2.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "FFB14AC5E88F8F0F761BDCE4AB45C51A4D370B4F99077673474287BB214790F0"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-prometheus-scraper-0.1.2
- Docker Image: `ghcr.io/opscotch/opscotch-prometheus-scraper:0.1.2`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-prometheus-scraper/0.1.2/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-prometheus-scraper:0.1.2 AS opscotch-prometheus-scraper
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-prometheus-scraper /apps/opscotch-prometheus-scraper.oapp /apps/opscotch-prometheus-scraper

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-prometheus-scraper-app` | `8E7993AA927BFF7F3AFE62C0899B96E5A78CAB3653BC73E89375DCEF6E30A070` |
| `opscotch-omad-2.x` | `FFB14AC5E88F8F0F761BDCE4AB45C51A4D370B4F99077673474287BB214790F0` |

## Verify Artifact

Download `opscotch-prometheus-scraper.oapp`, `opscotch-prometheus-scraper.oapp.sig`, and `opscotch-prometheus-scraper.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-prometheus-scraper.oapp.sig \
  --certificate opscotch-prometheus-scraper.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-prometheus-scraper.oapp
```
