# Opscotch Startup Orchestrator

This package exposes a small composite coordinator app that runs an ordered startup plan across sibling deployments.

## 3.0.0

- Package the workflow from opscotch-community `3.1.8` (`apps/startup-orchestrator`).
- Publish as a public package (`confidentiality: false`) with the 3.x signing lock.

## 2.0.0

- Rebuild on community and hopscotch `3.1.8` with the 2.x signing lock.

## Purpose

Use this app when a composite needs deterministic startup sequencing without hard-coding sibling knowledge into the participating apps.

Typical uses include:

- registering composite participants with a shared framework
- activating listeners or polling loops only after registration completes
- replaying composite startup order after a coordinated reload

## Bootstrap details

The orchestrator expects a `startupPlan` array in deployment `data`. Each entry names a deployment access id and step id to call.

```json
{
    "deploymentId": "startup-orchestrator",
    "packaging": {
        "packageId": "opscotch-startup-orchestrator"
    },
    "remoteConfiguration": "/apps/opscotch-startup-orchestrator.oapp",
    "startupPriority": 100,
    "allowDeploymentAccess": [
        {
            "id": "participant-a",
            "deploymentId": "participant-a",
            "access": "call"
        },
        {
            "id": "participant-b",
            "deploymentId": "participant-b",
            "access": "call"
        }
    ],
    "data": {
        "startupPlan": [
            {
                "deploymentAccessId": "participant-a",
                "stepId": "register-capabilities"
            },
            {
                "deploymentAccessId": "participant-b",
                "stepId": "activate-runtime"
            }
        ]
    }
}
```

## Participant expectations

Apps called by the orchestrator should expose explicit cross-deployment integration steps such as:

- `register-*`
- `activate-*`
- `reconcile-*`

If those apps also support standalone mode, any autonomous startup behavior should be disable-able through bootstrap `data`.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-startup-orchestrator-3.0.0/opscotch-startup-orchestrator.oapp",
  "packaging": {
    "packageId": "opscotch-startup-orchestrator",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-startup-orchestrator-app"
      },
      {
        "id": "opscotch-startup-orchestrator-3.x"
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
      "id": "opscotch-startup-orchestrator-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "0FFC4A0A53B822930DF4B7C0EE8695B514F804066E3E19337DA1D87116B86CD3"
    },
    {
      "id": "opscotch-startup-orchestrator-3.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "DA37CEC59E5E3C89C633B24241AA617ADFC5256C622719CB97E472A825F2DCAA"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-startup-orchestrator-3.0.0
- Docker Image: `ghcr.io/opscotch/opscotch-startup-orchestrator:3.0.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-startup-orchestrator/3.0.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-startup-orchestrator:3.0.0 AS opscotch-startup-orchestrator
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-startup-orchestrator /apps/opscotch-startup-orchestrator.oapp /apps/opscotch-startup-orchestrator

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-startup-orchestrator-app` | `0FFC4A0A53B822930DF4B7C0EE8695B514F804066E3E19337DA1D87116B86CD3` |
| `opscotch-startup-orchestrator-3.x` | `DA37CEC59E5E3C89C633B24241AA617ADFC5256C622719CB97E472A825F2DCAA` |

## Verify Artifact

Download `opscotch-startup-orchestrator.oapp`, `opscotch-startup-orchestrator.oapp.sig`, and `opscotch-startup-orchestrator.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-startup-orchestrator.oapp.sig \
  --certificate opscotch-startup-orchestrator.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-startup-orchestrator.oapp
```
