### [Demo](https://github.com/jefking/King.Azure.Imaging/tree/master/King.Azure.Imaging.Mvc)
Check out the demo MVC/Web API project to help you get started! Or [Live Demo](https://azureimaging.azurewebsites.net/)

### [WebAPI Controller](https://github.com/jefking/King.Azure.Imaging/wiki/WebAPI-Controller)
The WebAPI Controller allows you to quickly and easily put up an image ingestion API which can be called from JavaScript or Web Forms; as well as calling and re-sizing images dynamically.

### [Worker Role](https://github.com/jefking/King.Azure.Imaging/wiki/Worker-Role)
To enable reliable scalability much of the processing is done on background threads. In Azure it is best to have a dedicated VM to process these types of tasks. This type of VM is called a worker role; for the imaging tasks I have utilized the [King.Service](https://github.com/jefking/King.Azure.BackgroundWorker) framework, which simplifies the running of such tasks.

### [Global.asax](https://github.com/jefking/King.Azure.Imaging/wiki/Global.asax)
You are able to forgo the Worker Role and run everything within your Web Site (or Web Role) if you are not ready to add more servers.

_In the demo solution the web application loads the Azure Storage Emulator, if you are running this against Azure Storage please remove the following lines of code from Application_Start():_
```
//Load storage emulator for Blob/Queue/Table storage
var emulator = ConfigurationManager.AppSettings["AzureEmulator"];

//This is only for testing, and can be removed when using Azure Storage
using (var process = new Process())
{
    process.StartInfo = CreateProcessStartInfo(emulator, "start");
    process.Start();

    process.WaitForExit();
}
```