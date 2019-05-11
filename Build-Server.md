# Setting up your Build Server

[Azure Pipelines](https://azure.microsoft.com/en-gb/services/devops/pipelines) provides access to a range of [Microsoft-hosted agents](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/hosted?view=azure-devops).  These can be used to build your SQL Server projects, which gives you some faith in the quality of your software.  However, these hosted agents can only deploy to Azure-hosted services such as [Azure SQL Database](https://azure.microsoft.com/en-gb/services/sql-database/) and [Azure Analysis Services](https://azure.microsoft.com/en-gb/services/analysis-services/).  SSIS and SSRS projects are left out in the cold.

To effectively work with on-premise SQL Server instances, you need a in-house build server with the
[Azure Pipelines self-hosted agent](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/agents?view=azure-devops) installed.

Set up a [[Build Server]] and install the