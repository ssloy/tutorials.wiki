<h1>Balanced ternary</h1>

I am working on a computer architecture principles lectures for our university; and as an assignment I'd like to propose to my students to build a simple programmable machine working in <b>ternary</b>. The main reason is fun: as a lecturer I must bring a bit of entertainment, otherwise I won't be listened to. Besides, it is important for historic reasons. Any further "why?!" questions will be answered "Because I can".

This page describes the very basics, it won't go beyond a simple ternary adder (and its hardware implementation). Stay tuned for more.

I chose the balanced ternary system: every trit represents one of three possible states, -1, 0 or 1. A very extensive description of this system may be found <a href="http://homepage.divms.uiowa.edu/~jones/ternary/logic.shtml#xor">here</a>. 


<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/trimux-smd-photo.jpg"/>


<h1>The basic building block: ternary multiplexer</h1>
<h2>Abstraction</h2>

The only block that will be used in my computer is the ternary multiplexer. 
It can be seen as a black box with five pins: the selector pin receives a ternary signal (either -1, 0 or 1), and then there is a little switch inside the box that connects the output pin with one of three input pins inN, inO or inP.

Usually it is depicted as shown here:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/multiplexer.png"/>

Ternary demultiplexer works in the similar way: depending on the selector pin one input is connected with one of three possible output pins. Note that in my hardware I use CMOS analog switches. Those are bi-directional, so the hardware can be used both as multiplexer and demultiplexer. But anyways, for now I do not use demultiplexing possibilities.

<h2>Hardware implementation</h2>
The basic design was proposed by <a href="http://nedocon.com/store/trimux/">Shaos</a>.
The only thing I did is to create SMD version of the TRIMUX. Surface mount dg403 switches can be bought for 50p per piece in China.

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/trimux_smd_kicad.png"/>

Before I found this design I tried to use combinations of cd4007 and cd4016. It worked, but the hardware is cumbersome and ugly. DG403 switches provide true ternary computing possibilities without any redundancy like to use two-bit binary and ban one of four configurations.

One ternary multiplexer can be created with two DG403: one of the ICs receives -5V to 0V power input, while the other one is powered with 0V to 5V, and it allows use ternary signals represented by three tensions -5V, 0V and 5V, respectively. This design uses only half of dg403 pins, therefore it is natural to create a board with two multiplexers.

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/trimux-schema.png"/>

Do not hesitate to contact Shaos <a href="http://www.nedopc.org/forum/viewforum.php?f=62">here</a>. Amazing guy, instead of speculating about benefits of the ternary, he designed and fabricated his own ternary ICs!

<img src="https://hsto.org/getpro/habr/post_images/220/985/d36/220985d3606cf3ddf5eac15faf64a527.jpg"/>

<hr/>
<h1>How to use it? Unary functions</h1>
Let us omit the identity function that we can obtain by giving -1,0 and 1 to corresponding input pins of the multiplexer.

For the beginnning let us increment input signal A by computing A+1 (of course, in the -1,0,1 ring):

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/A%2B1.png"/>

<hr/>
Here is the way we can decrement the input:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/A-1.png"/>

<hr/>
Let us compute max(A,0):

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/max(A%2C0).png"/>

<hr/>
And the min(A,0):

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/min(A%2C0).png"/>

<hr/>
<h1>Functions of two arguments: half-adder</h1>
<h2>A+B</h2>
So, one multiplexer allows us to compute any unary function. To compute a function of two arguments we need to use three or four multiplexers. For example, if we want to compute a sum of two signals A and B (still in the ring -1,0,1), then we can use this schema:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/A%2BB.png"/>

There are two layers of multiplexers: the first one computes unary functions of A, and the second layer combines them in accordance with B.

<h2>Consensus</h2>
If we want to compute consensus function of two ternary signals (consensus equals -1 if A=B=-1, equals 1 if A=B=1 and is zero otherwise), then we can do it like this:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/cons(A%2CB).png"/>

<h2>Hardware implementation</h2>
In fact, we just created <a href="https://en.wikipedia.org/wiki/Adder_(electronics)#Half_adder">a half-adder</a>. For two inputs A and B it computes two outputs S and C related as A + B = S + 3*C. S is the sum and C is the carry flag.

Let us test the design! Red LED means -1, off means 0, green LED means 1. Thus, this photo tells us that S=-1, C=1, or, in other words, 1+1 = -1 + 3*1:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/half-adder.jpg"/>

Here is the table that lists all nine possible states of our half-adder. Each cell gives corresponding values for S and C. A link to a photo is provided for each cell.

<table style="text-align: center">
<tbody>
<tr>
<td colspan="2" rowspan="2"><b>S,C</b></td>
<td colspan="3"><b>B</b></td>
</tr>
<tr>
<td><b>-1</b></td>
<td><b>0</b></td>
<td><b>1</b></td>
</tr>
<tr>
<td rowspan="3"><b>A</b></td>
<td><b>-1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-NN.jpg">1,-1</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-NO.jpg">-1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-NP.jpg">0,0</a></td>
</tr>
<tr>
<td><b>0</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-ON.jpg">-1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-OO.jpg">0,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-OP.jpg">1,0</a></td>
</tr>
<tr>
<td><b>1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-PN.jpg">0,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-PO.jpg">1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/half-adder/breadboard-PP.jpg">-1,1</a></td>
</tr>
</tbody>
</table>

<h1>Three arguments: full adder</h1>

In the contrast with the half-adder, <a href="https://en.wikipedia.org/wiki/Adder_(electronics)#Full_adder">a full-adder</a> receives three inputs A,B,Cin and computes two outputs S and Cout related as A + B + Cin = S + 3*Cout. 

<h2>Sum of three trits</h2>

If we want to compute a sum of A+B+Cin, the idea is the same as before: we use layer-by-layer preparation of inputs. The first layer receives A as an input, the second uses B and the last single-multiplexer layer uses Cin. Here is one possible way to compute the output S:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/A%2BB%2BCin.png"/>

Note that when Cin=0, it behaves exactly in the same manner as the half-adder, therefore it is natural to see the inclusion (highlighted in green) of the half-adder schematics in the full-adder.

<h2>Overflow (carry flag)</h2>

The overflow trit can be computed in the same layer-by-layer way. It is also includes the half-adder!

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/overflow.png"/>

<h2>Hardware validation</h2>

This time I was too lazy to use breadboards to test the full adder, so I made this one layer PCB:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/pcb-layout.png"/>

Here it is after the copper was etched:

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/full-adder.jpg"/>

Three following tables list all 27 possible states of the full-adder. As before, the photos are available for each state. Note that the middle table (Cin=0) is exactly the same as for the half-adder.

<table style="text-align: center">
<tbody>
<tr>
<td colspan="2" rowspan="2"><b>Cin = 0</b></td>
<td colspan="3"><b>B</b></td>
</tr>
<tr>
<td><b>-1</b></td>
<td><b>0</b></td>
<td><b>1</b></td>
</tr>
<tr>
<td rowspan="3"><b>A</b></td>
<td><b>-1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NNO.jpg">1,-1</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NOO.jpg">-1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NPO.jpg">0,0</a></td>
</tr>
<tr>
<td><b>0</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-ONO.jpg">-1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-OOO.jpg">0,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-OPO.jpg">1,0</a></td>
</tr>
<tr>
<td><b>1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-PNO.jpg">0,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-POO.jpg">1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-PPO.jpg">-1,1</a></td>
</tr>
</tbody>
</table>

<table style="text-align: center">
<tbody>
<tr>
<td colspan="2" rowspan="2"><b>Cin = -1</b></td>
<td colspan="3"><b>B</b></td>
</tr>
<tr>
<td><b>-1</b></td>
<td><b>0</b></td>
<td><b>1</b></td>
</tr>
<tr>
<td rowspan="3"><b>A</b></td>
<td><b>-1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NNN.jpg">0,-1</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NON.jpg">1,-1</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NPN.jpg">-1,0</a></td>
</tr>
<tr>
<td><b>0</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-ONN.jpg">1,-1</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-OON.jpg">-1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-OPN.jpg">0,0</a></td>
</tr>
<tr>
<td><b>1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-PNN.jpg">-1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-PON.jpg">0,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-PPN.jpg">1,0</a></td>
</tr>
</tbody>
</table>


<table style="text-align: center">
<tbody>
<tr>
<td colspan="2" rowspan="2"><b>Cin = 1</b></td>
<td colspan="3"><b>B</b></td>
</tr>
<tr>
<td><b>-1</b></td>
<td><b>0</b></td>
<td><b>1</b></td>
</tr>
<tr>
<td rowspan="3"><b>A</b></td>
<td><b>-1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NNP.jpg">-1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NOP.jpg">0,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-NPP.jpg">1,0</a></td>
</tr>
<tr>
<td><b>0</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-ONP.jpg">0,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-OOP.jpg">1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-OPP.jpg">-1,1</a></td>
</tr>
<tr>
<td><b>1</b></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-PNP.jpg">1,0</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-POP.jpg">-1,1</a></td>
<td><a href="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/test-pcb-PPP.jpg">0,1</a></td>
</tr>
</tbody>
</table>

The advantage of the full adder with respect to the half-adder is the possibility to stack multiple adders until we get enough trits to represent the number we want.

Here is a stack of two adders:
<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/full-adder.jpg"/>

And here how it solves -4 + 2 (the least significant trit is on the left):
<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/full-adder-(-4%2B2).jpg"/>

Of course, we do not need a full adder board for the least significant trit (we do not have carry flag for the input of the least significant trit), half-adder would suffice.

<h1>Conclusion</h1>

This is the end of the introduction to ternary computing. Stay tuned for clocks, counters, memory and more!

