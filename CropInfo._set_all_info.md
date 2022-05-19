# _set_all_info(box)
> `Internal - Module function`  
> Updates all of the crop info interface elements and enables the crop controls.

> `box: CropBox(x0, y0, x1, y1)`  
> _Coordinates to crop the file._ 

## Definition
```python
def _set_all_info(self, box: CropBox) -> None:
    self._set_inputs_state(disabled=False)
    self._start_txt.update(_msgs.START_TXT(box), text_color='white')
    self._end_txt.update(_msgs.END_TXT(box))
    self._size_txt.update(_msgs.NEW_SIZE_TXT(box), text_color='yellow')
```

## Internal usage
```python
self._set_all_info(box)
```