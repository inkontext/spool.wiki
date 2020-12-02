## Introduction

Object spawner is an Object that allows you to spawn objects more conveniently.

## Initialization

The first thing we need to do is to tell the ObjectSpawner what do mean when you say you want to spawn "fruit" or "player". The reason why we don't use object type to spawn objects is because you can make multiple keys that spawn the same object, but with different parameters.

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

var constructors = { 
    'Box': { 
        const: Box
    },
    'BigBox': {
        const: Box,
        defs: {
            width: 200,
            height: 200
        }
    }
}
```

First, we need to import ObjectSpanwer from either spoolserver.js or spoolengine.js and then initialize it via constructor

```javascript
var {
    ObjectSpawner
} = require('./spool/spoolserver.js');
```

```javascript
var objSpawner = ObjectSpawner(server.handler, constructors);
```

## Simple calls 

### Spawn in radius 

You can create an n amount of objects in a certain radius from point cx, cy. Let's spawn 5 boxes in a circle with radius 1000 and 5 big boxes.
```javascript
spawnInRadius = (key, amount, radius, cx = 0, cy = 0)
```
example:
```javascript
objSpawner.spawnInRadius('Box', 100, 100, -500, 0);
objSpawner.spawnInRadius('BigBox', 100, 100, 0, 0);
```

### Spawn in a rectangle
```javascript
spawnInRectangle = (key, amount, x, y, width, height)
```
example: 
```javascript
objSpawner.spawnInRectangle('Box', 100, 400, -100, 200, 200);
```

## Spawning from image map

Let's spawn a simple level using ObjectSpawner. The first thing we need is to set the grid size. We will be spawning image from rgba map like png. Each pixel represents one unit of space and we need what this unit is.

```javascript
objSpawner.gx = 100;
objSpawner.gy = 100;
```

Create your map, and put it into some folder. Remember that these folders are relative to the server script location.

Now we need to define what pixel color means in terms of our object spawner keys that we defined earlier. Let's do something simple and make white pixels normal box and red pixels big boxes with black as a background.

```javascript
var colorToKey = {
    'ffffff': 'Box',
    'ff0000': 'BigBox'
}
```

Finally, we can spawn our objects using ObjectSpawner.spawnFromImageMap

```javascript
objSpawner.spawnFromImageMap('./maps/map.png', colorToKey);
```

## Spawning zones from image map

ObjectSpawner is capable of holding zones. These zones can be used to spawn objects. Let's add a simple zone.

First, we need to define what colors represent what zone type. Object spawner creates zones by looking at pixels and seeing what pixels are connected. If there is a way of going from one pixel to another by just using left, right, up, down, and the same color they are in the same zone. If you have two blobs of color that are separated by any margin they are considered two separate zones. They will have the same zoneType but will have different ids.

Let's define the color to zoneType dictionary.

```javascript
var colorToZoneType = {
    'ffffff': 'Room'
}
```

Now we can use this dictionary combined with our bitmap to spawn our zones.

```javascript
objSpawner.addZonesFromImage('./maps/map.png', colorToKey);
```

Now that our zones are created we can spawn objects in this zone. If you supply a very irregular map, you'll see the results better. Images are not loaded in a synchronous way. That means that if you write the following code, it won't work.

```javascript
objSpawner.addZonesFromImage('./maps/map.png', colorToKey);
objSpawner.spawnInZone('Box', 100, 'Room');
```

The reason is that addZonesFromImage calls FileReader to loadImage and sets callback when that happens and returns nothing. That means that getting the zone still isn't finished and you are already trying to spawnInZone. That's the reason why addZonesFromImage has a callback. This callback is executed after the zones are loaded.

```javascript
objSpawner.addZonesFromImage('./maps/zone_map.png', colorToZoneType, () => {
    objSpawner.spawnInZone('Box', 100, 'Room');
});
```

spawnInZone has a 4th argument that has a default of null. It is the ID of the zone. When ObjectSpawner loads zones, it gives them ids as he goes. He reads the file from top to bottom and left to right as people read normally (at least in the western parts of the world). 

You can set this argument to be any number, if you don't set it or send it to null, it will choose a random zone with desired zone type and spawn object there. The zone is chosen randomly for each object.