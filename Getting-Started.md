### [Demo](https://github.com/jefking/King.Azure.Imaging/tree/master/King.Azure.Imaging.Mvc)
Check out the demo MVC/Web API project to help you get started!

## [WebAPI Controller](https://github.com/jefking/King.Azure.Imaging/wiki/WebAPI-Controller)
```
public class ImageController : King.Azure.Imaging.ImageApiController
{
    public ImageController()
        : base("UseDevelopmentStorage=true;")
    {
    }
}
```

## [Worker Role](https://github.com/jefking/King.Azure.Imaging/wiki/Worker-Role)
```
public class WorkerRole : RoleEntryPoint
{
    private RoleTaskManager manager = new RoleTaskManager(new ImageTaskFactory("UseDevelopmentStorage=true;"));

    public override void Run()
    {
        this.manager.Run();

        base.Run();
    }

    public override bool OnStart()
    {
        return this.manager.OnStart();
    }

    public override void OnStop()
    {
        this.manager.OnStop();

        base.OnStop();
    }
}
```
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