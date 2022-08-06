# Welcome to the TCG wiki!
# Table of contents

# Basic concepts 
**Canvas**. To create any image, you need to create a Canvas object. Canvas is made up of layers.  
**Layer**. Layer contain the text, image or drawable objects that make a layered canvas. They let you work with content on one layer without affecting content on other layers.  
**Drawable**. Drawable is a abstraction for something that can be drawn.  
**Effect**. Effects let you create different looks for your images.  
**Randomization**. Randomization allows you to randomly change the parameters of display objects and effects depending on the provided Seed value.  
Now, lets try minimal example:
``` cs
// load system font with name arial
new FontCollection().AddSystemFonts().TryGet("Arial", out var fontFamily);

Size canvasSize = new(512, 256);
Point center = new(256, 128);
// create and render canvas
new Canvas(canvasSize)
    .WithLayer(
        new Layer(canvasSize)
            .WithBackground(Color.Orange)
            .WithDrawable(
                new Ellipse()
                    .WithPoint(center)
                    .WithSize(new Size(150))
                    .WithType(TCG.Base.Utils.DrawableType.FillWithOutline)
                    .WithBrush(brush =>
                    {
                        brush.WithColor(Color.Black);
                    }).
                    WithEffect(new Opacity(0.1f)))
            .WithDrawable(
                new Text()
                    .WithPoint(center)
                    .WithContent("SAMPLE")
                    .WithFontFamily(fontFamily)
                    .WithType(TCG.Base.Utils.DrawableType.Filled))
    ).Render().SaveAsPng("./result.png");
```
<p align="center">
  <img src="https://user-images.githubusercontent.com/44768267/183261864-1f86dffa-e871-47f2-841e-539b97bc8e7d.png" />
  <br>result.png</br>
</p>

# Drawables

# Layers
