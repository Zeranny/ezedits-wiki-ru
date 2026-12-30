# Параметры размещения

При размещении структура проходит через следующую последовательность этапов (именно в таком порядке):

* [Применение размеров](<placement-parameters(параметры размещения).md#dimensions-s>) (`-s`)
* [Случайное масштабирование](<placement-parameters(параметры размещения).md#random-scaling-o>) (`-t`)
* [Ориентация](<placement-parameters(параметры размещения).md#orientation-c-k>) (`-c` и `-k`)
* [Случайные отражения](<placement-parameters(параметры размещения).md#random-flips-f>) (`-f`)
* [Случайные повороты на 90°](<placement-parameters(параметры размещения).md#random-rotations-r>) (`-r`)
* [**Выравнивание**](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) (`<primary>` и `<secondary>`)

ezEdits позволяет полностью настраивать эту последовательность. В скобках указаны флаги и аргументы, изменяющие соответствующий этап.

***

### Управление размерами: <mark style="color:orange;">`-s <dimensions>`</mark> <a href="#dimensions-s" id="dimensions-s"></a>

Размеры определяют величину размещаемой структуры, задавая размер её ограничивающего параллелепипеда.

Флаг `-s <dimensions>` задаёт желаемые абсолютные базовые размеры размещения, переопределяя значения по умолчанию.

По умолчанию структуры на основе выражений имеют размеры `20,20,20`, а структуры Schematic/Clipboard размещаются с их исходными собственными размерами.

{% hint style="info" %}
В зависимости от выбранных значений структура может выглядеть **растянутой** или **сжатой**.
{% endhint %}

<details>

<summary><mark style="color:blue;">Пример</mark></summary>

Например, если содержимое буфера обмена изначально имеет размер 5x7x5, то размеры `-s 5,14,5` растянут размещаемую структуру вдоль оси Y:

Первое изображение: `//ezsc Clipboard -s 5,7,5` (исходный размер буфера обмена)

Второе изображение: `//ezsc Clipboard -s 5,14,5`

<img src="../../.gitbook/assets/PlacementDimensions_example1.png" alt="" data-size="original"> <img src="../../.gitbook/assets/PlacementDimensions_example2.png" alt="" data-size="original">

</details>

***

### Случайное масштабирование: <mark style="color:orange;">`-o <sizeMultiplierRange>`</mark> <a href="#random-scaling-o" id="random-scaling-o"></a>

Большинство команд структур размещают сразу несколько структур. Чтобы добавить разнообразия, к каждому размещению можно применить случайное масштабирование.

`-o <sizeMultiplierRange>` применяет случайное масштабирование к каждому размещению. Вы задаёте диапазон значений, из которого для каждого размещения случайно выбирается коэффициент масштаба.

По умолчанию диапазон равен `1,1`, то есть коэффициент масштаба всегда равен 1 и ничего не изменяет.

<details>

<summary><mark style="color:blue;">Пример</mark></summary>

Если задать диапазон `-o 0.5,2.0`, структуры, например из буфера обмена, будут размещаться со случайным размером от половины до удвоенного желаемого размера,

`//ezsc Clipboard -o 0.5,2.0`

<img src="../../.gitbook/assets/PlacementRandomScaling_example.png" alt="" data-size="original">

(Одно и то же дерево из буфера обмена в разных размерах)

</details>

***

### Случайные отражения: <mark style="color:orange;">`-f <randomFlipsAxes>`</mark> <a href="#random-flips-f" id="random-flips-f"></a>

Флаг `-f <randomFlipsAxes>` включает случайное отражение структуры по любой из осей для каждого размещения.

Доступные значения:

* None (по умолчанию)
* X
* Y
* Z
* XY
* XZ
* YZ
* XYZ

Отражения применяются после ориентации, но до выравнивания.

<details>

<summary><mark style="color:blue;">Пример</mark></summary>

Первое изображение: `//ezsc Clipboard` (без случайных отражений)

Второе изображение: `//ezsc Clipboard -f XZ` (случайные отражения по осям X и Z, но не Y)

<img src="../../.gitbook/assets/PlacementRandomFlips_example1.png" alt="" data-size="original"> <img src="../../.gitbook/assets/PlacementRandomFlips_example2.png" alt="" data-size="original">

</details>

***

### Случайные повороты на 90°: <mark style="color:orange;">`-r <randomRotationAxis>`</mark> <a href="#random-rotations-r" id="random-rotations-r"></a>

Флаг `-r <randomRotationAxis>` включает случайный поворот структуры на 90° вокруг одной из осей для каждого размещения.

Доступные значения:

* X
* Y
* Z

По умолчанию этот параметр не задан, то есть случайные повороты отключены.

Повороты на 90° применяются после ориентации, но до выравнивания.

<details>

<summary><mark style="color:blue;">Пример</mark></summary>

Первое изображение: `//ezsc Clipboard` (без случайных поворотов)

Второе изображение: `//ezsc Clipboard -r Y` (случайные повороты на 90° вокруг оси Y)

<img src="../../.gitbook/assets/PlacementRandomRotations_example1.png" alt="" data-size="original"> <img src="../../.gitbook/assets/PlacementRandomRotations_example2.png" alt="" data-size="original">

</details>

***

### Ориентация (продвинутое): <mark style="color:orange;">`-k <orientationAxis>`</mark> и <mark style="color:orange;">`-c <orientationAngle>`</mark> <a href="#orientation-c-k" id="orientation-c-k"></a>

Задание ориентации означает определение внутренней системы координат структуры. Затем эта система координат используется при случайных отражениях/поворотах и при выравнивании. _Проще говоря, ориентация определяет, где у структуры «верх» и где «вперёд»._

Ориентация задаётся осью вращения (`-k <direction>`) и углом вращения (`-c <angle>`). _Вращение работает так же, как в `//ezd rotate`._

По умолчанию ось вращения `-k` — `y` или `up`, а угол `-c` — `0`, то есть вращение отсутствует.

Например, если задать ось вращения `-k x` и угол `-c 90`, структура повернётся набок. Её восточная сторона станет направлением «вверх» и так далее.

***

### Размещение воздуха: <mark style="color:orange;">`-a`</mark> <a href="#place-air-a" id="place-air-a"></a>

По умолчанию, если этот флаг _не_ задан, блоки воздуха при размещении структуры пропускаются. Если флаг _задан_, воздух внутри структуры может заменять существующие блоки.

{% hint style="info" %}
Это поведение противоположно тому, как работает `//paste`: его флаг `-a` действует наоборот. Это может сбивать с толку, но для наших команд такой вариант удобнее.
{% endhint %}
