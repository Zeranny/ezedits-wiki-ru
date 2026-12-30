# Общие параметры

Следующие параметры и флаги доступны для **всех** подкоманд `//ezspline`.

***

### Изменение радиуса: <mark style="color:orange;">`<radii>`</mark> <a href="#radii" id="radii"></a>

Определяет толщину (сечение) сплайна.

**Допустимые значения:** одна или несколько записей через запятую, каждая из которых является одним из следующих вариантов:

1. **Значение радиуса** (например, `10`, `6.9`). Радиус должен быть больше 0.
2. **Позиция и радиус**, разделённые двоеточием, где позиция — десятичное число от 0 до 1 (например, `0:10`, `0.5:15.5`).

Если позиции указаны, каждая следующая _позиция_ должна быть строго больше предыдущей, а первая и последняя записи должны иметь позиции `0` и `1`. Если позиции опущены, они будут заданы и интерполированы автоматически.

Например

* `0.5:10`_`,`_`2` недопустимо, поскольку _первая_ запись, которая всегда соответствует позиции `0.0`, была указана как позиция «`0.5`»
* `5`_`,`_`0.6:10`_`,`_`15`_`,`_`0.4:20`_`,`_`5` недопустимо, поскольку позиции идут не в строго возрастающем порядке: 0.4 указано после 0.6.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsp rope clay`` `**`<radii>`**

Один радиус: GIF показывает переход от `//ezsp rope clay`` `**`5`** до `//ezsp rope clay`` `**`10`** :

<img src="../../.gitbook/assets/SplinesRadii_example1.gif" alt="" data-size="original">

Два радиуса: `//ezsp rope clay`` `**`1,12`** . Сплайн начинается с радиуса 1 и постепенно утолщается до радиуса 12 в конце:

<img src="../../.gitbook/assets/SplinesRadii_example2.png" alt="" data-size="original">

Три радиуса: `//ezsp rope clay`` `**`1,12,1`**. Сплайн начинается с радиуса 1, постепенно увеличивается до 12 в середине сплайна (50% пути), а затем снова уменьшается до радиуса 1 к концу:

<img src="../../.gitbook/assets/SplinesRadii_example3.png" alt="" data-size="original">

Поскольку первое и последнее значения всегда определяют начальный и конечный радиус сплайна, а все неуказанные позиции между ними интерполируются, `1,12,1` (без указанных позиций) при выполнении команды разворачивается в **`0`**`:1,`**`0.5`**`:12,`**`1`**`:1`. При желании позиции можно указать вручную.

При использовании команды `//ezsp rope clay`` `**`1,0.1:12,1`** и изменении значения от `1,`**`0.1`**`:12,1` до `1,`**`0.9`**`:12,1` «позиция ключевого кадра» записи с радиусом 12 смещается вдоль сплайна (начало и конец по-прежнему имеют радиус 1):

<img src="../../.gitbook/assets/SplinesRadii_example4.gif" alt="" data-size="original">

Много значений радиуса: `//ezsp rope clay 2,10,2,12,2,10,2`. Можно указать любое количество значений и соответствующих им позиций:

<img src="../../.gitbook/assets/SplinesRadii_example5.png" alt="" data-size="original">

</details>

***

### Параметры Кочанека — Бартелса: <mark style="color:orange;">`-p <kbParameters>`</mark> <a href="#kb-parameters" id="kb-parameters"></a>

Параметры, определяющие ход сплайна — то, какой путь он проходит через заданные узловые точки.

По умолчанию — `0:0:0`.

Укажите `<tension>:<bias>:<continuity>` через двоеточие именно в таком порядке. Ожидаемый диапазон каждого параметра — `[-1..1]`.

{% hint style="info" %}
[На этой диаграмме](https://en.wikipedia.org/wiki/Kochanek%E2%80%93Bartels_spline#/media/File:Kochanek_bartels_spline.svg) показано, за что отвечает каждый параметр.

(Примечание: порядок на диаграмме (c,t,b) отличается от порядка, ожидаемого ezspline (t,b,c).)
{% endhint %}

<details>

<summary><mark style="color:blue;">Примеры:</mark></summary>

`//ezsp polygon clay 10 4`` `**`-p <kbParameters>`**

**`-p 0:0:0`**

<img src="../../.gitbook/assets/SplinesKBParameters_example1.png" alt="" data-size="original">

**`-p 0:-1:0`**

<img src="../../.gitbook/assets/SplinesKBParameters_example2.png" alt="" data-size="original">

**`-p -1:0:0`**

<img src="../../.gitbook/assets/SplinesKBParameters_example4.png" alt="" data-size="original">

**`-p 0:1:0`**

<img src="../../.gitbook/assets/SplinesKBParameters_example3.png" alt="" data-size="original">

</details>

***

### Качество: <mark style="color:orange;">`-q <quality>`</mark> (v0.13.0 и новее) <a href="#quality" id="quality"></a>

Определяет точность генерации формы сплайна, позволяя выбирать между точностью и временем выполнения.

Доступно четыре режима:

1. <mark style="color:orange;">`FAST`</mark> (\~1.5x быстрее, чем BALANCED)
2. <mark style="color:orange;">`BALANCED`</mark>
3. <mark style="color:orange;">`HIGH`</mark> (\~3x медленнее, чем BALANCED)
4. <mark style="color:orange;">`EXACT`</mark> (ещё медленнее...)

По умолчанию — <mark style="color:orange;">`BALANCED`</mark> (даёт почти идеальный результат за сравнительно короткое время).

<details>

<summary><mark style="color:blue;">Примеры (для v0.13.0 и новее)</mark></summary>

`//ezspline rope clay 10`` `**`-q <quality>`**

`-q BALANCED`\
![](../../.gitbook/assets/SplinesQuality_BALANCED.png)

`-q FAST`\
![](../../.gitbook/assets/SplinesQuality_FAST.png)

</details>

***

### Качество: <mark style="color:orange;">`-q <quality>`</mark> (v0.12.0 и старее) <a href="#quality_old" id="quality_old"></a>

{% hint style="info" %}
В v0.13.0 появился значительно более качественный и быстрый алгоритм сплайнов. Этот раздел актуален только для тех, кто всё ещё использует ezEdits версии 0.12.0 или старее. Поведение в новых версиях описано [выше](<common-parameters(общие параметры).md#quality>).
{% endhint %}

Задаёт количество образцов формы на каждое измерение для каждого блока. Значение должно быть больше 0.

По умолчанию — `2.0` (даёт посредственный результат за сравнительно короткое время).

Если появляются воздушные пробелы либо шумный/несглаженный вид, установите более высокое качество, например `-q 5.0`.

{% hint style="warning" %}
Большие значения параметра `-q` могут значительно увеличить время обработки. Малые значения (например, `-q 2`) выполняются сравнительно быстро, а большие (например, `-q 10`) могут занимать минуты. Кроме того, после определённого значения прирост качества от увеличения `-q` становится всё меньше. Мы рекомендуем использовать 2 при подборе параметров и 4–6 для финального размещения.
{% endhint %}

<details>

<summary><mark style="color:blue;">Примеры (для v0.12.0 и старее)</mark></summary>

`//ezspline beads clay 10`` `**`-q <quality>`**

GIF начинается с `-q 1` и доходит до `-q 7`.

<img src="../../.gitbook/assets/SplinesQuality_example.gif" alt="" data-size="original">

В этом примере `-q 2` выполнилось менее чем за секунду, а `-q 7` — за 20 секунд.

</details>

***

### Начальный крен: <mark style="color:orange;">`-r <startRoll>`</mark> или <mark style="color:orange;">`-r <startRoll>,<endRoll>`</mark> <a href="#roll" id="roll"></a>

Позволяет вращать форму сплайна вокруг его оси, то есть задавать крен. Ожидается угол в градусах.

По умолчанию — `0`.

Есть два способа закручивать/вращать сплайн:

* Можно задать начальный угол крена через `-r` и угол закручивания через `-t`, получив постоянное закручивание на единицу длины.
* Либо можно задать начальный и конечный углы крена, передав `-r` два значения через запятую. В этом случае `-t` игнорируется.

<details>

<summary><mark style="color:blue;">Пример</mark></summary>

`//ezspline 2d Re(Y1:-0.2,Y2:0.2) clay 10`` `**`-r <angle>`**

GIF начинается с `-r 0` и доходит до `-r 180`.

<img src="../../.gitbook/assets/SplinesRollParameter.gif" alt="" data-size="original">

</details>

***

### Растяжение: <mark style="color:orange;">`-s <stretchFactor>`</mark> <a href="#stretch" id="stretch"></a>

Позволяет растягивать или сжимать форму сплайна в направлении его пути.

По умолчанию — `1`.

{% hint style="info" %}
Примечание: у `//ezspline structure` и `//ezspline expressions` флаг `-z` имеет приоритет над этим флагом. Если `-z` включён, то `-s` ничего не делает.
{% endhint %}

<details>

<summary><mark style="color:blue;">Пример:</mark></summary>

`//ezsp 3d Chainlink clay 10`` `**`-s <stretchFactor>`**

GIF начинается с `-s 0.2`, ненадолго останавливается на `-s 1` и увеличивается до `-s 4`.

<img src="../../.gitbook/assets/SplinesStretchParameter.gif" alt="" data-size="original">

</details>

***

### Закручивание: <mark style="color:orange;">`-t <angle>`</mark> <a href="#twist" id="twist"></a>

Определяет, насколько сильно форма закручивается вдоль сплайна. Вводится угол в градусах.

По умолчанию — `0`. (Кроме `//ezsp rope`, где значение равно 90)

Подробнее: угол определяет, на сколько форма поворачивается на протяжении длины, равной текущему диаметру сплайна. То есть если диаметр равен 30 блокам, то после 30 блоков пути форма повернётся на указанный угол.

Этот параметр игнорируется, если через `-r` указаны и начальный, и конечный угол.

<details>

<summary><mark style="color:blue;">Пример:</mark></summary>

`//ezsp 2d Polygon(S:4) clay 10`` `**`-t <angle>`**

GIF начинается с `-t 0` и увеличивается до `-t 90`.

<img src="../../.gitbook/assets/SplinesTwist_example.gif" alt="" data-size="original">

</details>

***

### Режим нормали: <mark style="color:orange;">`-n <normalMode>`</mark> <a href="#normal-mode" id="normal-mode"></a>

Доступно три режима:

1. <mark style="color:orange;">`CONSISTENT`</mark> стремится сохранять плавный и согласованный вид, «проворачивая» форму сплайна на изгибах.
2. <mark style="color:orange;">`HORIZONTAL`</mark> не позволяет форме сплайна «заваливаться набок», сохраняя её исходную ориентацию.
3. <mark style="color:orange;">`UPRIGHT`</mark> совмещает внутреннюю ось y формы сплайна с мировой осью y.

По умолчанию используется <mark style="color:orange;">`CONSISTENT`</mark>.

<details>

<summary><mark style="color:blue;">Примеры:</mark></summary>

`//ezspline expression black,red,blue,white,yellow 5 -o`` `**`-n <normalMode>`**` ``((z%2)>1.5?5:2*(x>0)+(y>0))+0.001`

`-n CONSISTENT`: Значение по умолчанию. Сплайн плавно изгибается вдоль пути. К концу заметно накапливается некоторый крен. (В начале верхней поверхностью является белая+красная, а ближе к концу — белая+синяя → сплайн «провернулся»).

<img src="../../.gitbook/assets/SplinesNormalMode_example1.png" alt="" data-size="original"><img src="../../.gitbook/assets/SplinesKBParameters_example7.png" alt="" data-size="original">

`-n HORIZONTAL`: Сплайн старается сохранять изначально направленную вверх поверхность сверху, не позволяя себе «заваливаться набок». Это видно по тому, что белая+красная грань остаётся направленной вверх по всей длине сплайна.

<img src="../../.gitbook/assets/SplinesNormalMode_example2.png" alt="" data-size="original"><img src="../../.gitbook/assets/SplinesKBParameters_example8.png" alt="" data-size="original">

`-n UPRIGHT`: Внутренняя ось y всегда совмещена с мировой осью y, а не перпендикулярна пути. Обратите внимание, что жёлтые полосы теперь не перпендикулярны пути, а идеально вертикальны.

<img src="../../.gitbook/assets/SplinesNormalMode_example3.png" alt="" data-size="original"><img src="../../.gitbook/assets/SplinesKBParameters_example9.png" alt="" data-size="original">

**Ещё один, более наглядный пример (та же команда, другой путь):**

`-n CONSISTENT`

<img src="../../.gitbook/assets/SplinesNormalMode_example4.png" alt="" data-size="original">

`-n HORIZONTAL`: На крутых/вертикальных участках сплайн вынужден закручиваться, чтобы оставаться горизонтальным. (Здесь он всегда старается оставить белую+красную поверхность сверху).

<img src="../../.gitbook/assets/SplinesNormalMode_example5.png" alt="" data-size="original">

`-n UPRIGHT`: Как и можно ожидать, когда ось y сплайна строго вертикальна, ему не очень подходят крутые/вертикальные участки пути...

<img src="../../.gitbook/assets/SplinesNormalMode_example6.png" alt="" data-size="original">

</details>

***

### Стиль концов: <mark style="color:orange;">`-e <endMode>`</mark> <a href="#end-style-e" id="end-style-e"></a>

Определяет, как должны выглядеть два конца сплайна.

Доступно пять режимов:

1. <mark style="color:orange;">`FLAT`</mark> Сплайн резко заканчивается точно в конечной точке пути.
2. <mark style="color:orange;">`SOFT`</mark> Сплайн заканчивается мягко: форма врезается в сплайн и плавно сужает его конец.
3. <mark style="color:orange;">`SPIKE`</mark> Сплайн заканчивается конусом, выходящим за конечную точку пути.
4. <mark style="color:orange;">`ROUND`</mark> Сплайн заканчивается куполом, выходящим за конечную точку пути.
5. <mark style="color:orange;">`CUBE`</mark> Сплайн заканчивается кубом за конечной точкой пути.

По умолчанию используется <mark style="color:orange;">`FLAT`</mark>.

<details>

<summary><mark style="color:blue;">Пример</mark></summary>

`//ezsp rope ice 15 6`` `**`-e <endMode>`**

`-e FLAT`\
![](../../.gitbook/assets/SplinesEndMode_FLAT1.png)

`-e SOFT`\
![](../../.gitbook/assets/SplinesEndMode_SOFT1.png)\\

`-e SPIKE`\
![](../../.gitbook/assets/SplinesEndMode_SPIKE1.png)\\

`-e ROUND`\
![](../../.gitbook/assets/SplinesEndMode_ROUND1.png)\\

`-e CUBE`\
![](../../.gitbook/assets/SplinesEndMode_CUBE1.png)

Линия из редстоун-блоков показывает использованное выпуклое выделение.

`//ezsp 2d square ice 15`` `**`-e <endMode>`**

`-e FLAT`\
![](../../.gitbook/assets/SplinesEndMode_FLAT2.png)

`-e SOFT`\
![](../../.gitbook/assets/SplinesEndMode_SOFT2.png)

`-e SPIKE`\
![](../../.gitbook/assets/SplinesEndMode_SPIKE2.png)

`-e ROUND`\
![](../../.gitbook/assets/SplinesEndMode_ROUND2.png)

`-e CUBE`\
![](../../.gitbook/assets/SplinesEndMode_CUBE2.png)

</details>

***

### Сглаживание блоками: <mark style="color:orange;">`-w <smoothblocks>`</mark> <a href="#help-page" id="help-page"></a>

См. [smoothblocks.md](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md> "mention").

***

### Внутриигровая страница помощи: <mark style="color:orange;">`-h`</mark> <a href="#help-page" id="help-page"></a>

Выводит внутриигровую страницу помощи. Сокращённый вариант `//help ezspline ...`

***
