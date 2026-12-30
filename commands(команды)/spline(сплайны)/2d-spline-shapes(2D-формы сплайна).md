# 2D-формы сплайна

Следующие подкоманды `//ezsp` создают сплайны из готовых 2D-форм, протянутых вдоль пути сплайна.

***

## Синтаксис

**`//ezspline 2d`** <mark style="color:orange;">**`<shape>`**</mark> <mark style="color:orange;">**`<pattern>`**</mark> [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

* <mark style="color:orange;">**`<shape>`**</mark> : 2D-форма определяет поперечное сечение сплайна. Выберите один вариант из списка ниже.
* <mark style="color:orange;">**`<pattern>`**</mark>: Задаёт блок(и), из которых состоит сплайн, например `clay`.

_Остальные аргументы описаны в_ [_Общих параметрах_](<common-parameters(общие параметры).md>) _на отдельной странице._

***

## Список <mark style="color:orange;">`<shape>`</mark>

<table data-view="cards"><thead><tr><th></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong><code>Circle</code></strong> (<strong><code>Ci</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesSimple.png">SplinesSimple.png</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#circle-spline">#circle-spline</a></td></tr><tr><td><strong><code>Square</code></strong> (<strong><code>Sq</code></strong>)</td><td><a href="../../.gitbook/assets/Splines2DSquare.png">Splines2DSquare.png</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#square-spline">#square-spline</a></td></tr><tr><td><strong><code>Diamond</code></strong> (<strong><code>Di</code></strong>)</td><td><a href="../../.gitbook/assets/Splines2DDiamond.png">Splines2DDiamond.png</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#diamond-spline">#diamond-spline</a></td></tr><tr><td><strong><code>RoundedSquare</code></strong> (<strong><code>RS</code></strong>)</td><td><a href="../../.gitbook/assets/Splines2DRoundedSquare.png">Splines2DRoundedSquare.png</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#roundedsquare-spline">#roundedsquare-spline</a></td></tr><tr><td><strong><code>SuperCircle</code></strong> (<strong><code>SC</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesSuperCircle.gif">SplinesSuperCircle.gif</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#supercircle-spline">#supercircle-spline</a></td></tr><tr><td><strong><code>CirclesCircle</code></strong> (<strong><code>CC</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesCirclesCircle.gif">SplinesCirclesCircle.gif</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#circlescircle-spline">#circlescircle-spline</a></td></tr><tr><td><strong><code>Strands</code></strong> (<strong><code>Sr</code></strong>)</td><td></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#strands-spline">#strands-spline</a></td></tr><tr><td><strong><code>Pipe</code></strong> (<strong><code>Pi</code></strong>)</td><td></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#pipe-spline">#pipe-spline</a></td></tr><tr><td><strong><code>Polygon</code></strong> (<strong><code>Po</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesPolygon.gif">SplinesPolygon.gif</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#polygon-spline">#polygon-spline</a></td></tr><tr><td><strong><code>Rectangle</code></strong> (<strong><code>Re</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesRectangle.gif">SplinesRectangle.gif</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#rectangle-spline">#rectangle-spline</a></td></tr><tr><td>Star (<strong><code>St</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesStar.gif">SplinesStar.gif</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#star-spline">#star-spline</a></td></tr><tr><td><strong><code>Flower</code></strong> (<strong><code>Fl</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesFlower.gif">SplinesFlower.gif</a></td><td><a href="2d-spline-shapes(2D-формы сплайна).md#flower-spline">#flower-spline</a></td></tr></tbody></table>

***

#### ![](../../.gitbook/assets/SplinesSimple.png)

### `//ezspline 2d`` `<mark style="color:orange;">`Circle (Ci)`</mark>`(`<mark style="color:blue;">`//ezspline basic`</mark>`)` <a href="#circle" id="circle"></a>

<details>

<summary><mark style="color:blue;">Круглый сплайн</mark></summary>

**`//ezsp 2d Circle`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт простой цилиндрический сплайн вдоль пути сплайна.

* _У формы Cylinder нет параметров._

`//ezsp basic` — псевдоним `//ezsp 2d Circle`.

</details>

***

#### ![](../../.gitbook/assets/Splines2DSquare.png)

### `//ezspline 2d`` `<mark style="color:orange;">`Square (Sq)`</mark> <a href="#square" id="square"></a>

<details>

<summary><mark style="color:blue;">Квадратный сплайн</mark></summary>

**`//ezsp 2d Square`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт простой сплайн квадратной формы вдоль пути сплайна.

* _У формы Square нет параметров._

</details>

***

#### ![](../../.gitbook/assets/Splines2DDiamond.png)

### `//ezspline 2d`` `<mark style="color:orange;">`Diamond (Di)`</mark> <a href="#diamond" id="diamond"></a>

<details>

<summary><mark style="color:blue;">Ромбовидный сплайн</mark></summary>

**`//ezsp 2d Diamond`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт простой сплайн ромбовидной формы вдоль пути сплайна.

* _У формы Diamond нет параметров._

</details>

***

#### ![](../../.gitbook/assets/Splines2DRoundedSquare.png)

### `//ezspline 2d`` `<mark style="color:orange;">`RoundedSquare (RS)`</mark> <a href="#rounded-square" id="rounded-square"></a>

<details>

<summary><mark style="color:blue;">Сплайн со скруглённым квадратом</mark></summary>

**`//ezsp 2d RoundedSquare`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт простой сплайн в форме скруглённого квадрата вдоль пути сплайна.

* _У формы RoundedSquare нет параметров._

</details>

***

#### ![](../../.gitbook/assets/SplinesSuperCircle.gif)

### `//ezspline 2d`` `<mark style="color:orange;">`SuperCircle (SC)`</mark> <a href="#super-circle" id="super-circle"></a>

<details>

<summary><mark style="color:blue;">Сплайн SuperCircle</mark></summary>

**`//ezsp 2d SuperCircle([`**<mark style="color:orange;">**`Exponent:<value>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн, поперечным сечением которого вдоль пути является заданная форма super-circle.

* **`[`**<mark style="color:orange;">**`Exponent:<value>`**</mark>**`]`** (<mark style="color:orange;">**`E`**</mark>) (По умолчанию: 2.0)
  * Определяет форму.
    * значения ниже 1 дают звёзды, 1 — ромб, 2 — круг, а при значениях выше 2 форма приближается к квадрату
  * См. [https://www.desmos.com/calculator/vewqf5sc0x](https://www.desmos.com/calculator/vewqf5sc0x)

Пример:

`//ezsp 2d SuperCircle(`<mark style="color:orange;">`Exponent:`</mark><mark style="color:orange;">**`0.5`**</mark>`) clay 15`

Этот GIF показывает выполнение команды выше со следующими значениями параметра exponent: `0.5, 1.0, 2.0, 3.0, 99.0`:

<img src="../../.gitbook/assets/SplinesSuperCircle.gif" alt="" data-size="original">

</details>

***

#### ![](../../.gitbook/assets/SplinesCirclesCircle.gif)

### `//ezspline 2d`` `<mark style="color:orange;">`CirclesCircle (CC)`</mark> (<mark style="color:blue;">`//ezspline rope`</mark>`)` <a href="#circles-circle" id="circles-circle"></a>

<details>

<summary><mark style="color:blue;">Сплайн CirclesCircle</mark></summary>

**`//ezsp 2d CirclesCircle([`**<mark style="color:orange;">**`Count:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Filled:<boolean>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт несколько цилиндрических сплайнов рядом друг с другом вдоль пути сплайна.

* **`[`**<mark style="color:orange;">**`Count:<value>`**</mark>**`]`** (<mark style="color:orange;">**`C`**</mark>) (По умолчанию: 3)
  * Определяет количество кругов в «круге из кругов». Значение должно быть от 1 до 12.
* **`[`**<mark style="color:orange;">**`Filled:<boolean>`**</mark>**`]`** (<mark style="color:orange;">**`F`**</mark>) (По умолчанию: false)
  * Определяет, должна ли внутренняя часть быть заполнена.

См. [https://www.desmos.com/calculator/ht9tak6nri](https://www.desmos.com/calculator/ht9tak6nri)

Пример:

`//ezsp 2d CC(`<mark style="color:orange;">`Count:`</mark><mark style="color:orange;">**`1`**</mark>`) clay 15`

Следующий GIF создан простым повторением команды выше с увеличением параметра <mark style="color:orange;">Count</mark> на каждом шаге — в данном случае от **1** до **10**:

<img src="../../.gitbook/assets/SplinesCirclesCircle.gif" alt="" data-size="original">

`//ezspline 2d CirclesCircle`` `<mark style="color:orange;">**`-t 90`**</mark>` ``clay 10`

Следующий сплайн можно создать командой выше, которая просто применяет [параметр закручивания](<common-parameters(общие параметры).md#twist>):

<img src="../../.gitbook/assets/SplinesRope.png" alt="" data-size="original">

Или командой `//ezspline rope clay 10`

<mark style="color:blue;">`//ezspline rope`</mark> — псевдоним для <mark style="color:orange;">`//ezspline 2d CirclesCircle`</mark><mark style="color:orange;">` `</mark><mark style="color:orange;">**`-t 90`**</mark>

</details>

***

### `//ezspline 2d` <mark style="color:orange;">`Strands (Sr)`</mark> <a href="#strands" id="strands"></a>

<details>

<summary><mark style="color:blue;">Сплайн Strands</mark></summary>

**`//ezsp 2d Strands([`**<mark style="color:orange;">**`Count:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Size:<value>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт несколько цилиндрических сплайнов рядом друг с другом вдоль пути сплайна, с настраиваемым размером пряди.

* **`[`**<mark style="color:orange;">**`Count:<value>`**</mark>**`]`** (<mark style="color:orange;">**`C`**</mark>) (По умолчанию: 2)
  * Определяет количество прядей. Значение должно быть от 1 до 12.
* **`[`**<mark style="color:orange;">**`Size:<value>`**</mark>**`]`** (<mark style="color:orange;">**`S`**</mark>) (По умолчанию: 0.5)
  * Задаёт относительный размер каждой пряди. От 0 до 1.

В отличие от [CirclesCircle](<2d-spline-shapes(2D-формы сплайна).md#circlescircle-spline>), центр нельзя заполнить.

</details>

***

### `//ezspline 2d` <mark style="color:orange;">`Pipe (Pi)`</mark> <a href="#pipe" id="pipe"></a>

<details>

<summary><mark style="color:blue;">Сплайн Pipe</mark></summary>

**`//ezsp 2d Pipe([`**<mark style="color:orange;">**`Inner:<value>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт полый цилиндрический сплайн вдоль пути сплайна.

* **`[`**<mark style="color:orange;">**`Inner:<value>`**</mark>**`]`** (<mark style="color:orange;">**`I`**</mark>) (По умолчанию: 0.8)
  * Задаёт размер внутреннего отверстия. От 0 до 1. Значение 0 даёт сплошной цилиндр.

</details>

***

#### ![](../../.gitbook/assets/SplinesPolygon.gif)

### `//ezspline 2d`` `<mark style="color:orange;">`Polygon (Po)`</mark> <a href="#polygon" id="polygon"></a>

<details>

<summary><mark style="color:blue;">Многоугольный сплайн</mark></summary>

**`//ezsp 2d Polygon([`**<mark style="color:orange;">**`Sides:<value>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн в форме многоугольника вдоль пути сплайна.

* **`[`**<mark style="color:orange;">**`Sides:<value>`**</mark>**`]`** (<mark style="color:orange;">**`S`**</mark>) (По умолчанию: 5):
  * Количество сторон многоугольника. 3 — треугольник, 4 — квадрат, 5 — пятиугольник и т. д. Минимум 3.
  * См. [https://www.desmos.com/calculator/eemibllcg8](https://www.desmos.com/calculator/eemibllcg8)

Пример:

`//ezsp 2d Polygon(`<mark style="color:orange;">`Sides:`</mark><mark style="color:orange;">**`3`**</mark>`) clay 15`

GIF создан выполнением команды выше с последовательным увеличением параметра count — в данном случае от 3 до 8:

<img src="../../.gitbook/assets/SplinesPolygon.gif" alt="" data-size="original">

</details>

***

#### ![](../../.gitbook/assets/SplinesRectangle.gif)

### `//ezspline 2d`` `<mark style="color:orange;">`Rectangle (Re)`</mark> <a href="#rectangle" id="rectangle"></a>

<details>

<summary><mark style="color:blue;">Прямоугольный сплайн</mark></summary>

**`//ezsp 2d Rectangle([`**<mark style="color:orange;">**`X1:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Y1:<value>`**</mark>**`],[`**<mark style="color:orange;">**`X2:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Y2:<value>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн прямоугольной формы вдоль пути сплайна.

* **`[`**<mark style="color:orange;">**`X1:<value>`**</mark>**`]`** (По умолчанию: -1.0):
  * Задаёт x-позицию первого угла прямоугольника. От -1 до 1.
* **`[`**<mark style="color:orange;">**`Y1:<value>`**</mark>**`]`** (По умолчанию: -1.0):
  * Задаёт y-позицию первого угла прямоугольника. От -1 до 1.
* **`[`**<mark style="color:orange;">**`X2:<value>`**</mark>**`]`** (По умолчанию: 1.0):
  * Задаёт x-позицию второго угла прямоугольника. От -1 до 1.
* **`[`**<mark style="color:orange;">**`Y2:<value>`**</mark>**`]`** (По умолчанию: 1.0):
  * Задаёт y-позицию второго угла прямоугольника. От -1 до 1.

(<mark style="color:red;">**`!`**</mark>) У нас есть удобный интерактивный график, где можно расположить прямоугольник и увидеть соответствующие значения — и наоборот: [https://www.desmos.com/calculator/jqyaujpdsk](https://www.desmos.com/calculator/jqyaujpdsk)

Пример:

* Надпись «Hi» выше была создана следующим набором команд:
  * `//ezsp 2d`` `<mark style="color:orange;">`Re(x1:`</mark><mark style="color:orange;">**`-1.0`**</mark><mark style="color:orange;">`,y1:`</mark><mark style="color:orange;">**`-1.0`**</mark><mark style="color:orange;">`,x2:`</mark><mark style="color:orange;">**`-0.6`**</mark><mark style="color:orange;">`,y2:`</mark><mark style="color:orange;">**`1.0`**</mark><mark style="color:orange;">`)`</mark>` ``clay 12`
    * (Левая стойка буквы H)
  * `//ezsp 2d`` `<mark style="color:orange;">`Re(x1:`</mark><mark style="color:orange;">**`-0.2`**</mark><mark style="color:orange;">`,y1:`</mark><mark style="color:orange;">**`-1.0`**</mark><mark style="color:orange;">`,x2:`</mark><mark style="color:orange;">**`0.2`**</mark><mark style="color:orange;">`,y2:`</mark><mark style="color:orange;">**`1.0`**</mark><mark style="color:orange;">`)`</mark>` ``clay 12`
    * (Правая стойка буквы H)
  * `//ezsp 2d`` `<mark style="color:orange;">`Re(x1:`</mark><mark style="color:orange;">**`-1.0`**</mark><mark style="color:orange;">`,y1:`</mark><mark style="color:orange;">**`-0.2`**</mark><mark style="color:orange;">`,x2:`</mark><mark style="color:orange;">**`0.2`**</mark><mark style="color:orange;">`,y2:`</mark><mark style="color:orange;">**`0.2`**</mark><mark style="color:orange;">`)`</mark>` ``clay 12`
    * (Горизонтальная перекладина буквы H)
  * `//ezsp 2d`` `<mark style="color:orange;">`Re(x1:`</mark><mark style="color:orange;">**`0.6`**</mark><mark style="color:orange;">`,y1:`</mark><mark style="color:orange;">**`-1.0`**</mark><mark style="color:orange;">`,x2:`</mark><mark style="color:orange;">**`1.0`**</mark><mark style="color:orange;">`,y2:`</mark><mark style="color:orange;">**`0.2`**</mark><mark style="color:orange;">`)`</mark>` ``clay 12`
    * (Стойка буквы i)
  * `//ezsp 2d`` `<mark style="color:orange;">`Re(x1:`</mark><mark style="color:orange;">**`0.6`**</mark><mark style="color:orange;">`,y1:`</mark><mark style="color:orange;">**`0.6`**</mark><mark style="color:orange;">`,x2:`</mark><mark style="color:orange;">**`1.0`**</mark><mark style="color:orange;">`,y2:`</mark><mark style="color:orange;">**`1.0`**</mark><mark style="color:orange;">`)`</mark>` ``clay 12`
    * (Точка буквы i)

</details>

***

#### ![](../../.gitbook/assets/SplinesStar.gif)

### `//ezspline 2d`` `<mark style="color:orange;">`Star (St)`</mark> <a href="#star" id="star"></a>

<details>

<summary><mark style="color:blue;">Звёздный сплайн</mark></summary>

**`//ezsp 2d Star([`**<mark style="color:orange;">**`Sides:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн в форме звезды вдоль пути сплайна.

* **`[`**<mark style="color:orange;">**`Sides:<value>`**</mark>**`]`** (<mark style="color:orange;">**`S`**</mark>) (По умолчанию: 5):
  * Количество сторон многоугольника. 3 — треугольник, 4 — квадрат, 5 — пятиугольник и т. д. Минимум 3.
* **`[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`]`** (<mark style="color:orange;">**`D`**</mark>) (По умолчанию: 0.5):
  * Определяет, насколько глубоко впадины звезды уходят к центру. От 0 до 1.
  * 0 имитирует многоугольники,
  * значения, близкие к 1, создают очень тонкие лучи.
* (<mark style="color:red;">**`!`**</mark>) См. [https://www.desmos.com/calculator/gqclaezcxc](https://www.desmos.com/calculator/gqclaezcxc)

</details>

***

#### ![](../../.gitbook/assets/SplinesFlower.gif)

### `//ezspline 2d`` `<mark style="color:orange;">`Flower (Fl)`</mark> <a href="#flower" id="flower"></a>

<details>

<summary><mark style="color:blue;">Цветочный сплайн</mark></summary>

**`//ezsp 2d Flower([`**<mark style="color:orange;">**`Count:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`])`** [**`<pattern>`**](<2d-spline-shapes(2D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн в форме цветка вдоль пути сплайна.

* **`[`**<mark style="color:orange;">**`Count:<value>`**</mark>**`]`** (<mark style="color:orange;">**`S`**</mark>) (По умолчанию: 5):
  * Количество лепестков цветка.
* **`[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`]`** (<mark style="color:orange;">**`D`**</mark>) (По умолчанию: 0.5):
  * Определяет, насколько глубоко впадины между двумя лепестками уходят к центру. От 0 до 1.
* (<mark style="color:red;">**`!`**</mark>) См. [https://www.desmos.com/calculator/tah7yjltyr](https://www.desmos.com/calculator/tah7yjltyr)

</details>

***
