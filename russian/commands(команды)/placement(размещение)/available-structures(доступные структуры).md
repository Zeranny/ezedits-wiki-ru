# Доступные структуры

В контексте ezEdits «структурой» называется расположение блоков в трёхмерном пространстве. Каждая команда размещения требует аргумент `<structure>`.

На данный момент доступны следующие структуры:

***

### Общие параметры

Следующие необязательные параметры можно использовать с любым типом структуры:

* <mark style="color:blue;">**RelativeOffset (RO)**</mark>. По умолчанию `(0,0,0)`. Смещает структуру от точки размещения относительно её ориентации.
* <mark style="color:blue;">**WorldOffset (WO)**</mark>. По умолчанию `(0,0,0)`. Смещает структуру от точки размещения вдоль мировых координат.
* <mark style="color:blue;">**OffsetJitter (OJ)**</mark>. Если задан, случайно умножает силу RelativeOffset и WorldOffset для каждого размещения. Диапазон значений: 1.0-[заданное значение]..1.0, поэтому значение 0.5 даст диапазон множителя 0.5..1.0

Пример: <mark style="color:orange;">`Shape(S:Cone,P:stone,RO:(0,1,0),WO:(0,0,2))`</mark>

***

<details>

<summary><mark style="color:blue;"><strong>Clipboard (Cl)</strong></mark></summary>

Структура на основе текущего буфера обмена WorldEdit (//copy).

Синтаксис: <mark style="color:orange;">`Clipboard`</mark>

Сокр.: <mark style="color:orange;">`Cl`</mark>

Параметры:

* <mark style="color:blue;">**`Origin`**</mark><mark style="color:blue;">**&#x20;**</mark><mark style="color:blue;">**(O)**</mark>. По умолчанию INHERENT.
  * INHERENT (I) использует позицию, в которой содержимое было скопировано
  * CENTER (C) использует геометрический центр буфера обмена
* <mark style="color:blue;">**`PasteMethod`**</mark><mark style="color:blue;">**&#x20;**</mark><mark style="color:blue;">**(PM**</mark><mark style="color:blue;">)</mark>. По умолчанию FAST. См. [#comparison-between-fast-and-smooth-pastemethod](<available-structures(доступные структуры).md#comparison-between-fast-and-smooth-pastemethod> "mention")
  * FAST (fast): стандартная вставка буфера обмена без изменений, как //paste
  * SMOOTHED (smooth): применяет интерполяцию, когда размещение нельзя точно совместить с мировой сеткой, например при ориентации с поворотом на 45°. Результат выглядит немного более сглаженным, что может быть предпочтительно для свободно повёрнутых размещений.
  * См. [#comparison-between-fast-and-smooth-pastemethod](<available-structures(доступные структуры).md#comparison-between-fast-and-smooth-pastemethod> "mention")
* <mark style="color:blue;">**`Rotation`**</mark> **(**<mark style="color:blue;">**`R`**</mark>**)**. По умолчанию `0`. Поворачивает входную форму перед размещением.

- Пример: <mark style="color:orange;">`Clipboard(Origin:INHERENT,PasteMethod:SMOOTHED,Rotation:90)`</mark> <mark style="color:orange;">или</mark> <mark style="color:orange;">`Cl(O:I,PM:smooth,R:90)`</mark>

</details>

<details>

<summary><mark style="color:blue;"><strong>Schematic (Sc)</strong></mark></summary>

Структура на основе файла схемы.

Синтаксис: <mark style="color:orange;">`Schematic(Filename:<name>,...)`</mark>

Сокр.: <mark style="color:orange;">`Sc(N:<name>,...)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**`Filename`**</mark> **(**<mark style="color:orange;">**`N`**</mark>**)**. Регулярное выражение для указания имён всех файлов схем, которые нужно размещать.
  * Например, если ввести `Sc(N:tree_.*)`, будут выбраны все файлы схем, соответствующие регулярному выражению `tree.*,` — например `tree_1`, `tree_2`, `tree_3` и т. д.
  * Если используется система путей FAWE с отдельными схемами для каждого игрока, где схемы разделены по папкам с UUID игроков, можно использовать сокращение `%p` для собственного UUID и обращаться к своей папке, например `%p/your_schematic.schem`

Параметры:

* <mark style="color:blue;">**`Format`**</mark> **(**<mark style="color:blue;">**`F`**</mark>**)**. Формат файла схемы. По умолчанию <mark style="color:blue;">`sponge.3`</mark> (или fast от FAWE, если используется FAWE). Значение по умолчанию подходит для большинства случаев.
* <mark style="color:blue;">**`Origin`**</mark> **(**<mark style="color:blue;">**`O`**</mark>**)**. По умолчанию <mark style="color:blue;">`INHERENT`</mark>.
  * INHERENT (I) использует позицию, в которой схема была скопирована.
  * CENTER (C) вместо этого использует центр региона буфера обмена как исходную точку.
* <mark style="color:blue;">**`PasteMethod`**</mark> **(**<mark style="color:blue;">**`PM`**</mark>). По умолчанию <mark style="color:blue;">`FAST`</mark>.
  * FAST (fast): стандартная вставка буфера обмена без изменений, как //paste
  * SMOOTHED (smooth): применяет интерполяцию, когда размещение нельзя точно совместить с мировой сеткой, например при ориентации с поворотом на 45°. Результат выглядит немного более сглаженным, что может быть предпочтительно для свободно повёрнутых размещений.
  * См. [#comparison-between-fast-and-smooth-pastemethod](<available-structures(доступные структуры).md#comparison-between-fast-and-smooth-pastemethod> "mention")
* <mark style="color:blue;">**`Rotation`**</mark> **(**<mark style="color:blue;">**`R`**</mark>**)**. По умолчанию `0`. Поворачивает входную форму перед размещением.

</details>

<details>

<summary><mark style="color:blue;"><strong>Shape (Sh)</strong></mark></summary>

Форма на основе выражения. ezEdits содержит множество готовых форм. Материал задаётся паттерном.

Синтаксис: <mark style="color:orange;">`Shape(Shape:<shape>,Pattern:<pattern>)`</mark>

Сокр.: <mark style="color:orange;">`Sh(S:<shape>,P:<pattern>)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**`Shape`**</mark> (<mark style="color:orange;">**`S`**</mark>). Определяет форму структуры Shape. Дополнительные параметры указываются в скобках после неё. Доступные формы:
  *   `Cone`

      ![](../../.gitbook/assets/StructuresShapesCone.png)
  *   `Crystal([Sides:<sides>],[Extrusion:<value>])`

      ![](../../.gitbook/assets/StructuresShapesCrystal.gif)
  *   `Cuboid`

      ![](../../.gitbook/assets/StructuresShapesCuboid.png)
  *   `Curl`

      ![](../../.gitbook/assets/StructuresShapesCurl.png)
  *   `Cylinder`

      ![](../../.gitbook/assets/StructuresShapesCylinder.png)
  *   `Ellipsoid`

      ![](../../.gitbook/assets/StructuresShapesEllipsoid.png)
  *   `Fur`

      ![](../../.gitbook/assets/StructuresShapesFur.png)
  *   `Heart`

      ![](../../.gitbook/assets/StructuresShapesHeart.png)
  *   `Jellybean`

      ![](../../.gitbook/assets/StructuresShapesJellybean.png)
  *   `Leaf`

      ![](../../.gitbook/assets/StructuresShapesLeaf.png)
  *   `Lemon`

      ![](../../.gitbook/assets/StructuresShapesLemon.png)
  *   `Onion`

      ![](../../.gitbook/assets/StructuresShapesOnion.png)
  *   `Polygon([Sides:<sides>])`

      ![](../../.gitbook/assets/StructuresShapesPolygon.gif)
  *   `Pyramid([Sides:<sides>])`

      ![](../../.gitbook/assets/StructuresShapesPyramid.gif)
  *   `Supersphere(Exponent:<exponent>)`

      ![](../../.gitbook/assets/StructuresShapesSupersphere.gif)
  *   `Tetrahedron`

      ![](../../.gitbook/assets/StructuresShapesTetrahedron.png)
  *   `Torus(Thickness:<value>)`

      ![](../../.gitbook/assets/StructuresShapesTorus.gif)
  * `=<expression>`
    * Помимо готовых форм, можно задать собственную форму с помощью выражения WorldEdit.
    * Например, это выражение создаст спирали:\
      <mark style="color:blue;">`Shape(S:`</mark><mark style="color:blue;">**`=x+=sin(2*pi*y)/2;z+=cos(2*pi*y)/2;x*x+z*z<0.3^2`**</mark><mark style="color:blue;">`,P:clay)`</mark>
* <mark style="color:orange;">**`Pattern`**</mark> (<mark style="color:orange;">**`P`**</mark>). Паттерн, из которого должна состоять форма.
  * Примечание: запятые `,` внутри аргумента нарушают работу парсера ввода. Если нужен паттерн с запятыми, аргумент Pattern необходимо заключить в кавычки. Например: <mark style="color:blue;">`Sh(S:Cone,Pattern:`</mark><mark style="color:blue;">**`"dirt,diamond_block"`**</mark><mark style="color:blue;">`)`</mark>

</details>

<details>

<summary><mark style="color:blue;"><strong>Expression (Ex)</strong></mark></summary>

Форма на основе выражения. Одно выражение определяет и форму, и текстурирование.

Синтаксис: <mark style="color:orange;">`Expression(Expression:=<expression>,Palette:<palette>)`</mark>

Сокр.: <mark style="color:orange;">`Ex(E:=<expression>,P:<palette>)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**`Expression`**</mark> **(**<mark style="color:orange;">**`E`**</mark>**)**. Входные переменные: `x`, `y`, `z` в диапазоне \[-1,1] и `seed`.
  * `x=0`,`y=0`,`z=0` — начало координат структуры.
  * Если выражение f(x,y,z) даёт _f_≤_0_, то есть 0 или отрицательное значение, в этой позиции будет воздух.
  * Если результат _1>f>0_, то есть между 0 и 1, размещается соответствующий блок палитры.
  * В противном случае любое значение 1 или больше размещает последний блок палитры.
  * `seed` — случайное целое число от 0 до 2147483647, разное для каждого размещения (и, что особенно важно, постоянное внутри одного размещения)
* <mark style="color:orange;">**`Palette`**</mark> **(**<mark style="color:orange;">**`P`**</mark>**)**. Набор блоков, из которых должна состоять структура.
  * Примечание: запятые `,` внутри аргумента нарушают работу парсера ввода. Если нужна палитра с запятыми, аргумент Palette необходимо заключить в кавычки. Например: <mark style="color:blue;">`Ex(E:=y*.5+.5,Palette:`</mark><mark style="color:blue;">**`"##GlowOrange,-##GlowPurple"`**</mark><mark style="color:blue;">`)`</mark>

Пример:

<mark style="color:blue;">`Ex(E:"=x*x+y*y+z*z<perlin(seed,x,y,z,1,1,.5)",P:clay)`</mark>

<img src="../../.gitbook/assets/StructuresExpression_example1.gif" alt="" data-size="original">

</details>

<details>

<summary><mark style="color:blue;"><strong>TexturedShape (TS)</strong></mark></summary>

Форма на основе выражения с текстурированием на основе выражения. Параметр Shape определяет форму, а параметры Palette и Texturing-Shape — её материал.

Синтаксис: <mark style="color:orange;">`TexturedShape(Shape:<shape>,TexturingShape:<shape>,Palette:<palette>)`</mark>

Сокр.: <mark style="color:orange;">`TS(S:<shape>,T:<shape>,P:<palette>)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**`Shape`**</mark> **(**<mark style="color:orange;">**`S`**</mark>**)**. См. [структуру Shape](<available-structures(доступные структуры).md#shape-sh>).
* <mark style="color:orange;">**`TexturingShape`**</mark> **(**<mark style="color:orange;">**`T`**</mark>**)**. Определяет, какие части формы окрашиваются какими блоками палитры. Принимает форму так же, как параметр Shape.
* <mark style="color:orange;">**`Palette`**</mark> **(**<mark style="color:orange;">**`P`**</mark>**)**<mark style="color:orange;">.</mark> Набор блоков, из которых должна состоять форма.
  * Примечание: запятые `,` внутри аргумента нарушают работу парсера ввода. Если нужна палитра с запятыми, аргумент Palette необходимо заключить в кавычки. Например: <mark style="color:blue;">`TS(S:Cone,T:=y*.5+.5;Palette:`</mark><mark style="color:blue;">**`"dirt,diamond_block"`**</mark><mark style="color:blue;">`)`</mark>

</details>

<details>

<summary><mark style="color:blue;"><strong>Icosphere (Ic)</strong></mark></summary>

(<mark style="color:red;">**`!`**</mark>) Доступно только если на сервере запущен [Arceon](https://www.patreon.com/c/arcaniax/home) версии 0.4.9 или выше.

Деформированная икосфера. Популяризирована в сообществе строителей как [Arceon Boulder](https://github.com/Brennian/Arceon-1.14/wiki/Brushes#boulder-brush).

Синтаксис: <mark style="color:orange;">`Icosphere(Pattern:<pattern>,Randomness:<value>,Subdivisions:<value>,Platform:<value>)`</mark>

Сокр.: <mark style="color:orange;">`Ic(P:<pattern>,R:<value>,S:<value>,PL:<value>)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**`Pattern`**</mark> (<mark style="color:orange;">**`P`**</mark>). Паттерн, из которого должна состоять форма.
  * Примечание: запятые `,` внутри аргумента нарушают работу парсера ввода. Если нужен паттерн с запятыми, аргумент Pattern необходимо заключить в кавычки. Например: <mark style="color:blue;">`Ic(P:`</mark><mark style="color:blue;">**`"dirt,diamond_block"`**</mark><mark style="color:blue;">`)`</mark>

Необязательные параметры:

* <mark style="color:blue;">**`Randomness`**</mark> **(**<mark style="color:blue;">**`R`**</mark>**)**. Определяет силу деформации икосферы.
  * По умолчанию <mark style="color:blue;">`0.5`</mark>.
  * Принимает значение от 0 до 1:
    * 0 создаёт идеально равномерную икосферу,
    * ![](../../.gitbook/assets/StructuresIcosphere_example1.png)
    * 0.5 создаёт заметно деформированную форму валуна.
    * ![](../../.gitbook/assets/StructuresIcosphere_example2.gif)
    * 1 создаёт максимально деформированную форму валуна.
    * ![](../../.gitbook/assets/StructuresIcosphere_example3.gif)
    * Во всех примерах выше Subdivisions=0.
* <mark style="color:blue;">**`Subdivisions`**</mark> **(**<mark style="color:blue;">**`S`**</mark>**)**. Определяет количество используемых полигонов.
  * По умолчанию <mark style="color:blue;">`0`</mark>.
  * Выберите 0, 1, 2, 3 или 4:
    * 0 даёт наиболее низкополигональный вид
    * ![](../../.gitbook/assets/StructuresIcosphere_example2.gif)
    * 1
    * ![](../../.gitbook/assets/StructuresIcosphere_example4.gif)
    * 2
    * ![](../../.gitbook/assets/StructuresIcosphere_example5.gif)
    * 3
    * ![](../../.gitbook/assets/StructuresIcosphere_example6.gif)
    * 4 использует много полигонов, но также ограничивает степень случайности, из-за чего форма выглядит довольно сферической даже при максимальной Randomness — это уже заметно при 3 подразделениях.
  * (<mark style="color:red;">**`!`**</mark>) Большое количество подразделений значительно влияет на производительность.
* <mark style="color:blue;">**`Platform`**</mark> **(**<mark style="color:blue;">**`PL`**</mark>**)**. Определяет, насколько сильно сжимается верхняя половина икосферы.
  * По умолчанию <mark style="color:blue;">`0.0`</mark>.
  * Принимает значение от 0 до 1

Помните: все приведённые примеры были отрендерены с одинаковыми размерами по всем трём осям. Используйте [параметр размеров](<placement-parameters(параметры размещения).md#dimensions-s>), чтобы растягивать и сжимать форму вдоль трёх осей.

</details>

***

### Сравнение PasteMethod FAST и SMOOTH:

У [Clipboard](<available-structures(доступные структуры).md#clipboard-cl>) и [Schematic](<available-structures(доступные структуры).md#schematic-sc>) есть параметр PasteMethod. Ниже сравнение двух режимов:

<details>

<summary><mark style="color:blue;">Сравнение</mark></summary>

Предположим, это наш буфер обмена или схема:

<img src="../../.gitbook/assets/StructuresPasteMethod_example1.png" alt="" data-size="original">

Вот как она будет выглядеть при вставке под необычным углом с использованием

* `PasteMethod:FAST`

<img src="../../.gitbook/assets/StructuresPasteMethod_example2.png" alt="" data-size="original">

* по сравнению с `PasteMethod:SMOOTHED`

<img src="../../.gitbook/assets/StructuresPasteMethod_example3.png" alt="" data-size="original">

Или при вставке со значительно большим размером:

* `PasteMethod:FAST`

<img src="../../.gitbook/assets/StructuresPasteMethod_example4.png" alt="" data-size="original">

* по сравнению с `PasteMethod:SMOOTHED`

<img src="../../.gitbook/assets/StructuresPasteMethod_example5.png" alt="" data-size="original">

У PasteMethod SMOOTHED также есть дополнительный параметр `FillBias`. Он позволяет указать, должен ли инструмент стараться размещать _больше_ или _меньше_ блоков. Это может быть особенно полезно, например, для очень тонких структур.

Теперь предположим, что нашим буфером обмена/схемой является этот изогнутый лист толщиной в один блок.

<img src="../../.gitbook/assets/StructuresPasteMethod_example6.png" alt="" data-size="original">

Вот как _он_ будет выглядеть при вставке **под необычным углом** с использованием

* `//paste` или`PasteMethod:FAST`

<img src="../../.gitbook/assets/StructuresPasteMethod_example7.png" alt="" data-size="original">

* по сравнению с `PasteMethod:SMOOTHED`

<img src="../../.gitbook/assets/StructuresPasteMethod_example9.png" alt="" data-size="original">

* по сравнению с `PasteMethod:SMOOTHED,FillBias:3` (по умолчанию FillBias равен 1.0)

<img src="../../.gitbook/assets/StructuresPasteMethod_example8.png" alt="" data-size="original">

* по сравнению с GIF, где `Fillbias:`**`0.25`** постепенно увеличивается до `Fillbias:`**`3.0`**

<img src="../../.gitbook/assets/StructuresPasteMethod_example10.gif" alt="" data-size="original">

</details>
