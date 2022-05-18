# start ( )
> `Instance function`  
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
