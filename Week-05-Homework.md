## Visualizing Sound

## Part 1. Reading
Read chapter 1 Vectors of the [Nature of Code](http://natureofcode.com/book/chapter-1-vectors/) or watch the [videos](https://vimeo.com/channels/natureofcode) and study the [p5.js examples](https://github.com/shiffman/The-Nature-of-Code-Examples-p5.js/tree/master/introduction).

## Part 2. Coding
For this assignment you will be visualizing a piece of music using p5.js. This is a two part assignment that we will continue to develop next week in class and homework. Before start writing code, listen to the track multiple times being mindful of dynamics, instrumentation, and structure of the song. Then translate what you hear to the screen using p5.js and p5.sound.js.

While you are listening create a plan for the animation. Sketch out ideas and jot them down into a google doc that explain the shapes, movement, and code that comes to mind. Include timecode from the song such as "00:25 Big change in the song bring in new color and use oscillation to animate stroked vertex paths around a circle"

### Specs for animation
1. Choose a song you would like to visualize
2. Use at least one class to create instances new objects, for example:
```
var audioReactiveThings = [];
audioReactiveThingy.push( new AudioReactiveThing );
audioReactiveThingy[1].update( amplitude );
audioReactiveThingy[1].draw();
```
3. Use the amplitude or FFT frequencies to affect different instances of objects created from your class
4. Use probability / non-uniform distributions to change properties of your animations i.e. color, size, position, rotation, etc
5. Upload to the repo a completed p5.js visualization with audio
6. In that folder include your animation and code plan as a formatted .md markdown file.

### Reference
* [p5.js learn](http://p5js.org/learn/) See the Sound section
* [Plaid Tether](http://tether.plaid.co.uk)
* [Patatap](http://www.patatap.com)

### Homework Links
* Your name and link to your project here
* [Neil's Electric Sun](http://rybotron.github.io/wnm498genart15s/week05/homework/neil_week05/)