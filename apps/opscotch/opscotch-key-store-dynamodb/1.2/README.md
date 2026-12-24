# Opscotch Key Store DynamoDB

Deployment-only DynamoDB storage provider for `opscotch-key-store`.

## 1.2

- Rebuild as a public package on community `3.1.8` with the 1.x signing lock (`confidentiality: false`).

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-key-store-dynamodb-1.2/opscotch-key-store-dynamodb.oapp",
  "packaging": {
    "packageId": "opscotch-key-store-dynamodb",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-key-store-dynamodb-1.x"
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
      "id": "opscotch-key-store-dynamodb-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "618E09B627C6F77EE26BB850F25966736388AB0D2B4E351A345465E17479EBBC"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-key-store-dynamodb-1.2
- Docker Image: `ghcr.io/opscotch/opscotch-key-store-dynamodb:1.2`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-key-store-dynamodb/1.2/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-key-store-dynamodb:1.2 AS opscotch-key-store-dynamodb
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-key-store-dynamodb /apps/opscotch-key-store-dynamodb.oapp /apps/opscotch-key-store-dynamodb

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-key-store-dynamodb-1.x` | `618E09B627C6F77EE26BB850F25966736388AB0D2B4E351A345465E17479EBBC` |

## Verify Artifact

Download `opscotch-key-store-dynamodb.oapp`, `opscotch-key-store-dynamodb.oapp.sig`, and `opscotch-key-store-dynamodb.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-key-store-dynamodb.oapp.sig \
  --certificate opscotch-key-store-dynamodb.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-key-store-dynamodb.oapp
```
