# _set_start_info(box)
> `Internal - Module function`  
> Updates half of the crop info interface elements and enables the reset button.

> `box: CropBox(x0, y0, x1, y1)`  
> _Coordinates to crop the file._ 

## Definition
```python
def _set_start_info(self, box: CropBox) -> None:
    start_txt = _msgs.START_TXT(box)
    self._reset_btn.update(disabled=False)
    self._start_txt.update(start_txt, text_color='yellow')
```

## Internal usage
```python
self._set_start_info(box)
```
