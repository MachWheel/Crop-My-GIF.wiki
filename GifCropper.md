# GifCropper *(controllers.gif_cropper)*
**Controller responsible for cropping the GIF file**

### Definition
```python
class GifCropper:
    def __init__(self, info: model.GifInfo, box: model.units.CropBox, preserve_fps: bool):
        self.info = info
        self.box = box
        self.preserve_fps = preserve_fps
```

> **Initializes a new GifCropper instance with attributes:**

> `info: GifInfo` Object containing the gif file information.  
> `box: CropBox(x0, y0, x1, y1)` Coordinates to crop the file.  
> `preserve_fps: bool` If true the output will have the same frame rate as the input.

### Usage
```python
cropper = GifCropper(info, box, preserve_fps)
```

***

# Module attributes
> `_DEFAULT_FPS: float = 20.0` _Default exporting frame rate value_
