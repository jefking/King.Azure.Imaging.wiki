### [NuGet](https://www.nuget.org/packages/King.Azure.Imaging)
```
PM> Install-Package King.Azure.Imaging
```

### Config
#### Web App
Add configuration to the Azure portal (or the web.config)
StorageAccount = Imaging Storage account; for BLOB/Queue/Table

#### WebJob
Add configuration to the Azure portal (or the King.Azure.Imaging.WebJob.exe.config)
StorageAccount = Imaging Storage account; for BLOB/Queue/Table
AzureWebJobsStorage = Tracks status of WebJobs
AzureWebJobsDashboard = Reports the status of WebJobs