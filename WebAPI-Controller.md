+ Post
+ Get?file="file name"
+ Get?file=*&width=*&height=*&format=*&quality=*&cache=*
  + file (Required): File Name
  + width (Required): Image Width
  + height: Image Height (default dynamic)
  + format: Image format (default Jpeg); Bitmap, Gif, Jpeg, Png, Tiff
  + quality: Image Quality Percentage (default 85); 1-100
  + cache: Cache Image (default true); true/false

```
public class ImageController : King.Azure.Imaging.ImageApiController
{
    public ImageController()
        : base("UseDevelopmentStorage=true;")
    {
    }
}
```