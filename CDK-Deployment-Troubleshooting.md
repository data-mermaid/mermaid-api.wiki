When performing a CDK deploy, it can be difficult to see what is happening, when the deploy is taking a long time and could the the result of an error.

Effective troubleshooting requires knowledge of how the process works, and common errors to look for. This document will describe the process and some of the common errors with resolutions.

## Process

In general the deployment process occurs in the general steps:
- The CDK CLI is used to initiate the deployment
- The CDK process will first build the local Assets and publish to destinations. (typically Docker images, or Lambda source code)
- Once the Assets are handled, CDK generate the Cloudformation templates, create a Cloudformation changeset, and initiates the Cloudformation update.
- From this point on, the CDK will provide a log of the Cloudformation events. Cloudformation handles the actual resource updates. 
  - This includes updating ECS services with the new Asset versions (docker images), which is of most note. 

## Common Errors

The below is not a comprehensive list of errors. It will start with the most common, and will be updated continuously with new errors. This wiki is meant for the operations team, to quickly identify deploy issues, as there is no full time operations person.

### ECS Deploy Errors

