# Opscotch Key Store HTTP

HTTP adapter for the deployment-access-only `opscotch-key-store` app.

## 1.2

- Rebuild as a public package on community `3.1.8` with the 1.x signing lock (`confidentiality: false`).

## Included workflow

The package contains the HTTP adapter workflow from
`opscotch-community/apps/opscotch-key-store-http/workflow.json` and its resource processor.

The adapter exposes `POST /key-store` and forwards the request to the
configured `opscotch-key-store` deployment through deployment access.

## Required bootstrap wiring

The consuming bootstrap must provide:

- an HTTP server permission with id `api` for the workflow's HTTP trigger;
- an outbound deployment permission with id `key-store-call` targeting the
  `opscotch-key-store` deployment.

The key-store deployment must separately authorize this deployment to receive
the `key-store-call` request and must be wired to its storage deployment.

## Packaging note

This initial metadata intentionally contains no signing keys. Signing and
release trust material should be added before publishing the package.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-key-store-http-1.2/opscotch-key-store-http.oapp",
  "packaging": {
    "packageId": "opscotch-key-store-http",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-key-store-http-1.x"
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
      "id": "opscotch-key-store-http-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "709A5666376E44C3660F4E43A80DD2202039F5F780A2EB889D5BD2FF5F3078FF"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-key-store-http-1.2
- Docker Image: `ghcr.io/opscotch/opscotch-key-store-http:1.2`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-key-store-http/1.2/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-key-store-http:1.2 AS opscotch-key-store-http
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-key-store-http /apps/opscotch-key-store-http.oapp /apps/opscotch-key-store-http

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-key-store-http-1.x` | `709A5666376E44C3660F4E43A80DD2202039F5F780A2EB889D5BD2FF5F3078FF` |

## Verify Artifact

Download `opscotch-key-store-http.oapp`, `opscotch-key-store-http.oapp.sig`, and `opscotch-key-store-http.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-key-store-http.oapp.sig \
  --certificate opscotch-key-store-http.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-key-store-http.oapp
```
