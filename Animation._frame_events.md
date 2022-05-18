# _frame_events (n_frames, stop)
> `Internal - Instance function`  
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
