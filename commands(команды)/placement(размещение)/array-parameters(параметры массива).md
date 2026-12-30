# Параметры массива

[`//ezarray`](<README(размещение).md#overview>) и [`//ezbrush array`](<README(размещение).md#overview>) размещают несколько форм вдоль пути. К этим командам применяются следующие параметры:

***

### Расстояние: <mark style="color:orange;">`-g <gap>`</mark> <a href="#distance-g" id="distance-g"></a>

Управляет расстоянием между размещениями, задавая промежуток между каждым из них.

По умолчанию — `0`. Это означает, что на прямой линии каждое размещение следует сразу за предыдущим без промежутка.

Положительные значения увеличивают расстояние и уменьшают общее количество структур.\
Отрицательные значения заставляют размещения перекрываться.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

` //ezarray Clipboard`` `` `**`-g <gap>`** (буфер обмена здесь содержит стандартное ванильное дерево дуба — без особой причины)

` //ezar Cl`` `` `**`-g 0`** : (значение по умолчанию, размещения находятся вплотную друг к другу)

<img src="../../.gitbook/assets/ArrayGap_example1.png" alt="" data-size="original">

` //ezar Cl`` `` `**`-g 10`** : (теперь размещения находятся дальше друг от друга)

<img src="../../.gitbook/assets/ArrayGap_example2.png" alt="" data-size="original">

` //ezar Cl`` `` `**`-g -3`** (отрицательные значения заставляют размещения перекрываться)

<img src="../../.gitbook/assets/ArrayGap_example3.png" alt="" data-size="original">

</details>

***

### Максимальное вертикальное смещение: <mark style="color:orange;">`-y <maxOffset>`</mark> <a href="#max-vertical-offset-y" id="max-vertical-offset-y"></a>

Позволяет ограничить вертикальное расстояние между соседними позициями размещения, сдвигая позицию размещения по вертикали.

Специально предназначено для создания Jump'n'Run-трасс. Например, при `-y 1` каждая следующая позиция размещения никогда не будет выше предыдущей более чем на 1 блок. Однако это ограничение действует только в одном направлении.

<sub>(Добавлено в 0.14.0)</sub>

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezar Cl -g 1` vs `//ezar Cl -g 1` **`-y 1`**

![](../../.gitbook/assets/Array_maxYOffset_example1.gif)

</details>

***

### Прогрессивное масштабирование: <mark style="color:orange;">`-q <radii>`</mark> <a href="#progressive-scaling-q" id="progressive-scaling-q"></a>

Как и [случайное масштабирование](<placement-parameters(параметры размещения).md#random-scaling-o>), этот модификатор позволяет масштабировать размещения относительными значениями: например, 1 сохраняет размер, 2 удваивает его, а 0.5 уменьшает вдвое.

Коэффициенты масштаба задаются как последовательность вдоль сплайна. Можно указать любое количество коэффициентов через запятую, и вдоль пути сплайна будет выполняться плавная интерполяция между всеми значениями.

Синтаксис такой же, как в //ezspline: [#radii](<../spline(сплайны)/common-parameters(общие параметры).md#radii> "mention")

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

` //ezarray Clipboard`` `` `**`-q <radii>`**

` //ezar Cl`` `` `**`-q 1`**

(значение по умолчанию, масштабирование не применяется)

<img src="../../.gitbook/assets/ArrayGap_example1.png" alt="" data-size="original">

` //ezar Cl`` `` `**`-q 0.3,3`**

(в начале пути размещения уменьшаются с коэффициентом 0.3, а затем постепенно увеличиваются до тройного исходного размера к концу пути сплайна)

<img src="../../.gitbook/assets/ArrayScaling_example2.png" alt="" data-size="original">

` //ezar Cl`` `` `**`-q 1.5,0.5,5.0,2.0,0.2`**

(Размер дерева прогрессивно изменяется по всем заданным значениям вдоль пути сплайна)

<img src="../../.gitbook/assets/ArrayScaling_example3.png" alt="" data-size="original">

` //ezar Cl`` `` `**`-q 1.5,0.5,5.0,2.0,0.2 -o 0.7,1.3`**

(Совмещение прогрессивного масштабирования -q со [случайным масштабированием](<placement-parameters(параметры размещения).md#random-scaling-o>) -o)

<img src="../../.gitbook/assets/ArrayScaling_example4.png" alt="" data-size="original">

</details>

***

### Параметры пути: <mark style="color:orange;">`-p <kbParameters>`</mark> <a href="#path-parameters-p" id="path-parameters-p"></a>

Изменяет способ построения пути по входным точкам (выпуклого выделения).

См. документацию //ezspline: [#kb-parameters](<../spline(сплайны)/common-parameters(общие параметры).md#kb-parameters> "mention")

***

### Ориентация сплайна: <mark style="color:orange;">`-n <normalMode>`</mark> <a href="#spline-orientation-n" id="spline-orientation-n"></a>

Изменяет поведение опции ORTHOGONAL для аргументов `<primary>` и `<secondary>`.

См. документацию //ezspline: [#normal-mode](<../spline(сплайны)/common-parameters(общие параметры).md#normal-mode> "mention")

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezarray Clipboard Orthogonal Constant`**`-n <normalMode>`**

` //ezar Cl O C`` `` `**`-n CONSISTENT`**

(значение по умолчанию)

<img src="../../.gitbook/assets/OrthogonalAlignment_example1.png" alt="" data-size="original">

` //ezar Cl O C`` `` `**`-n UPRIGHT`**

(размещения теперь наклонены меньше)

<img src="../../.gitbook/assets/OrthogonalAlignment_example2.png" alt="" data-size="original">

</details>

***

### Привязка размещений к поверхностям: <mark style="color:orange;">`-b`</mark> <a href="#snap-to-surfaces-b" id="snap-to-surfaces-b"></a>

По умолчанию структуры размещаются вдоль пути сплайна, заданного входными точками (выпуклого выделения). Этот флаг вместо этого перемещает позиции размещения к ближайшему блоку поверхности, если позиция на пути находится в воздухе или внутри блоков.

{% hint style="info" %}
По умолчанию максимальный радиус поиска — 96 блоков. Его можно изменить в конфигурации. Если в пределах этого радиуса поверхность не найдена, будет использована исходная позиция.
{% endhint %}

<details>

<summary><mark style="color:blue;">Пример</mark></summary>

GIF-сравнение

`//ezarray Clipboard` (размещения располагаются вдоль пути)

` //ezarray Clipboard`` `` `**`-b`** (позиции размещения перемещаются к ближайшему блоку поверхности)

<img src="../../.gitbook/assets/ezgif.com-animated-gif-maker.gif" alt="" data-size="original">

</details>

***
