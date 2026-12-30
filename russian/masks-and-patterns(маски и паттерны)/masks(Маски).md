# Маски

### `#aim`

<details>

<summary>Маска #aim</summary>

**`#aim` или `#aim[True|False]`**

Берёт в качестве маски блок, на который целится игрок.

Опционально принимает значение True/False, чтобы сделать прицеливание чувствительным к хитбоксам блоков.

* False будет считать все блоки полноразмерными. Например, вы не сможете навестись через `#aim` на блок за кнопкой.
* True будет учитывать хитбоксы блоков, на которые вы смотрите. Например, вы сможете навестись через `#aim` на блок за плитой (slab).

Если игрок не смотрит на блок в пределах досягаемости, маска не совпадает ни с чем.

<img src="../.gitbook/assets/aimMask.gif" alt="" data-size="original">

</details>

### `#attached`

<details>

<summary>Маска #attached</summary>

**`#attached[<vector,vector,vector ...>]`**

Маскирует блоки, которые прилегают хотя бы к одному соседнему непрозрачному (не воздушному) блоку.

Опционально принимает список векторов направлений для проверки вместо всех сторон.\
например `#attached[up,down,left,north]`

\
В обоих случаях "прилегание" означает, что блок "касается" соседнего блока. Так, нижняя плита (slab) не пройдёт `#attached[up]`, тогда как фонарь (lantern) в состоянии `[hanging=true]` — пройдёт.

</details>

### `#blocklight`

<details>

<summary>Маска #blocklight</summary>

**`#blocklight[lightLevel]` или `#blocklight[minLevel][maxLevel]`**

Маскирует блоки с заданным уровнем блочного света (освещение от источников света, помимо света неба). Опционально принимает минимальный и максимальный уровень света, подходя под любое значение в этом диапазоне.

</details>

### `#clipblocks`

<details>

<summary>Маска #clipblocks</summary>

**`#clipblocks[<includeAir>][<strict>]`**\
Сокращение: **`#cb`**

Маскирует блоки, найденные в буфере обмена игрока.

Опциональное значение `<includeAir>` True или False включает блоки воздуха. По умолчанию **False**.\
например, `#clipblocks[True]` включает воздух.

Опциональное значение `<strict>` True или False определяет, должны ли также совпадать состояния блока. По умолчанию **False**.\
например, `#clipblocks[False][True]` совпадает с точными состояниями блоков.

</details>

### `#current`

<details>

<summary>Маска #current</summary>

Сокращение: **`#c`**

Маска, представляющая вашу текущую глобальную маску (gmask).

например, выполнение `//gmask !#current` инвертирует вашу текущую gmask

</details>

### `#eznoisemask`

<details>

<summary>Маска #eznoisemask</summary>

**`#eznoisemask[noisePreset][<scale>][<threshold>][<seed>]`**\
**Псевдоним: `#eznm`**

Использует значения пресета шума `0.0-1.0`, чтобы отбирать блоки выше заданного порога шума.

</details>

### `#fullblock`

<details>

<summary>Маска #fullblock</summary>

Маскирует блоки, которые полностью заполняют пространство куба.

например, 1-7 слоёв снега не пройдут маску, а 8 слоёв снега, такой блок как камень, или прозрачный блок вроде стекла — пройдут.

</details>

### `#fuzzypalette`

<details>

<summary>Маска #fuzzypalette</summary>

**`#fuzzypalette[palette]`**

Сокращение: **`#fpalette`**

Маскирует блоки, совпадающие с любым блоком в палитре, независимо от состояний блока.\
Эквивалентно **`#palette[palette][False]`**

</details>

### `#infested`

<details>

<summary>Маска #infested</summary>

Маскирует блоки, заражённые силверфишами.

</details>

### `#lightsource`

<details>

<summary>Маска #lightsource</summary>

**`#lightsource` или `#lightsource[lightLevel]` или `#lightsource[minLevel][maxLevel]`**

Маскирует блоки, излучающие свет. Опционально принимает конкретный уровень света для сравнения, либо минимальный и максимальный уровень света, подходя под любое значение в этом диапазоне.

</details>

### `#near`

<details>

<summary>Маска #near</summary>

**`#near[mask][distance]`**\
\&#xNAN;**`#near[mask][minDistance][maxDistance]`**\
\
Маскирует все блоки в пределах заданного сферического (евклидова) расстояния от маски.\
Не изменяет блоки, которые сами подходят под внутреннюю `mask`.\
Также можно исключить блоки, находящиеся ближе минимального расстояния.\\

![](../.gitbook/assets/mask_near_mask.gif) **`[mask]`**

<img src="../.gitbook/assets/mask_near_max.gif" alt="" data-size="original"> **`[distance]`**

<img src="../.gitbook/assets/mask_near_min_max.gif" alt="" data-size="original"> **`[minDistance][maxDistance]`**

</details>

### `#palette`

<details>

<summary>Маска #palette</summary>

**`#palette[palette][<strict>]`**

Маскирует блоки, совпадающие с любым блоком в палитре.

Опциональное значение `<strict>` True или False определяет, должны ли также совпадать состояния блока.\
например, `oak_stairs[facing=east]` совпадёт с `oak_stairs[facing=west]`, только если strict установлено в **False**.

</details>

### `#radialgradientmask`

<details>

<summary>Маска #radialgradient</summary>

**`#radialgradientmask[distance][<distanceMode][<offset>][<noisePreset>][<noiseScale>][<noiseSeed>]`**

Сокращение: `#rgradientm`

Маскирует блоки на основе расстояния от игрока. Чем ближе блок, тем выше вероятность, что он пройдёт проверку маски.\
Совместимо с пресетами шума.

</details>

### `#schemblocks`

<details>

<summary>Маска #schemblocks</summary>

**`#schemblocks[<schematic>][<includeAir>][<strict>]`**\
Сокращение: **`#sb`**

Маскирует блоки, найденные в файле схемы.

Опциональное значение `<includeAir>` True или False включает блоки воздуха. По умолчанию **False**.\
например, `#schemblocks[mybuild][True]` включает воздух.

Опциональное значение `<strict>` True или False определяет, должны ли также совпадать состояния блока. По умолчанию **False**.\
например, `#schemblocks[mybuild][False][True]` совпадает с точными состояниями блоков.

</details>

### `#truelight`

<details>

<summary>Маска #truelight</summary>

**`#truelight[lightLevel]` или `#truelight[minLevel][maxLevel]`**

Маскирует блоки с заданным суммарным уровнем света (освещение от любых источников света, включая свет неба). Опционально принимает минимальный и максимальный уровень света, подходя под любое значение в этом диапазоне.

</details>

### `#vectorgradientmask`

<details>

<summary>Маска #vectorgradientmask</summary>

**`#vectorgradientmask[vector][distance][<noisePreset>][<noiseScale>][<noiseSeed>]`**

Сокращение: `#vgradientm`

Маскирует блоки вдоль вектора заданной длины. Чем ближе блок, тем выше вероятность, что он пройдёт проверку маски.\
Совместимо с пресетами шума.

</details>
