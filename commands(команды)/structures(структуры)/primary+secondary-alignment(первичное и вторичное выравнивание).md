# Первичное+вторичное выравнивание

Выравнивание определяет ориентацию, с которой размещается структура.

## Объяснение

У каждой структуры есть собственное направление «вверх» и собственное направление «вперёд». По умолчанию структуры размещаются так, чтобы направление вверх смотрело вверх (+y), а направление вперёд — вперёд (+x).

Главное здесь то, что теперь можно управлять размещением структуры, задавая, куда должны быть направлены её «вверх» и «вперёд».

Пользователь задаёт выравнивание с помощью двух направлений:

{% hint style="info" %}
Направление `<primary>` определяет направление +y размещения.

Направление `<secondary>` вместе с primary определяет направление +x размещения.

Примечание: primary и secondary не могут быть одним и тем же направлением.
{% endhint %}

<details>

<summary>Более подробное объяснение на примерах:</summary>

Предположим, у нас есть постройка, которую нужно разместить, например, находящаяся в текущем буфере обмена WorldEdit.

<img src="../../.gitbook/assets/AlignmentGuide_example1.png" alt="" data-size="original">

Для ориентира: красный луч направлен по положительной оси X (восток), синий — по положительной оси Z (юг), а зелёный — по положительной оси Y (вверх).

Теперь мы хотим разместить её в разных ориентациях с помощью любой команды структур ezEdits. Для этого можно задать направления `<primary>` и `<secondary>`. Рассмотрим несколько примеров таких значений и разберёмся, что происходит:

Зададим `<primary>` как `up`, а `<secondary>` как `east` (для этого используется режим [Constant](<primary+secondary-alignment(первичное и вторичное выравнивание).md#constant>)). (Эти направления используются по умолчанию):

<img src="../../.gitbook/assets/AlignmentGuide_example1.png" alt="" data-size="original">

Наша форма вставляется точно в той же ориентации, в которой была скопирована. Верх остаётся сверху, правая сторона — справа и так далее.

Теперь рассмотрим следующие три примера:

1. **`<primary>`** задан как **`south`**, а `<secondary>` остаётся `east`:

<img src="../../.gitbook/assets/AlignmentGuide_example2.png" alt="" data-size="original">

Обратите внимание: то, что при копировании было направлено _«вверх»_ — в нашем случае зелёный луч — теперь смотрит в направлении, заданном для primary: _на юг_. При этом то, что изначально было направлено _на восток_, по-прежнему направлено _на восток_. Синий луч в результате этого поворота на 90° направлен вниз.

2. **`<primary>`** задан вектором **`(0,1,1)`**, то есть направлением «по диагонали» вверх и на юг, а `<secondary>` — `east`:

<img src="../../.gitbook/assets/AlignmentGuide_example3.png" alt="" data-size="original">

И снова то, что при копировании было направлено _«вверх»_ — зелёный луч — смотрит в заданное для primary направление: _по диагонали вверх и на юг_.

3. **`<primary>`** задан вектором **`(1,1,0)`**, то есть направлением по диагонали вверх и **на восток**, а `<secondary>` задан как `east`:

<img src="../../.gitbook/assets/AlignmentGuide_example4.png" alt="" data-size="original">

Зелёный луч правильно направлен вдоль primary — по диагонали вверх и на восток. То, что при //copy было направлено _вверх_, всегда выравнивается по направлению, указанному в primary!

Но теперь, хотя secondary задан как _east_, красный луч уже не направлен строго на восток (он идёт по диагонали вниз и на восток). Это ожидаемое поведение.

Представьте, если бы он был направлен строго на восток: тогда угол между зелёным и красным лучами стал бы 45° вместо исходных 90°. Структура оказалась бы деформированной/изогнутой/скошенной.

Поэтому реализовано следующее: направление +y структуры выравнивается по заданному primary, а направление +x не выравнивается напрямую по secondary — вместо этого выбирается направление, максимально похожее на secondary, но при этом перпендикулярное primary.

Таким образом, если primary и secondary не идеально перпендикулярны, как в примере выше, secondary заменяется наиболее похожим, но всё ещё перпендикулярным вектором!

Для наглядности вот небольшой GIF, показывающий оставшиеся возможные перпендикулярные направления secondary при фиксированном primary:

<img src="../../.gitbook/assets/AlignmentGuide_example5.gif" alt="" data-size="original">

И последний пример:

**`<primary>`** задан вектором **`(-1,2,-1)`**, то есть направлением вверх и на северо-запад, а **`<secondary>`** задан как **`west`**:

<img src="../../.gitbook/assets/AlignmentGuide_example6.png" alt="" data-size="original">

Как видно, зелёный луч — то, что изначально было направлено вверх при копировании постройки — теперь направлен в указанное `northwest+2*up`, а красный луч — то, что изначально было направлено на восток — смотрит настолько на `west`, насколько возможно, оставаясь перпендикулярным primary.

Всё это работает независимо от содержимого текущего буфера обмена. Вот другая структура в исходной ориентации, а затем её размещение с таким же выравниванием, как в предыдущем примере.

<img src="../../.gitbook/assets/AlignmentGuide_example7.png" alt="" data-size="original"> <img src="../../.gitbook/assets/AlignmentGuide_example8.png" alt="" data-size="original">

Понимаете, почему primary `(-1,2-1)` и secondary `west` приводят именно к такой ориентации листа?

***

Кстати, использовалась команда

`//ezbrush place Clipboard Constant(Direction:(-1,2,-1)) Constant(Direction:west)`

или, если вам нравятся сокращения,

`//ezbr pl Cl C(D:(-1,2,-1)) C(D:west)`

С этой системой primary + secondary можно быстро и удобно задавать нужную трёхмерную ориентацию каждого размещения структуры в любой ситуации.

</details>

## Обзор

Primary и secondary могут быть заданы одним из следующих способов:

<table data-view="cards" data-full-width="false"><thead><tr><th>Название</th><th>Сокращение</th><th>Описание</th></tr></thead><tbody><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#constant"><strong><code>Constant</code></strong></a></td><td><strong><code>C</code></strong></td><td>Явно задаёт постоянное направление для всех размещений.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#random"><strong><code>Random</code></strong></a></td><td><strong><code>R</code></strong></td><td>Случайное направление для каждого размещения.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#noise"><strong><code>Noise</code></strong></a></td><td><strong><code>N</code></strong></td><td>Направление на основе результата функции шума в позиции размещения.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#aim"><strong><code>Aim</code></strong></a></td><td><strong><code>A</code></strong></td><td>Направление взгляда игрока.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#playerrelative"><strong><code>PlayerRelative</code></strong></a></td><td><strong><code>P</code></strong></td><td>Направление от позиции размещения к текущей позиции игрока.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#surfacenormal"><strong><code>SurfaceNormal</code></strong></a></td><td><strong><code>S</code></strong></td><td>Приблизительная нормаль поверхности в области позиции размещения.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#viewdiff"><strong><code>ViewDiff</code></strong></a></td><td><strong><code>V</code></strong></td><td>Задаёт направление двумя нажатиями. Только для кистей.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#tangential"><strong><code>Tangential</code></strong></a></td><td><strong><code>T</code></strong></td><td>Направление по касательной к пути. Только для массивов.</td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#orthogonal"><strong><code>Orthogonal</code></strong></a></td><td><strong><code>O</code></strong></td><td>Направление, ортогональное пути. Только для массивов.</td></tr></tbody></table>

## Настройки

***

### Constant

Явно задаёт постоянное направление для всех размещений.

Синтаксис: <mark style="color:orange;">**`Constant`**</mark> или <mark style="color:orange;">**`Constant(Direction:<direction>)`**</mark>

Сокращение: <mark style="color:orange;">**`C`**</mark> или <mark style="color:orange;">**`C(D:<direction>)`**</mark>

Если `<direction>` не указано:

* направление по умолчанию — **+y**, если задаётся `<primary>`.
* направление по умолчанию — **+x**, если задаётся `<secondary>`.

Направление можно задать разными способами: осями, сторонами света, векторной записью или направлениями относительно игрока — forward, left, right и т. д. Совет: направления также можно складывать простыми арифметическими операторами, например `east-z+(0,0.5,0)`. Ещё один совет: добавьте `=` в конец, чтобы выражение направления вычислялось прямо во время ввода.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard C(D:(0,2,0)) C(D:east)`

<img src="../../.gitbook/assets/ConstantAlignment_example1.png" alt="" data-size="original">

`//ezsc Clipboard C(D:(-1,2,-1)) C(D:east)`

<img src="../../.gitbook/assets/ConstantAlignment_example2.png" alt="" data-size="original">

`//ezsc Clipboard C(D:(-1,2,-1)) C(D:-aim)`

<img src="../../.gitbook/assets/ConstantAlignment_example3.png" alt="" data-size="original">

</details>

***

### Random

Случайное направление для каждого размещения.

Синтаксис: <mark style="color:orange;">**`Random`**</mark>

Сокращение: <mark style="color:orange;">**`R`**</mark>

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard Constant Random`

* Только `<secondary>` установлен в Random, primary по-прежнему направлен вверх
* Обратите внимание: направление вверх нашей структуры (зелёный луч) остаётся направленным вверх (primary задан вверх), но каждое размещение случайно повёрнуто вокруг primary (в данном случае оси y), поскольку secondary задан как Random.

<img src="../../.gitbook/assets/RandomAlignment_demo1.png" alt="" data-size="original">

`//ezsc Clipboard Random Constant`

* Только `<primary>` установлен в Random, secondary по-прежнему направлен на восток.
* Для лучшей видимости ландшафт заменён стеклом.
* Обратите внимание: зелёный луч теперь направлен во всевозможные стороны, но красный луч у всех размещений примерно направлен на восток.

<img src="../../.gitbook/assets/RandomAlignment_demo2.png" alt="" data-size="original">

`//ezsc Clipboard Random Random`

* Оба направления установлены в Random

<img src="../../.gitbook/assets/RandomAlignment_demo3.png" alt="" data-size="original">

</details>

***

### Noise

Направление на основе результата функции шума в позиции размещения.

Синтаксис: <mark style="color:orange;">**`Noise`**</mark> или <mark style="color:orange;">**`Noise(Noise:<noise>)`**</mark>

Сокращение: <mark style="color:orange;">**`N`**</mark> или <mark style="color:orange;">**`N(N:<noise>)`**</mark>

По умолчанию `<noise>` — `Perlin(Freq:0.01)`.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard Constant Noise`

* Скриншот сверху
* `<primary>` по-прежнему направлен вверх, а только `<secondary>` установлен в Noise.
* Шум Noise по умолчанию — Perlin Noise.

<img src="../../.gitbook/assets/NoiseAlignment_example2.png" alt="" data-size="original">

`//ezsc Clipboard Constant Noise(N:Vor(Freq:0.02,DistReturn:cell))`

* Тот же случай, что выше, но с использованием [клеточного шума](https://en.wikipedia.org/wiki/Voronoi_diagram#/media/File:Coloured_Voronoi_3D_slice.svg).
* Видно, что у каждой ячейки своё случайное направление.

<img src="../../.gitbook/assets/NoiseAlignment_example1.png" alt="" data-size="original">

</details>

***

### Aim

Направление взгляда игрока.

Синтаксис: <mark style="color:orange;">**`Aim`**</mark>

Сокращение: <mark style="color:orange;">**`A`**</mark>

Примечание: для кистей `Constant(Direction:aim)` использует направление взгляда игрока в момент привязки кисти, а `Aim` — текущее направление взгляда при каждом использовании кисти.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard Aim Constant`

* Если установить `<primary>` в `Aim`, направление вверх нашей структуры — зелёный луч в примере — выровняется по текущему направлению взгляда игрока.
* Для ориентира на изображении показана модель моего игрока. Именно оттуда я выполнял команду. _Направление взгляда визуализируется в F3+B тонкой синей линией_

<img src="../../.gitbook/assets/AimAlignment_demo1.png" alt="" data-size="original"><img src="../../.gitbook/assets/AimAlignment_demo2.png" alt="" data-size="original">

</details>

***

### PlayerRelative

Направление от позиции размещения к текущей позиции игрока.

Синтаксис: <mark style="color:orange;">**`PlayerRelative`**</mark>

Сокращение: <mark style="color:orange;">**`P`**</mark>

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard PlayerRelative Constant`

* Если установить `<primary>` в `PlayerRelative`, каждая структура размещается так, чтобы её направление вверх было направлено к текущей позиции игрока.
* Если присмотреться, на изображениях видна модель моего игрока. Именно оттуда я выполнял команду.

<img src="../../.gitbook/assets/PlayerRelative_demo1.png" alt="" data-size="original"><img src="../../.gitbook/assets/PlayerRelative_demo2.png" alt="" data-size="original">

`//ezbr place Shape(S:Cone,P:diamond_block) PlayerRelative Constant -s 12,36,12`

<img src="../../.gitbook/assets/PlayerRelative_demo3.gif" alt="" data-size="original">

</details>

***

### SurfaceNormal

Приблизительная нормаль поверхности в области позиции размещения.

Синтаксис: <mark style="color:orange;">**`SurfaceNormal`**</mark>

Сокращение: <mark style="color:orange;">**`S`**</mark>

Под [нормалью](https://en.wikipedia.org/wiki/Normal_\(geometry\)) здесь понимается направление, перпендикулярное рассматриваемой поверхности.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezbr place Shape(P:57,S:Cone) SurfaceNormal Constant -s 12,36,12`

Можно увидеть, как внутриигровой визуализатор выравнивания динамически меняет ориентацию в зависимости от того, на какую часть поверхности вы смотрите, держа кисть.

<img src="../../.gitbook/assets/SurfaceNormal_demo1.gif" alt="" data-size="original">

</details>

***

### ViewDiff

Задаёт направление двумя нажатиями. Только для кистей.

Синтаксис: <mark style="color:orange;">**`ViewDiff`**</mark>

Сокращение: <mark style="color:orange;">**`V`**</mark>

Каждое размещение требует правого и левого нажатия. Первое нажатие правой кнопкой задаёт позицию размещения на целевом блоке. Затем нажатие левой кнопкой в другом месте задаёт направление: от позиции первого (правого) нажатия к позиции второго (левого).

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezbr place Clipboard SurfaceNormal ViewDiff`

Здесь primary установлен в SurfaceNormal, а secondary управляется вторым нажатием через режим ViewDiff. Обратите внимание на руку игрока: правые и левые нажатия чередуются. Правое нажатие задаёт позицию размещения, левое — направление ViewDiff. Внутриигровой визуализатор выравнивания динамически обновляется в зависимости от движения и действий игрока.

<img src="../../.gitbook/assets/output.gif" alt="" data-size="original">

`//ezbr place Shape(S:Torus(Thickness:0.4),P:57) PlayerRelative ViewDiff -s 20,20,30 -k x -c 90`

Для этой формы тора понадобилось немного больше параметров, поэтому пример получился длиннее обычного. Важно заметить, что primary установлен в PlayerRelative — верх тора всегда обращён к игроку, а secondary установлен в ViewDiff — окончательная ориентация определяется вторым нажатием. После каждого правого нажатия я поочерёдно нажимаю левой кнопкой сверху и слева/справа от позиции размещения, создавая связанную цепь.

<img src="../../.gitbook/assets/output (1).gif" alt="" data-size="original">

</details>

***

### Tangential

Направление по касательной к пути. Только для массивов.

Синтаксис: <mark style="color:orange;">**`Tangential`**</mark>

Сокращение: <mark style="color:orange;">**`T`**</mark>

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezarray Clipboard Tangential Constant -g 11 -o 2`

Направление _Tangential_ направлено по касательной к пути сплайна в позиции размещения. Если установить primary в _Tangential_, верх формы будет направлен вдоль сплайна, как здесь.

<img src="../../.gitbook/assets/TangentialAlignment_example1.png" alt="" data-size="original">

</details>

***

### Orthogonal

Направление, ортогональное пути. Только для массивов.

Синтаксис: <mark style="color:orange;">**`Orthogonal`**</mark> или <mark style="color:orange;">**`Orthogonal(Angle:<angle>)`**</mark>

Сокращение: <mark style="color:orange;">**`O`**</mark> или <mark style="color:orange;">**`O(A:<angle>)`**</mark>

Угол в градусах задаёт начальное ортогональное направление: 0° и 360° направлены вверх, 90° и 270° — влево и вправо, а 180° — вниз (по крайней мере в начале сплайна. Дальше направление может закручиваться, если режим нормали установлен в CONSISTENT, что является значением по умолчанию).

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezarray Clipboard Orthogonal Constant`

Направление _Orthogonal_ перпендикулярно пути сплайна в позиции размещения. Если установить primary в _Orthogonal_, верх формы будет направлен перпендикулярно пути сплайна, как здесь.

<img src="../../.gitbook/assets/OrthogonalAlignment_example1.png" alt="" data-size="original">

Вот GIF, показывающий изменение параметра `<angle>`:

<img src="../../.gitbook/assets/StructuresAlignmentsOrthogonal_example.gif" alt="" data-size="original">

`//ezarray Clipboard Orthogonal Constant -n HORIZONTAL`

[Флаг -n](<array-parameters(параметры массива).md#spline-orientation-n-less-than-normalmode-greater-than>) напрямую влияет на ортогональное направление.

<img src="../../.gitbook/assets/OrthogonalAlignment_example2.png" alt="" data-size="original">

</details>

***

## Параметры

Следующие флаги изменяют способ вычисления выравнивания.

***

### Привязка к определённым направлениям: <mark style="color:orange;">`[-j <snapDirections>]`</mark>

Этот параметр позволяет ограничить выбранное направление выравнивания указанным набором. Например, привязать его только к основным направлениям, то есть к поворотам на 90°.

Доступные варианты:

* <mark style="color:orange;">**`MULTIPLES_90`**</mark>
  * Разрешает только углы, кратные 90°, то есть все направления вдоль осей.
* <mark style="color:orange;">**`MULTIPLES_45`**</mark>
  * Разрешает только углы, кратные 45°, то есть направления вдоль осей И все точные диагонали.
* <mark style="color:orange;">**`MULTIPLES_22_5`**</mark>
  * Разрешает только углы, кратные 22.5°.
* <mark style="color:orange;">**`MULTIPLES_15`**</mark>
  * Разрешает только углы, кратные 15°.
* <mark style="color:orange;">**`DIAGONALS_1_1`**</mark>
  * Разрешает только направления вдоль осей и точные диагонали «1:1».
* <mark style="color:orange;">**`DIAGONALS_2_1`**</mark>
  * Разрешает направления <mark style="color:orange;">`DIAGONALS_1_1`</mark> и все диагонали «2:1».
* <mark style="color:orange;">**`DIAGONALS_3_1`**</mark>
  * Разрешает направления <mark style="color:orange;">`DIAGONALS_2_1`</mark> и все диагонали «3:1».
* <mark style="color:orange;">**`DIAGONALS_4_1`**</mark>
  * Разрешает направления <mark style="color:orange;">`DIAGONALS_3_1`</mark> и все диагонали «4:1».
* <mark style="color:orange;">**`DIAGONALS_5_1`**</mark>
  * Разрешает направления <mark style="color:orange;">`DIAGONALS_4_1`</mark> и все диагонали «5:1».

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezbrush Cl Constant ViewDiff -j MULTIPLES_45`

<img src="../../.gitbook/assets/AlignmentSnapToAngles_example.gif" alt="" data-size="original">

</details>

***

### Коррекция secondary: <mark style="color:orange;">\[-x]</mark>

В системе primary+secondary размещение завершается ошибкой, если оба вектора коллинеарны (то есть лежат на одной прямой).

При включении этого флага ezEdits пытается обойти такую ситуацию, слегка изменяя направление secondary.
