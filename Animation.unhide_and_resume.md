# unhide_and_resume ( )
> `Instance function`  
> **Show hidden view and restarts the animation thread.**
## Definition
```python
def unhide_and_resume(self):
    self.view.un_hide()
    self.stop_animation = False
    self.start()
```
## Usage
```python
animation.unhide_and_resume()
```
