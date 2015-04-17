# Week 11 Notes

## Loading Models into Three.js

* [OBJ Loader Example](http://threejs.org/examples/#webgl_loader_obj)
* [Collada Loader Example](http://threejs.org/examples/#webgl_loader_collada)

### LoadingManager

Handles and keeps track of loaded and pending data.
```javascript
var manager = new THREE.LoadingManager();
manager.onProgress = function ( item, loaded, total ) {

	console.log( item, loaded, total );

};
```
### OBJLoader
A loader for loading an .obj resource.

```javascript
// instantiate a loader
var loader = new THREE.OBJLoader();

// load a resource
loader.load(
	// resource URL
	'models/skinned/UCS_config.json',
	// Function when resource is loaded
	function ( object ) {
		scene.add( object );
	}
);

var loader = new THREE.OBJLoader( manager );
loader.load( 'file.obj', function ( object ) {

	//

} );
```

#### THREE.js Loaded Mesh Examples:
* [Zoetrope](http://lab.sehsucht.de/)
* [Hello Racer](http://helloracer.com/webgl/)
* [Find your way](http://www.findyourwaytooz.com/)
* [Trigger Rally](https://triggerrally.com/)
* [Witness Gotham](http://witnessgotham.com/)

## [Websockets](https://developer.mozilla.org/en-US/docs/WebSockets)

> WebSockets is an advanced technology that makes it possible to open an interactive communication session between the user's browser and a server. With this API, you can send messages to a server and receive event-driven responses without having to poll the server for a reply.

* [socket.io](http://socket.io/)
* [Node.js Socket.io Example] (http://itp.nyu.edu/~sve204/liveweb_fall2013/week3.html)
* Collaborative sketches with websockets with [p5.js - Node.js - Socket.io](https://github.com/processing/p5.js/wiki/p5.js,-node.js,-socket.io)
* [Building a 3D MMO with Three.js and websockets](http://davidwalsh.name/3d-websockets)

#### Websocket Examples:
* [Cube Slam](https://www.cubeslam.com/gyahbg)
* [Kick with Chrome](https://kickwithchrome.withgoogle.com/en-US/#/)
* [Racer](https://www.chrome.com/racer)


### Web Audio API & Drag and Drop
* [web audio](http://rybotron.com/webaudio/)
* [Buzz Web Audio Library](http://buzz.jaysalvat.com/)
