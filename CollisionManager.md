## Introduction

CollisionManager is a manager that is appended to the handler.managers or handler.premanagers and on handler.update checks collisions for objects.

## Box
 
Let's start by creating a simple box entity so we can test our collision

```javascript
var Box = (initPack = {}) => {
    var self = Entity({

        width: 50,
        height: 50,
        bodyType: 'rect',
        
        objectType: 'Box',

        color: SpoolMath.randomHsvColor(0.8, 0.8),

        ...initPack
    });

    return self;
}

var box = Box({
    x: 100,
    y: 100,
})
server.handler.add(box);
```

## Collision Manager

Collision manager needs to know what pairs of objects you want to collide. We meed to define these pairs.

ColPair:
a - array of objects types that are checked by collision manager
b - array of objects that are checked with objects

this means that if object A with objectType from 'a' collides with object B that has objectType in 'b', object A is moved to the position that is outside of the bounds.

```javascript
var colPairs = [
    { a: ['Player'], b: ['Box'] }
]
```

Make sure to ipmort your CollisionManager 

```javascript
var {
    CollisionManager
} = require('./spool/spoolserver.js');
```

Now we need to create out collision manager and add it to the handler. Notice that colPairs is wrapped in {} because it is a single key in initObject object.

```javascript
var collisionManager = CollisionManager({
        colPairs
    },
    server.handler);
server.handler.addManager(collisionManager);
```

Difference between managers and preManagers is that managers act after update and premanagers act before the update, we want to check our collision after object moved, thus we want postupdate manager - manager.

**Make sure you call updatePos in your object. It sets px and py to be the last x and y. These coordinates are used by the collision manager.**

## Non-solid collisions

Let's say you want your player to interact with objects, but you don't want him to be blocked by said object. You want something like non-solid collision detection. You can make this work by adding `solid: false` to your colPair.

```javascript
var colPairs = [
    { a: ['Player'], b: ['Box'], solid: false}
]
```

Even though it may seem that we just remove the collsion, we didn't. This collision is now checked and evaluated, but not acted upon. You need to define what you want to happen on this collision. We make this work by adding `func: (a, b, col) => {}` to our colPair. Let's eat the box with our player and add its content to the player by making him larger.

```javascript
var colPairs = [{
    a: ['Player'],
    b: ['Box'],
    solid: false,
    func: (a, b, col) => {
        server.handler.remove(b)

        var radius = a.width / 2;
        var newArea = (radius * radius * Math.PI) + (b.width * b.height)
        var newRadius = Math.sqrt(newArea / Math.PI);

        a.width = newRadius * 2;
        a.height = newRadius * 2;
    }
}]
```

You'll see that our player ate the box, but his size may not have changed. If it didn't change, try to open up new window and connec to the same localhost. You'll see that the player infact grew. We discussed why this is in our Entity wiki. You need to either add width and height to your update pack or even better for situations like this you can use the asyncUpdatePackage. This package is sent to the client only if it has a content, and after it is sent, it is emptied. That means you send this package only once.

```javascript
var colPairs = [{
    a: ['Player'],
    b: ['Box'],
    solid: false,
    func: (a, b, col) => {
        server.handler.remove(b)

        var radius = a.width / 2;
        var newArea = (radius * radius * Math.PI) + (b.width * b.height)
        var newRadius = Math.sqrt(newArea / Math.PI);

        a.width = newRadius * 2;
        a.height = newRadius * 2;

        a.addAsyncUpdatePackage({
            width: a.width,
            height: a.height
        });
    }
}]
```

## Exception and Solid exception

Exceptions and solid exceptions are callbacks that allow you to determine if you want to make an exception. For example you want to make exception if player collides with his own arrows or bullets.

Let's write simple exception that allows our player to go throught the box if he is moving downwards.

We can create this exception by checking if the previous y of our objectt is bigger than its current y.

```javascript
var colPairs = [{
    a: ['Player'],
    b: ['Box'],
    exception: (a, b) => {
        return a.py > a.y
    }
}]
```

The difference between exception and solid exception is that solid exception still executes collision function. Let's see the difference for ourselves.

```javascript
var colPairs = [{
    a: ['Player'],
    b: ['Box'],
    exception: (a, b) => {
        return a.py > a.y
    },
    func: (a, b) => {
        console.log('collision');
    }
}]
```

This code doesn't produce the messsage collision if your player moves downwards.

```javascript
var colPairs = [{
    a: ['Player'],
    b: ['Box'],
    solidException: (a, b) => {
        return a.py > a.y
    },
    func: (a, b) => {
        console.log('collision');
    }
}]
```

This code does, because the collision is still evaluated, just the solid part of the collision is removed by the exception (moving object A back to position where it doesn't collide with B)