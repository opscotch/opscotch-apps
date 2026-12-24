# opscotch-key-store

The key-store exposes secret operations through Opscotch deployment access.

## 1.2

- Rebuild as a public package on community `3.1.8` with the 1.x signing lock (`confidentiality: false`).
The deployment intentionally has no HTTP trigger, HTTP listener, or public endpoint.

## Topology

```text
authorized service
        │ deployment access: key-store-call
        ▼
opscotch-key-store
        │ deployment access: storage-call
        ▼
opscotch-key-store-storage
```

The key-store owns request validation, key generation, derivation, encryption,
integrity checks, decryption, and response shaping. The storage app owns
persistence only and receives opaque public/secret records.

## Calling the API

The operation is the top-level property name:

```json
{"get":{"keyId":"service/example","purpose":"sign"}}
```

```json
{"getOrGenerate":{"keyId":"service/example","purpose":"sign"}}
```

`get` returns an existing immutable pair and does not create records.
`getOrGenerate` requires a crypto `purpose` and delegates key-pair generation
to Opscotch's shared `generate-key-pair.js` processor. It returns the generated
or existing key pair and includes `created` so callers can distinguish those
cases.

Administrative imports use a separate `key-store-admin-call` deployment-access
seam and the `opscotch-key-store-admin-http` adapter. A load request creates an
absent identity once, rejects existing identities, verifies the persisted
records, and returns metadata without returning the imported key material.

Successful responses have this general shape:

```json
{"keyId":"service/example","purpose":"sign","keyPair":{"publicKeyHex":"<hex>","secretKeyHex":"<hex>"},"created":false,"version":1}
```

Errors are safe, stable outcomes. Callers should handle not-found, conflict,
invalid-record/integrity, and storage-unavailable outcomes without relying on
provider-specific messages.

## Bootstrap responsibilities

The key-store bootstrap must receive its seed and domain values from deployment
secrets or environment substitution. Do not commit these values in bootstrap
files. The supported variables are:

- `OPSCOTCH_KEY_STORE_PUBLIC_SEED_HEX`
- `OPSCOTCH_KEY_STORE_SECRET_SEED_HEX`
- `OPSCOTCH_KEY_STORE_PUBLIC_DOMAIN`
- `OPSCOTCH_KEY_STORE_SECRET_DOMAIN`

Keep these values stable for an existing store. Changing a seed or domain
prevents verification or decryption of records written with the previous
configuration.

Key-store bootstrap data supplies:

- `publicKeyStoreSeedHex` and `publicKeyStoreDomain`: public-record integrity
  domain.
- `secretKeyStoreSeedHex` and `secretKeyStoreDomain`: private-record encryption
  domain. Public-only deployments provide an empty secret seed when the
  bootstrap property is required.
- `derivationVersion`: derivation and record format version.
- `storageDeploymentAccessId` and `storageStepId`: storage call route.
- The shared key-pair processor controls supported crypto purposes.

The `key-store-call` permitter controls inbound callers. The `storage-call`
permitter is outbound access to the storage deployment. These permissions are
bootstrap-controlled and are not caller-supplied request fields.

## Cryptography

Each `(keyId, purpose)` identity gets distinct public and secret record IDs.
Secret records use independent encryption and authentication keys derived from
the secret seed, domain, purpose, and canonical key ID. Secret material is
encrypted with XSalsa20 using a fresh 24-byte nonce. Public and secret record
tags authenticate the record type, identity, pair ID, domain, version, and
payload.

## HTTP adapters

The normal HTTP adapter is a separate deployment. It owns HTTP authentication,
parsing, status mapping, and listener permissions, then calls this app through
`key-store-call`. It must not copy key derivation, encryption,
storage-provider, or seed-handling logic.

The administrative HTTP adapter exposes `POST /admin/key-store/load` through a
separate deployment-access permitter. It must be independently authenticated
and authorized; the core key-store does not expose an HTTP listener.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-key-store-1.2/opscotch-key-store.oapp",
  "packaging": {
    "packageId": "opscotch-key-store",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-key-store-1.x"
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
      "id": "opscotch-key-store-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "253126A8566AAADCD04AF907147FB2AFFB281E6031DC97711D21F193108D4439"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-key-store-1.2
- Docker Image: `ghcr.io/opscotch/opscotch-key-store:1.2`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-key-store/1.2/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-key-store:1.2 AS opscotch-key-store
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-key-store /apps/opscotch-key-store.oapp /apps/opscotch-key-store

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-key-store-1.x` | `253126A8566AAADCD04AF907147FB2AFFB281E6031DC97711D21F193108D4439` |

## Verify Artifact

Download `opscotch-key-store.oapp`, `opscotch-key-store.oapp.sig`, and `opscotch-key-store.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-key-store.oapp.sig \
  --certificate opscotch-key-store.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-key-store.oapp
```
