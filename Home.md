# Controllers
## [Animation](Animation)
> **Controls the currently displayed GIF animation**

> **Initializing:**
  - [`animation = Animation(view, info)`](Animation#definition)

> **Instance functions:**
  - [`start()`](Animation.start)
  - [`hide_and_pause()`](Animation.hide_and_pause)
  - [`unhide_and_resume()`](Animation.unhide_and_resume)

> **Internal - Instance function:**
  - [`_frame_events()`](Animation._frame_events)


## [GifCropper](GifCropper)
> **Controller responsible for cropping the GIF file**

> **Initializing:**
  - [`cropper = GifCropper(info, box, preserve_fps)`](GifCropper#definition)

> **Instance function:**
  - [`export_gif()`](GifCropper.export_gif)

> **Internal - Instance function:**
  - [`_crop_file()`](GifCropper._crop_file)

> **Internal - Module attribute**
  - [`_DEFAULT_FPS`](GifCropper#module-attributes)

> **Internal - Module functions:**
  - [`_write_output(output, obj, fps)`](GifCropper._write_output)
  - [`_calculate_real_fps(output, in_n_frames)`](GifCropper._calculate_real_fps)
  - [`_show_progress(task)`](GifCropper._show_progress)