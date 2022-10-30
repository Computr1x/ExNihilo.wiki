## Saving

The library allows you to save an image in three ways:
1. Saving directly using ImageSharp.Image
``` cs
container.Render().SaveAsPng(path)
```

2. Use the ImageSaver utility class. This class is suitable for simplifying saving multiple images.
``` cs
new Image Saver(images)
    .WithOutputType(ImageType.Png)
    .WithOutputPath("./")
    .CreateFolder("Results")
    .Save();
```

or to save to a zip archive, use the SaveAsZip method
``` cs
new Image Saver(images)
    .WithOutputPath("./")
    .SaveAsZip();
```

There is also support for asynchronous file operations using the SaveAsync and SaveAsZipAsync methods.

## Generation  

In order to generate different images, you need to set random parameters for container objects.
The library allows you to generate images in three ways:
1. Manual generation
``` cs
container.Randomize(new Random());
var image = container.Render();
```

2. Generation using ImageGenerator.
``` cs
var images = new ImageGenerator(container)
.WithSeedsCount(15)
.Generate();
```

3. Captcha generation. The difference from ImageGenerator is the ability to substitute text into captcha objects using the WithCaptchaInput method.
``` cs
var capthas = new CaptchaGenerator(container)
    .WithCaptchaInput(new string[] { "Hello", "world" }, 1)
    .Generate();
```
