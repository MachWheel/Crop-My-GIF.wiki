# _set_inputs_state(disabled)
> `Internal - Module function`  
> Updates crop interface controls and inputs state.

> `disabled: bool`  
> _State to be applied to GUI crop inputs._ 

## Definition
```python
def _set_inputs_state(self, disabled: bool) -> None:
        self._reset_btn.update(disabled=disabled)
        self._crop_btn.update(disabled=disabled)
        self._preserve_check.update(disabled=disabled)
```

## Internal usage
_Enabling all controls and inputs:_
```python
self._set_inputs_state(disabled=True)
```

_Disabling all controls and inputs:_
```python
self._set_inputs_state(disabled=True)
```
