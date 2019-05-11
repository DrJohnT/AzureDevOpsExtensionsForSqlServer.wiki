One of the great things about the Microsoft development tools is that you can keep your desktop up-to-date, yet still develop for older SQL Server platforms.  Unlike some earlier releases, Visual Studio 2017 is extremely stable, so we highly recommend upgrading your desktop tools to this version.

## Minimum Toolset

As a minimum, you will need to have the following installed on your desktop machine:
* [Visual Studio 2017](https://visualstudio.microsoft.com/downloads/)
* [SQL Server Data Tools (SSDT) for Visual Studio](https://docs.microsoft.com/en-us/sql/ssdt/download-sql-server-data-tools-ssdt?view=sql-server-2017) adds support for Analysis Services, Integration Services and Reporting Services to Visual Studio
* [SQL Server Management Studio (SSMS)](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017)
* [BI Developer Extensions](https://bideveloperextensions.github.io/downloads/) for Visual Studio (formally BIDS Helper)

## T-SQL Development Tools
Apart from SSDT and SSMS outlined above, you may consider extending your toolset with the following:
* [RedGate SQL Search](https://www.red-gate.com/products/sql-development/sql-search/) a free tool to search your SQL code on your deployed databases
* [RedGate SQL Toolbelt Essentials](https://www.red-gate.com/Dynamic/purchase/product/sqldatacompare) a paid for toolset which encompasses 10 tools including:

    * [SQL Prompt](https://www.red-gate.com/products/sql-development/sql-prompt/) which helps you write, format, analyze and refactor your SQL effortlessly
    * [SQL Schema Compare](https://www.red-gate.com/products/sql-development/sql-compare/)
    * [SQL Data Compare]()
    * [SQL Data Generator](https://www.red-gate.com/products/sql-development/sql-data-generator/)
    * NOTE: Do not make the mistake of using SQL Source Control product as this works counter to how SSDT operates.

## SSIS Development Tools
We strongly recommend developing all your new SSIS packages using BIML.  [Cathrine Wilhelmsen](https://www.cathrinewilhelmsen.net/biml/) has published many blogs and useful guides to BIML development on her web site.
* [Varigence BIML Express](https://varigence.com/bimlexpress) extension for Visual Studio

## SSAS Tabular Cube Development Tools
* [BISM Normalizer](https://marketplace.visualstudio.com/items?itemName=ChristianWade.BISMNormalizer3) for
* [DAX Studio](https://daxstudio.org/) for DAX query development
* [Tabular Editor](https://tabulareditor.github.io/) alternative editor to Visual Studio

## Test Development Tools
* [SSDT Unit Tests](https://blogs.msdn.microsoft.com/ssdt/2012/12/07/getting-started-with-sql-server-database-unit-testing-in-ssdt/) simple test framework built into Visual Studio but often overlooked
* [tSQLt](https://tsqlt.org/) open source database unit testing framework for SQL Server
* [NBi open-source framework for testing your Business Intelligence solutions](http://www.nbi.io/)
* [SpecFlow](https://specflow.org/) is an extensible test framework which supports natual language test development

## BI Visualization Tools
* [Microsoft Power BI](https://powerbi.microsoft.com/en-us/desktop/)
* [Develop R visualization in Power BI](https://docs.microsoft.com/en-us/power-bi/desktop-r-visuals)

## Other Tools
* [Microsoft Power Platform](https://docs.microsoft.com/en-us/business-applications-release-notes/April19/index) combines Power BI, PowerApps, Microsoft Flow, and Common Data Service for Apps into an integrated toolset you can use to extend, customize, and integrate Office 365 and Dynamics 365 into your environment.
* [Beyond Compare 4](https://www.scootersoftware.com/download.php) is great for comparing auto-generated files with each other