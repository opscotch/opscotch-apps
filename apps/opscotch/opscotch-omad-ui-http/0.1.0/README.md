# opscotch-omad-ui-http

## 0.1.0

- First public package that serves the OMAD UI zip over HTTP.
- Pair with `opscotch-http-file-sync` 1.1.0 so a missing zip is downloaded before the UI is served, including GitHub release `302` redirects.
- Set `Content-Type` from the zip entry extension so browsers can load `index.html`, JavaScript modules, and CSS.

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-omad-ui-http-0.1.0/opscotch-omad-ui-http.oapp",
  "packaging": {
    "packageId": "opscotch-omad-ui-http",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-omad-ui-http-app"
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
      "id": "opscotch-omad-ui-http-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "E6608C44C4E97FBE5929EFA17A000A7979B94023D5E514774A35109C6C2BAD27"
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

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-omad-ui-http-0.1.0
- Docker Image: `ghcr.io/opscotch/opscotch-omad-ui-http:0.1.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-omad-ui-http/0.1.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-omad-ui-http:0.1.0 AS opscotch-omad-ui-http
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-omad-ui-http /apps/opscotch-omad-ui-http.oapp /apps/opscotch-omad-ui-http

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-omad-ui-http-app` | `E6608C44C4E97FBE5929EFA17A000A7979B94023D5E514774A35109C6C2BAD27` |
| `opscotch-omad-1.x` | `C97D6842EF1F9A6D474D4B42DA31E2D0F2BF182E80F9515380723E269022C42F` |

## Verify Artifact

Download `opscotch-omad-ui-http.oapp`, `opscotch-omad-ui-http.oapp.sig`, and `opscotch-omad-ui-http.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-omad-ui-http.oapp.sig \
  --certificate opscotch-omad-ui-http.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-omad-ui-http.oapp
```
