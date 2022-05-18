# export_gif( )
> `Instance function`  
> Executes a threaded call to GifCropper object [`_crop_file()`](GifCropper._crop_file()) function

### Definition
```python
    def export_gif(self):
        with ThreadPoolExecutor() as e:
            task = e.submit(self._crop_file)
            _show_progress(task)
            result = task.result()
        return result
```

### Usage
```python
output = cropper.export_gif()
```