## Getting Spool

Spool is based on node.js so you need to install it. After you create your own repository you should add Spool as a submodule. Spool won't work until you do npm install. It uses many packages and packages are part of .gitignore.
```
git submodule add https://github.com/sixkey/spool.git spool
cd spool
git pull
npm install
```

## Server-side 

### Importing 

Each part that is coming from spoolserver needs to be imported.
```javascript
var {
    Server,
    Entity
} = require('./spool/spoolserver.js');
```

### Server
Each multiplayer application in Spool needs a Server object. Server object is responsible for handling and serving files, handler, game loop and basically everything

First we need to designate certain folders to be public. Spool creates its own public folder that can be accessed via /spool. These public folders are served to the client and their content is, you guessed it, public. That means that anybody can see this files and code. 
**The first folder in this array should contain the index.html file that is served to the client.**
```javascript
var publicDirectiories = ['/htmlfolder', '/public', '/textures'];
```

Then we create our server. Server needs initObject - object that is assigned to the server in the beginning, __dirname - root folder of the project and array of directories that are relative to the root folder 
```javascript
var server = Server({
    port: 2000, // if not defined 2000
    TPS: 65, // if not defined 60
}, __dirname, publicDirectiories);
```

### Player

Every game written in Spool requires that you give each client a player object. This player doesn't have to be active but needs to be created. It represents the client connected to the server. Its constructor is used by the server and is used upon connection. Its ID is the same as the ID of the socket this player uses.

You should base your game objects in our entity. An Entity is an abstract concept of a game object and holds many variables needed for the game to function correctly.

```javascript
var Player = (initPack = {}) => { 
    var self = Entity({
        objectType: "Player",

        width: 20,
        height: 20,
 
        ...initPack
    });
    
    console.log(`Player created: ${self.id}`);

    return self;
}
```

### Starting the server

Of course, the "game" we've written is simple, but it can give you the basic idea of how the game works. We need to start our server and write some client code. First let's start the server.

fullStart is a function that contains every possible function needed to do a full start (surprise). It starts the express server that servers your files, then it creates the socket listeners and so on, and then it starts a game loop.

```javascript
server.fullStart(Player);
```

## Client-side

### Index.html

The first thing we need to write is our index.html file. Spool is currently in early stages so we don't have any javascript packaging system, thus you need to import all the necessary js files you'll need. 
```html
<html>
<!--- your head of choice-->
<body style="overflow:hidden; padding:0px; margin:0px">
    <!--You need to include this socket.io script-->
    <script src="/socket.io/socket.io.js"></script>

    <!--All your scripts that you use in your client script-->
    <script src="/spool/spoolmath.js"></script>
    <script src="/spool/spoolutils.js"></script>
    <script src="/spool/spoolclientfilereader.js"></script>
    <script src="/spool/spoolmessagecodes.js"></script>
    <script src="/spool/spoolrenderer.js"></script>
    <script src="/spool/spoolui.js"></script>
    <script src="/spool/spoolengine.js"></script>
    <script src="/spool/spoolclient.js"></script>

    <script src="/folder_that_contains_your_scripts/yourclient.js"></script>
</body>
</html>
```

### Client

On client side we need to define what should our client do when he receives objects from the server. The way we do it is by creating a dictionary.
In this our case we create ClientEntity - very simple entity that renders our object as a circle.
const - constructor function of your object
defs - object that is assigned to the object upon creation
...

```javascript
var constructors = {
    'Player': {
        const: ClientEntity
    }
}
```
Then we can set up our client object. Client object is something like the Server in your server-side script. It is a parent to everything and holds everything together. It holds its own handler and more.

```javascript
var client = Client({
    keyToConstructor: constructors,
    FPS: 60, // default also 60, just wanted to brag that there is this feature
})
```

### Start client

After creating client you need to init it and start the game loop, the reason why we don't a full start is that more often than not, you need to do these steps separately.

```javascript
client.socketInit()
client.startGameLoop()
```

## First start

After you move to the folder that contains the server script, start it via nodemon (not required but recommended for debug)
```
nodemon yourserver.js
```

Your console should tell you that the server was started and on what ported it started.
```
EXRESS SERVER START
Express serving "C:\dev\spool-boilerplate/examplelocal/index.html" as the root html file
Express static using C:\dev\spool-boilerplate/examplelocal as /examplelocal
Express static using C:\dev\spool-boilerplate/public as /public  
Express static using C:\dev\spool-boilerplate/textures as /textures
Express static using C:\dev\spool-boilerplate/maps as /maps      
EXRESS SERVER STARTED

Server started on port: 2000
```

Open your browser of choice (for now we do tests on chrome) and type in localhost:2000.

You should see a player as a circle on your client and his id in your server console.
