# Opscoth AWS Lambda integration

This package allows opscotch to run as a AWS lambda function.

## 2.0.0

- First public package on community `3.1.8` with the 2.x signing lock (`confidentiality: false`).
- Includes the AWS Lambda post-process reply path from opscotch-community#33.

## Bootstrap details

When using this as an AWS Lambda function it is critical that this app starts first.

The `deferLoading` and `startupPriority` settings are critical.

AWS will supply the `${AWS_LAMBDA_RUNTIME_API}`.

Use `allowDeploymentAccess` to declare which deploymentId the lamdba payloads should be sent to. Use the "data.eventRouting" to declare which step to send the payload to.

```
{
    "deferLoading" : "false",
    "startupPriority": 1,
    "deploymentId": "lambda",
    "packaging": {
        "packageId": "opscotch-aws-lambda",
    },
    "remoteConfiguration": "/apps/opscotch-aws-lambda.oapp",
    "allowExternalHostAccess": [
        {
            "id": "aws-lambda-runtime-api",
            "host": "http://${AWS_LAMBDA_RUNTIME_API}"
        }
    ],
    "allowDeploymentAccess": [
        {
            "id": "aws-lambda-processor",
            "access": "call",
            "deploymentId": "your-processor"
        }
    ]
    "data": {
        "eventRouting": {
            "apigw-v2": {
                "deploymentAccessId": "aws-lambda-processor",
                "stepId": "<your apigw-v2 step>"
            },
            "sqs": {
                "deploymentAccessId": "aws-lambda-processor",
                "stepId": "<your sqs step>"
            }
        }
    }
}
```

# Packaging and keys

```json
{
  "deploymentId": "",
  "remoteConfiguration": "https://github.com/opscotch/opscotch-apps/releases/download/opscotch-aws-lambda-2.0.0/opscotch-aws-lambda.oapp",
  "packaging": {
    "packageId": "opscotch-aws-lambda",
    "requiredSigners": [
      {
        "id": "opscotch-app"
      },
      {
        "id": "opscotch-aws-lambda-app"
      },
      {
        "id": "opscotch-aws-lambda-2.x"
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
      "id": "opscotch-aws-lambda-app",
      "purpose": "sign",
      "type": "public",
      "keyHex": "F0F2BED9A53B5BA618868CDD2D248ED2ACC35959E14CC5A614D0F10945352351"
    },
    {
      "id": "opscotch-aws-lambda-2.x",
      "purpose": "sign",
      "type": "public",
      "keyHex": "9BA9680495197E9032E68B7F4F2D9BE0B32DD9CCECAE3779E6ED81714CD0BAB8"
    }
  ]
}
```

## Release Links

- Release: https://github.com/opscotch/opscotch-apps/releases/tag/opscotch-aws-lambda-2.0.0
- Docker Image: `ghcr.io/opscotch/opscotch-aws-lambda:2.0.0`
- Catalog: https://github.com/opscotch/opscotch-apps/blob/main/apps/opscotch/opscotch-aws-lambda/2.0.0/README.md

To use this as a docker image, here is an example Dockerfile:

```Dockerfile
FROM ghcr.io/opscotch/opscotch-aws-lambda:2.0.0 AS opscotch-aws-lambda
FROM ghcr.io/opscotch/opscotch-agent:latest

COPY --from=opscotch-aws-lambda /apps/opscotch-aws-lambda.oapp /apps/opscotch-aws-lambda

# your custom bootstrap
COPY bootstrap.json /config/bootstrap.json
```

## Signing Public Keys

| Key ID | Public Key |
| --- | --- |
| `opscotch-app` | `8C9AED01FF5E6695E4464E754697F22D653A9FB35E1233627D81D91F89CF2874` |
| `opscotch-aws-lambda-app` | `F0F2BED9A53B5BA618868CDD2D248ED2ACC35959E14CC5A614D0F10945352351` |
| `opscotch-aws-lambda-2.x` | `9BA9680495197E9032E68B7F4F2D9BE0B32DD9CCECAE3779E6ED81714CD0BAB8` |

## Verify Artifact

Download `opscotch-aws-lambda.oapp`, `opscotch-aws-lambda.oapp.sig`, and `opscotch-aws-lambda.oapp.pem` from the release, then run:

```bash
cosign verify-blob \
  --signature opscotch-aws-lambda.oapp.sig \
  --certificate opscotch-aws-lambda.oapp.pem \
  --certificate-identity-regexp '^https://github.com/opscotch/builder/.github/workflows/app-release.yml@refs/(heads|tags)/.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  opscotch-aws-lambda.oapp
```
