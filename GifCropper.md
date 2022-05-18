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

***

# Module attributes
> `_DEFAULT_FPS: float = 20.0` _Default exporting frame rate value_

***

# _write_output(output, obj, fps)
> `Internal - Module function`  
> Exports a GIF file and returns the specified output path. 

> `output: str` Output GIF file path  
> `obj` MoviePy GIF object  
> `fps: float` Exporting frame rate value, where `_DEFAULT_FPS = 20.0`

### Definition
```python
def _write_output(output, obj, fps=_DEFAULT_FPS) -> str:
    obj.write_gif(filename=output, program='ffmpeg', fps=fps)
    return output
```

### Usage
```python
output = _write_output(output, gif_obj)
```
```python
output = _write_output(output, gif_obj, 60.0)
```

***

# _calculate_real_fps(output, in_n_frames)
> `Internal - Module function`  
> Calculates and returns the exact input gif frame rate  
> It does that by checking the difference between the input and the **default** output
> **number of frames**.

> `output: str` Output GIF file path  
> `in_n_frames: int` The input gif file number of frames.  


### Definition
```python
def _calculate_real_fps(output, in_n_frames: int) -> float:
    out_n_frames = 0
    for _ in iio.imiter(output):
        out_n_frames += 1
    fps = (in_n_frames * _DEFAULT_FPS) / out_n_frames
    return fps
```

### Usage
```python
fps = _calculate_real_fps(output, in_n_frames)
```

***

# _show_progress(task)
> `Internal - Module function`    
> Displays a popup showing the exporting progress  
> It loops until the task is done, since it can't determine how much time time the task will take to finish.

> `task: Future[str]` Output GIF file path  

### Definition
```python
def _show_progress(task: Future[str]) -> None:
    bar_end, reload_i, i = 100, 99, 0
    view = PROGRESS_VIEW(importing=False, bar_end=bar_end)
    while task.running():
        view.read(timeout=10)
        if i == reload_i:
            i = 0
            view['-TXT-'].update(_msgs.SLOW_EXPORTING())
        view['-PROG-'].update(current_count=(i + 1))
        i += 1
    view.close()
```

### Usage
```python
_show_progress(task)
```
