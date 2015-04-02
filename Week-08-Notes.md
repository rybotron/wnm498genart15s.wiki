# Tween.js 

Javascript tweening engine [Tween.js](https://github.com/tweenjs/tween.js/tree/master)

The following code creates a Tween which will change the `x` attribute of the agent vector, so that it goes from 50 to 400 in 2 seconds. We'll use the p5.js draw loop to call `TWEEN.update` so that the `tween` gets updated and the agent vector to update the position of the ellipse.

```javascript
function setup() {

     createCanvas( windowWidth, windowHeight );
     agent = createVector(50, height/2);

     var tween = new TWEEN.Tween( agent )
     .to( { x: 400 }, 2000 )
     .easing( TWEEN.Easing.Elastic.InOut )
     .onUpdate( function () { } )
     .start();
}

function draw() {

     background(255);
     strokeWeight(10);
     ellipse( agent.x, agent.y, 100, 100);
     TWEEN.update();

}

```