# _crop_file( )
> `Internal - Instance function`  
> _Needs to be called within a thread._  
> Crops a gif file according to instance attributes:  
> [`info, box, preserve_fps`](GifCropper#definition)

### Definition
```python
    def _crop_file(self) -> str:
        file = self.info.gif_file
        output = f"{splitext(file)[0]}_CROP.gif"
        gif_obj = VideoFileClip(file).subclip(0)
        gif_obj = crop(gif_obj, *self.box)
        output = _write_output(output, gif_obj)
        if self.preserve_fps:
            in_n_frames = self.info.n_frames
            fps = _calculate_real_fps(output, in_n_frames)
            output = _write_output(output, gif_obj, fps)
        gif_obj.close()
        return output
```

### Usage
> Called by [`export_gif()`](GifCropper#export_gif--) function.