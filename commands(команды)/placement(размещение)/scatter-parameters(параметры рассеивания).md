# Параметры рассеивания

[`//ezscatter`](<README(размещение).md#overview>) и [`//ezbrush scatter`](<README(размещение).md#overview>) размещают несколько структур внутри региона. Позиции, выбираемые этими командами, можно настроить с помощью параметров на этой странице.

Сначала `scatter` извлекает из региона, заданного `-h <region>`, все блоки поверхности (все не-воздушные блоки, соприкасающиеся с воздухом). Поверхности, не соответствующие определённым условиям, можно отфильтровать с помощью `-d <directions>` и `-e <threshold>`, а также `-m <mask>`. На оставшихся поверхностях рассчитывается распределение позиций размещения согласно заданной плотности `-n <density>` и равномерности `-u <iterations>`, после чего размещаются структуры.

Если в регионе мало или совсем нет блоков поверхности, `//ezscatter` предупредит вас расширить выделение так, чтобы оно включало воздух.

***

### Регион рассеивания: <mark style="color:orange;">`-h <region>`</mark> <a href="#scatter-region-h" id="scatter-region-h"></a>

Определяет регион, внутри которого рассеиваются позиции размещения.

* По умолчанию:
  * Текущее выбранное выделение для `//ezscatter`
    * <mark style="color:blue;">`-h Active(UseOriginalPosition:true)`</mark>
  * либо кубоидный регион 40x40x40 вокруг позиции нажатия для `//ezbrush scatter`.
    * <mark style="color:blue;">`-h Box(Dimensions:"40,40,40")`</mark>

Доступные варианты:

* <mark style="color:orange;">**`Box`**</mark> (<mark style="color:orange;">**`B`**</mark>): Кубоидный регион. (Назван Box, чтобы иметь однобуквенное сокращение)
* <mark style="color:orange;">**`Ellipsoid`**</mark> (<mark style="color:orange;">**`E`**</mark>): Эллипсоидный регион
* <mark style="color:orange;">**`Cylinder`**</mark> (<mark style="color:orange;">**`C`**</mark>): Цилиндрический регион
  * Размеры первых трёх вариантов можно задать параметром <mark style="color:blue;">**`Dimensions`**</mark> (<mark style="color:blue;">**`D`**</mark>), например `Box(Dimensions:"60,30,60")` или `B(D:"60,30,60")`. По умолчанию — `"40,40,40"`.
* <mark style="color:orange;">**`Saved`**</mark> (<mark style="color:orange;">**`S`**</mark>): Выделение, сохранённое с помощью `//ezsel save`.
  * Требует задать параметр <mark style="color:blue;">**`Name`**</mark> (<mark style="color:blue;">**`N`**</mark>), выбрав одно из сохранённых выделений.
* <mark style="color:orange;">**`Active`**</mark> (<mark style="color:orange;">**`A`**</mark>): Текущее выбранное выделение.
  * В отличие от первых трёх вариантов региона, последние два имеют собственную позицию в мире. Можно переопределить её, переместив регион к игроку (`//ezsc`) или к позиции нажатия (`//ezbr sc`), либо использовать исходную позицию с помощью параметра <mark style="color:blue;">**`UseOriginalPosition`**</mark> (<mark style="color:blue;">**`P`**</mark>).\
    Значение аргумента региона по умолчанию для `//ezsc` фактически равно `-h Active(UseOriginalPosition:true)`. Если установить false, команда выполняется с регионом, смещённым к позиции игрока.
* По умолчанию центр региона располагается в целевой позиции. С помощью параметра <mark style="color:blue;">**`Offset`**</mark> (<mark style="color:blue;">**`O`**</mark>) можно задать смещение относительно неё. По умолчанию — `(0,0,0)`.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

Пример команды: `//ezbrush scatter Clipboard`` `**`-h <region>`**

GIF, последовательно показывающий следующие варианты при одном использовании кисти в одной и той же позиции:

* <mark style="color:orange;">`-h Box`</mark>
* <mark style="color:orange;">`-h Cylinder`</mark>
* <mark style="color:orange;">`-h Saved(Name:$triangle)`</mark>
* <mark style="color:orange;">`-h Saved(Name:$triangle,Offset:(0,0,10))`</mark>

<img src="../../.gitbook/assets/ScatterRegion_example1.gif" alt="" data-size="original">

Где `$triangle` — обычное сохранённое через //ezsel полигональное выделение из 3 точек.

Для наглядности выделение показано розовой шерстью (с помощью [флага -l](<scatter-parameters(параметры рассеивания).md#mask-cover-pattern-l>)).

</details>

***

### Фильтр направления: <mark style="color:orange;">`-d <directions>`</mark> и <mark style="color:orange;">`-e <threshold>`</mark> <a href="#directional-filter-d-e" id="directional-filter-d-e"></a>

Позволяет отфильтровывать позиции размещения на поверхностях, направленных в определённые стороны.

Параметр `-d <directions>` задаёт список сторон света (up, down, north, east, south, west), в которые должна быть направлена поверхность, на которой находится позиция размещения. Если позиция не удовлетворяет условию, структура в ней не размещается.

Параметр `-e <threshold>` определяет, насколько нормаль поверхности в позиции размещения должна совпадать с одним из направлений из `-d`. Чем выше значение, тем строже фильтр.

По умолчанию `-d` — пустой список (ничего).

По умолчанию `-e` — 0.5. Ожидаемый диапазон значений: от -1 до 1.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard S C`` `**`-d <directions>`** **`-e <threshold>`**

**`-d west,up`** **`-e 0.5`** (точки рассеивания должны находиться на поверхности, направленной либо на запад, либо вверх.)

<img src="../../.gitbook/assets/ScatterDirectionalFilter_example.png" alt="" data-size="original">

**`-d up`** **`-e <threshold>`** (точки рассеивания должны находиться на поверхности, направленной примерно вверх)

* начинается с **`-e -1.0`** (самый слабый порог фильтра, размещаются все формы)
* приостанавливается на **`-e 0.0`** (отфильтровывается половина всех направлений)
* и заканчивается на **`-e 1.0`** (самый строгий порог фильтра, формы больше не размещаются).

<img src="../../.gitbook/assets/ScatterDirectionalFilter_demo.gif" alt="" data-size="original">

</details>

***

### Фильтр маски: <mark style="color:orange;">`-m <mask>`</mark> <a href="#mask-filter-m" id="mask-filter-m"></a>

Позволяет отфильтровывать позиции размещения, не соответствующие маске `-m <mask>`. Чтобы структура была размещена, позиция должна удовлетворять маске.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard S C`` `**`-m <mask>`** (в буфере обмена находится стандартное ванильное дерево дуба)

Используются следующие маски:

* **`-m red`** (выбираются только позиции на блоках красной шерсти)
* **`-m !red`** (выбираются позиции на любых блоках, кроме красной шерсти)
* **`-m =y>95`** (выбираются только позиции выше y>95)

<img src="../../.gitbook/assets/ScatterMaskFilter_demo.gif" alt="" data-size="original">

</details>

***

### Плотность: <mark style="color:orange;">`-n <density>`</mark> <a href="#density-n" id="density-n"></a>

Определяет количество размещений через процент плотности.

Значение плотности задаётся в процентах. Оно определяет, на каком проценте блоков поверхности будет размещена структура. В частности, процент рассчитывается для позиций _после_ применения фильтра направления и фильтра маски.

Если совсем точно: пусть _N_ — количество оставшихся блоков поверхности (например, результат `//count [!air]&[~air]`, если ни один фильтр не используется), тогда итоговое количество размещённых структур равно _N \* density / 100_.

{% hint style="info" %}
Знак процента "%" необязателен. `0.5` интерпретируется как `0.5%`.
{% endhint %}

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

**`//ezsc Clipboard C C -n <density>`** (в буфере обмена находится стандартное ванильное дерево дуба)

**`-n 2%`** (по умолчанию) или **`-n 2`** (`%` необязателен):

<img src="../../.gitbook/assets/ScatterDensity_example1.png" alt="" data-size="original">

**`-n 0.5%`**

<img src="../../.gitbook/assets/ScatterDensity_example2.png" alt="" data-size="original">

**`-n 5%`**

<img src="../../.gitbook/assets/ScatterDensity_example3.png" alt="" data-size="original">

</details>

<details>

<summary>Примечание при использовании <code>-d</code> или <code>-m</code>:</summary>

Плотность определяет процент _**оставшихся**_ блоков поверхности, на которых выполняется размещение.

Например, если фильтр маски ограничивает размещение определённым блоком, который редко встречается в выделении, как в следующем регионе с `-m sea_lantern`,

<img src="../../.gitbook/assets/ScatterDensityHint_example1.png" alt="" data-size="original">

Тогда `-n 2%`, плотность по умолчанию, означает, что из всех блоков sea\_lantern (соприкасающихся с воздухом) только 2% выбираются как позиции размещения. Поэтому результат `//ezsc Clipboard -m sea_lantern` будет таким:

<img src="../../.gitbook/assets/ScatterDensityHint_example2.png" alt="" data-size="original">

В подобных случаях, когда структура должна размещаться на каждом экземпляре определённого блока, следует использовать `-n 100%`. В нашем примере `//ezsc Clipboard -m sea_lantern -n 100%` даст следующий результат:

<img src="../../.gitbook/assets/ScatterDensityHint_example3.png" alt="" data-size="original">

</details>

***

### Сид распределения: <mark style="color:orange;">`-i <seed>`</mark> <a href="#distribution-seed-i" id="distribution-seed-i"></a>

Задаёт сид генератора случайных чисел, который выбирает исходные случайные позиции размещения.

По умолчанию — `-1` (случайный сид), поэтому при каждом выполнении команды scatter позиции размещения отличаются.

***

### Равномерность: <mark style="color:orange;">`-u <iterations>`</mark> <a href="#uniformity-u" id="uniformity-u"></a>

Определяет, насколько равномерно распределены все позиции размещения. Ожидается положительное целое число, включая 0.

По умолчанию — `15`.

Алгоритм равномерности начинает с полностью случайных позиций размещения, а затем итеративно отталкивает все позиции друг от друга. Этот параметр задаёт количество итераций отталкивания. Таким образом, 0 означает полностью случайные позиции внутри региона.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard C C`` `**`-u <iterations>`** (в буфере обмена находится стандартное ванильное дерево дуба)

* `-u 0` (полностью случайное распределение)
* `-u 2` (слегка равномерное распределение)
* `-u 20` (очень равномерное распределение)

GIF начинается с **`-u 0`** и заканчивается на **`-u 20`**:

<img src="../../.gitbook/assets/ScatterUniformity_demo.gif" alt="" data-size="original">

</details>

***

### Блок покрытия маски: <mark style="color:orange;">`-l <pattern>`</mark> <a href="#mask-cover-pattern-l" id="mask-cover-pattern-l"></a>

После размещения всех структур заменяет указанным блоком все незатронутые блоки поверхности внутри региона, соответствующие [фильтру маски (`-m`)](<scatter-parameters(параметры рассеивания).md#mask-filter-m>). (Чтобы флаг работал, должен быть задан `-m`.)

Это узкоспециализированная опция для случаев, когда scatter несколько раз применяется к соседним регионам, но вы не хотите размещать структуры там, где scatter уже выполнялся. С этим флагом можно (временно, в рамках рабочего процесса) заменить все блоки поверхности региона указанным блоком, чтобы последующие операции scatter, перекрывающие уже обработанные регионы, не размещали там структуры, поскольку поверхность уже «покрыта».

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezbrush scatter Clipboard -m clay`

Использование ezbrush scatter **без** флага `-l` создаёт чрезмерно плотное размещение там, где области нажатий перекрываются, что может быть нежелательно.

<img src="../../.gitbook/assets/ScatterMaskCoverBlock_example1.gif" alt="" data-size="original">

`//ezbrush scatter Clipboard -m clay -l pink`

Использование ezbrush scatter **с** `-l pink`, где розовая шерсть в данном случае — просто произвольный блок, покрывает затронутые области так, что вместе с фильтром маски `-m clay` последующие нажатия кистью не размещают там новые формы даже при перекрытии регионов.

<img src="../../.gitbook/assets/ScatterMaskCoverBlock_example2.gif" alt="" data-size="original">

</details>

***

### Обрезка за пределами выделения: <mark style="color:orange;">`-t`</mark> <a href="#trim-outside-selection-t" id="trim-outside-selection-t"></a>

По умолчанию `scatter` определяет позиции размещения внутри текущего выбранного региона, но может размещать блоки за его пределами, если позиция находится у границы региона. Флаг `-t` обрезает такие блоки, не позволяя им размещаться.

Включение этого флага примерно соответствует запуску команды с `//gmask #region` (по крайней мере для `//ezscatter`).

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

Если это наш выбранный регион:

<img src="../../.gitbook/assets/ScatterTrimFlag_example1.png" alt="" data-size="original">

Тогда выполнение команды ezsc без флага может привести к размещению блоков за пределами региона. Регионом ограничиваются только позиции размещения/начала структуры.

Без флага `-t`:

`//ezsc Cl C C -s 15,21,15 -n 0.5%`

<img src="../../.gitbook/assets/ScatterTrimFlag_example2.png" alt="" data-size="original">

С флагом `-t`:

`//ezsc Cl C C -s 15,21,15 -n 0.5%`` `**`-t`**

<img src="../../.gitbook/assets/ScatterTrimFlag_example3.png" alt="" data-size="original">

</details>

***
