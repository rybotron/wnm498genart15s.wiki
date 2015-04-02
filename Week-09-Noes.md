# WebGL with Three.js

## Resources
#### WebGL
* [Intro to WebGL](https://dev.opera.com/articles/introduction-to-webgl-part-1/)
* [Getting Started With WebGl](https://developer.mozilla.org/en-US/docs/Web/WebGL/Getting_started_with_WebGL)
* [Can I use WebGL?](http://caniuse.com/#search=webgl)

#### Three.js
* [Three.js Docs](http://threejs.org/docs/)
* [Beginners Guide to Three.js](http://blog.teamtreehouse.com/the-beginners-guide-to-three-js)
* [Aerotwist - Getting started with Three.js](http://aerotwist.com/tutorials/getting-started-with-three-js/)

#### Inspiration
* [Jellyfish](http://aleksandarrodic.com/p/jellyfish/)
* [Rome](http://www.ro.me/)
* [Hello Run](http://hellorun.helloenjoy.com/)
* [People behind the pixels](http://www.peoplebehindthepixels.com/)
* [WebGL Examples](http://oos.moxiecode.com/blog/index.php/experiments/javascript-webgl/)
* [Mr Doob](http://mrdoob.com/)
* [Anti VJ Paleodictyon](http://antivj.com/paleodictyon_app/)

### Request Animation Frame

[MDN requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)

> The Window.requestAnimationFrame() method tells the browser that you wish to perform an animation and requests that the browser call a specified function to update an animation before the next repaint. The method takes as an argument a callback to be invoked before the repaint.****

> > Note: Your callback routine must itself call requestAnimationFrame() if you want to animate another frame at the next repaint.

> You should call this method whenever you're ready to update your animation onscreen. This will request that your animation function be called before the browser performs the next repaint. The number of callbacks is usually 60 times per second, but will generally match the display refresh rate in most web browsers as per W3C recommendation. The callback rate may be reduced to a lower rate when running in background tabs.