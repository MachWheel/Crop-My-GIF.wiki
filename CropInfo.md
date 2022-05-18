# CropInfo *(controllers.crop_info)*
**Controls UI elements related to cropping**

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
animation = Animation(view, info)
```
