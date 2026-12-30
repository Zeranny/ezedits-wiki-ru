# Первичное+вторичное выравнивание

Два направления выравнивания определяют _ориентацию_, с которой размещается структура.

## Объяснение

У каждой структуры есть собственное направление «вверх» и собственное направление «вперёд». По умолчанию структуры размещаются так, чтобы направление вверх смотрело вверх (+y), а направление вперёд — вперёд (+x).

Главное здесь то, что теперь можно управлять размещением структуры, задавая, куда должны быть направлены её «вверх» и «вперёд».

Пользователь задаёт выравнивание с помощью двух направлений:

{% hint style="info" %}
Направление `<primary>` _определяет_ направление +y размещения.

Направление `<secondary>` _задаёт_ направление +x размещения. Из всех направлений, перпендикулярных primary, выбирается то направление +x, которое наиболее близко к указанному secondary.

Примечание: primary и secondary не могут быть одним и тем же направлением.
{% endhint %}

<details>

<summary><mark style="color:blue;">Более подробное объяснение на примерах:</mark></summary>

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

<img src="../../.gitbook/assets/AlignmentGuide_example7.png" alt="" data-size="original"><img src="../../.gitbook/assets/AlignmentGuide_example8.png" alt="" data-size="original">

Понимаете, почему primary `(-1,2-1)` и secondary `west` приводят именно к такой ориентации листа?

***

Кстати, использовалась команда

`//ezbrush place Clipboard Constant(Direction:(-1,2,-1)) Constant(Direction:west)`

или, если вам нравятся сокращения,

`//ezbr pl Cl C(D:(-1,2,-1)) C(D:west)`

С этой системой primary + secondary можно быстро и удобно задавать нужную трёхмерную ориентацию каждого размещения структуры в любой ситуации.

</details>

***

## Обзор

Primary и secondary могут быть заданы одним из следующих способов:

<table data-view="cards" data-full-width="false"><thead><tr><th>Название</th><th>Сокращение</th><th>Описание</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#constant"><strong><code>Constant</code></strong></a></td><td><strong><code>C</code></strong></td><td>Явно задаёт постоянное направление для всех размещений.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#constant">#constant</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#random"><strong><code>Random</code></strong></a></td><td><strong><code>R</code></strong></td><td>Случайное направление для каждого размещения.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#random">#random</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#noise"><strong><code>Noise</code></strong></a></td><td><strong><code>N</code></strong></td><td>Направление на основе результата функции шума в позиции размещения.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#noise">#noise</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#aim"><strong><code>Aim</code></strong></a></td><td><strong><code>A</code></strong></td><td>Направление взгляда игрока.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#aim">#aim</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#upward"><strong><code>Upward</code></strong></a></td><td><strong><code>U</code></strong></td><td>Наиболее направленное вверх направление, перпендикулярное взгляду.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#upward">#upward</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#playerrelative"><strong><code>PlayerRelative</code></strong></a></td><td><strong><code>P</code></strong></td><td>Направление от позиции размещения к текущей позиции игрока.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#playerrelative">#playerrelative</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#surfacenormal"><strong><code>SurfaceNormal</code></strong></a></td><td><strong><code>S</code></strong></td><td>Приблизительная нормаль поверхности в области позиции размещения.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#surfacenormal">#surfacenormal</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#viewdiff"><strong><code>ViewDiff</code></strong></a></td><td><strong><code>V</code></strong></td><td>Задаёт направление двумя нажатиями. Только для кистей.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#viewdiff">#viewdiff</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#expression"><strong><code>Expression</code></strong></a></td><td><strong><code>E</code></strong></td><td>Задаёт направление через выражение для каждой позиции размещения.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#expression">#expression</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#tangential"><strong><code>Tangential</code></strong></a></td><td><strong><code>T</code></strong></td><td>Направление по касательной к пути. Только для массивов.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#tangential">#tangential</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#orthogonal"><strong><code>Orthogonal</code></strong></a></td><td><strong><code>O</code></strong></td><td>Направление, ортогональное пути. Только для массивов.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#orthogonal">#orthogonal</a></td></tr><tr><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#mixed"><strong>Смешанный</strong></a></td><td>-</td><td>Смешивает и комбинирует любые другие режимы выравнивания с помощью взвешенного списка.</td><td><a href="primary+secondary-alignment(первичное и вторичное выравнивание).md#mixed">#mixed</a></td></tr></tbody></table>

***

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

Здесь только `<secondary>` установлен в Random, а primary по-прежнему направлен вверх. Обратите внимание, что направление «вверх» нашей структуры (зелёный луч) остаётся направленным вверх (primary = up), но каждое размещение случайно поворачивается вокруг primary (в данном случае оси Y), поскольку secondary случайный.

<img src="../../.gitbook/assets/RandomAlignment_demo1.png" alt="" data-size="original">

`//ezsc Clipboard Random Constant`

Здесь только `<primary>` установлен в Random, а secondary по-прежнему направлен на восток. Ландшафт заменён стеклом для лучшей видимости. Зелёный луч теперь направлен в самые разные стороны, но красный луч у всех размещений приблизительно смотрит на восток.

<img src="../../.gitbook/assets/RandomAlignment_demo2.png" alt="" data-size="original">

`//ezsc Clipboard Random Random`

Если установить оба направления в Random, получится настоящий случайный хаос.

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

Если установить `<primary>` в `Aim`, направление «вверх» структуры — зелёный луч в нашем примере — выровняется по текущему направлению взгляда игрока.

Для ориентира на изображении показана модель моего игрока. Именно туда я смотрел при выполнении команды. _Направление взгляда отображается в F3+B тонкой синей линией_

<img src="../../.gitbook/assets/AimAlignment_demo1.png" alt="" data-size="original"><img src="../../.gitbook/assets/AimAlignment_demo2.png" alt="" data-size="original">

</details>

***

### Upward

Наиболее направленное вверх направление, перпендикулярное вашему взгляду.

Синтаксис: <mark style="color:orange;">**`Upward`**</mark>

Сокращение: <mark style="color:orange;">**`U`**</mark>

<details>

<summary><mark style="color:blue;">Схема</mark></summary>

<img src="../../.gitbook/assets/Alignments_aimVSupward.png" alt="" data-size="original">

</details>

***

### PlayerRelative

Направление от позиции размещения к текущей позиции игрока.

Синтаксис: <mark style="color:orange;">**`PlayerRelative`**</mark>

Сокращение: <mark style="color:orange;">**`P`**</mark>

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Clipboard PlayerRelative Constant`

Если установить `<primary>` в `PlayerRelative`, каждая структура будет размещена так, чтобы её направление «вверх» смотрело на позицию игрока.

Если присмотреться, на изображениях видна модель моего игрока. Именно там я находился при выполнении команды.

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

### Expression

Задаёт направление через выражение для каждой позиции размещения.

Синтаксис: <mark style="color:orange;">**`Expression(Expression:=<expression>,Space:<space>)`**</mark>

Сокращение: <mark style="color:orange;">**`E(E:=<expression>,S:<space>)`**</mark>

Обязательные аргументы:

* <mark style="color:orange;">**`Expression`**</mark> **(**<mark style="color:orange;">**`E`**</mark>**)**: Выражение, задающее трёхмерный вектор для каждой позиции в пространстве.
  * Входные переменные: <mark style="color:blue;">`x`</mark>, <mark style="color:blue;">`y`</mark>, <mark style="color:blue;">`z`</mark>.
  * Выходные переменные: <mark style="color:blue;">`rx`</mark>, <mark style="color:blue;">`ry`</mark>, <mark style="color:blue;">`rz`</mark>.
  * Для каждого размещения выражение вычисляется с соответствующей позицией размещения, а результат используется для выравнивания.

Необязательные аргументы:

* <mark style="color:blue;">**`Space`**</mark>**&#x20;(**<mark style="color:blue;">**`S`**</mark>**)**: Определяет область значений входных переменных.
  * По умолчанию <mark style="color:blue;">`WORLD`</mark>.
  * <mark style="color:blue;">`WORLD`</mark>: позиция размещения. x, y, z задаются в мировых координатах
  * <mark style="color:blue;">`LOCAL`</mark>: При использовании в...
    * ezplace: Всегда 0,0,0.
    * ezscatter: Координаты смещаются так, чтобы центр региона находился в 0,0,0.
    * ezarray: x=y=0. z=0 в начале пути, z=L в конце пути, где L — длина пути.
  * <mark style="color:blue;">`NORMALIZED`</mark>: При использовании в...
    * ezplace: Всегда 0,0,0.
    * ezscatter: Координаты нормализуются относительно региона так, чтобы x,y,z ∈ \[-1,1].
    * ezarray: x=y=0. z=0 в начале пути, z=1 в конце пути.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc TS(P:##Grayscale,S:Fur,T:=y) C Ex(E:"=rx=z;rz=-x",S:N)`

* <mark style="color:blue;">`TS(P:##Grayscale,S:Fur,T:=y)`</mark> — форма Fur с градиентом оттенков серого.
* <mark style="color:blue;">`C`</mark> — primary, использующий стандартное направление вверх.
* <mark style="color:blue;">`Ex(E:"=rx=z;rz=-x",S:N)`</mark> задаёт secondary как (z,0,-x), где x,z — нормализованные координаты позиции размещения.

<img src="../../.gitbook/assets/AlignmentsExpression_example1.png" alt="" data-size="original">

`//ezar Sh(S:Fur,P:clay) C E(E:"=rx=sin(2*pi*z);rz=cos(2*pi*z)",S:N) -g -12`

Этот пример показывает, как координата z изменяется от 0 до 1 вдоль пути при использовании нормализованного режима.

<img src="../../.gitbook/assets/AlignmentsExpression_example2.png" alt="" data-size="original">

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

[Флаг -n](<array-parameters(параметры массива).md#spline-orientation-n>) напрямую влияет на ортогональное направление.

<img src="../../.gitbook/assets/OrthogonalAlignment_example2.png" alt="" data-size="original">

</details>

***

### Смешанный режим

Можно объединять любое количество любых других режимов выравнивания с помощью взвешенного списка:

Синтаксис: <mark style="color:orange;">`<weight1>%<alignment1>,<weight2>%<alignment2>,...`</mark>

Направления выравнивания умножаются на заданный вес и складываются.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

`//ezsc Sh(P:clay,S:Cone)`` `**`Constant`**` ``-s 11,30,11 -n 1`

(для сравнения)

<img src="../../.gitbook/assets/AlignmentsExpression_example3.png" alt="" data-size="original">

`//ezsc Sh(P:clay,S:Cone)`` `**`10%C,10%R`**` ``-s 11,30,11 -n 1`

GIF, последовательно показывающий

* `10%Constant`
* `10%Constant,1%Random`
* `10%Constant,2%Random`
* ...
* `10%Constant,10%Random`

<img src="../../.gitbook/assets/AlignmentsMixed_example1.gif" alt="" data-size="original">

</details>

***

## Параметры

Следующие флаги изменяют способ вычисления выравнивания.

***

### Привязка к определённым направлениям: <mark style="color:orange;">`[-j <snapDirections>]`</mark> <a href="#snap-to-angles-j" id="snap-to-angles-j"></a>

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

### Коррекция secondary: <mark style="color:orange;">\[-x]</mark> <a href="#perturb-secondary-x" id="perturb-secondary-x"></a>

В системе primary+secondary размещение завершается ошибкой, если оба вектора коллинеарны (то есть лежат на одной прямой).

При включении этого флага ezEdits пытается обойти такую ситуацию, слегка изменяя направление secondary.

***
