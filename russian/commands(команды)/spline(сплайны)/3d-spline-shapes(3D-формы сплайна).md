# 3D-формы сплайна

На этой странице описана подкоманда `//ezspline 3d`, которая создаёт трёхмерные формы сплайна, встроенные вдоль его пути.

***

## Синтаксис

**`//ezspline 3d`** <mark style="color:orange;">**`<shape>`**</mark> <mark style="color:orange;">**`<pattern>`**</mark> [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

* <mark style="color:orange;">**`<shape>`**</mark> : Выберите один вариант из списка ниже.
* <mark style="color:orange;">**`<pattern>`**</mark>: Задаёт блок(и), из которых состоит сплайн, например `clay`.

_Остальные аргументы описаны в_ [_Общих параметрах_](<common-parameters(общие параметры).md>) _на отдельной странице._

***

## Список <mark style="color:orange;">**`<shape>`**</mark>

<table data-view="cards"><thead><tr><th></th><th data-hidden data-card-cover data-type="files"></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong><code>Beads</code></strong> (<strong><code>Be</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesBeads.png">SplinesBeads.png</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#bead-spline">#bead-spline</a></td></tr><tr><td><strong><code>Cubes</code></strong> (<strong><code>Cu</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesCubes.gif">SplinesCubes.gif</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#cubes-spline">#cubes-spline</a></td></tr><tr><td><strong><code>Braids</code></strong> (<strong><code>Br</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesBraids.gif">SplinesBraids.gif</a></td><td></td></tr><tr><td><strong><code>Oscillate</code></strong> (<strong><code>Os</code></strong>)</td><td><a href="../../.gitbook/assets/SplineOscillate.gif">SplineOscillate.gif</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#oscillation-spline">#oscillation-spline</a></td></tr><tr><td><strong><code>Fishnet</code></strong> (<strong><code>Fi</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesFishnet.gif">SplinesFishnet.gif</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#fishnet-spline">#fishnet-spline</a></td></tr><tr><td><strong><code>Honeycomb</code></strong> (<strong><code>Ho</code></strong>)</td><td></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#honeycomb-spline">#honeycomb-spline</a></td></tr><tr><td><strong><code>Chainlink</code></strong> (<strong><code>Ch</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesChainlink.gif">SplinesChainlink.gif</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#chain-link-spline">#chain-link-spline</a></td></tr><tr><td><strong><code>Rings</code></strong> (<strong><code>Ri</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesRings.gif">SplinesRings.gif</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#rings-spline">#rings-spline</a></td></tr><tr><td><strong><code>Scales</code></strong> (<strong><code>Sc</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesScales.gif">SplinesScales.gif</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#scales-spline">#scales-spline</a></td></tr><tr><td><strong><code>Noodles</code></strong> (<strong><code>No</code></strong>)</td><td><a href="../../.gitbook/assets/SplinesNoodles.gif">SplinesNoodles.gif</a></td><td><a href="3d-spline-shapes(3D-формы сплайна).md#noodles-spline">#noodles-spline</a></td></tr></tbody></table>

***

#### ![](../../.gitbook/assets/SplinesBeads.png)

### `//ezspline 3d`` `<mark style="color:orange;">`Beads (Be)`</mark> <a href="#beads" id="beads"></a>

<details>

<summary><mark style="color:blue;">Сплайн из бусин</mark></summary>

**`//ezsp 3d Beads`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн в форме бусин вдоль выбранных позиций.

* _У формы Beads нет параметров._

**Пример:**

`//ezsp 3d`` `<mark style="color:orange;">`Beads`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesBeads.png" alt="" data-size="original">

_Эту форму также можно получить с помощью_ [_Rings_](<3d-spline-shapes(3D-формы сплайна).md#ezspline-3d-rings>) _со следующим набором параметров: `Rings(E:0,T:1,G:0,M:2,N:2)`_

</details>

***

#### ![](../../.gitbook/assets/SplinesCubes.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Cubes (Cu)`</mark> <a href="#cubes" id="cubes"></a>

<details>

<summary><mark style="color:blue;">Сплайн из кубов</mark></summary>

**`//ezsp 3d Cubes([`**<mark style="color:orange;">**`Gap:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт набор деформированных кубов вдоль выбранных позиций.

* **`[`**<mark style="color:orange;">**`Gap:<value>`**</mark>**`]`** (<mark style="color:orange;">**`G`**</mark>) (По умолчанию: 0.5):
  * Задаёт промежуток между кубами

(<mark style="color:blue;">**`!`**</mark>) Для настройки всех параметров доступен интерактивный 3D-график: [https://www.desmos.com/3d/xbmia9wiwo](https://www.desmos.com/3d/xbmia9wiwo)

**Примеры:**

`//ezsp 3d`` `<mark style="color:orange;">`Cubes`</mark>` ``clay 7`

Промежуток по умолчанию — 0.5

<img src="../../.gitbook/assets/SplinesCubes_example1.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Cubes(Gap:0.0)`</mark>` ``clay 7`

<img src="../../.gitbook/assets/SplinesCubes_example2.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Cubes(Gap:1.0)`</mark>` ``clay 7`

<img src="../../.gitbook/assets/SplinesCubes_example3.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Cu(G:2.0)`</mark>` ``clay 7`

<img src="../../.gitbook/assets/SplinesCubes_example4.png" alt="" data-size="original">

</details>

***

#### ![](../../.gitbook/assets/SplinesBraids.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Braids (Br)`</mark> <a href="#cubes" id="cubes"></a>

<details>

<summary><mark style="color:blue;">Плетёный сплайн</mark></summary>

**`//ezsp 3d Braids([`**<mark style="color:orange;">**`Thickness:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн в форме переплетённых жгутов вдоль выбранных позиций.

* **`[`**<mark style="color:orange;">**`Thickness:<value>`**</mark>**`]`** (<mark style="color:orange;">**`T`**</mark>) (По умолчанию: 0.5):
  * Задаёт относительную толщину отдельных жгутов

(<mark style="color:blue;">**`!`**</mark>) Для настройки всех параметров доступен интерактивный 3D-график: [https://www.desmos.com/3d/89xdz5xmsh](https://www.desmos.com/3d/89xdz5xmsh)

**Примеры:**

`//ezsp 3d`` `<mark style="color:orange;">`Braids`</mark>` ``clay 7`

![](../../.gitbook/assets/SplinesBraids_example1.png)

`//ezsp 3d`` `<mark style="color:orange;">`Braids(Thickness:0.2)`</mark>` ``clay 7`

![](../../.gitbook/assets/SplinesBraids_example2.png)

`//ezsp 3d`` `<mark style="color:orange;">`Br(G:1)`</mark>` ``clay 7`

![](../../.gitbook/assets/SplinesBraids_example3.png)



</details>

***

#### ![](../../.gitbook/assets/SplinesChainlink.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Chainlink (Ch)`</mark> <a href="#chainlink" id="chainlink"></a>

<details>

<summary><mark style="color:blue;">Сплайн из звеньев цепи</mark></summary>

**`//ezsp 3d Chainlink([`**<mark style="color:orange;">**`Extrusion:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Thickness:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Gap:<value>`**</mark>**`],[`**<mark style="color:orange;">**`MajorExponent:<value>`**</mark>**`],[`**<mark style="color:orange;">**`MinorExponent:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Place:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт вдоль выбранных позиций гибко настраиваемый сплайн в форме звеньев цепи.

* **`[`**<mark style="color:orange;">**`Extrusion:<value>`**</mark>**`]`** (<mark style="color:orange;">**`E`**</mark>) (По умолчанию: 0.2):
  * Задаёт дополнительную длину каждого отдельного звена цепи.
* **`[`**<mark style="color:orange;">**`Thickness:<value>`**</mark>**`]`** (<mark style="color:orange;">**`T`**</mark>) (По умолчанию: 1.0):
  * Внутренний/малый радиус каждого звена.
* **`[`**<mark style="color:orange;">**`Gap:<value>`**</mark>**`]`** (<mark style="color:orange;">**`G`**</mark>) (По умолчанию: 0.0):
  * Задаёт смещение каждого звена, регулируя степень перекрытия звеньев цепи.
* **`[`**<mark style="color:orange;">**`MajorExponent:<value>`**</mark>**`]`** (<mark style="color:orange;">**`M`**</mark>) (По умолчанию: 3.0):
  * Экспонента, определяющая внешнюю форму отдельного звена цепи.
* **`[`**<mark style="color:orange;">**`MinorExponent:<value>`**</mark>**`]`** (<mark style="color:orange;">**`N`**</mark>) (По умолчанию: 3.0):
  * Экспонента, определяющая форму поперечного сечения отдельного звена цепи.
* **`[`**<mark style="color:orange;">**`Place:<value>`**</mark>**`]`** (<mark style="color:orange;">**`P`**</mark>) (По умолчанию: "BOTH"):
  * Выберите "FIRST", "SECOND" или "BOTH", чтобы размещать только половину звеньев цепи либо обе половины.

(<mark style="color:red;">**`!`**</mark>) Для настройки всех параметров доступен интерактивный 3D-график (он действительно удобный): [https://www.desmos.com/3d/yvrsv605mf](https://www.desmos.com/3d/yvrsv605mf)

**Примеры:**

`//ezsp 3d`` `<mark style="color:orange;">`Chainlink`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesChainlink_example1.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Chainlink(M:99,N:99,Extrusion:0.6)`</mark>` ``clay 10`

* `M:99` отвечает за прямоугольный вид звеньев (вместо эллиптического).
* `N:99` делает поперечное сечение квадратного звена квадратным.

<img src="../../.gitbook/assets/SplinesChainlink_example2.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Chainlink(M:1,N:1,E:0.7,G:-0.2,T:1.2)`</mark>` ``clay 11`

<img src="../../.gitbook/assets/SplinesChainlink_example3.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Chainlink(M:2,N:2,E:0,G:1)`</mark>` ``clay 11`

<img src="../../.gitbook/assets/SplinesChainlink_example4.png" alt="" data-size="original">

`//ezspline 3d`` `<mark style="color:orange;">`Chainlink(P:FIRST)`</mark> <mark style="color:red;">`red_terracotta`</mark>` ``10`

`//ezspline 3d`` `<mark style="color:orange;">`Chainlink(P:SECOND)`</mark> <mark style="color:blue;">`blue_wool`</mark>` ``10`

<img src="../../.gitbook/assets/SplinesChainlink_example5.png" alt="" data-size="original">

</details>

***

#### ![](../../.gitbook/assets/SplinesFishnet.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Fishnet (Fi)`</mark> <a href="#fishnet" id="fishnet"></a>

<details>

<summary><mark style="color:blue;">Сплайн-сетка</mark></summary>

**`//ezsp 3d Fishnet([`**<mark style="color:orange;">**`Spacing:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Width:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн в форме сетки вдоль выбранных позиций.

* **`[`**<mark style="color:orange;">**`Spacing:<value>`**</mark>**`]`** (<mark style="color:orange;">**`S`**</mark>) (По умолчанию: 1.0):
  * Расстояние между нитями сетки.
* **`[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`]`** (<mark style="color:orange;">**`D`**</mark>) (По умолчанию: 0.2):
  * Глубина каждой нити сетки — насколько сильно она выступает к центру сплайна.
* **`[`**<mark style="color:orange;">**`Width:<value>`**</mark>**`]`** (<mark style="color:orange;">**`W`**</mark>) (По умолчанию: 0.2):
  * Ширина каждой нити.

(<mark style="color:blue;">**`!`**</mark>) Для настройки всех параметров доступен интерактивный 3D-график (он действительно удобный): [https://www.desmos.com/3d/eww8fzzyuj](https://www.desmos.com/3d/eww8fzzyuj)

**Примеры:**

`//ezspline 3d`` `<mark style="color:orange;">`Fishnet`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesFishnet_example1.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Fishnet(Spacing:2.0)`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesFishnet_example2.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Fishnet(S:2.0,Depth:1.0,Width:0.3)`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesFishnet_example3.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Fi(S:2.0,D:0.5,W:0.5)`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesFishnet_example4.png" alt="" data-size="original">

</details>

***

### `//ezspline 3d` <mark style="color:orange;">`Honeycomb (Ho)`</mark> <a href="#honeycomb" id="honeycomb"></a>

<details>

<summary><mark style="color:blue;">Сплайн Honeycomb</mark></summary>

**`//ezsp 3d Honeycomb([`**<mark style="color:orange;">**`CellSize:<value>`**</mark>**`],[`**<mark style="color:orange;">**`WireWidth:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>) [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн с узором сот вдоль выбранных позиций.

* **`[`**<mark style="color:orange;">**`CellSize:<value>`**</mark>**`]`** (<mark style="color:orange;">**`C`**</mark>) (По умолчанию: 0.25):
  * Задаёт размер каждой шестиугольной ячейки.
* **`[`**<mark style="color:orange;">**`WireWidth:<value>`**</mark>**`]`** (<mark style="color:orange;">**`W`**</mark>) (По умолчанию: 0.06):
  * Задаёт ширину перегородок сот.
* **`[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`]`** (<mark style="color:orange;">**`D`**</mark>) (По умолчанию: 0.2):
  * Задаёт, насколько глубоко узор уходит внутрь от внешней поверхности. От 0 до 1.

</details>

***

#### ![](../../.gitbook/assets/SplineOscillate.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Oscillate (Os)`</mark> <a href="#oscillate" id="oscillate"></a>

<details>

<summary><mark style="color:blue;">Пульсирующий сплайн</mark></summary>

**`//ezsp 3d Oscillate([`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Interval:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>)[**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн с колеблющейся толщиной вдоль выбранных позиций.

* **`[`**<mark style="color:orange;">**`Depth:<value>`**</mark>**`]`** (<mark style="color:orange;">**`D`**</mark>) (По умолчанию: 0.2):
  * Определяет, на сколько блоков гребни врезаются в поверхность сплайна.
* **`[`**<mark style="color:orange;">**`Interval:<value>`**</mark>**`]`** (<mark style="color:orange;">**`I`**</mark>) (По умолчанию: 0.5):
  * Задаёт расстояние между гребнями.

(<mark style="color:blue;">**`!`**</mark>) Для настройки всех параметров доступен интерактивный 3D-график: [https://www.desmos.com/3d/xilpdwcnom](https://www.desmos.com/3d/xilpdwcnom)

Примеры:

`//ezspline 3d`` `<mark style="color:orange;">`Oscillate`</mark>` ``clay 10`

Используются значения по умолчанию <mark style="color:orange;">`Depth:0.2`</mark> и <mark style="color:orange;">`Interval:0.5`</mark>

<img src="../../.gitbook/assets/SplinesOscillate_example1.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Oscillate(Depth:0.6)`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesOscillate_example2.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Oscillate(Depth:0.6,Interval:1.5)`</mark>` ``clay 10`

<img src="../../.gitbook/assets/SplinesOscillate_example3.png" alt="" data-size="original">

`//ezsp 3d`` `<mark style="color:orange;">`Oscillate(Depth:0.2,Interval:1.5)`</mark>` ``clay 10`

Можно сократить до <mark style="color:orange;">`Os(D:0.2,I:1.5)`</mark>

<img src="../../.gitbook/assets/SplinesOscillate_example4.png" alt="" data-size="original">

</details>

***

#### ![](../../.gitbook/assets/SplinesRings.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Rings (Ri)`</mark> <a href="#rings" id="rings"></a>

<details>

<summary><mark style="color:blue;">Сплайн из колец</mark></summary>

**`//ezsp Rings([`**<mark style="color:orange;">**`Extrusion:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Thickness:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Gap:<value>`**</mark>**`],[`**<mark style="color:orange;">**`MajorExponent:<value>`**</mark>**`],[`**<mark style="color:orange;">**`MinorExponent:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>)[**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт гибко настраиваемый сплайн из повторяющихся колец/кубов/сфер вдоль пути сплайна.

* **`[`**<mark style="color:orange;">**`Extrusion:<value>`**</mark>**`]`** (<mark style="color:orange;">**`E`**</mark>) (По умолчанию: 0.2):
  * Задаёт дополнительную длину каждого отдельного звена вдоль цепочки.
* **`[`**<mark style="color:orange;">**`Thickness:<value>`**</mark>**`]`** (<mark style="color:orange;">**`T`**</mark>) (По умолчанию: 0.15):
  * Толщина каждого кольца. Меньшие значения создают большее отверстие посередине. Значение 1.0 даёт (супер-)сферу.
* **`[`**<mark style="color:orange;">**`Gap:<value>`**</mark>**`]`** (<mark style="color:orange;">**`G`**</mark>) (По умолчанию: 0.0):
  * Относительный размер промежутка между торами. 0 означает отсутствие промежутка — торы идут вплотную друг за другом. 1 означает расстояние, равное размеру одного тора. Отрицательные значения приводят к перекрытию.
* **`[`**<mark style="color:orange;">**`MajorExponent:<value>`**</mark>**`]`** (<mark style="color:orange;">**`M`**</mark>) (По умолчанию: 2.0):
  * Экспонента, определяющая внешнюю форму отдельного тора.
* **`[`**<mark style="color:orange;">**`MinorExponent:<value>`**</mark>**`]`** (<mark style="color:orange;">**`N`**</mark>) (По умолчанию: 2.0):
  * Экспонента, определяющая форму поперечного сечения отдельного тора.

(<mark style="color:red;">**`!`**</mark>) Для настройки всех параметров доступен интерактивный 3D-график (он действительно удобный): [https://www.desmos.com/3d/eukcghnohc](https://www.desmos.com/3d/eukcghnohc)

</details>

***

#### ![](../../.gitbook/assets/SplinesScales.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Scales (Sc)`</mark> <a href="#scales" id="scales"></a>

<details>

<summary><mark style="color:blue;">Чешуйчатый сплайн</mark></summary>

**`//ezsp Scales([`**<mark style="color:orange;">**`Scale:<value>`**</mark>**`],[`**<mark style="color:orange;">**`HorizontalOffset:<value>`**</mark>**`],[`**<mark style="color:orange;">**`VerticalOffset:<value>`**</mark>**`],[`**<mark style="color:orange;">**`MajorExponent:<value>`**</mark>**`],[`**<mark style="color:orange;">**`MinorExponent:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Angle:<value>`**</mark>**`],[`**<mark style="color:orange;">**`DepthMultiplier:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>)[**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт гибко настраиваемый сплайн с трёхмерной текстурой, похожей на чешую.

* <mark style="color:orange;">**`Columns`**</mark>**&#x20;(**<mark style="color:orange;">**`C`**</mark>**).** (По умолчанию: 8):
  * Задаёт, сколько плиток должно помещаться в каждом «слое».
* <mark style="color:orange;">**`HorizontalOffset`**</mark> **(**<mark style="color:orange;">**`H`**</mark>**).** По умолчанию: 1.05):
  * Определяет боковое расстояние между плитками.
* <mark style="color:orange;">**`VerticalOffset`**</mark> **(**<mark style="color:orange;">**`V`**</mark>**).** (По умолчанию: 1.2):
  * Определяет расстояние между плитками вдоль направления пути сплайна.
* <mark style="color:orange;">**`MajorExponent`**</mark> **(**<mark style="color:orange;">**`M`**</mark>**).** (По умолчанию: 1.4):
  * Экспонента, определяющая форму плитки.
* <mark style="color:orange;">**`MinorExponent`**</mark> **(**<mark style="color:orange;">**`N`**</mark>**).** (По умолчанию: 14.0):
  * Экспонента, определяющая форму поперечного сечения каждой плитки.
* <mark style="color:orange;">**`Angle`**</mark> **(**<mark style="color:orange;">**`A`**</mark>**).** (По умолчанию: 14.0):
  * Определяет ориентацию каждой плитки.
* <mark style="color:orange;">**`DepthMultiplier`**</mark> **(**<mark style="color:orange;">**`D`**</mark>**).** (По умолчанию: 1.0):
  * Регулирует глубину борозд между плитками.
  * Значения больше 1 вырезают блоки.
  * Значения меньше 1 заполняют больше блоков.

(<mark style="color:red;">**`!`**</mark>) Для настройки всех параметров доступен интерактивный 3D-график (он действительно удобный): [https://www.desmos.com/3d/ymmixtkdgf](https://www.desmos.com/3d/ymmixtkdgf)

Пример:

`//ezsp 3d`` `<mark style="color:orange;">`Sc(c:8,d:1.2)`</mark>` ``clay 22,9`

<mark style="color:blue;">`//ezt ambient clay ##EnchantedBright`</mark>

<img src="../../.gitbook/assets/SplinesScales_example1.png" alt="" data-size="original">

</details>

***

#### ![](../../.gitbook/assets/SplinesNoodles.gif)

### `//ezspline 3d`` `<mark style="color:orange;">`Noodles (No)`</mark> <a href="#noodles" id="noodles"></a>

<details>

<summary><mark style="color:blue;">Сплайн-лапша</mark></summary>

**`//ezsp Noodles([`**<mark style="color:orange;">**`Amount:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Density:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Frequency:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Tangle:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Width:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Seed:<value>`**</mark>**`])`** [**`<pattern>`**](<3d-spline-shapes(3D-формы сплайна).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>)[**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Экспериментальный сплайн, создающий набор закрученных, переплетающихся и не пересекающихся подсплайнов.

* **`[`**<mark style="color:orange;">**`Amount:<value>`**</mark>**`]`** (<mark style="color:orange;">**`A`**</mark>) (По умолчанию: 12):
  * Количество переплетающихся линий.
* **`[`**<mark style="color:orange;">**`Tangle:<value>`**</mark>**`]`** (<mark style="color:orange;">**`T`**</mark>) (По умолчанию: 3.0):
  * Определяет, насколько сильно линии-«лапша» переплетаются и смещаются. Низкие значения дают полностью прямые линии, высокие — более хаотичные пути.
  * ![](../../.gitbook/assets/SplinesNoodlesTangle.gif)
* **`[`**<mark style="color:orange;">**`Density:<value>`**</mark>**`]`** (<mark style="color:orange;">**`D`**</mark>) (По умолчанию: 70%):
  * Косвенно определяет ширину линий, задавая, какая часть поперечного сечения должна быть заполнена материалом, а какая — воздухом. При 100% линии становятся максимально толстыми, но всё ещё должны помещаться в радиус сплайна в заданном количестве. Поэтому большие значения оставляют линиям мало пространства для движения и могут приводить к глючным траекториям. Малые значения оставляют между линиями большие воздушные промежутки.
  * Пример: поперечное сечение сплайна при 100%
  * ![](../../.gitbook/assets/SplinesNoodleSplineDensity_example2.png)
  * Пример: поперечное сечение сплайна при 50% (то же количество линий)
  * ![](../../.gitbook/assets/SplinesNoodleSplineDensity_example1.png)
  * Чем меньше плотность, тем меньше индивидуальный радиус линий. Отличие от параметра width: рассчитанный радиус используется для обнаружения столкновений. Параметр width не влияет на столкновения между линиями.
  * ![](../../.gitbook/assets/SplinesNoodlesDensity.gif)
* **`[`**<mark style="color:orange;">**`Width:<value>`**</mark>**`]`** (<mark style="color:orange;">**`W`**</mark>) (По умолчанию: 0.8):
  * Относительный множитель ширины всех линий, не влияющий на обнаружение их столкновений. Столкновения рассчитываются при ширине 1.0. Этот параметр задаёт ширину, с которой линии отрисовываются/размещаются. Значения больше 1 заставляют линии перекрываться и врезаться друг в друга, а значения меньше 1 обеспечивают воздушный промежуток между всеми линиями.
  * ![](../../.gitbook/assets/SplinesNoodlesWidth.gif)
* **`[`**<mark style="color:orange;">**`Frequency:<value>`**</mark>**`]`** (<mark style="color:orange;">**`F`**</mark>) (По умолчанию: 0.5):
  * Задаёт частоту базового шума, отвечающего за случайные отклонения. Более высокие значения делают путь более дёрганым.
* **`[`**<mark style="color:orange;">**`Seed:<value>`**</mark>**`]`** (<mark style="color:orange;">**`S`**</mark>) (По умолчанию: -1 (случайный)):
  * Задаёт сид базового шума, отвечающего за случайные отклонения.

</details>

***
