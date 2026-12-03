# Opscotch AWS Services integration

This package allows Opscotch to integrate with AWS Services workflows.

## 2.0.1

- Package against community `3.1.8` tip including S3 BodyBase64 `setStream` (opscotch-community#81) so PutObject sends binary parquet bytes instead of a ByteBufferHandle id string.
- Built with packager `ghcr.io/opscotch/opscotch-packager-standalone:3.1.8.9`.

## 2.0.0

- First **public** package (`confidentiality: false`, encoding v5) on the 2.x signing line (`opscotch-aws-services-2.x`).
- Package against community `3.1.8` tip `9d67744` (opscotch-community#80): S3 `UNSIGNED-PAYLOAD` / `x-amz-content-sha256`, virtual-hosted `urlGenerator` (`addressingStyle`), and S3 resource diagnostics.
- Built with packager `ghcr.io/opscotch/opscotch-packager-standalone:3.1.8.9`.

## 1.0.9

- Package against community `3.1.8` tip including virtual-hosted S3 URL generation (`addressingStyle=virtual`) (opscotch-community#77 / #74).

## 1.0.8

- Package against community `3.1.8` tip including S3 SigV4 `disableDoubleEncoding` for pre-encoded Athena path keys (opscotch-community#76).

## 1.0.7

- Package against community `3.1.8` tip including S3 path-segment encoding for Athena keys (`year=YYYY`) (opscotch-community#75 / #74).

## 1.0.6

- Package against community `3.1.8` tip including SigV4 fix for binary PutObject (opscotch-community#73 / #72): prefer `x-amz-content-sha256` as the canonical payload hash so BodyBase64 Parquet uploads no longer 403.

## 1.0.5

- Package against community `3.1.8` tip including `s3-request` **BodyBase64** PutObject (opscotch-community#70) for binary Parquet uploads (`metric-store-s3` / apps-source#464).
- `Body` (UTF-8 string) remains the path for JSON object binders; opaque GetObject non-JSON bodies are wrapped as `{ BodyBase64 }`.

## 1.0.4

- Package against community `3.1.8` tip including `s3-request` (opscotch-community#69).
- Callers that write objects need bootstrap `allowExternalHostAccess` for `s3` (see community aws-services bootstrap).

## Bootstrap details

It is safe to set `"deferLoading" : "true"` so that this loads on first request.

It is important to add `allowExternalHostAccess` hosts for the services that you need to use. 

The `sts` host should always be added.

A fully exhaustive list of available hosts can be found [here](https://github.com/opscotch/opscotch-community/blob/3.1.8/apps/aws/aws-services/bootstrap.json)

```
{
    "deploymentId": "aws-services",
    "packaging": {
        "packageId": "opscotch-aws-services"
    },
    "remoteConfiguration": "/apps/opscotch-aws-services.oapp",
    "deferLoading" : "true",
    "allowExternalHostAccess": [
        {
            "id": "sts",
            "host": "https://sts.amazonaws.com",
            "data": {
                "region": "us-east-1",
                "host": "sts.amazonaws.com",
                "service": "sts",
                "accessKey": "${AWS_ACCESS_KEY_ID}",
                "secretKey": "${AWS_SECRET_ACCESS_KEY}",
                "amzSecurityToken": "${AWS_SESSION_TOKEN}"
            }
        },
        {
            "id": "sqs",
            "host": "https://sqs.${AWS_REGION}.amazonaws.com",
            "data": {
                "host": "sqs.${AWS_REGION}.amazonaws.com",
                "service": "sqs"
            }
        },
        {
            "id": "ses",
            "host": "https://email.${AWS_REGION}.amazonaws.com",
            "data": {
                "host": "email.${AWS_REGION}.amazonaws.com",
                "service": "ses"
            }
        }
    ],
    "allowDeploymentAccess": [
        {
            "id": "callers",
            "access": "receive",
            "anyDeployment": true
        }
    ],
    "data": {
        "awsRegion": "${AWS_REGION}",
        "awsAccount": "${AWS_ACCOUNT}"
    }
}
```

## Calling example

Review [the config](https://github.com/opscotch/opscotch-community/blob/3.1.8/apps/aws/aws-services/aws-services.config.json) to see the available steps, for example `sns-request`, `s3-request`, `ec2-request` etc.

Here is how you call an aws service:

```
var response = context.sendToStep(`aws-services`, `sqs-request`, JSON.stringify( { aws_sqs_queue : 'test-queue', action : 'SendMessage', params : { MessageBody : `some body` } } ))
```

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-aws-services-2.0.1/opscotch-aws-services.oapp",
  "packaging": {
    "packageId": "opscotch-aws-services",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-aws-services-app"
      },
      {
        "id": "opscotch-aws-services-1.x"
      },
      {
        "id": "opscotch-aws-services-2.x"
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
      "id": "opscotch-aws-services-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "03DBDC90F71E53AA84CD4FAA8BC8E5025743E55385C4163EE92B2FFA33EBA457"
    },
    {
      "id": "opscotch-aws-services-1.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "2C2698E5C868257C58A6B1D6D2D81388403FA0ED1A159068EEFB0F4DF87A3535"
    },
    {
      "id": "opscotch-aws-services-2.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "C15BA272019993096C73DCFB45ADFA9C8AA68F6C4306EAA62A34368234D349B3"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-aws-services-2.0.1
- Docker Image: `ghcr.io/opscotch/opscotch-aws-services:2.0.1`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-aws-services/2.0.1/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-aws-services:2.0.1 AS opscotch-aws-services
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-aws-services /apps/opscotch-aws-services.oapp /apps/opscotch-aws-services

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-aws-services-app` | `03DBDC90F71E53AA84CD4FAA8BC8E5025743E55385C4163EE92B2FFA33EBA457` |
| `opscotch-aws-services-1.x` | `2C2698E5C868257C58A6B1D6D2D81388403FA0ED1A159068EEFB0F4DF87A3535` |
| `opscotch-aws-services-2.x` | `C15BA272019993096C73DCFB45ADFA9C8AA68F6C4306EAA62A34368234D349B3` |

## Verify Artifact

Download `opscotch-aws-services.oapp`, `opscotch-aws-services.oapp.sig`, and `opscotch-aws-services.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-aws-services.oapp.sig \
  --certificate opscotch-aws-services.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-aws-services.oapp
```
