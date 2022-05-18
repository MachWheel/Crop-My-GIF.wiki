# Controllers
## [Animation](https://github.com/MachWheel/Crop-My-GIF/wiki/Animation)
## [GifCropper](https://github.com/MachWheel/Crop-My-GIF/wiki/GifCropper)
> **Controller responsible for cropping the GIF file**
- `__init__:`
  - [`cropper = GifCropper(info, box, preserve_fps)`](GifCropper#definition)

- `Instance function:`
  - [`export_gif()`](GifCropper.export_gif)

- `Internal - Instance function:`
  - [`_crop_file()`](GifCropper._crop_file)

- `Internal - Module attribute`
  - [`_DEFAULT_FPS`](GifCropper#module-attributes)

- `Internal - Module functions:`
  - [`_write_output(output, obj, fps)`](GifCropper._write_output)
  - [`_calculate_real_fps(output, in_n_frames)`](GifCropper._calculate_real_fps)
  - [`_show_progress(task)`](GifCropper._show_progress)