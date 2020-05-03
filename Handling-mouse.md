## Introduction

Handling mouse inputs is very easy and similar to handling the keyboard. The client catches the input, uses transformation function to transform coords and sends it to the server.

## Client-side

First we need to initialize MouseListener.

```
mouseListener = MouseListener(client)
mouseListener.initListener()
mouseListener.onMouseDown = (e) => {
    console.log(e);
}
```

The problem with this mouse listener is that it tells the server position of the mouse relative to the screen in normal color system meaning that y++ is down. As we discussed in the HandlingKeyboard Spool coord system works differently and if you imagine that you use the camera, that follows your object, these coordinates are going to be inaccurate.
