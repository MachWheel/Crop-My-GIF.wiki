# _calculate_real_fps(output, in_n_frames)
> `Internal - Module function`  
> Calculates and returns the exact input gif frame rate  
> It does that by checking the difference between the input and the **default** output
> **number of frames**.

> `output: str`  
> _Output GIF file path_  

> `in_n_frames: int`  
> _The input gif file number of frames._  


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
