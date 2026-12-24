# opscotch-key-store-admin-http

Administrative HTTP adapter for importing existing immutable key pairs.

## 1.2

- Rebuild as a public package on community `3.1.8` with the 1.x signing lock (`confidentiality: false`).

## Endpoint

`POST /admin/key-store/load` on the `api` HTTP server:

```json
{
  "load": {
    "keyId": "my-app-identity",
    "purpose": "sign",
    "keyPair": {
      "publicKeyHex": "...",
      "secretKeyHex": "..."
    }
  }
}
```

The endpoint returns `201` when the pair is loaded and `409` when the identity
already exists. Existing keys cannot be updated or rotated. The response never
contains the imported secret key.

This app must be separately authenticated and authorized. The core key-store
deployment receives requests through the `key-store-admin-call` deployment
access permitter.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-key-store-admin-http-1.2/opscotch-key-store-admin-http.oapp",
  "packaging": {
    "packageId": "opscotch-key-store-admin-http",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-key-store-admin-http-1.x"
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
      "id": "opscotch-key-store-admin-http-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "577741B5DA77039A0DA22CBBF8871688952080573F016217CCC810B1F8B2DC1F"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-key-store-admin-http-1.2
- Docker Image: `ghcr.io/opscotch/opscotch-key-store-admin-http:1.2`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-key-store-admin-http/1.2/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-key-store-admin-http:1.2 AS opscotch-key-store-admin-http
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-key-store-admin-http /apps/opscotch-key-store-admin-http.oapp /apps/opscotch-key-store-admin-http

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-key-store-admin-http-1.x` | `577741B5DA77039A0DA22CBBF8871688952080573F016217CCC810B1F8B2DC1F` |

## Verify Artifact

Download `opscotch-key-store-admin-http.oapp`, `opscotch-key-store-admin-http.oapp.sig`, and `opscotch-key-store-admin-http.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-key-store-admin-http.oapp.sig \
  --certificate opscotch-key-store-admin-http.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-key-store-admin-http.oapp
```
