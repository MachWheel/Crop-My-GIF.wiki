# WARNING: OUTDATED!

# Controllers
## [Animation](Animation)
**Controls the currently displayed GIF animation**

> **Initialization:**
  - [`animation = Animation(view, info)`](Animation#definition)

> **Instance functions:**
  - [`start()`](Animation.start)
  - [`hide_and_pause()`](Animation.hide_and_pause)
  - [`unhide_and_resume()`](Animation.unhide_and_resume)

> **Internal - Instance function:**
  - [`_frame_events()`](Animation._frame_events)

## [CropInfo](CropInfo)
**Controls PySimpleGUI elements related to cropping**

> **Initialization:**
  - [`crop_info = CropInfo(view, gif_info)`](CropInfo)

> **Property:**
  - [`preserve_fps`](CropInfo#property)

> **Instance functions:**
  - [`update_info(box)`](CropInfo.update_info)
  - [`clear()`](CropInfo.clear)

> **Internal - Instance functions:**
  - [`_set_start_info(box)`](CropInfo._set_start_info)
  - [`_set_all_info(box)`](CropInfo._set_all_info)
  - [`_set_inputs_state(disabled)`](CropInfo._set_inputs_state)


## [GifCropper](GifCropper)
**Controller responsible for cropping the GIF file**

> **Initialization:**
  - [`cropper = GifCropper(info, box, preserve_fps)`](GifCropper#definition)

> **Instance function:**
  - [`export_gif()`](GifCropper.export_gif)

> **Internal - Instance function:**
  - [`_crop_file()`](GifCropper._crop_file)

> **Internal - Module attribute**
  - [`_DEFAULT_FPS`](GifCropper#internal---module-attribute)

> **Internal - Module functions:**
  - [`_write_output(output, obj, fps)`](GifCropper._write_output)
  - [`_calculate_real_fps(output, in_n_frames)`](GifCropper._calculate_real_fps)
  - [`_show_progress(task)`](GifCropper._show_progress)