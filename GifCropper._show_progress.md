# _show_progress(task)
> `Internal - Module function`    
> Displays a popup showing the exporting progress  
> It loops until the task is done, since it can't determine how much time time the task will take to finish.

> `task: Future[str]`   
> _Output GIF file path_  

### Definition
```python
def _show_progress(task: Future[str]) -> None:
    bar_end, reload_i, i = 100, 99, 0
    view = PROGRESS_VIEW(importing=False, bar_end=bar_end)
    while task.running():
        view.read(timeout=10)
        if i == reload_i:
            i = 0
            view['-TXT-'].update(_msgs.SLOW_EXPORTING())
        view['-PROG-'].update(current_count=(i + 1))
        i += 1
    view.close()
```

### Usage
```python
_show_progress(task)
```
