# Параметры массива

`//ezarray` и `//ezbrush array` размещают несколько форм вдоль пути. К этим командам применяются следующие параметры:

***

### Расстояние: <mark style="color:orange;">`-g <gap>`</mark>

Управляет расстоянием между размещаемыми структурами.

По умолчанию — `0`.

Положительные значения увеличивают расстояние и уменьшают общее количество структур.

Отрицательные значения заставляют структуры перекрываться.

> **Примеры**
>
> Пример команды: `//ezarray Clipboard `**`-g <gap>`** (буфер обмена содержит стандартный дуб Minecraft — просто для примера)
>
> `//ezar Cl `**`-g 0`** : (значение по умолчанию, размещения находятся вплотную друг к другу)
>
> <img src="../../.gitbook/assets/ArrayGap_example1.png" alt="" data-size="original">
>
> `//ezar Cl `**`-g 10`** : (теперь размещения находятся дальше друг от друга)
>
> <img src="../../.gitbook/assets/ArrayGap_example2.png" alt="" data-size="original">
>
> `//ezar Cl `**`-g -3`** (отрицательные значения заставляют размещения перекрываться)
>
> <img src="../../.gitbook/assets/ArrayGap_example3.png" alt="" data-size="original">

***

### Прогрессивное масштабирование: <mark style="color:orange;">`-q <radii>`</mark>

Подобно случайному масштабированию, этот модификатор позволяет масштабировать размещения относительными значениями: например, 1 сохраняет исходный масштаб, 2 удваивает размер, а 0.5 уменьшает его вдвое.

Коэффициенты масштаба задаются как последовательность вдоль сплайна. Можно указать сколько угодно значений через запятую, а путь сплайна плавно интерполирует между всеми значениями.

Продвинутый совет: перед каждым значением можно указать позицию от 0 до 1, чтобы задать, в какой части сплайна должен быть достигнут определённый масштаб. `-q 0:1,0.8:3,1:1` означает начать и закончить с масштабом 1 (`0:1` & `1:1`), но задать «ключевой кадр» масштаба 3 на 80% пути сплайна (`0.8:3`). (Если позиции не заданы, выбираются равноудалённые позиции.)

> **Примеры**
>
> Пример команды: `//ezarray Clipboard `**`-q <radii>`**
>
> `//ezar Cl `**`-q 1`**
>
> (значение по умолчанию, масштабирование не применяется)
>
> <img src="../../.gitbook/assets/ArrayGap_example1.png" alt="" data-size="original">
>
> `//ezar Cl `**`-q 0.3,3`**
>
> (в начале пути размещения уменьшены в 0.3 раза и постепенно увеличиваются до тройного исходного размера к концу пути сплайна)
>
> <img src="../../.gitbook/assets/ArrayScaling_example2.png" alt="" data-size="original">
>
> `//ezar Cl `**`-q 1.5,0.5,5.0,2.0,0.2`**
>
> (дерево последовательно масштабируется через все заданные значения вдоль пути сплайна)
>
> <img src="../../.gitbook/assets/ArrayScaling_example3.png" alt="" data-size="original">
>
> `//ezar Cl `**`-q 1.5,0.5,5.0,2.0,0.2 -o 0.7,1.3`**
>
> (сочетание прогрессивного масштабирования -q со [случайным масштабированием](<placement-parameters(параметры размещения).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>) -o)
>
> <img src="../../.gitbook/assets/ArrayScaling_example4.png" alt="" data-size="original">

***

### Параметры пути: <mark style="color:orange;">`-p <kbParameters>`</mark>

Изменяет способ построения пути по входным точкам (выпуклого выделения). См. [#kochanek-bartel-parameters-p-less-than-kbparameters-greater-than](<../spline(сплайны)/common-parameters(общие параметры).md#kochanek-bartel-parameters-p-less-than-kbparameters-greater-than> "mention")

***

### Ориентация сплайна: <mark style="color:orange;">`-n <normalMode>`</mark>

Изменяет поведение режима ORTHOGONAL для аргументов `<primary>` и `<secondary>`. См. [#spline-normal-mode-n-less-than-normalmode-greater-than](<../spline(сплайны)/common-parameters(общие параметры).md#spline-normal-mode-n-less-than-normalmode-greater-than> "mention")

> **Примеры**
>
> Пример команды: `//ezarray Clipboard Orthogonal Constant`**`-n <normalMode>`**
>
> `//ezar Cl O C `**`-n CONSISTENT`**
>
> (значение по умолчанию)
>
> <img src="../../.gitbook/assets/OrthogonalAlignment_example1.png" alt="" data-size="original">
>
> `//ezar Cl O C `**`-n UPRIGHT`**
>
> (размещения теперь наклонены меньше)
>
> <img src="../../.gitbook/assets/OrthogonalAlignment_example2.png" alt="" data-size="original">

***

### Привязка размещений к поверхностям: <mark style="color:orange;">`-b`</mark>

По умолчанию позиции размещаются непосредственно вдоль пути. Этот флаг перемещает каждую позицию размещения к ближайшему блоку поверхности.

> **Пример**
>
> GIF со сравнением
>
> `//ezarray Clipboard` (размещения располагаются вдоль пути)
>
> `//ezarray Clipboard `**`-b`** (позиции размещений перемещены к ближайшему блоку поверхности)
>
> <img src="../../.gitbook/assets/ezgif.com-animated-gif-maker.gif" alt="" data-size="original">

{% hint style="info" %}
По умолчанию максимальная дальность поиска составляет 96 блоков. Максимальную дальность поиска можно изменить в конфигурации. Если в этом диапазоне не найден блок поверхности, вместо него будет использована исходная позиция.
{% endhint %}

***
