# Opscotch Package

This produces opscotch packages.

The API will be started on port 39575.

# 1.2.21
- rebuild from hopscotch `3.1.8` with the packager multipart upload limit raised to 16 MiB so Fast Boot inspect can accept uncompressed artifacts

# 1.2.20
- rebuild from hopscotch `3.1.8` with the bootstrap schema sync for `deferLoadingUntilCalled`, `packageHttpMaxHeaderSize`, and workflow `httpMaxHeaderSize`

# 1.2.19
- rebuild from hopscotch `3.1.8-3` on the `3.1.8-1` line with hopscotch#825 / PR #828 public package format (`confidentiality: false`, encoding v5)

# 1.2.18
- rebuild from hopscotch `3.1.8-2` with recursive local schema `$ref` support (hopscotch#823); fixes packaging workflows that use processor-style self refs such as `#/$defs/processor`

# 1.2.17
- rebuild from hopscotch `3.1.8-1` with Fast Boot workflow `fileVersionId` / `configVersionId` stamping (hopscotch#822); fixes agent startup hang when Fast Boot packages left those fields null

# 1.2.16
- rebuild from hopscotch `3.1.8-1` with Fast Boot package response stream adoption (hopscotch#803); fixes corrupt Fast Boot binaries that failed `/fast-boot-inspect`

# 1.2.15
- rebuild from hopscotch `3.1.8-1` with Fast Boot package-time `noRoot: true` (hopscotch#801)

# 1.2.14
- rebuild from hopscotch `3.1.8-1` so expand-includes.js loads under agent 3.1.8 include expansion

# 1.2.9
- updates packager to use schemas

# 1.2.7
- removes logging

# Bootstrap detail

`allowHttpServerAccess` allows for api access to the packager.
`allowFileAccess` allows for access to resource directories, and when comparing workflows: workflow directories.

These data structures wire in the resource and workflows directories
```
"data": {
    "resourceIds": [
        "communityResources",
        "localResources",
        "anotherLotOfResources"
    ],
    "workflowSourceIds": [
        "compareWorkflow1",
        "compareWorkflow2"
    ]
}
```

Example bootstrap:
```
{
  "deploymentId": "opscotch-packager",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-packager-1.0.0/opscotch-packager.oapp",
  "persistenceRoot": "persistence",
  "allowHttpServerAccess": [
    {
      "id": "api",
      "port": 39575
    }
  ],
  "allowFileAccess": [
    {
      "id": "communityResources",
      "directoryOrFile": "/opscotch-community/resources",
      "READ": true,
      "LIST": true
    },
    {
      "id": "localResources",
      "directoryOrFile": "/localapp/resources",
      "READ": true,
      "LIST": true
    },
    {
      "id": "anotherLotOfResources",
      "directoryOrFile": "/localapp/moreResources",
      "READ": true,
      "LIST": true
    },
    {
      "id": "compareWorkflow1",
      "directoryOrFile": "/localapp/workflow1",
      "READ": true,
      "LIST": true
    },
    {
      "id": "compareWorkflow2",
      "directoryOrFile": "/localapp/workflow1",
      "READ": true,
      "LIST": true
    }
  ],
  "data": {
    "resourceIds": [
      "communityResources",
      "localResources",
      "anotherLotOfResources"
    ],
    "workflowSourceIds": [
      "compareWorkflow1",
      "compareWorkflow2"
    ]
  },
  "packaging": {
    "packageId": "opscotch-packager",
    "packagerIdentities": [
      "opscotch-packager-identiy"
    ],
    "requiredSigners": [
      {
        "id": "opscotch-app",
        "description": "Official opscotch app"
      },
      {
        "id": "opscotch-packager-app",
        "description": "Official opscotch Packager"
      },
      {
        "id": "opscotch-packager-1.x",
        "description": "Opscotch Packager v2 version 1.x lock"
      }
    ]
  },
  "keys": [
    {
      "id": "opscotch-packager-identiy",
      "type": "public",
      "purpose": "authenticated",
      "keyHex": "D1F8F5CD6424A638A938903EBEA7C140A678873417E5642A3993D2C1BE74A01E"
    },
    {
      "id": "opscotch-app",
      "type": "public",
      "purpose": "sign",
      "keyHex": "8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874"
    },
    {
      "id": "opscotch-packager-app",
      "type": "public",
      "purpose": "sign",
      "keyHex": "6D9841078C83239B1CF148BF92A533A4C8BA4901DA0AD1ADDE2FE2D23BA3F156"
    },
    {
      "id": "opscotch-packager-1.x",
      "type": "public",
      "purpose": "sign",
      "keyHex": "5912C087D6C958A84433F666784CE228B17EF34E39E5D9C7FD2BBA5927A760F9"
    }
  ]
}
```

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-packager-1.2.21/opscotch-packager.oapp",
  "packaging": {
    "packageId": "opscotch-packager",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-packager-app"
      },
      {
        "id": "opscotch-packager-1.x"
      },
      {
        "id": "opscotch-packager-schema-3.1.8"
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
      "id": "opscotch-packager-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "6D9841078C83239B1CF148BF92A533A4C8BA4901DA0AD1ADDE2FE2D23BA3F156"
    },
    {
      "id": "opscotch-packager-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "5912C087D6C958A84433F666784CE228B17EF34E39E5D9C7FD2BBA5927A760F9"
    },
    {
      "id": "opscotch-packager-schema-3.1.8",
      "purpose": "sign",
      "type": "public",
      "keyHex": "E1D84B260E7454649D315C2D0B6C9C98E9E1514CDE06F887EEB55F4BE29BC5A1"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-packager-1.2.21
- Docker Image: `ghcr.io/opscotch/opscotch-packager:1.2.21`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-packager/1.2.21/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-packager:1.2.21 AS opscotch-packager
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-packager /apps/opscotch-packager.oapp /apps/opscotch-packager

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-packager-app` | `6D9841078C83239B1CF148BF92A533A4C8BA4901DA0AD1ADDE2FE2D23BA3F156` |
| `opscotch-packager-1.x` | `5912C087D6C958A84433F666784CE228B17EF34E39E5D9C7FD2BBA5927A760F9` |
| `opscotch-packager-schema-3.1.8` | `E1D84B260E7454649D315C2D0B6C9C98E9E1514CDE06F887EEB55F4BE29BC5A1` |

## Verify Artifact

Download `opscotch-packager.oapp`, `opscotch-packager.oapp.sig`, and `opscotch-packager.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-packager.oapp.sig \
  --certificate opscotch-packager.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-packager.oapp
```
