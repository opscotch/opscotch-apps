# Opscotch HTTP App Proxy

This package exposes one public HTTP port and maps request paths onto Opscotch apps whose HTTP receivers are internal.

## 1.1.0

- Rebuild from opscotch-community `3.1.8` so the package forwards bootstrap-allowed request and response headers.
- Keep the previous `content-type` behaviour when `allowedRequestHeaders` or `allowedResponseHeaders` is omitted.

## 1.0.0

- First public package from opscotch-community `3.1.8` (`apps/http-app-proxy`).
- Publish as a public package (`confidentiality: false`) with the 1.x signing lock.

## Purpose

Use this app when several Opscotch apps should share one HTTP listener. Each request path is matched against bootstrap `data.routes`. A matching prefix is forwarded in-process to the configured backend deployment. Backend apps set `allowHttpServerAccess[].inProcOnly` so they do not bind their own ports. Unmatched paths return `404`. An unreachable backend returns `502`.

Longest prefix wins. `stripPrefix` defaults to `true`. Each backend keeps its own HTTP paths, methods, authentication, and status codes. The proxy copies the backend status and body back to the client. Header forwarding is controlled by bootstrap `data.allowedRequestHeaders` and `data.allowedResponseHeaders`. When a list is omitted, the proxy keeps the previous `content-type` behaviour.

`GET /_proxy/health` is answered by the proxy.

## Bootstrap details

The proxy listens on one HTTP port. Give backend deployments a lower `startupPriority` than the proxy. Adding a backend is a bootstrap change and needs an agent restart.

```json
{
    "deploymentId": "http-app-proxy",
    "startupPriority": 20,
    "packaging": {
        "packageId": "opscotch-http-app-proxy"
    },
    "remoteConfiguration": "/apps/opscotch-http-app-proxy.oapp",
    "data": {
        "routes": [
            {
                "prefix": "/alpha",
                "hostId": "alpha",
                "stripPrefix": true
            }
        ],
        "allowedRequestHeaders": [
            "accept",
            "authorization",
            "content-type",
            "origin",
            "access-control-request-method",
            "access-control-request-headers"
        ],
        "allowedResponseHeaders": [
            "content-type",
            "cache-control",
            "location",
            "www-authenticate",
            "set-cookie",
            "access-control-allow-origin",
            "access-control-allow-methods",
            "access-control-allow-headers",
            "access-control-allow-private-network",
            "access-control-max-age"
        ]
    },
    "allowHttpServerAccess": [
        {
            "id": "public",
            "port": 18080,
            "bindAddress": "127.0.0.1"
        },
        {
            "id": "unmatched",
            "inProcOnly": true
        }
    ],
    "allowExternalHostAccess": [
        {
            "id": "unmatched",
            "transport": "inProc",
            "inProcServerId": "unmatched",
            "allowList": [
                { "method": "GET", "uriPattern": ".*" },
                { "method": "POST", "uriPattern": ".*" }
            ]
        },
        {
            "id": "alpha",
            "transport": "inProc",
            "inProcServerId": "internal",
            "inProcDeploymentId": "http-app-proxy-alpha",
            "allowList": [
                { "method": "GET", "uriPattern": ".*" },
                { "method": "POST", "uriPattern": ".*" }
            ]
        }
    ]
}
```

Each backend needs an internal HTTP server:

```json
{
    "deploymentId": "http-app-proxy-alpha",
    "startupPriority": 10,
    "allowHttpServerAccess": [
        {
            "id": "internal",
            "inProcOnly": true
        }
    ]
}
```

## Limits

The first version forwards text request bodies from the HTTP trigger wrapper. Binary and multipart proxying is out of scope. TLS stays outside this app.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-http-app-proxy-1.1.0/opscotch-http-app-proxy.oapp",
  "packaging": {
    "packageId": "opscotch-http-app-proxy",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-http-app-proxy-app"
      },
      {
        "id": "opscotch-http-app-proxy-1.x"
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
      "id": "opscotch-http-app-proxy-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "D821478E394BF0BA67ECED253EC3402D7DA2027D3C9EE91A8C88DB5F3090D098"
    },
    {
      "id": "opscotch-http-app-proxy-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "6B4B685B379E70BCCCE07F56E0336A08450233AE4D9EB12C152435C0C2589171"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-http-app-proxy-1.1.0
- Docker Image: `ghcr.io/opscotch/opscotch-http-app-proxy:1.1.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-http-app-proxy/1.1.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-http-app-proxy:1.1.0 AS opscotch-http-app-proxy
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-http-app-proxy /apps/opscotch-http-app-proxy.oapp /apps/opscotch-http-app-proxy

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-http-app-proxy-app` | `D821478E394BF0BA67ECED253EC3402D7DA2027D3C9EE91A8C88DB5F3090D098` |
| `opscotch-http-app-proxy-1.x` | `6B4B685B379E70BCCCE07F56E0336A08450233AE4D9EB12C152435C0C2589171` |

## Verify Artifact

Download `opscotch-http-app-proxy.oapp`, `opscotch-http-app-proxy.oapp.sig`, and `opscotch-http-app-proxy.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-http-app-proxy.oapp.sig \
  --certificate opscotch-http-app-proxy.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-http-app-proxy.oapp
```
