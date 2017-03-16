<h2>Balanced ternary</h2>

Я готовлю курс лекций по архитектуре компьютеров для студентов нашего университета, и в качестве небольшой практической разминки я бы хотел предложить студентам построить примитивный программируемый вычислитель в троичной логике. Конкретно эта статья рассказывает про базовый модуль, который будет использоваться в постройке, а именно про троичный мультиплексор. В данном тексте я не пойду дальше простейшего сумматора (и его реализации в железе), текст и так получается достаточно насыщенным. В последующих статьях я буду потихоньку рассказывать, куда меня эта кривая заведёт, так как я в самом начале авантюры.

Я выбрал сбалансированную троичную систему, в которой один трит может представлять одно из трёх значений -1, 0 или 1. Весьма подробно о ней можно почитать <a href="http://homepage.divms.uiowa.edu/~jones/ternary/logic.shtml#xor">тут</a>. 

На любые вопросы из разряда "зачем?!" я отвечаю заранее: "Because I can".

<img src="https://habrastorage.org/getpro/habr/post_images/712/d3c/f01/712d3cf01d8b437e26a030f5878da525.jpg"/>
<habracut/>
<h2>Стройматериал: троичный мультиплексор</h2>
<h3>Логический уровень</h3>
Базовым стройматериалом является троичный мультиплексор. Логически это штука о пяти выводах: на один из них (sel) подаётся троичный сигнал селектора, и в зависимости от него на выход мультиплексора (out) подаётся один из трёх входных сигналов inN, inO или inP. 

На схемах его обычно рисуют как-то так:

<img src="https://habrastorage.org/getpro/habr/post_images/fa6/2f1/326/fa62f1326b7053dc3054e614053ba6c3.png"/>

Демультиплексор работает похожим образом: в зависимости от селектора один вход замыкается на один из трёх выходов. Та железка, что использую я, имеет двунаправленные ключи, так что она разом и мультиплексор, и демультиплексор (впрочем, возможности демультиплексирования я пока не использую).

<h2>Реализация в железе</h2>
Дизайн железки принадлежит <a href="http://nedocon.com/store/trimux/">Александру Шабаршину</a>, я его честно целиком свистнул. Единственное, что я сделал, так это развёл железку под поверхностный монтаж, т.к. эти микросхемы существенно дешевле выводных, в китае можно их взять по 50 центов за штуку.

<img src="https://habrastorage.org/getpro/habr/post_images/836/b05/101/836b05101a367c485c0b0e23f4c240f3.png"/>

До того, как я наткнулся на этот дизайн (к слову, немало информации по троичным вычислениям и железкам для них есть на <a href="http://www.nedopc.org/forum/">форуме Александра</a>), я пытался городить огород из cd4016 и cd4007, что работало, но было крайне громоздко и неудобно. Использование ключей dg403 даёт настоящий троичный элемент без какой бы то ни было избыточности типа кодирования троичной системы в двухбитовой двоичной.

Кстати, в отличие от многих теоретиков, Александр пошёл гораздо дальше, он разработал и заказал собственные микросхемы, работающие на троичной логике:

<img src="https://habrastorage.org/getpro/habr/post_images/220/985/d36/220985d3606cf3ddf5eac15faf64a527.jpg"/>

Для создания одного мультиплексора TRIMUX Александр использовал две микросхемы ключей dg403, у одной логика запитана между -5В и 0В, а у второй между 0В и 5В, что позволяет работать с троичным сигналом, представленным тремя уровнями напряжения -5, 0 и 5В. Но это оставляет половину ног свободной, поэтому в две микросхемы dg403 как раз умещаются два троичных мультиплексора.

<img src="https://habrastorage.org/getpro/habr/post_images/ed6/c8c/23e/ed6c8c23e36c5f0c0cdb73879ea1d2e2.png"/>

<hr/>
<h2>Как это использовать? Функции одного аргумента</h2>
Давайте пропустим тривиальную тождественную функцию, которую можно получить, подав на соответствующие входы мультиплексора -1, 0, 1.

Для начала давайте прибавим ко входному сигналу А единицу (разумеется, в кольце -1,0,1):

<img src="https://habrastorage.org/getpro/habr/post_images/6ec/418/89b/6ec41889be1febaec02426cdf76c5aa7.png"/>

<hr/>
А вот так мы можем единицу вычесть:

<img src="https://habrastorage.org/getpro/habr/post_images/d04/e09/7c6/d04e097c641100cee37e1e74dc47b400.png"/>

<hr/>
Вот так мы можем посчитать функцию одного аргумента max(A,0):

<img src="https://habrastorage.org/getpro/habr/post_images/689/b1b/36f/689b1b36f1151b600e93994c8f547eec.png"/>

<hr/>
А вот так min(A,0):

<img src="https://habrastorage.org/getpro/habr/post_images/569/3fb/da1/5693fbda1d585d3c6dff13d9c8a6303c.png"/>

<hr/>
<h1>Функции двух аргументов: полусумматор</h1>
<h2>A+B</h2>
Итак, одного мультиплексора нам хватает для того, чтобы посчитать функцию одного аргумента. Чтобы посчитать функцию двух аргументов, придётся использовать три или четыре мультиплексора. Например, если мы хотим посчитать сумму двух троичных сигналов A и B (по-прежнему в рамках кольца -1,0,1), то можно использовать такую схему:

<img src="https://habrastorage.org/getpro/habr/post_images/07f/113/944/07f11394402a81d3b74ccd9d1daf959b.png"/>

Первый уровень мультиплексоров считает функции одного аргумента от сигнала А, а второй их использует в зависимости от уровня сигнала B.

<h2>Консенсус</h2>
Если мы хотим посчитать функцию консенсуса от двух троичных сигналов (она равна -1 если A=B=-1 и равна 1 если A=B=1, иначе она равняется нулю), то это можно сделать так:

<img src="https://habrastorage.org/getpro/habr/post_images/af6/5dd/f4c/af65ddf4c6f4d4fded5103e42cf97c94.png"/>

<h3>Реализация в железе</h3>
Итак, мы только что создали <a href="https://en.wikipedia.org/wiki/Adder_(electronics)#Half_adder">полусумматор</a>. В зависимости от двух входов А и B он выдаёт два выхода S и С, которые можно посчитать как A+B = S + 3*C.

Давайте его тестировать! Красный диод = -1, выключенный = 0, зелёный = 1. Таким образом, эта фотография нам говорит, что S=-1, C=1, то есть, 1+1 = -1 + 3*1:

<img src="https://habrastorage.org/getpro/habr/post_images/867/642/243/86764224362674d974a56f2059077754.jpg"/>

Вот эта табличка даёт все девять возможных состояний нашего полусумматора, каждая ячейка приводит соответствующие значения S и С. По ссылкам в ячейках соответствующие фотографии железа. 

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

