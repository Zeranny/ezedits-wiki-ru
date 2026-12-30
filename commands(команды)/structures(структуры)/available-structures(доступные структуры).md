# Доступные структуры

В контексте ezEdits «структурой» называется расположение блоков в трёхмерном пространстве. Каждая из упомянутых выше команд требует указать аргумент `<structure>`.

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

* <mark style="color:blue;">**Origin (O)**</mark>. По умолчанию INHERENT.
  * INHERENT (I) использует позицию, в которой буфер обмена был скопирован.
  * CENTER (C) вместо этого использует центр региона буфера обмена как начало координат.
* <mark style="color:blue;">**PasteMethod (PM**</mark><mark style="color:blue;">)</mark>. По умолчанию FAST. См. [#comparison-between-fast-and-smooth-pastemethod](<available-structures(доступные структуры).md#comparison-between-fast-and-smooth-pastemethod> "mention")
  * FAST (fast): стандартная вставка буфера обмена без изменений, как //paste
  * SMOOTHED (smooth): применяет интерполяцию, когда размещение нельзя точно совместить с мировой сеткой, например при ориентации с поворотом на 45°. Результат выглядит немного более сглаженным, что может быть предпочтительно для свободно повёрнутых размещений.
  * См. [#comparison-between-fast-and-smooth-pastemethod](<available-structures(доступные структуры).md#comparison-between-fast-and-smooth-pastemethod> "mention")
* <mark style="color:blue;">**Rotation (R)**</mark>. По умолчанию `0`. Поворачивает входную форму перед размещением.

- Пример: <mark style="color:orange;">`Clipboard(Origin:INHERENT,PasteMethod:SMOOTHED,Rotation:90)`</mark> <mark style="color:orange;">или</mark> <mark style="color:orange;">`Cl(O:I,PM:smooth,R:90)`</mark>

</details>

<details>

<summary><mark style="color:blue;"><strong>Schematic (Sc)</strong></mark></summary>

Структура на основе файла схемы.

Синтаксис: <mark style="color:orange;">`Schematic(Filename:<name>,...)`</mark>

Сокр.: <mark style="color:orange;">`Sc(N:<name>,...)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**Filename (N)**</mark>. Имя файла схемы, которую вы хотите разместить.

Опции:

* <mark style="color:blue;">**Format (F)**</mark>. Формат файла схемы. По умолчанию sponge.3 (или fast от FAWE, если используется FAWE). Значение по умолчанию подходит для большинства случаев.
* <mark style="color:blue;">**Origin (O)**</mark>. По умолчанию INHERENT.
  * INHERENT (I) использует позицию, в которой схема была скопирована.
  * CENTER (C) вместо этого использует центр региона буфера обмена как начало координат.
* <mark style="color:blue;">**PasteMethod (PM**</mark><mark style="color:blue;">)</mark>. По умолчанию FAST.&#x20;
  * FAST (fast): стандартная вставка буфера обмена без изменений, как //paste
  * SMOOTHED (smooth): применяет интерполяцию, когда размещение нельзя точно совместить с мировой сеткой, например при ориентации с поворотом на 45°. Результат выглядит немного более сглаженным, что может быть предпочтительно для свободно повёрнутых размещений.
  * См.  [#comparison-between-fast-and-smooth-pastemethod](<available-structures(доступные структуры).md#comparison-between-fast-and-smooth-pastemethod> "mention")&#x20;
* <mark style="color:blue;">**Rotation (R)**</mark>. По умолчанию `0`. Поворачивает входную форму перед размещением.

</details>

<details>

<summary><mark style="color:blue;"><strong>Shape (Sh)</strong></mark></summary>

Форма на основе выражения. ezEdits содержит множество готовых форм. Материал задаётся паттерном.

Синтаксис: <mark style="color:orange;">`Shape(Shape:<shape>,Pattern:<pattern>)`</mark>

Сокр.: <mark style="color:orange;">`Sh(S:<shape>,P:<pattern>)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**`Shape`**</mark> (<mark style="color:orange;">**`S`**</mark>). Определяет форму структуры Shape. Дополнительные параметры указываются в скобках после неё. Доступные формы:
  * `Cone`
    
    ![](../../.gitbook/assets/StructuresShapesCone.png)
  * `Crystal([Sides:<sides>],[Extrusion:<value>])`&#x20;
    
    ![](../../.gitbook/assets/StructuresShapesCrystal.gif)
  * `Cuboid`
    
    ![](../../.gitbook/assets/StructuresShapesCuboid.png)
  * `Curl`
    
    ![](../../.gitbook/assets/StructuresShapesCurl.png)
  * `Cylinder`
    
    ![](../../.gitbook/assets/StructuresShapesCylinder.png)
  * `Ellipsoid`
    
    ![](../../.gitbook/assets/StructuresShapesEllipsoid.png)
  * `Fur`
    
    ![](../../.gitbook/assets/StructuresShapesFur.png)
  * `Heart`
    
    ![](../../.gitbook/assets/StructuresShapesHeart.png)
  * `Jellybean`
    
    ![](../../.gitbook/assets/StructuresShapesJellybean.png)
  * `Leaf`
    
    ![](../../.gitbook/assets/StructuresShapesLeaf.png)
  * `Lemon`
    
    ![](../../.gitbook/assets/StructuresShapesLemon.png)
  * `Onion`
    
    ![](../../.gitbook/assets/StructuresShapesOnion.png)
  * `Polygon([Sides:<sides>])`
    
    ![](../../.gitbook/assets/StructuresShapesPolygon.gif)
  * `Pyramid([Sides:<sides>])`
    
    ![](../../.gitbook/assets/StructuresShapesPyramid.gif)
  * `Supersphere(Exponent:<exponent>)`
    
    ![](../../.gitbook/assets/StructuresShapesSupersphere.gif)
  * `Tetrahedron`
    
    ![](../../.gitbook/assets/StructuresShapesTetrahedron.png)
  * `Torus(Thickness:<value>)`
    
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

* <mark style="color:orange;">**Expression (E)**</mark>. Входные переменные: `x`, `y` и `z`, все в диапазоне \[-1,1]. `x=0`,`y=0`,`z=0` — начало координат структуры.
  * Если выражение f(x,y,z) даёт _f_≤_0_, то есть 0 или отрицательное значение, в этой позиции будет воздух.
  * Если результат _1>f>0_, то есть между 0 и 1, размещается соответствующий блок палитры.&#x20;
  * В противном случае любое значение 1 или больше размещает последний блок палитры.
*   <mark style="color:orange;">**Palette (P)**</mark>. Набор блоков, из которых должна состоять структура.

    * Примечание: запятые `,` внутри аргумента нарушают работу парсера ввода. Если нужна палитра с запятыми, аргумент Palette необходимо заключить в кавычки. Например: `Ex(E:=y*.5+.5,Palette:`**`"##GlowOrange,-##GlowPurple"`**`)`



</details>

<details>

<summary><mark style="color:blue;"><strong>TexturedShape (TS)</strong></mark></summary>

Форма на основе выражения с текстурированием на основе выражения. Параметр Shape определяет форму, а параметры Palette и Texturing-Shape — её материал.

Синтаксис: <mark style="color:orange;">`TexturedShape(Shape:<shape>,TexturingShape:<shape>,Palette:<palette>)`</mark>

Сокр.: <mark style="color:orange;">`TS(S:<shape>,T:<shape>,P:<palette>)`</mark>

Обязательные параметры:

* <mark style="color:orange;">**Shape (S)**</mark>. См. [структуру Shape](<available-structures(доступные структуры).md#shape-sh>).
* <mark style="color:orange;">**TexturingShape (T)**</mark>. Определяет, какие части формы окрашиваются какими блоками палитры. Принимает форму так же, как параметр Shape.
*   <mark style="color:orange;">**Palette (P)**</mark><mark style="color:orange;">.</mark>  Набор блоков, из которых должна состоять форма.

    * Примечание: запятые `,` внутри аргумента нарушают работу парсера ввода. Если нужна палитра с запятыми, аргумент Palette необходимо заключить в кавычки. Например: `TS(S:Cone,T:=y*.5+.5;Palette:`**`"dirt,diamond_block"`**`)`



</details>

***

### Сравнение PasteMethod FAST и SMOOTH:

<details>

<summary><mark style="color:blue;">&#x3C;-   Нажмите сюда</mark></summary>

Предположим, это наш буфер обмена или схема:

![](../../.gitbook/assets/StructuresPasteMethod_example1.png)

Вот как она будет выглядеть при вставке под необычным углом с использованием

* `PasteMethod:FAST`
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example2.png)
* по сравнению с `PasteMethod:SMOOTHED`
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example3.png)

Или при вставке со значительно большим размером:

* `PasteMethod:FAST`
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example4.png)
* по сравнению с `PasteMethod:SMOOTHED`
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example5.png)

У PasteMethod SMOOTHED также есть дополнительный параметр `FillBias`. Он позволяет указать, должен ли инструмент стараться размещать _больше_ или _меньше_ блоков. Это может быть особенно полезно, например, для очень тонких структур.

Предположим, теперь это наш буфер обмена/схема.

* Изогнутый лист толщиной в один блок:
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example6.png)

Вот как _он_ будет выглядеть при вставке под необычным углом с использованием `//paste` или

* `PasteMethod:FAST`
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example7.png)
* по сравнению с `PasteMethod:SMOOTHED`&#x20;
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example9.png)
* по сравнению с `PasteMethod:SMOOTHED,FillBias:3` (по умолчанию FillBias равен 1.0)
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example8.png)
* по сравнению с GIF, где `Fillbias:`**`0.25`** постепенно увеличивается до `Fillbias:`**`3.0`**
  
  ![](../../.gitbook/assets/StructuresPasteMethod_example10.gif)

</details>

