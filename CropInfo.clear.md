# clear( )
> `Instance function`  
> Clears crop info interface elements and disables crop interface inputs.

### Definition
```python
    def clear(self) -> None:
        txt = 'Click GIF'
        self._start_txt.update(txt, text_color='white')
        self._end_txt.update(txt)
        self._size_txt.update(txt, text_color='white')
        self._set_inputs_state(disabled=True)
```

### Usage
```python
crop_info.clear()
```
