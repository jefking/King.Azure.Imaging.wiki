If you need to add security to the image uploading, this is how I would recommend to do it; however this may or may not work for you.

## API Security
When extending the image API controller it is possible to decorate the class with the regular Authorize Role attribute.
```
[Authorize(Roles = "Users")]
public class SecureImageController : ImageApiController
{
}
```
## Method Level Security
However if you need more granular control, or want to block an API method completely you may need to override the API methods:
```
[HttpPost]
[Authorize(Roles = "Users")]
public override async Task<HttpResponseMessage> Post()
{
    return await base.Post();
}
```
### [Example](https://github.com/jefking/King.Azure.Imaging/blob/master/King.Azure.Imaging.Mvc/Controllers/api/SecureImageController.cs)