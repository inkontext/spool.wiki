## Introduction

## Client-side
 
Listening to the keyboard is very easy in Spool. All you need to do is create a keyboard listener. KeyboardListener needs client to communicate with the server (it sends the input to the server automatically). 
.initListener() creates the callbacks that catch the events from the browser

You can use onKeyDown or onKeyUp to catch these events if you want to do some custom handling.

```javascript
keyListener = KeyboardListener(client)
keyListener.initListener()
keyListener.onKeyDown = (e) => {
    console.log(e);
}
```

The way inputsending works in spool is that KeyboardListener holds a dictionary keyListeners that contains keys representing key codes and required actions. If you want some custom message to be sent upon pressing a key u define it in rather easy manor.

```javascript
var additionalKeyListeners = {
    69: { inputMessage: "hahafunny" } //69 = e
} 
```

Now we need to submit this dictionary to our keyListener. We replace the code from before with this code. Notice that we surround the additionalKeyListeners with {}. That's because we don't want to assign its values to the key listener but rather assigned additionalKeyListeners as one key (same as writing {additionalKeyListeners: additionalKeyListeners}

```javascript
keyListener = KeyboardListener(client, {additionalKeyListeners})
keyListener.initListener()
keyListener.onKeyDown = (e) => {
    console.log(e);
}
```

## Client: customization

KeyboardListener sends both keyup and keydown to server. You can change this via initObject in MouseListener's constructor.

```javascript
keyListener = KeyboardListener(client, {
    additionalKeyListeners,
    activeTypes: ['keydown']
})
```

**Not recommended because it will break the movement system. Your server won't be able to tell that you released a button** 

## Server-side

Now we need to catch this message on our server. We use our own message codes to send this key inputs (spoolmessages.js). Server object that we talked about in the getting started handlers keyboard inputs, so the only thing you need to do is set a callback.

data - contains inputId (message we were sending) and value (true or false)

```javascript
server.keyEvent = (data, socket, player) => {
    console.log(data.inputId, data.value);
}
```

If you press 'e' you should see a message on server that says 

```
hahafunny true
hahafunny false
```

If you play around with wasd you'll see that there are already some keyboard listeners present from the start. These keys are handled by the server natively and are sent to the player. Let's add an update function to the player so we can see it. Add this code to your player.

```javascript
var superUpdate = self.update;
self.update = () => {
    superUpdate();
    console.log(self.pressedLeft, self.pressedUp, self.pressedRight, self.pressedDown);
}
```

At first you'll receive a bunch of undefined because no input was ever present, after pressing keys these values will change to true and false.

You can create a simple movement.

```javascript
var superUpdate = self.update;
self.update = () => {
    superUpdate();   
    if (self.pressedLeft) {
        self.x -= 10;
    }
    if (self.pressedRight) {
        self.x += 10;
    }
    if (self.pressedUp) {
        self.y += 10;
    }
    if (self.pressedDown) {
        self.y -= 10;
    } 
}
```
Your player should move around.

**In spool axes don't work the same on a game plane and on the UI plane. The game works on normal mathematical axes. That means that y++ is up and y-- is down x-- is left and x++ is right. UI plane works like normal software that means y++ is down. The reason is that spool was created based on angles and it is easier to imagine these angles in the normal mathematical plane. These coordinates are translated by the camera in camera.transformPoint(x, y)**
