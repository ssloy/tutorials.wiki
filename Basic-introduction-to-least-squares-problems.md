My original post in Russian is available [here](https://habrahabr.ru/post/277275/).

# Introduction

![](https://hsto.org/getpro/habr/post_images/b40/674/e3a/b40674e3a67756352c763ea4e52dad54.png)

I am a math-oriented programmer. I made the biggest leap in my carrier when I learned to say: "I do not understand". Due to my profession I often assist to various courses and presentations. I am not ashamed to tell to a famous lecturer that I do not understand what he is talking about. And to be honest, it is hard. Nobody likes to show his ignorance. Do you feel the same? How often have you lost the lecturer? If the answer is "pretty often", then I feel your pain. The problem is not in you, it is not in me. The problem is in math itself. 

First of all, it is broadly admitted (in the scientific community at least) that everyone must know all the math, especially basic. And it is impossible. Then, math purifies concepts to the point that they loose any meaning. Do you know what a derivative is? Chances are you would tell me about Newton's difference quotient:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/52f8a3ef721b7705ef72e10d29176a215b088584)

The photo below shows our analysis lecturer, Professor Havin. In his lectures has **defined** the derivative as the coefficient of the first member of Taylor series. Homework assignment: try to imagine the definition for Taylor series that does not use derivatives.

![](http://spbu.ru/i/upload/faces/professor/xavin.jpg)
 
I give lectures to computer science students who are **afraid** of maths. If you are afraid of maths, welcome aboard. If you try to read some text and it is impossible to understand, it is poorly written. Math is simple, you just need to find the right words. (Please note that I do not pretend to be a great lecturer.)

My nearest goal is to explain to my students what [Linear-Quadratic Regulator](https://en.wikipedia.org/wiki/Linear-quadratic_regulator) is. Don't be shy, take a look at the page. If you do not understand the text, let us surf through it together, I assure you that with a basic understanding of vectors and matrices you can understand it easily.

So this article is a **rapid introduction to least squares problems**, and the core explanations of the LQR is given in the [next one](https://github.com/ssloy/tutorials/wiki/Least-squares-view-on-the-linear-quadratic-regulator).

Do you know how to solve systems of linear equations? If you are reading this text, probably not.
Let us start. Given two points (x0, y0), (x1, y1), for example, (1,1) and (3,2), the problem is to find an equation of a straight line through these points:

![](https://habrastorage.org/getpro/habr/post_images/aaf/816/9dc/aaf8169dc9c322d98274787f02fac245.png)

This line will have an equation like this one:

![](https://habrastorage.org/getpro/habr/post_images/eeb/0cf/eb8/eeb0cfeb85de2039d232f7c8933dd6e1.svg)

Alpha and beta are unknowns, but we do know two points on the line:

![](https://habrastorage.org/getpro/habr/post_images/148/13a/8b1/14813a8b14bea8af674bd7a798f55a04.svg)

For convenience we can put in a matrix form:

![](https://habrastorage.org/getpro/habr/post_images/cff/143/5a0/cff1435a0e83ffe090eb231d2148a89d.svg)

_A short excursus: what a matrix is? Matrix is nothing more than a 2D array of numbers. It is a way to store data, no more meaning attached. It depends on us how to interpret the data. From times to times I'll interpret it as a linear map, sometimes as a quadratic form, and even as a set of vectors, it should be clear from the context._

Let us replace actual matrices by their symbolic names:

![](https://habrastorage.org/getpro/habr/post_images/a52/6f9/cbb/a526f9cbbde1a7d753466a4cd9d2ab7a.svg)

Then we can easily find (alpha, beta):

![](https://habrastorage.org/getpro/habr/post_images/6a6/528/682/6a652868252e4463a51ba07583b33f08.svg)

To be more specific for our previous data:

![](https://habrastorage.org/getpro/habr/post_images/aaf/3b8/0ad/aaf3b80ad96475380c9098ccb3c2e35a.svg)

![](https://habrastorage.org/getpro/habr/post_images/cf7/4b6/f88/cf74b6f886f9a0ed82347012e80c2a84.svg)

And we obtain an equation of the straight line through (1,1) и (3,2):

![](https://habrastorage.org/getpro/habr/post_images/e7d/57c/167/e7d57c16700dabba2ef88e8ac34bc1a8.svg)

Okay, it was really easy. What happens if we want to find a straight line through **three** points: (x0,y0), (x1,y1) и (x2,y2)?

![](https://habrastorage.org/getpro/habr/post_images/b0b/d60/bfc/b0bd60bfcc4b11fcdb8171c514d1d5f3.svg)

Shucks. Three equations for two unknowns. A common mathematician would say that no solution exists (in general settings). But the programmer must have the job done. The boss won't listen for any excuses... 
He rewrites the previous system as follows:

![](https://habrastorage.org/getpro/habr/post_images/afb/1eb/955/afb1eb955426b67b26026b5a445162fa.svg)

**And tries to find the solution that has minimum deviation from given specification.** Let us call vector (x0,x1,x2) by **i**, vector (1,1,1) by **j**, and (y0,y1,y2) will be denoted as **b**:

![](https://habrastorage.org/getpro/habr/post_images/478/d26/8b3/478d268b340e57a40c5749398bd1c7ee.svg)

In our case vectors **i**,**j**,**b** are three-dimensional, therefore, in general settings exact solution does not exits. Any vector (alpha* **i** + beta* **j**) lies in the plane generated by the basis (**i**, **j**). If **b** does not belong to the plane, no solution. What do we do? We are looking for a good trade-off. Let us denote by **e**(alpha, beta) our deviation from the exact equality:

![](https://habrastorage.org/getpro/habr/post_images/780/e35/bcb/780e35bcb6f00ceff6f5710701aaedea.svg)

Then we minimize this error:

![](https://habrastorage.org/getpro/habr/post_images/7af/103/fb4/7af103fb4a1d75bb9c4c2ba7f23489d6.svg)

Note that we do not minimize the norm of the vector e, but the square of the norm. Why? It is because both functions have the same minimum, but the squared norm is much nicer to minimize, because it is a smooth function in (alpha, beta) arguments, whereas the norm itself would give a conic function with no derivatives in the minimum. Ugly. The squared norm is convenient.

Obviously, the error is minimized when the vector **e** is orthogonal to the plane, generated by the basis **i** and **j**.

![](https://habrastorage.org/getpro/habr/post_images/a75/c8f/b20/a75c8fb2010a0f1013d8c1d2b0946b4c.png)

In other words, we are looking for a straight line minimizing the sum of squared distances (taken on a vertical lines) from the line itself to given points:

![](https://raw.githubusercontent.com/ssloy/tutorials/master/tutorials/ls_b.png)

Let me abuse math for a second (very ill-formulated!): we take all possible straight lines through all pairs of points and the final line is the average between all of them:

![](https://habrastorage.org/getpro/habr/post_images/621/743/423/621743423c6924cb348c91d69184f005.png)

One more explication: we attach a (vertical) spring between all given points (three here) and the straight line. Then we are looking for the line in the equilibrium.

# Minimum of a quadratic form

So, given a vector **b** and the feasible plane, generated by the column vectors of a matrix **A** (here (x0,x1,x2) and (1,1,1)), we are looking for a vector **e** with a minimum of its squared length. Obviously happens when **e** is orthogonal to the feasible plane:

![](https://habrastorage.org/getpro/habr/post_images/23d/587/e1e/23d587e1e2bf74446e2ba48f585770ee.svg)

We are looking for the vector **x**=(alpha, beta) such that:

![](https://habrastorage.org/getpro/habr/post_images/8b2/d3c/8d9/8b2d3c8d9ccce47c104debf0140438ad.svg)

So we solve this regular linear system for the vector **x** and we are done.

As a side note, it is easy to see that the vector **x**=(alpha, beta) minimizes the squared norm ||**e**(alpha, beta)||^2:

![](https://habrastorage.org/getpro/habr/post_images/98a/46a/1e0/98a46a1e0865fc460173951f438cd3ba.svg)

Now is a good moment to recall that a matrix can be interpreted as a quadratic form. For example, an identity matrix  ((1,0),(0,1)) can be interpreted as the function x^2 + y^2:

![](https://habrastorage.org/getpro/habr/post_images/3d3/c8d/b4c/3d3c8db4cc91ca5ce6abe1bf786da2dc.svg)

![](https://habrastorage.org/getpro/habr/post_images/cc9/2f1/623/cc92f162312986ee52287877166829de.png)

All this acrobatics is known under the name of <a href="https://ru.wikipedia.org/wiki/%D0%A0%D0%B5%D0%B3%D1%80%D0%B5%D1%81%D1%81%D0%B8%D1%8F_(%D0%BC%D0%B0%D1%82%D0%B5%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B0)">linear regression</a>.


# Dirichlet problem for the Laplace equation

Usually least squares introductory lectures stop at the linear regression, but I need to get you a bit further. Let us consider a simple, but non-trivial problem. Let us say we have a triangulated surface that we need to smooth a bit. For example, here is a 3d model of my head:

![](https://habrastorage.org/getpro/habr/post_images/844/cdf/50a/844cdf50aff42605ab666464a089fcfe.png)

The starting code base is [available here](https://github.com/ssloy/tinyrenderer/tree/67ce731c11431b7d9fa8d652aa93d5b584cabfab). In order to minimize external dependencies I took 3d model parser from my [computer graphics course](https://github.com/ssloy/tinyrenderer/wiki). I solve linear systems with [OpenNL](http://alice.loria.fr/index.php/software/4-library/23-opennl.html). It is a very nice solver easy to use and install: you simply put two files (.h and .c) in your project.

All the smoothing can be done with the following code:

```C++
    for (int d=0; d<3; d++) {
        nlNewContext();
        nlSolverParameteri(NL_NB_VARIABLES, verts.size());
        nlSolverParameteri(NL_LEAST_SQUARES, NL_TRUE);
        nlBegin(NL_SYSTEM);
        nlBegin(NL_MATRIX);

        for (int i=0; i<(int)verts.size(); i++) {
            nlBegin(NL_ROW);
            nlCoefficient(i, 1);
            nlRightHandSide(verts[i][d]);
            nlEnd(NL_ROW);
        }

        for (unsigned int i=0; i<faces.size(); i++) {
            std::vector<int> &face = faces[i];
            for (int j=0; j<3; j++) {
                nlBegin(NL_ROW);
                nlCoefficient(face[ j     ],  1);
                nlCoefficient(face[(j+1)%3], -1);
                nlEnd(NL_ROW);
            }
        }

        nlEnd(NL_MATRIX);
        nlEnd(NL_SYSTEM);
        nlSolve();

        for (int i=0; i<(int)verts.size(); i++) {
            verts[i][d] = nlGetVariable(i);
        }
    }
```

X, Y and Z coordinates are separable, I smooth it separately one from another. It means that I solve three different linear systems, and number of variables in these systems is equal to the number of vertices in the 3d model. First n rows of the matrix A have one 1 per row, and first n rows of the column-vector b contain corresponding vertex coordinates. It means that I put a spring between the new and the old vertex position: new positions should not be very far from the initial ones.

All following rows of the matrix A (faces.size()*3 = number of edges for all triangles in the mesh) have one 1 entry and one -1 entry per row, and corresponding entry of the vector b is zero. It means that I put a spring between all the vertices that share an edge.

**Let us repeat once again: my variables are vertex positions, they can not go far from initial coordinates, but they do want to come near to their neighbours.**

Here is the result:

![](https://hsto.org/files/b14/093/e48/b14093e488d34f0abd9d61453a8058cd.png)

It seems cool, the model is effectively smoothed, but it is shrunk and deviates from its initial border. Let us modify the source code a little bit:

```C++
        for (int i=0; i<(int)verts.size(); i++) {
            float scale = border[i] ? 1000 : 1;
            nlBegin(NL_ROW);
            nlCoefficient(i, scale);
            nlRightHandSide(scale*verts[i][d]);
            nlEnd(NL_ROW);
        }
```

For all vertices on the border instead of adding an equation v_i = verts[i][d] I add an equation 1000*v_i = 1000*verts[i][d]. What does it change? It changes the quadratic form of our error. A deviation from initial position on the border costs 1000*1000 times more than a deviation from initial position for other vertices. It means that we attached much more strong springs on the boundary vertices. The final solution prefers to stretch other springs. Here is the result:

![](https://hsto.org/files/a3a/e29/245/a3ae292454464629b87426c74fea5a9b.png)

Let us put two times stronger springs between neighbouring vertices:
```C++
                nlCoefficient(face[ j     ],  2);
                nlCoefficient(face[(j+1)%3], -2);
```

Naturally, the surface becomes smoother:

![](https://hsto.org/files/3bd/02f/ee4/3bd02fee414346d5ada9ae47290dbff7.png)

100 times stronger springs:

![](https://hsto.org/files/25f/8bd/0d8/25f8bd0d8d654e65914067e90efebae4.png)

Что это? Представьте, что мы обмакнули проволочное кольцо в мыльную воду. В итоге образовавшаяся мыльная плёнка будет стараться иметь наименьшую кривизну, насколько это возможно, касаясь-таки границы - нашего проволочного кольца. Именно это мы и получили, зафиксировав границу и попросив получить гладкую поверхность внутри. Поздравляю вас, мы только что решили <a href="https://ru.wikipedia.org/wiki/%D0%97%D0%B0%D0%B4%D0%B0%D1%87%D0%B0_%D0%94%D0%B8%D1%80%D0%B8%D1%85%D0%BB%D0%B5">уравнение Лапласа с граничными условиями Дирихле.</a> Круто звучит? А на деле всего-навсего одну систему линейных уравнений решить.

<h1>Уравнение Пуассона</h1>
Давайте ещё крутое <a href="https://ru.wikipedia.org/wiki/%D0%A3%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5_%D0%9F%D1%83%D0%B0%D1%81%D1%81%D0%BE%D0%BD%D0%B0">имя вспомним.</a>

Предположим, что у меня есть такая картинка:

![](https://hsto.org/files/330/c8e/bf0/330c8ebf0f1441598f125d9cca54ee87.jpg)

Всем хороша, только стул мне не нравится.

Разрежу картинку пополам:
![](https://hsto.org/files/f63/f81/680/f63f81680fdf4686971dc934c27d4bde.png)
![](https://hsto.org/files/3e3/5d5/56d/3e35d556d5e14ef385a70e831749be3b.png)

И выделю руками стул:
![](https://hsto.org/files/ad8/d60/526/ad8d60526fa24d5b95b4cb87da690f3c.png)

Затем всё, что белое в маске, притяну к левой части картинки, а заодно по всей картинке скажу, что разница между двумя соседними пикселями должна равняться разнице между двумя соседними пикселями правой картинки:

```C++
    for (int i=0; i<w*h; i++) {
        if (m.get(i%w, i/w)[0]<128) continue;
        nlBegin(NL_ROW);
        nlCoefficient(i, 1);
        nlRightHandSide(a.get(i%w, i/w)[0]);
        nlScaleRow(100);
        nlEnd(NL_ROW);
    }

    for (int i=0; i<w-1; i++) {
        for (int j=0; j<h-1; j++) {
            for (int d=0; d<2; d++) {
                nlBegin(NL_ROW);
                int v1 = b.get(i,   j    )[0];
                int v2 = b.get(i+d, j+1-d)[0];
                nlCoefficient( i   + j     *w,  1);
                nlCoefficient((i+d)+(j+1-d)*w, -1);
                nlRightHandSide(v1-v2);
                nlScaleRow(10);
                nlEnd(NL_ROW);
            }
        }
    }
```

Here is the result:

![](https://hsto.org/files/522/c38/3c9/522c383c9730476680bcabfa95e90e51.jpg)

Код и картинки доступны <a href="https://github.com/ssloy/tinyrenderer/tree/least_squares/poisson">здесь.</a>

# Real life example

As I simply wanted to show you how it is possible to use least squares, the above example is quick and dirty, it is a tutorial code. Let me show you a real life example.

I have plenty of photos of printed fabrics like this one:

![](https://hsto.org/files/86f/532/a54/86f532a543924307a0bce8188f7d505d.jpg)

The goal is to create seamless textures from this kind of photos. First of all I am looking for a repeating pattern (automatically, by means of [phase correlation](https://en.wikipedia.org/wiki/Phase_correlation)):

![](https://hsto.org/files/920/c2e/a4c/920c2ea4c76c40798356b7d508a28b40.jpg)

If I cut out this quad, then because of non-rigid fabric and lens distortions I will obtain clearly visible seams. Here is the quad mapped on a rectangle, repeated 4 times:

![](https://hsto.org/files/f1c/11d/0a8/f1c11d0a8fd2454a93c338b54048a671.jpg)

Here is a zoom that shows the seam:

![](https://hsto.org/files/f6c/71a/f7e/f6c71af7effb47debd5b0266e35aeb4c.jpg)

So I won't cut along a straight line, the cut is curved ([I used graph-cut technique](http://www.cc.gatech.edu/cpl/projects/graphcuttextures/)):

![](https://hsto.org/files/dba/080/272/dba080272597477ca6288de171ae0357.png)

Here is the pattern repeated four times:

![](https://hsto.org/files/1fd/00d/478/1fd00d478db34ca0b5f2a8c307e24419.jpg)

And a zoom on a fragment:

![](https://hsto.org/files/555/07f/ebb/55507febb6cc44cd903fa38b5bf70f9e.jpg)

It is much better than before, the cut follows the pattern, but we still see the seam because of the uneven lighting. Here is the good moment to use our least-squares solver for the Poisson problem. Here is the final result:

![](https://hsto.org/files/4cf/689/2b7/4cf6892b70d644cb8e39f6b9f03e6641.jpg)

We obtained a perfectly seamless texture from a so-so photo. Do not be afraid of math and you will have your engineering happiness!