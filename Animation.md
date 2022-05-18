# Animation *(controllers.animation)*
**Controls the currently displayed GIF animation**


## Definition
```python
class Animation:
    def __init__(self, view: Window, gif_info: GifInfo):
        self.view = view
        self.info = gif_info
        self.stop_animation = False
```

**New Animation instance initializes with following attributes:**

> `view: sg.Window`  
> _Object containing PySimpleGUI view_  

> `gif_info: model.GifInfo`  
> _Model object containing the GIF file information_ 


## Usage
```python
animation = Animation(view, info)
```

## Instance functions
  - [`start()`](Animation.start)
  - [`hide_and_pause()`](Animation.hide_and_pause)
  - [`unhide_and_resume()`](Animation.unhide_and_resume)

## Internal - Instance function
  - [`_frame_events()`](Animation._frame_events)
