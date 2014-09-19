### [Demo](https://github.com/jefking/King.Azure.Imaging/tree/master/King.Azure.Imaging.Mvc)
Check out the demo MVC/Web API project to help you get started!

## [WebAPI Controller](https://github.com/jefking/King.Azure.Imaging/wiki/WebAPI-Controller)
The WebAPI Controller allows you to quickly and easily put up an image ingestion API which can be called from JavaScript or Forms.

## [Worker Role](https://github.com/jefking/King.Azure.Imaging/wiki/Worker-Role)
To enable reliable scalability much of the processing is done on background threads. In Azure it is best to have a dedicated VM to process these types of tasks. This type of VM is called a worker role; for the imaging tasks I have utilized the [King.Service](https://github.com/jefking/King.Azure.BackgroundWorker) framework, which simplifies the running of such tasks.

## [Global.asax](https://github.com/jefking/King.Azure.Imaging/wiki/Global.asax)
```
public class MvcApplication : System.Web.HttpApplication
{
    private RoleTaskManager manager = new RoleTaskManager(new ImageTaskFactory("UseDevelopmentStorage=true;"));

    protected void Application_Start()
    {
        //Regular application start-up

        this.manager.OnStart();
        this.manager.Run();
    }
    protected void Application_End()
    {
        this.manager.OnStop();
    }
}
```