# CropInfo *(controllers.crop_info)*
**Controls PySimpleGUI elements related to cropping**

## Definition
```python
class CropInfo:
    def __init__(self, view, gif_info: GifInfo):
        self._start_txt = view['-START-']
        self._end_txt = view['-END-']
        self._size_txt = view['-BOX-']
        self._reset_btn = view['-RESET_BTN-']
        self._crop_btn = view['-CROP_BTN-']
        self._preserve_check = view['-PRESERVE_CHECK-']
        self._resize = gif_info.resize_factor
```
## Usage
```python
crop_info = CropInfo(view, gif_info)
```

## Property
```python
    @property
    def preserve_fps(self) -> bool:
        return self._preserve_check.get()
```

## Instance functions:
  - [`update_info(box)`](CropInfo.update_info)
  - [`clear()`](CropInfo.clear)

## Internal - Instance functions:
  - [`_set_start_info(box)`](CropInfo._set_start_info)
  - [`_set_all_info(box)`](CropInfo._set_all_info)
  - [`_set_inputs_state(disabled)`](CropInfo._set_inputs_state)
  
