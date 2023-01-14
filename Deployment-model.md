![deployment_model](https://user-images.githubusercontent.com/57559998/212465475-f715ffd0-485e-4f45-8673-95049716788e.png)
- Desktop application is .NET WPF application installed on users PC.
- SQL DB is SQL Database deployed using Azure Cloud.
- Currency API is API provided by third-party company (National Bank of Ukraine) for gathering currency rates.

Deployment process:
1) Clone project (https://github.com/TroianArt/FundsManager) using git clone command.
2) Download Visual Studio and WPF dependencies.
3) Create SQL Database in Azure Cloud: [Guide](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart?view=azuresql&tabs=azure-portal)
4) Run server.
5) Provide database connection string in applications code.
6) Open and compile a project in Visual Studio. (Alternatively you can use [MSBuild](https://learn.microsoft.com/en-us/visualstudio/msbuild/walkthrough-using-msbuild?view=vs-2022) for compiling using PowerShell)