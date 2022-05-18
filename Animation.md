# Animation *(controllers.animation)*
**Controls GIF animation**

> **Class Functions**:  
>  - [start](https://github.com/MachWheel/Crop-My-GIF/wiki/Animation#start--)
>  - [_frame_events](https://github.com/MachWheel/Crop-My-GIF/wiki/Animation#_frame_events-n_frames-stop)
>  - [hide_and_pause](https://github.com/MachWheel/Crop-My-GIF/wiki/Animation#hide_and_pause--)
>  - [unhide_and_resume](https://github.com/MachWheel/Crop-My-GIF/wiki/Animation#unhide_and_resume--)

## Definition
```python
class Animation:
    def __init__(self, view: Window, gif_info: GifInfo):
        self.view = view
        self.info = gif_info
        self.stop_animation = False
```
## Usage
```python
animation = Animation(view, info)
```
