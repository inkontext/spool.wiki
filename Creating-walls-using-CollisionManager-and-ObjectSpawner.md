## Introduction

In many games, we want to create some sort of walls or blocks. These blocks and walls are usually connected and present a hard time for collision systems. When we look at walls as humans we see one huge object, but to a server that created the wall from many blocks. We can remove this effect by setting correct parameters to our object.

## Spawning walls 

First, let's define GRID_SIZE. GRID_SIZE will represent both the width and height of our grid cells. If we want our walls to touch we want them to be the size of our grid.

```js
const GRID_SIZE = 60;
```

Let's define our walls.

```js
var Wall = (initPack = {}) => {
    var self = Entity({
        width: GRID_SIZE,
        height: GRID_SIZE,
        
        bodyType: 'rect',
        gridColRemoval: true,
        
        objectType: 'WALL',

        color: SpoolMath.randomHsvColor(0.8, 0.8),
        ...initPack
    });

    return self;
}
```

Notice the line `gridColRemoval: true`. This flag tells the object spawner to remove the sides that are exposed to objects with the same ObjectType (or are in the same ObjectType group, will explain later). 

## ObjectSpawner

we talked about ObjectSpawner in our [ObjectSpawner](https://github.com/sixkey/spool/wiki/ObjectSpawner) entry. We will use its capability to spawn objects from a map. 

```js
var constructors = {
    'Wall': {
        const: Wall
    }
}

var objSpawner = ObjectSpawner(server.handler, constructors);
objSpawner.gx = GRID_SIZE
objSpawner.gy = GRID_SIZE

var colorToKey = {
    'ffffff': 'Wall',
}
objSpawner.spawnFromImageMap('./maps/map_0.png', colorToKey);
```

We spawned our objects with `gridColRemoval: true`. Our spawning function looks at the neighbors and determines if the side collision is necessary. If I am a block, and there is a block above me, I shouldn't care about collision coming from the top, because nothing should be there in the first place.

## ObjectType families

In some cases, you may be in a situation in which you have objects with a different ObjectType but you want them to act as though they are siblings and should act the same way we described above. You can achieve this effect by changing ObjectSpawner constructors dictionary.

```js
var constructors = {
    'Wall': {
        const: Wall,
        gridColRemovalSiblings: ['Door', 'Pillar'],
    }
}
```

gridColRemovalSiblings is an array that contains ObjectSpawner that are considered the same by ObjectSpawner when removing collision sides.
