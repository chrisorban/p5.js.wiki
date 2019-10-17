https://GitHub.com/processing/p5.js/issues/4089#issue-508017348:
> I would like to be able to use code like var x = sin(0.25); or var x= random(-10,10); BEFORE the draw() function like I do in this code:

https://Discourse.Processing.org/t/when-can-you-use-cos-and-sin-outside-of-setup-or-draw/11805/4:
> Indeed, none of its API is available until either it finds out that **setup()** or **draw()** is in the global context ( *window* ) or we manually instantiate class p5: `new p5;` :cowboy_hat_face:

