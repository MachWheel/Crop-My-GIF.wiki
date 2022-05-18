# _write_output(output, obj, fps)
> `Internal - Module function`  
> Exports a GIF file and returns the specified output path. 

> `output: str`  
> _Output GIF file path_

> `obj`  
> _MoviePy GIF object_

> `fps: float`  
> _Exporting frame rate value,  
> where_ [`_DEFAULT_FPS = 20.0`](GifCropper#internal---module-attribute)

## Definition
```python
def _write_output(output, obj, fps=_DEFAULT_FPS) -> str:
    obj.write_gif(filename=output, program='ffmpeg', fps=fps)
    return output
```

## Usage
> With default fps
```python
output = _write_output(output, gif_obj)
```
> With set fps
```python
output = _write_output(output, gif_obj, 60.0)
```