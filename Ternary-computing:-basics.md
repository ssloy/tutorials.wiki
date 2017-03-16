J'ai reçu les switches DG403, voici ce que ça donne une fois soudé :

<img src="https://members.loria.fr/dsokolov/files/ternary/trimux-smd-photo.jpg" />

Pour le premier essai du multiplexeur ternaire je tente le demi-additionneur, il prend deux trits en entrée (A + B) et il sort le résultat (S) et le retenu (C). Les entrées et les sorties sont affichées avec des LEDs bicouleurs : rouge pour -1, éteinte pour 0 et verte pour 1. L'opération calculée est donc A + B = S + C*3.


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

<h1>Et un petit essai avec un additionneur complet</h1>

L'additionneur complet possede trois entrées A,B et Cin, et il donne deux sorties S et Cout de sorte à ce que
A+B+Cin = S + 3*Cout.

<img src="https://raw.githubusercontent.com/ssloy/tutorials/master/ternary/doc/photos/full-adder/full-adder.jpg" />

Les trois tables suivantes donnent 27 configurations possibles. Les données sont presentées par trois tables : une pour chaque valeur de Cin. Les cellules des tables sont les couples de (S,Cout) correspondants aux entrées :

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

