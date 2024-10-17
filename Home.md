# ARM Templates for Function App Deployment

This repo contains currently available Azure Resource Manager templates for deploying Function App with recommended settings and best practices. 

This repo also contains wiki pages on the following:

1. [Best Practices Guide](Best-Practices-Guide)
2. [Frequently Asked Questions (FAQs)](Frequently-Asked-Questions-(FAQs))
3. [Important App Settings for Function Apps](App-Settings-for-Function-Apps)
4. [ARM Templates for Function App with different Hosting Plans](ARM-Templates-for-Function-Apps-with-different-Hosting-Plans)

Templates for the following OS and SKU are available:

1. Create [Function App with Consumption Plan on Linux](../blob/main/function-app-linux-consumption)
2. Create [Function App with Consumption Plan on Windows](../blob/main/function-app-windows-consumption)
3. Create [Function App with Premium Plan](../blob/main/function-app-premium-plan) on Windows/Linux
4. Create [Function App with Dedicated Plan](../blob/main/function-app-dedicated-plan) on Windows/Linux
5. Create [Function App with Flex Consumption Plan on Linux](../blob/main/function-app-linux-flex-consumption)

Templates for the following deployment and networking scenarios are available:

1. Create [Function App with a Deployment Slot](../blob/main/function-app-deployment-slot)
2. Create [Function App with Virtual Network Integration](../blob/main/function-app-vnet-integration)
3. Create [Function App with Azure Storage private endpoints](../blob/main/function-app-storage-private-endpoints)
4. Create [Function App with private endpoints and Azure Storage with private endpoints](../blob/main/function-app-private-endpoints-storage-private-endpoints)
    - Deploy [Function App with ARM template using Az CLI](../blob/main/zip-deploy-arm-az-cli)
    - Deploy [Function App with ARM template in GitHub Workflow](../blob/main/zip-deploy-arm-github-workflow)
5. Deploy [Function App with ZipDeploy using Run From Package](../blob/main/zip-deploy-run-from-package)

For more information on deploying ARM template, please refer: [Deploy resources with ARM templates](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-portal)


