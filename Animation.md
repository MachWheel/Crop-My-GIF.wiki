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

***

# start ( )
> Starts a thread that generates animation events.
## Definition
```python
    def start(self):
        frames_thread = Thread(
            target=self._frame_events,
            args=(
                self.info.n_frames,
                lambda: self.stop_animation,
            ),
            daemon=True
        )
        frames_thread.start()
```
## Usage
```python
animation = Animation(view: sg.Window, info: GifInfo)
animation.start()
```

***

# _frame_events (n_frames, stop)
> **Needs to be called within a thread.**  
Generates a PySimpleGUI Window event: **("NextFrame", n)** every **0.01 second**.  
**"n"** represents the **current gif frame**.
## Definition
```python
    def _frame_events(self, n_frames: int, stop):
        print('Animation thread started.')
        frame = 0
        while True:
            if stop():
                print('Animation thread killed.')
                break
            sleep(0.01)
            frame = (frame + 1) % n_frames
            self.view.write_event_value('NextFrame', frame)
```
## Usage
> See [start( )](https://github.com/MachWheel/Crop-My-GIF/wiki/Controllers/#start--)

***

# hide_and_pause ( )
**Hides current view and stops the animation thread.**
## Definition
```python
    def hide_and_pause(self):
        self.view.hide()
        self.stop_animation = True
```
## Usage
```python
animation.hide_and_pause()
```

***

# unhide_and_resume ( )
**Show hidden view and restarts the animation thread.**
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