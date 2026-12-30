# Паттерны

### `#aim`

<details>

<summary>Паттерн #aim</summary>

**`#aim` или `#aim[True|False]`**

Берёт в качестве паттерна блок, на который целится игрок.

Опционально принимает значение True/False, чтобы сделать прицеливание чувствительным к хитбоксам блоков.

* False будет считать все блоки полноразмерными. Например, вы не сможете навестись через `#aim` на блок за кнопкой.
* True будет учитывать хитбоксы блоков, на которые вы смотрите. Например, вы сможете навестись через `#aim` на блок за плитой (slab).

<img src="../.gitbook/assets/aimPattern.gif" alt="" data-size="original">

</details>

### `#eznoisepattern`

<details>

<summary>Паттерн #eznoisepattern</summary>

**`#eznoisepattern[palette][noisePreset][<scale>][<seed>]`**\
**Псевдоним: `#eznp`**

Использует значения пресета шума для возврата блоков из палитры.\
**Также имеет следующие встроенные пресеты:**

* **`#ridged[palette][<scale>][<seed>]`**
* **`#smoothcells[palette][<scale>][<seed>]`**
* **`#voronoiedge[palette][<scale>][<seed>]`**

</details>

### `#palette`

<details>

<summary>Паттерн #palette</summary>

**`#palette[palette]`**

Берёт указанную палитру и возвращает список блоков из неё. Может использоваться как случайный паттерн блоков.

например, `//set #palette[##ice]` — то же самое, что и `//set [blue_ice,packed_ice,ice]`

</details>

### `#vectorgradient`

<details>

<summary>Паттерн #radialgradient</summary>

**`#radialgradientpattern[palette][distance][<distanceMode>][<offset>][<noisePreset>][<noiseScale>][<noiseSeed>]`**\
**Псевдоним: `#rgradientp`**

Устанавливает блоки из палитры в зависимости от расстояния до игрока. Выбор блока определяется расстоянием с учётом коэффициента смешивания.\
Совместимо с пресетами шума.

</details>

### `#selection`

<details>

<summary>Паттерн #selection</summary>

**`#selection[selection][<offset>]`**

Сокращение: **`#sel[selection][<offset>]`**

Устанавливает блоки, используя блоки, находящиеся в мире в месте сохранённого выделения.\
Работает так, как если бы выделение было выложено плиткой/повторялось.

Опциональная переменная `<offset>` позволяет сместить паттерн на заданный вектор.

</details>

### `#vectorgradientpattern`

<details>

<summary>Паттерн #vectorgradientpattern</summary>

**`#vectorgradientpattern[palette][vector][distance][<noisePreset>][<noiseScale>][<noiseSeed>]`**\
**Сокращение: `#vgradientp`**

Устанавливает блоки из палитры вдоль вектора заданной длины. Выбор блока определяется расстоянием с учётом коэффициента смешивания. Также можно использовать пресеты шума.

</details>
