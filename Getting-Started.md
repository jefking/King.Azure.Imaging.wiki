### [Demo](https://github.com/jefking/King.Azure.Imaging/tree/master/King.Azure.Imaging.Mvc)
Check out the demo MVC/Web API project to help you get started!

## WebAPI Controller
```
public class ImageController : King.Azure.Imaging.ImageApiController
{
    public ImageController()
        : base("UseDevelopmentStorage=true;")
    {

    }
}
```

## Worker Role

## Global.asax