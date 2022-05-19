# update_info(box)
> `Instance function`  
> Updates crop controls and info interface elements according to current user selection.

> `box: CropBox(x0, y0, x1, y1)`  
> _Currently selected coordinates to crop the file._ 


### Definition
```python
    def update_info(self, box: CropBox) -> None:
        if (box.x1 or box.y1) is not None:
            return self._set_all_info(box)
        return self._set_start_info(box)
```

### Usage
```python
crop_info.update_info(crop_box)
```
