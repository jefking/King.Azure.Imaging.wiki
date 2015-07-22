Start a WebAPI project, or MVC with WebAPI then follow these two steps!

### [NuGet](https://www.nuget.org/packages/King.Azure.Imaging)
```
PM> Install-Package King.Azure.Imaging
```
#### Controllers
Feel free to delete or change the API; files added are a starting point.
![Controllers](https://raw.githubusercontent.com/jefking/King.Azure.Imaging/master/Diagrams/VS-Controllers.PNG)

#### WebJob
This is added for the background processing of images.
![WebJob](https://raw.githubusercontent.com/jefking/King.Azure.Imaging/master/Diagrams/VS-WebJob.PNG)

### Configuration
Add configuration to your Web App through the Azure Portal.
![Azure Portal](https://raw.githubusercontent.com/jefking/King.Azure.Imaging/master/Diagrams/AP-Config.PNG)
#### Web App
Add configuration to the Azure portal _(or the web.config)_
* **StorageAccount** = Imaging Storage account; for BLOB/Queue/Table

#### WebJob
Add configuration to the Azure portal _(or the King.Azure.Imaging.WebJob.exe.config)_
* **StorageAccount** = Imaging Storage account; for BLOB/Queue/Table
* **AzureWebJobsStorage** = Tracks status of WebJobs
* **AzureWebJobsDashboard** = Reports the status of WebJobs