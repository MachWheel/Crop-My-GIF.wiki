# _write_output(output, obj, fps)
> `Internal - Module function`  
> Exports a GIF file and returns the specified output path. 

> `output: str` Output GIF file path  
> `obj` MoviePy GIF object  
> `fps: float` Exporting frame rate value, where `_DEFAULT_FPS = 20.0`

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