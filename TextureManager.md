## Introduction

If you can add textures to your object, we recommend using TextureManager. TextureManager is an object that takes care of loading, slicing, and managing sprites. Of course, you can use FileReader and it may be a little easier at first, but this approach isn't very scalable.

## Box

Let's start by creating a box on the server-side, so we have something to texture.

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
    y: 0
});
server.handler.add(box);
```

## Box - client

On the client, we will use something called SpriteEntity. It is an object that extends ClientEntity but instead of rendering a simple circle, it renders sprite that is defined by the texture manager. If we define our texture manager correctly, the handler will use it to texture our objects on the creation and we don't need to do anything else.

Let's define our box for the client.

```js 
var constructors = {
    'Player': {
        const: ClientEntity
    },
    'Box': {
        const: SpriteEntity
    }
}
```

Now we can move to our texture manager

## TextureManager 

First things first, we need to load our textures. We can do so by defining a dictionary that will define our textures.

In our case we have a sheet that contains one row and one column, we can define our box_texture by doing the following. (the name of the sheet can be anything you want)

**Make sure your folder is public, we discussed this in our [Getting started multiplayer](https://github.com/sixkey/spool/wiki/Getting-started-multiplayer)**

```js
var sheets = { 
    'box_sheet': { 
        src: '/textures/box.png',
        r: 1,
        c: 1,
    }
};
```
Our box: 

<img src="images/texturemanager_boxsingle.png" height="120">

The way we define this dictionary is that the key is the objectType of the object we want to texture, src is the name or the key of the sheet we are trying to grab the texture from. For now, we have a sheet with one row and one column, so we don't need to define any subsheet (will be discussed later)

```js
var texturingDict = {
    'Box': {
        src: 'box_sheet'
    }
};
```

Let's initialize our texture manager.

```js
var textureManager = TextureManager(sheets, texturingDict);
```

Our texture managers is initialized but we aren't done yet. First, we need to tell the handler we are using this texture manager.

```js
client.handler.textureManager = textureManager;
```

Now that our handler knows about our texture manager we need to actually load the textures. Let's go to the bottom of our client.js and add load function

```js
textureManager.load();
```

Loading textures in asynchronous. That means that it isn't in sync with our program. We are not guaranteed that the line after our texture manager will already have our textures loaded. For this reason, we need to set a callback. This callback will be called after all the texture is loaded. The reason why we need to do it is that our objects get their sprites on handler.add. If you start your game too early and the client receives its init package before the textures are loaded, you may be in a situation in which your objects don't have textures because they were created too early.

Our client starting should like something like this.

```js
textureManager.onLoad = () => {
    client.socketInit()
    client.startGameLoop()
}

textureManager.load();
```

## Using sheets 

We know that games that use the same sprite over and over again start to look boring after a while. That means that not every box should look the same and every tile of grass should look the same. That's not a problem.

Let's define a new sheet that has two rows and two columns.

```js
var sheets = {
    'box_sheet': {
        src: '/textures/box.png',
        r: 2,
        c: 2,
    }
};
```

Our boxes: 

<img src="images/texturemanager_box.png" height="120">

If we start this code, the first texture in the sheet will be chosen every time. To use the other textures we need to object's textureId.

Let's use a random textureId. You'll be able to see the results better if you use object spawner to spawn a group of boxes. 

We may achieve this random texture id with creating onConstructorFinished callback and changing the textureId of the object there. 

```js
var constructors = {
    'Player': {
        const: ClientEntity
    },
    'Box': {
        const: SpriteEntity,
        defs: { 
            onConstructorFinished: (self) => { 
                self.textureId = SpoolMath.randomInt(0, 3);
            }
        }
    }
}
```

This approach is problematic in the fact that every player will see the box in a different way. Another way is adding textureId into initPack on the server. We discussed this in our [Entity](https://github.com/sixkey/spool/wiki/Entity) entry.

## Shared sheets

Let's say that you have multiple objects in your sheet. That means that you want to assign only a subsheets to your objects. We can achieve this in our texturingDict

Let's define a tree first so we can see what's happening.

```js
var Tree = (initPack = {}) => {
    var self = Box({
        objectType: 'Tree',
        ...initPack
    });
    return self;
}
```

A tree is the same thing as a box, except the ObjectType is different so we can make our life easier by inheriting the Box in tree's constructor.

Let's define a simple object spawner so we can spawn a group of objects in an easy way.

```js
var objectSpawner = ObjectSpawner(server.handler, {
    'Box': {
        const: Box
    },
    'Tree': {
        const: Tree
    }
});
objectSpawner.spawnInRadius('Box', 20, 100, 200, 0);
objectSpawner.spawnInRadius('Tree', 20, 100, -200, 0);
```

On client define what's a tree

```js
var constructors = {
    'Player': {
        const: ClientEntity
    },
    'Box': {
        const: SpriteEntity,
        defs: {
            onConstructorFinished: (self) => {
                self.textureId = SpoolMath.randomInt(0, 3);
            }
        }
    },
    'Tree': {
        const: SpriteEntity,
        defs: {
            onConstructorFinished: (self) => {
                self.textureId = SpoolMath.randomInt(0, 3);
            }
        }
    }
}
```

Finally, update our sheets and texturing dict. Our texture now has 4 columns and two rows. The first two rows are for the box the second two are for the tree.

```js
var sheets = {
    'sprite_sheet': { 
        src: '/textures/sprite.png',
        r: 2,
        c: 4,
    }
};

var texturingDict = {
    'Box': {
        src: 'sprite_sheet',
        x: 0,
        y: 0,
        xx: 1,
        yy: 1,
    },
    'Tree': { 
        src: 'sprite_sheet',
        x: 2,
        y: 0,
        xx: 3,
        yy: 1
    }
};
```

Our Boxes and trees:

<img src="images/texturemanager_sprites.png" height="120">

We changed the box_sheet to sprite_sheet because there are more things than a box, and introduced x,y,xx,yy into our texturingDict. x and y are coordinates of your upper left texture of the new subsheet, xx and yy are coordinates of your lower right texture of the new subsheet, this way you can divide one sheet into multiple sheets for objects.

Our final result should look something like this:

<img src="images/texturemanager_sharedsheets.png" height="250">