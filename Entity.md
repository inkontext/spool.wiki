## Introduction

Every game object in the game should inherit Entity. 

## Fruit

### Basic server-side entity

Let's create a simple fruit object. We start by defining a function that takes an object as an argument. This object should be assigned to the self at the start of the function.

```javascript
var Fruit = (initPack = {}) => {
    var self = Entity({
        ...initPack
    });

    return self;
}
```

We created an object. The problem is that it has no width or height, its color is always red and objectType is BLANK_ENTITY. Let's change that via adding stuff to the initObject of the entity.

```javascript
var Fruit = (initPack = {}) => {
    var self = Entity({

        width: 10,
        height: 10,

        objectType: 'Fruit'

        ...initPack
    });

    return self;
}
```

Our fruit is still red, let's change that via SpoolMath.randomHsvColor(sat, val). First, we need to import SpoolMath. We have two options. The first is to require SpoolMath directly from its file. 

```javascript
var {
    SpoolMath
} = require('./spool/public/spoolmath.js');
```

Second way of including SpoolMath is directly from the SpoolServer.

```javascript
var {
    SpoolMath
} = require('./spool/spoolserver.js');
```

Our fruit yet doesn't exist. We created it's constructor but we haven't called it yet. 

```javascript
var fruit = Fruit({});
```

You can log this fruit to see what's inside. We created our fruit but we have to add it to the handler.

```javascript
server.handler.add(fruit);
```
Our fruit has coords of 0 0 because those are the default coordinates. We haven't redefined them yet. This is the reason why we gave our Fruit initObject in the constructor. We can use it to override the object's value.

```javascript
var fruit = Fruit({x: 20, y: 20})
```

Our fruit is on the server, but the client can't handle it yet.

### Let's see our fruit on client

First, we need to tell our client what to do with our Fruit. We can make this happen via the constructors dictionary that we created in our Getting Started Multiplayer.

```javascript
var constructors = {
    'Player': {
        const: ClientEntity
    },
    'Fruit': {
        const: ClientEntity
    }
}
```

### Making our fruit more interesting

The way fruit communicates its parameters with the client is via initPack and updatePack. InitPack is a package that is sent to the server after the object is created and is sent only once. UpdatePack is a package that is sent every update (there is some optimization but basically every update where it is needed). 

Let's override our update function. First, we need to archive our update function.

```javascript
var Fruit = (initPack = {}) => {
    var self = Entity({...
    });

    var superSelf = {
        update: self.update
    }

    // Our tutorial will continue in this block//

    /////////////////////////////////////////////

    return self;
}
```

Now we can override the update function.


```javascript
...
self.update = () => { 
    self.x++;
    superSelf.update();
} 
...
```

Your fruit should move to the right. If we do the same thing with width it won't work until we refresh our page.

```javascript
...
self.update = () => { 
    self.width++;
    superSelf.update();
} 
...
```

The reason is that width is only in the initPack not in the updatePack. After refresh we reconnect and handler sends our initPacks of all the objects. If we want to add our width to updatePack it is very simple. First, we need to archive the updatePack the same way we did with the update.

```javascript
var superSelf = {
    update: self.update,
    updatePack: self.updatePack
}
```

Now we can override our udpatePack function. InitPack and updatePack both return an object that contains the data that is transmitted to the client. We define that width is represented by self.width

```javascript
self.updatePack = () => { 
    return { 
        width: self.width,
        ...superSelf.updatePack()
    }
}
```

Our fruit will get wider every update. Let's get our fruit a name. Let's call him George.

```javascript
var fruit = Fruit({x: 20, y: 20, name: 'George'})
```

We need to tell our server about its only once. You need to archive your initPack and then override it the same way we did with our updatePack

```javascript
var superSelf = {
    update: self.update,
    updatePack: self.updatePack,
    initPack: self.initPack
}

self.initPack = () => {
    return {
        name: self.name,
        ...superSelf.initPack()
    }
}

```

Our fruit has a name. Let's show it to the client.

## Making custom client entity

We defined to the client what to do if he receives an object with 'Fruit' as its objectType. We may want to create a custom entity that renders things differently than just a circle. Let's create a custom ClientEntity.

```javascript
var Fruit = (initPack = {}) => { 
    var self = ClientEntity(initPack);
    
    return self;
}

var constructors = {
    'Player': {
        const: ClientEntity
    },
    'Fruit': {
        const: Fruit
    }
}
```

This is just a pointless renaming of the ClientEntity to fruit. Everything should work the same. We added our name to the initPack, thus we can use it in our new Fruit to render this name. First archive and override render method

```javascript
var Fruit = (initPack = {}) => { 
    var self = ClientEntity(initPack);
    
    var superSelf = {
        render: self.render
    }

    self.render = (ctx, camera) => { 
        //// RENDERING CODE ////
        superSelf.render(ctx, camera);
    }

    return self;
}
```

Now we need to write some rendering code. superSelf.render will make sure that the circle is rendered. We need to only care about the text. We can use SpoolRenderer a library that contains some rendering functions. GameArea gives the ctx (2d context from html canvas) to the SpoolRenderer so we don't need to input it.

Because we are in a game we need to transform our object's position.

```javascript
var point = camera.transformPoint(self.x, self.y);
```

Now we can render the name to this point with some offset. This point represents coordinates on the screen so they are in the standard form. Meaning 0 0 is upper-left corner and y++ is down. Thus if we want to show fruits name above it, we can do so via offsetting the y by -20.

```javascript
self.render = (ctx, camera) => { 
    superSelf.render(ctx, camera);
    var point = camera.transformPoint(self.x, self.y);


    // text is centered
    ctx.textAlign = 'center';
    SpoolRenderer.setFont('Arial', 20);
    SpoolRenderer.simpleText(self.name, point.x, point.y - 20);
}
```

Your basic fruit should now display the name you want.