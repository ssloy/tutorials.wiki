My original post in Russian is available [here](https://habrahabr.ru/post/277275/).

# Introduction

![](https://hsto.org/getpro/habr/post_images/b40/674/e3a/b40674e3a67756352c763ea4e52dad54.png)

I am a math-oriented programmer. I made the biggest leap in my carrier when I learned to say: "I do not understand". Due to my profession I often assist to various courses and presentations. I am not ashamed to tell to a famous lecturer that I do not understand what he is talking about. And to be honest, it is hard. Nobody likes to show his ignorance.


Я математик-программист. Самый большой скачок в своей карьере я совершил, когда научился говорить:<b>"Я ничего не понимаю!"</b> Сейчас мне не стыдно сказать светилу науки, что мне читает лекцию, что я не понимаю, о чём оно, светило, мне говорит. И это очень сложно.  Да, признаться в своём неведении сложно и стыдно. Кому понравится признаваться в том, что он не знает азов чего-то-там. В силу своей профессии я должен присутствовать на большом количестве презентаций и лекций, где, признаюсь, в подавляющем большинстве случаев мне хочется спать, потому что я ничего не понимаю.  А не понимаю я потому, что огромная проблема текущей ситуации в науке кроется в математике. Она предполагает, что все слушатели знакомы с абсолютно всеми областями математики (что абсурдно). Признаться в том, что вы не знаете, что такое производная (о том, что это - чуть позже) - стыдно. 

Но я научился говорить, что я не знаю, что такое умножение. Да, я не знаю, что такое подалгебра над алгеброй Ли. Да, я не знаю, зачем нужны в жизни квадратные уравнения. К слову, если вы уверены, что вы знаете, то нам есть над чем поговорить! Математика - это серия фокусов. Математики стараются запутать и запугать публику; там, где нет замешательства, нет репутации, нет авторитета. Да, это престижно говорить как можно более абстрактным языком, что есть по себе полная чушь.
<cut text="Математика для программистов!" />
Знаете ли вы, что такое производная? Вероятнее всего вы мне скажете про предел разностного отношения. На первом курсе матмеха СПбГУ <a href="http://spbu.ru/faces/professors/168-faces/professors/mat-mex/826-xavin.html">Виктор Петрович Хавин</a> мне <b>определил</b> производную как коэффициент первого члена ряда Тейлора функции в точке (это была отдельная гимнастика, чтобы определить ряд Тейлора без производных). Я долго смеялся над таким определением, покуда в итоге не понял, о чём оно. Производная не что иное, как просто мера того, насколько функция, которую мы дифференцируем, похожа на функцию y=x, y=x^2, y=x^3.

Я сейчас имею честь читать лекции студентам, которые <b>боятся</b> математики. Если вы боитесь математики - нам с вами по пути. Как только вы пытаетесь прочитать какой-то текст, и вам кажется, что он чрезмерно сложен, то знайте, что он хреново написан. Я утверждаю, что нет ни одной области математики, о которой нельзя говорить "на пальцах", не теряя при этом точности.

Задача на ближайшее время: я поручил своим студентам понять, что такое <a href="https://en.wikipedia.org/wiki/Linear-quadratic_regulator">линейно-квадратичный регулятор</a>. Не постесняйтесь, потратьте три минуты своей жизни, сходите по ссылке. Если вы ничего не поняли, то нам с вами по пути. Я (профессиональный математик-программист) тоже ничего не понял. И я уверяю, в этом можно разобраться "на пальцах". На данный момент я не знаю, что это такое, но я уверяю, что мы сумеем разобраться.

Итак, первая лекция, которую я собираюсь прочитать своим студентам после того, как они в ужасе прибегут ко мне со словами, что линейно-квадратичный регулятор - это страшная бяка, которую никогда в жизни не осилить, это <b>методы наименьших квадратов</b>. Умеете ли вы решать линейные уравнения? Если вы читаете этот текст, то скорее всего нет. 

Итак, даны две точки (x0, y0), (x1, y1), например, (1,1) и (3,2), задача найти уравнение прямой, проходящей через эти две точки:

![](https://habrastorage.org/getpro/habr/post_images/aaf/816/9dc/aaf8169dc9c322d98274787f02fac245.png)

Эта прямая должна иметь уравнение типа следующего:

![](https://habrastorage.org/getpro/habr/post_images/eeb/0cf/eb8/eeb0cfeb85de2039d232f7c8933dd6e1.svg)

Здесь альфа и бета нам неизвестны, но известны две точки этой прямой:

![](https://habrastorage.org/getpro/habr/post_images/148/13a/8b1/14813a8b14bea8af674bd7a798f55a04.svg)

Можно записать это уравнение в матричном виде:

![](https://habrastorage.org/getpro/habr/post_images/cff/143/5a0/cff1435a0e83ffe090eb231d2148a89d.svg)

<i>Тут следует сделать лирическое отступление: что такое матрица? Матрица это не что иное, как двумерный массив. Это способ хранения данных, более никаких значений ему придавать не стоит. Это зависит от нас, как именно интерпретировать некую матрицу. Периодически я буду её интерпретировать как линейное отображение, периодически как квадратичную форму, а ещё иногда просто как набор векторов. Это всё будет уточнено в контексте.</i>

Давайте заменим конкретные матрицы на их символьное представление:

![](https://habrastorage.org/getpro/habr/post_images/a52/6f9/cbb/a526f9cbbde1a7d753466a4cd9d2ab7a.svg)

Тогда (alpha, beta) может быть легко найдено:

![](https://habrastorage.org/getpro/habr/post_images/6a6/528/682/6a652868252e4463a51ba07583b33f08.svg)

Более конкретно для наших предыдущих данных:

![](https://habrastorage.org/getpro/habr/post_images/aaf/3b8/0ad/aaf3b80ad96475380c9098ccb3c2e35a.svg)

![](https://habrastorage.org/getpro/habr/post_images/cf7/4b6/f88/cf74b6f886f9a0ed82347012e80c2a84.svg)

Что ведёт к следующему уравнению прямой, проходящей через точки (1,1) и (3,2):

![](https://habrastorage.org/getpro/habr/post_images/e7d/57c/167/e7d57c16700dabba2ef88e8ac34bc1a8.svg)

Окей, тут всё понятно. А давайте найдём уравнение прямой, проходящей через <b>три</b> точки: (x0,y0), (x1,y1) и (x2,y2):

![](https://habrastorage.org/getpro/habr/post_images/b0b/d60/bfc/b0bd60bfcc4b11fcdb8171c514d1d5f3.svg)

Ой-ой-ой, а ведь у нас три уравнения на две неизвестных! Стандартный математик скажет, что решения не существует. А что скажет программист? А он для начала перепишет предыдующую систему уравнений в следующем виде:

![](https://habrastorage.org/getpro/habr/post_images/afb/1eb/955/afb1eb955426b67b26026b5a445162fa.svg)

<b>И дальше постарается найти решение, которое меньше всего отклонится от заданных равенств. </b> Давайте назовём вектор (x0,x1,x2) вектором i, (1,1,1) вектором j, а (y0,y1,y2) вектором b:

![](https://habrastorage.org/getpro/habr/post_images/478/d26/8b3/478d268b340e57a40c5749398bd1c7ee.svg)

В нашем случае векторы i,j,b трёхмерны, следовательно, (в общем случае) решения этой системы не существует. Любой вектор (alpha\*i + beta\*j) лежит в плоскости, натянутой на векторы (i, j). Если b не принадлежит этой плоскости, то решения не существует (равенства в уравнении  не достичь). Что делать? Давайте искать компромисс. Давайте обозначим через <b>e(alpha, beta)</b> насколько именно мы не достигли равенства:

![](https://habrastorage.org/getpro/habr/post_images/780/e35/bcb/780e35bcb6f00ceff6f5710701aaedea.svg)

И будем стараться минимизировать эту ошибку:

![](https://habrastorage.org/getpro/habr/post_images/7af/103/fb4/7af103fb4a1d75bb9c4c2ba7f23489d6.svg)

<spoiler title="Почему квадрат?">Мы ищем не просто минимум нормы, а минимум квадрата нормы. Почему? Сама точка минимума совпадает, а квадрат даёт гладкую функцию (квадратичную функцию от агрументов (alpha,beta)), в то время как просто длина даёт функцию в виде конуса, недифференцируемую в точке минимума. Брр. Квадрат удобнее.</spoiler>

Очевидно, что ошибка минимизируется, когда вектор <b>e</b> ортогонален плоскости, натянутой на векторы <b>i</b> и  <b>j</b>.

![](https://habrastorage.org/getpro/habr/post_images/a75/c8f/b20/a75c8fb2010a0f1013d8c1d2b0946b4c.png)

Иными словами: мы ищем такую прямую, что сумма квадратов длин (по вертикали) расстояний от всех точек до этой прямой минимальна:

![](https://raw.githubusercontent.com/ssloy/tutorials/master/tutorials/ls_b.png)

Совсеми иными словами (осторожно, плохо формализовано, но на пальцах должно быть ясно): мы берём все возможные прямые между всеми парами точек и ищем среднюю прямую между всеми:

![](https://habrastorage.org/getpro/habr/post_images/621/743/423/621743423c6924cb348c91d69184f005.png)

Иное объяснение на пальцах: мы прикрепляем пружинку между всеми точками данных (тут у нас три) и прямой, что мы ищем, и прямая равновесного состояния есть именно то, что мы ищем.

<h2>Минимум квадратичной формы</h2>
Итак, имея данный вектор <b>b</b> и плоскость, натянутую на столбцы-векторы матрицы <b>A</b> (в данном случае (x0,x1,x2) и (1,1,1)), мы ищем вектор <b>e</b> с минимум квадрата длины. Очевидно, что минимум достижим только для вектора <b>e</b>, ортогонального плоскости, натянутой на столбцы-векторы матрицы  <b>A</b>:

![](https://habrastorage.org/getpro/habr/post_images/23d/587/e1e/23d587e1e2bf74446e2ba48f585770ee.svg)

Иначе говоря, мы ищем такой вектор x=(alpha, beta), что:

![](https://habrastorage.org/getpro/habr/post_images/8b2/d3c/8d9/8b2d3c8d9ccce47c104debf0140438ad.svg)

Напоминаю, что этот вектор x=(alpha, beta) является минимумом квадратичной функции ||e(alpha, beta)||^2:
![](https://habrastorage.org/getpro/habr/post_images/98a/46a/1e0/98a46a1e0865fc460173951f438cd3ba.svg)

Тут нелишним будет вспомнить, что матрицу можно интерпретирвать в том числе как и квадратичную форму, например, единичная матрица ((1,0),(0,1)) может быть интерпретирована как функция x^2 + y^2:

![](https://habrastorage.org/getpro/habr/post_images/3d3/c8d/b4c/3d3c8db4cc91ca5ce6abe1bf786da2dc.svg)

![](https://habrastorage.org/getpro/habr/post_images/cc9/2f1/623/cc92f162312986ee52287877166829de.png)

Вся эта гимнастика известна под именем <a href="https://ru.wikipedia.org/wiki/%D0%A0%D0%B5%D0%B3%D1%80%D0%B5%D1%81%D1%81%D0%B8%D1%8F_(%D0%BC%D0%B0%D1%82%D0%B5%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B0)">линейной регрессии</a>.

<h1>Уравнение Лапласа с граничным условием Дирихле</h1>
Теперь простейшая реальная задача: имеется некая триангулированная поверхность, необходимо её сгладить. Например, давайте загрузим модель моего лица:

![](https://habrastorage.org/getpro/habr/post_images/844/cdf/50a/844cdf50aff42605ab666464a089fcfe.png)

Изначальный коммит доступен <a href="https://github.com/ssloy/tinyrenderer/tree/67ce731c11431b7d9fa8d652aa93d5b584cabfab">здесь</a>. Для минимизации внешних зависимостей я взял код своего софтверного рендерера, уже <a href="http://habrahabr.ru/post/248153/">подробно описанного</a> на хабре. Для решения линейной системы я пользуюсь <a href="http://alice.loria.fr/index.php/software/4-library/23-opennl.html">OpenNL</a>, это отличный солвер, который, правда, очень сложно установить: нужно скопировать два файла (.h+.c) в папку с вашим проектом. Всё сглаживание делается следующим кодом:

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

X, Y и Z координаты отделимы, я их сглаживаю по отдельности. То есть, я решаю три системы линейных уравнений, каждое имеет количество переменных равным количеству вершин в моей модели. Первые n строк матрицы A имеют только одну единицу на строку, а первые n строк вектора b имеют оригинальные координаты модели. То есть, я привязываю по пружинке между новым положением вершины и старым положением вершины - новые не должны слишком далеко уходить от старых.

Все последующие строки матрицы A (faces.size()*3 = количеству рёбер всех треугольников в сетке) имеют одно вхождение 1 и одно вхождение -1, причём вектор b имеет нулевые компоненты напротив. Это значит, я вешаю пружинку на каждое ребро нашей треугольной сетки: все рёбра стараются получить одну и ту же вершину в качестве отправной и финальной точки. 

<b>Ещё раз: переменными являются все вершины, причём они не могут далеко отходить от изначального положения, но при этом стараются стать похожими друг на друга.</b>

Вот результат:

![](https://hsto.org/files/b14/093/e48/b14093e488d34f0abd9d61453a8058cd.png)

Всё бы было хорошо, модель действительно сглажена, но она отошла от своего изначального края.  Давайте чуть-чуть изменим код:

```C++
        for (int i=0; i<(int)verts.size(); i++) {
            float scale = border[i] ? 1000 : 1;
            nlBegin(NL_ROW);
            nlCoefficient(i, scale);
            nlRightHandSide(scale*verts[i][d]);
            nlEnd(NL_ROW);
        }
```

В нашей матрице A я для вершин, что находятся на краю, добавляю не строку из разряда v_i = verts[i][d], а 1000*v_i = 1000*verts[i][d]. Что это меняет? А меняет это нашу квадратичную форму ошибки. Теперь единичное отклонение от вершины на краю будет стоить не одну единицу, как раньше, а 1000*1000 единиц. То есть, мы повесили более сильную пружинку на крайние вершины, решение предпочтёт сильнее растянуть другие. Вот результат:

![](https://hsto.org/files/a3a/e29/245/a3ae292454464629b87426c74fea5a9b.png)

Давайте вдвое усилим пружинки между вершинами:
```C++
                nlCoefficient(face[ j     ],  2);
                nlCoefficient(face[(j+1)%3], -2);
```

Логично, что поверхность стала более гладкой:

![](https://hsto.org/files/3bd/02f/ee4/3bd02fee414346d5ada9ae47290dbff7.png)

А теперь ещё в сто раз сильнее:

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