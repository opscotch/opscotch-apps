# Opscotch MCP Framework

This package exposes the reusable Opscotch MCP Framework as a packaged public app.

## 2.0.0

- First public package on community `3.1.8` with the 2.x signing lock (`confidentiality: false`).

## Bootstrap details

Run this deployment before sibling apps that register tools, prompts, or resources into it.

Each sibling deployment should:

- add an `allowDeploymentAccess` entry with `access: "call"` to deployment `mcp-framework`
- add a `runOnce` step that sends its registration payload to framework step `register`
- expose any callback steps referenced by registered tools, resources, or prompts

The framework deployment must also include `allowDeploymentAccess` entries with `access: "call"` for every sibling callback target it needs to invoke.

```
{
    "deploymentId": "mcp-framework",
    "packaging": {
        "packageId": "opscotch-mcp-framework"
    },
    "remoteConfiguration": "/apps/opscotch-mcp-framework.oapp",
    "startupPriority": 10,
    "allowHttpServerAccess": [
        {
            "id": "mcp-http",
            "port": 39590,
            "bindAddress": "127.0.0.1"
        }
    ],
    "allowDeploymentAccess": [
        {
            "id": "mcp-register",
            "access": "receive",
            "anyDeployment": true
        }
    ]
}
```

## Included MCP surface

- `POST /mcp`
- `GET /mcp`
- `GET /mcp` returns a lightweight JSON `200 OK` warm-up response
- `initialize`
- `ping`
- `tools/list`
- `tools/call`
- `resources/list`
- `resources/read`
- `prompts/list`
- `prompts/get`

## Registration model

Tools and prompts are normalized to `namespace.name`. Resource URIs must already be globally unique. Re-registering the same namespace requires `"replace": true`.

See the source app documentation at `community/opscotch-community/apps/mcp-framework/README.md` for a full registration payload example and sample sibling app wiring.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-mcp-framework-2.0.0/opscotch-mcp-framework.oapp",
  "packaging": {
    "packageId": "opscotch-mcp-framework",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-mcp-framework-app"
      },
      {
        "id": "opscotch-mcp-framework-2.x"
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
      "id": "opscotch-mcp-framework-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "BBFC4D442A70486F4D4D5217AD0B57F24ED558AECC9AB9459D1F972F972F8B8C"
    },
    {
      "id": "opscotch-mcp-framework-2.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "911C655E8950930607A27A1EC051AF3B8FCD511EF9D1E365C7A85F51ABCDB34C"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-mcp-framework-2.0.0
- Docker Image: `ghcr.io/opscotch/opscotch-mcp-framework:2.0.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-mcp-framework/2.0.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-mcp-framework:2.0.0 AS opscotch-mcp-framework
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-mcp-framework /apps/opscotch-mcp-framework.oapp /apps/opscotch-mcp-framework

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-mcp-framework-app` | `BBFC4D442A70486F4D4D5217AD0B57F24ED558AECC9AB9459D1F972F972F8B8C` |
| `opscotch-mcp-framework-2.x` | `911C655E8950930607A27A1EC051AF3B8FCD511EF9D1E365C7A85F51ABCDB34C` |

## Verify Artifact

Download `opscotch-mcp-framework.oapp`, `opscotch-mcp-framework.oapp.sig`, and `opscotch-mcp-framework.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-mcp-framework.oapp.sig \
  --certificate opscotch-mcp-framework.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-mcp-framework.oapp
```
