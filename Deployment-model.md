![FSDFS drawio (6)](https://user-images.githubusercontent.com/57559998/212465441-56eff40c-e00d-43e7-9fbf-03ff002ac0a8.png)
![FSDFS drawio (8)](https://user-images.githubusercontent.com/57559998/212465444-c7a6c615-ccdf-4599-9d2d-594a99b8eb6d.png)
- Desktop application is .NET WPF application installed on users PC.
- SQL DB is SQL Database deployed using Azure Cloud.
- Currency API is API provided by third-party company (National Bank of Ukraine) for gathering currency rates.

Deployment process:
1) Clone project (https://github.com/TroianArt/FundsManager) using git clone command.
2) Download Visual Studio and WPF dependencies.
3) Create SQL Database in Azure Cloud: [Guide](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart?view=azuresql&tabs=azure-portal)
4) Provide database connection string in applications code.
5) Open and compile a project in Visual Studio. (Alternatively you can use [MSBuild](https://learn.microsoft.com/en-us/visualstudio/msbuild/walkthrough-using-msbuild?view=vs-2022) for compiling using PowerShell)