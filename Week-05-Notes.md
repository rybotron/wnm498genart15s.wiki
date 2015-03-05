# Inheritance & Audio

## Inheritance
* All objects in JavaScript inherit from at least one other object. 
* Example: A Javascript number inherits from Number.prototype.toString()

***

    var num = 5100
    num.toString()
    num.valueOf()

***

* Subclass - Inheritance gives us a way to create a class as a specialized version of another class.
* Child - this subclass is called the child, while the class we inherit from is the parent like a parent / child relationship in after effects
* You do this by assigning an instance of the parent class to the child class, and then specializing it.

### Call parent constructor.

    function Superball(x, y, gray) {
        Ball.call(this, “SuperBall’);  // pass this, and any arguments for Ball constructor in order
        this.color = color( random( 100, 255 ), random( 100, 255 ), random( 100, 255 ) );
    }

### Specify inheritance
Use ball as the template and inherit all the properties and methods from Ball

    Superball.prototype = Object.create(Ball.prototype);

### Reset constructor
Now that you have told SuperBall to use Ball as the template, you have to tell it NOT to use the Ball constructor, to use it's own instead.

    SuperBall.prototype.constructor = SuperBall;

### Add or overwrite methods or properties.

    Superball.prototype.move = function() {
        this.xPos -= this.xSpeed;
    };

    Superball.prototype.display = function(){
        stroke(20);
        fill(this.color);
        ellipse(this.xPos, this.yPos, this.size, this.size);
    }

## Sources
* [NYU Creative Javascript Week 02](https://github.com/lmccart/itp-creative-js/wiki/Week-2)
* [Intro to Object Oriented JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Introduction_to_Object-Oriented_JavaScript)
* [Design Patterns Book](http://addyosmani.com/resources/essentialjsdesignpatterns/book/)