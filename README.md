# Deploying Azure Container Instances with an ARM Template

## Objective

Deploy an Azure Container Instance declaratively with an Azure Resource Manager template, verify the container group in the Azure Portal, and validate the web workload in a browser.

## Resources Created

- Container group `instancecontainer` in East US, Standard SKU, Linux
- 1 vCPU and 2 GB memory, restart policy Always
- Container image `mcr.microsoft.com/azuredocs/aci-helloworld`
- Public IP address exposing HTTP port 80
- ARM template `template.json` at the repository root

## Implementation

### 1. Upload and deploy the ARM template

Uploaded `template.json` to Azure Cloud Shell and ran an Azure Resource Manager group deployment with `instancecontainer` as the container group name parameter.

![Upload and deploy ARM template](images/02-upload-arm-template.png)

### 2. Verify the container instance

Inspected `instancecontainer` in the Azure Portal and confirmed the container group was Running with a Succeeded provisioning state on the Standard SKU.

![Verify container instance](images/03-verify-container-instance.png)

### 3. Review the deployed resources

Reviewed the resource group to confirm the container instance resource was created in East US.

![Resource group resources](images/01-resource-group-resources.png)

## Validation

Opened the public IP address in a web browser. The container responded on port 80 with the Welcome to Azure Container Instances page.

![Validate web application](images/04-validate-web-application.png)

## Key Learnings

- Declarative deployment with ARM templates
- Azure Cloud Shell template upload and group deployment
- Azure Container Instances configuration and public IP exposure
- Validating a containerised web workload
