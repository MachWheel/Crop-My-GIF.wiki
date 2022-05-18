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

**New GifCropper instance initializes with following attributes:**

> `info: GifInfo`  
> _Object containing the gif file information._  

> `box: CropBox(x0, y0, x1, y1)`  
> _Coordinates to crop the file._ 

> `preserve_fps: bool`  
> _If true the output will have the same frame rate as the input._

### Usage
```python
cropper = GifCropper(info, box, preserve_fps)
```

## Instance function
  - [`export_gif()`](GifCropper.export_gif)

## Internal - Instance function
  - [`_crop_file()`](GifCropper._crop_file)
  
## Internal - Module attribute
> `_DEFAULT_FPS: float = 20.0`    
> _Default exporting frame rate value_

## Internal - Module attribute
  - [`_DEFAULT_FPS`](GifCropper#module-attributes)

## Internal - Module functions
  - [`_write_output(output, obj, fps)`](GifCropper._write_output)
  - [`_calculate_real_fps(output, in_n_frames)`](GifCropper._calculate_real_fps)
  - [`_show_progress(task)`](GifCropper._show_progress)