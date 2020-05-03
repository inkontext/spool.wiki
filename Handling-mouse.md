## Introduction

Handling mouse inputs is very easy and similar to handling the keyboard. The client catches the input, uses transformation function to transform coords and sends it to the server.

## Client-side

First we need to initialize MouseListener.

```javascript
mouseListener = MouseListener(client)
mouseListener.initListener()
mouseListener.onMouseDown = (e) => {
    console.log(e);
}
```

The problem with this mouse listener is that it tells the server position of the mouse relative to the screen in normal color system meaning that y++ is down. As we discussed in the HandlingKeyboard Spool coord system works differently and if you imagine that you use the camera, that follows your object, these coordinates are going to be inaccurate.

For this reason we need to transform these coords. Mouse listener has a 'mouseCoordTransformation' parameter that is a transformation callback (x, y) => point{x: x, y:y}. You can set this callback to be whatever callback you want. If you want the MouseListener to work with our camera, we recommend to use Camera.inverseTransformPoint. It's the inverse of the operation used in rendering.

```javascript
mouseListener.mouseCoordTransformation = client.camera.inverseTransformPoint;
```

Now we changed the way, mouse handles coordinates. We can catch these transformed coordinates in our onMouseDown callback.

```javascript
mouseListener.onMouseDown = (e, x, y) => {
    console.log(x, y);
}
```

You'll see that if you click on your player it will be roughly 0 0 (if you follow our getting started guide that is, otherwise it will be the cords of the player from the server). That's because the x, y from the function are transformed to be relative to the world. You can always get the original information from the event (e) via e.clientX and e.clientY

We are building a multiplayer game so we care about handling this information on server. Spool sends the information to the server automatically and if you set your transformation function, it will be used.

## Client: customization

MouseListener sends both mousedown and mouseup to server from buttons 0 and 2 at the start. You can change this via initObject in MouseListener's constructor.

```javascript
mouseListener = MouseListener(client, {
    activeButtons: [0],
    activeTypes: ['mousedown']
})
``` 

## Server-side

Now we need to catch the events on our server. The reason why we do it this way, is so you can verify if the input is valid. 

Again we need to only set a callback to the server. 
data - x (x coord of the mouse event), y (y coord of the mouse event), value (mousedown is true and mouseup is false)

```javascript
server.mouseEvent = (data, socket, player) => {
    console.log(data.x, data.y, data.value);
}
```

Now you have a working mouse listener.