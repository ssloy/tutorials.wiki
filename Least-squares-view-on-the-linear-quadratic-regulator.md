# One day of a math-oriented programmer or how I read wiki

> — Hi, my name is %username and I secretly disclose the brackets in sums expressed in sigma notation to understand what is happening.

> — Hi %username!

# Used sources: wiki

Well, whenever I see something new for me, I check <a href="https://en.wikipedia.org/wiki/Linear-quadratic_regulator">wikipedia</a>. In this particular article all I can see is an awful wall of text that I can not understand. However one sentence catches my eye:

>The theory of optimal control is concerned with operating a dynamic system at minimum cost. The case where the system dynamics are described by a set of linear differential equations and the cost is described by a quadratic function is called the LQ problem.

This sentence means that for a physical object (e.g. a car) the control (e.g. steering wheel angle) can be chosen by minimizing some cost function. Cool, I can sense least squares problem and this is **good**. 

Okay, let us contunue reading:

> Finite-horizon, continuous-time LQR,
[scary formulas]

Skipping, I do not want to understand these. Computing continuous functions by hand can be really messy.

> Infinite-horizon, continuous-time LQR,
[more scary formulas]

Mein gott, improper integrals. Skipping, let us check if there is something interesting below...

> Finite-horizon, discrete-time LQR

Cool, I like discrete systems. There is a system that can be described by a set of values x, we observe it every few moments (any time interval for me equals one second unless specified otherwise). No more derivatives, they can be approximated as (x_{k+1}-x_{k})/1 sec = x_{k+1}-x_{k}. All we have to do now is to understand what x_k is.

# 1D example

Let us perform an imaginary experiment. In his book Feynman wrote how he read all the equations:

> Actually, there was a certain amount of genuine quality to my guesses. I had a scheme, which I still use today when somebody is explaining something that I'm trying to understand: I keep making up examples. For instance, the mathematicians would come in with a terrific theorem, and they're all excited. As they're telling me the conditions of the theorem, I construct something which fits all the conditions. You know, you have a set (one ball) — disjoint (two balls). Then the balls turn colors, grow hairs, or whatever, in my head as they put more conditions on. Finally they state the theorem, which is some dumb thing about the ball which isn't true for my hairy green ball thing, so I say, "False!"

Even Feynman instantiated all the formulas, so I humbly follow his approach. Let us say we have a car with some initial speed. The goal is to hit the gas pedal, thus influencing the acceleration, to reach some given final speed.

So, let us suppose that we have an ideal car with the following law:

![](https://raw.githubusercontent.com/ssloy/tutorials/master/tutorials/lqr/doc/f00.png)

x_k - is the speed of the car at the second k, u_k - is the position of the gas pedal at the same moment, we can interpret it as an acceleration. So, we are starting with some speed x_0, and then we perform a numerical integration. Scary words aside, if we have a speed x_0 and acceleration u_0, then in one second the speed will be equal to x_0 + u_0. Please note that the units are correct: I am not summing m/s with (m/s)/s, the speed increment will be obtained by multiplying the acceleration by 1 second time interval. **All coefficients in my imaginary experiments are equal either to 0 or 1**.

So to understand what is happening I write [the following code](https://github.com/ssloy/tutorials/tree/2ac7a4d03f2dfb4ee4d26431d89f8e0dff81eaf5/tutorials/lqr). I write **tons** of disposable code that I throw away immediately.



