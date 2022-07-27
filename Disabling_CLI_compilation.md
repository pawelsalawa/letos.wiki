Just edit the `SQLiteStudio3.pro` and delete the line with `cli` in the statement:
```
SUBDIRS += \
    core \
    gui \
    cli \
    gui_app
```
so it looks like:
```
SUBDIRS += \
    core \
    gui \
    gui_app
```