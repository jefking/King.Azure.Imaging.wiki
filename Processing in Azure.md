The preferred way to process images in the background is to run the Image Task Factory on a Worker Role. This will ensure that your web server is strictly processing web requests and not the heavy lifting of image processing.

```
public class WorkerRole : RoleEntryPoint
{
   IRoleTaskManager<ITaskConfiguration>
       manager = new RoleTaskManager<ITaskConfiguration>(new ImageTaskFactory());

    public override void Run()
    {
        this.manager.Run();

        base.Run();
    }

    public override bool OnStart()
    {
        var config = new TaskConfiguration
        {
            ConnectionString = "UseDevelopmentStorage=true;",
            StorageElements = new StorageElements(), // Modify for different storage names
            Versions = new Versions(), // Modify for custom sizing/formats
        };

        return this.manager.OnStart(config);
    }

    public override void OnStop()
    {
        this.manager.OnStop();

        base.OnStop();
    }
}
```

By using [King.Service](https://github.com/jefking/King.Service) you are quickly able to build up other data driven tasks you need to run, which makes it much less expensive.