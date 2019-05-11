There are so many extensions for Azure DevOps Pipelines that it is hard to know where to start.  This wiki will explain the basics of applying DevOps to your Data Warehouse.  The table of contents on the right lists the main pages in the wiki.

The first steps you need to take are:

1. Set up your development desktop
1. Set up a build server and install the [Azure Pipelines self-hosted agent](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/agents?view=azure-devops)
1. Put your databases, cubes and SSIS packages under source code control by importing them into SQL Server Data Tools (SSDT)
1. Set up an Azure DevOps Pipeline which builds all components

When you have done all the above, you are ready to extend your Azure DevOps Pipeline by having the agent deploy the databases, cubes and SSIS packages to a build server, load test data and then run a set of automated tests against all the components.


