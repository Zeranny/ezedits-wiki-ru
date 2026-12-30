# Деформация

Команды деформации преобразуют содержимое указанного региона в новые формы.

Все подкоманды находятся в `//ezdeform` (`//ezd`)\
например, `//ezdeform hexagonalize`

***

## Список подкоманд

***

#### ![](../../.gitbook/assets/ezdeform_hexagonalize_xrot.gif)

### `//ezdeform`` `<mark style="color:orange;">`hexagonalize`</mark>

<details>

<summary><mark style="color:blue;">Гексагонализация</mark></summary>

**`//ezdeform hexagonalize [`**<mark style="color:orange;">**`size`**</mark>**`] [`**<mark style="color:orange;">**`air_gap`**</mark>**`] [`**<mark style="color:orange;">**`x_rotation`**</mark>**`] [`**<mark style="color:orange;">**`z_rotation`**</mark>**`] [`**<mark style="color:orange;">**`offset_angle`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Деформирует регион в шестигранные колонны.

* <mark style="color:orange;">**Размер**</mark> (По умолчанию: 12): Задаёт размер шестиугольников.

![](../../.gitbook/assets/ezdeform_hexagonalize_size.gif)

* <mark style="color:orange;">**Воздушный промежуток**</mark> (По умолчанию: 0.0): Задаёт ширину воздушного промежутка между колоннами.

![](../../.gitbook/assets/ezdeform_hexagonalize_airgap.gif)

* <mark style="color:orange;">**Поворот по X**</mark> (По умолчанию: 0.0): Задаёт угол поворота колонн вдоль оси X в градусах.

![](../../.gitbook/assets/ezdeform_hexagonalize_xrot.gif)

* <mark style="color:orange;">**Поворот по Z**</mark> (По умолчанию: 0.0): Задаёт угол поворота колонн вдоль оси Z в градусах.

![](../../.gitbook/assets/ezdeform_hexagonalize_zrot.gif)

* <mark style="color:orange;">**Угол смещения**</mark> (По умолчанию: 60.0): Регулирует угол смещения, управляющий формой (диапазон: 0–90 градусов).

![](../../.gitbook/assets/ezdeform_hexagonalize_shape.gif)

* <mark style="color:orange;">**-w**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***

#### ![](../../.gitbook/assets/ezdeform_noise.gif)

### `//ezdeform`` `<mark style="color:orange;">`noise`</mark>

<details>

<summary><mark style="color:blue;">Шум</mark></summary>

**`//ezdeform noise <`**<mark style="color:orange;">**`noise`**</mark>**`> [`**<mark style="color:orange;">**`strength`**</mark>**`] [`**<mark style="color:orange;">**`-z <zoom>`**</mark>**`] [`**<mark style="color:orange;">**`-s <seed>`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Деформирует регион в соответствии с заданным полем шума.

* <mark style="color:orange;">**Шум**</mark>: Задаёт тип шума для деформации.

- <mark style="color:orange;">**Сила**</mark> (По умолчанию: 2.0): Задаёт силу эффекта шума.

![](../../.gitbook/assets/ezdeform_noise_strength.gif)

* <mark style="color:orange;">**Масштаб**</mark> (По умолчанию: 1): Определяет масштаб шума.

![](../../.gitbook/assets/ezdeform_noise_frequency.gif)

* <mark style="color:orange;">**-s \<seed>**</mark> (По умолчанию: -1): Необязательный сид паттерна шума.
* <mark style="color:orange;">**-h**</mark>: Деформирует регион только по горизонтали.

![](../../.gitbook/assets/ezdeform_noise_hflag.gif)

* <mark style="color:orange;">**-v**</mark>: Деформирует регион только по вертикали.

![](../../.gitbook/assets/ezdeform_noise_vflag.gif)

* <mark style="color:orange;">**-w**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***

#### ![](../../.gitbook/assets/ezdeform_rotate_angle.gif)

### `//ezdeform`` `<mark style="color:orange;">`rotate`</mark>

<details>

<summary><mark style="color:blue;">Поворот</mark></summary>

**`//ezdeform rotate <`**<mark style="color:orange;">**`angle`**</mark>**`> [`**<mark style="color:orange;">**`-o`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Поворачивает регион по часовой стрелке. Центром вращения является центр выделения (или позиция головы игрока при использовании -o), а направление взгляда игрока задаёт ось вращения.

* <mark style="color:orange;">**Угол**</mark>: Задаёт угол поворота в градусах.

![](../../.gitbook/assets/ezdeform_rotate_angle.gif)

* <mark style="color:orange;">**-o**</mark>: Использует позицию игрока как центр вращения вместо центра выделения.
* <mark style="color:orange;">**-w**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***

#### ![](../../.gitbook/assets/ezdeform_voronoialize_airgap.gif)

### `//ezdeform`` `<mark style="color:orange;">`voronoialize`</mark>

<details>

<summary><mark style="color:blue;">Вороноизация</mark></summary>

**`//ezdeform voronoialize [`**<mark style="color:orange;">**`size`**</mark>**`] [`**<mark style="color:orange;">**`air_gap`**</mark>**`] [`**<mark style="color:orange;">**`-s <seed>`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Деформирует регион в случайно распределённые ячейки Вороного.

* <mark style="color:orange;">**Размер**</mark> (По умолчанию: 12): Определяет размер ячеек Вороного.

![](../../.gitbook/assets/ezdeform_voronoialize_size.gif)

* <mark style="color:orange;">**Воздушный промежуток**</mark> (По умолчанию: 0.0): Задаёт ширину воздушного промежутка между ячейками.

![](../../.gitbook/assets/ezdeform_voronoialize_airgap.gif)

* <mark style="color:orange;">**-s \<seed>**</mark> (По умолчанию: -1): Необязательный сид для генерации паттерна.
* <mark style="color:orange;">**-w \<profile>**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***

#### ![](../../.gitbook/assets/ezdeform_voronoialize2_airgap.gif)

### `//ezdeform`` `<mark style="color:orange;">`voronoialize2`</mark>

<details>

<summary><mark style="color:blue;">Альтернативная вороноизация</mark></summary>

**`//ezdeform voronoialize2 <`**<mark style="color:orange;">**`amount`**</mark>**`> [`**<mark style="color:orange;">**`air_gap`**</mark>**`] [`**<mark style="color:orange;">**`-s <seed>`**</mark>**`] [`**<mark style="color:orange;">**`-r <uniformity>`**</mark>**`] [`**<mark style="color:orange;">**`-n <normalOffset>`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Деформирует регион в ячейки Вороного, распределённые вдоль формы поверхности. Может точнее сохранять исходную форму по сравнению с первым вариантом voronoialize.

* <mark style="color:orange;">**Количество**</mark>: Задаёт количество ячеек в паттерне Вороного. Небольшое количество естественным образом приводит к более крупным ячейкам и наоборот.

![](../../.gitbook/assets/ezdeform_voronoialize2_amount.gif)

* <mark style="color:orange;">**Воздушный промежуток**</mark> (По умолчанию: 0.0): Определяет ширину воздушного промежутка между ячейками.

![](../../.gitbook/assets/ezdeform_voronoialize2_airgap.gif)

* <mark style="color:orange;">**-s \<seed>**</mark> (По умолчанию: -1): Необязательный сид для генерации паттерна. `-1` создаёт случайный сид.
* <mark style="color:orange;">**-r \<uniformity>**</mark> (По умолчанию: 15): Задаёт количество итераций отталкивания исходных точек Вороного. 0 означает полностью случайное распределение. 15 итераций дают более равномерный вид.

![](../../.gitbook/assets/ezdeform_voronoialize2_repulsion.gif)

* <mark style="color:orange;">**-n \<normalOffset>**</mark> (По умолчанию: 5): Технический параметр. Регулирует глубину размещения исходной точки ячейки внутри формы. Для более крупных/толстых форм может быть полезно большее значение. Для тонких форм следует использовать меньшее значение, если генерация начинает работать некорректно.
* <mark style="color:orange;">**-w \<profile>**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***

#### ![](../../.gitbook/assets/ezdeform_voxelize_scales.gif)

### `//ezdeform`` `<mark style="color:orange;">`voxelize`</mark>

<details>

<summary><mark style="color:blue;">Вокселизация</mark></summary>

**`//ezdeform voxelize <`**<mark style="color:orange;">**`scales`**</mark>**`> <`**<mark style="color:orange;">**`gap`**</mark>**`> <`**<mark style="color:orange;">**`distortion`**</mark>**`> [`**<mark style="color:orange;">**`-i <primary>`**</mark>**`] [`**<mark style="color:orange;">**`-j <secondary>`**</mark>**`] [`**<mark style="color:orange;">**`-s <seed>`**</mark>**`] [`**<mark style="color:orange;">**`-hv`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Деформирует регион в более крупные кубоидные формы.

* <mark style="color:orange;">**Масштабы**</mark> (По умолчанию: 3): Задаёт масштаб кубоидов.&#x20;

![](../../.gitbook/assets/ezdeform_voxelize_scales.gif)

Можно указать три значения через запятую, чтобы задать размер по каждой оси. \
![](../../.gitbook/assets/ezdeform_voxelize_scales3.gif)

* <mark style="color:orange;">**Промежуток**</mark> (По умолчанию: 0.0): Задаёт ширину воздушного промежутка между вокселями.

![](../../.gitbook/assets/ezdeform_voxelize_airgap.gif)

* <mark style="color:orange;">**Искажение**</mark> (По умолчанию: 0.0): Регулирует силу случайного искажения сетки (диапазон: 0–1).

- <mark style="color:orange;">**-s \<seed>**</mark> (По умолчанию: -1): Необязательный сид искажения.

![](../../.gitbook/assets/ezdeform_voxelize_distortion.gif)

* <mark style="color:orange;">**-i \<primary>**</mark> (По умолчанию: y): Задаёт направление оси Y сетки.

![](../../.gitbook/assets/ezdeform_voxelize_primary.gif)

* <mark style="color:orange;">**-j \<secondary>**</mark> (По умолчанию: -x): Задаёт направление оси X сетки.

![](../../.gitbook/assets/ezdeform_voxelize_secondary.gif)

* <mark style="color:orange;">**-h**</mark>: Выполняет вокселизацию только по горизонтали.

![](../../.gitbook/assets/ezdeform_voxelize_hflag1.gif) ![](../../.gitbook/assets/ezdeform_voxelize_hflag2.gif)

* <mark style="color:orange;">**-v**</mark>: Выполняет вокселизацию только по вертикали.

![](../../.gitbook/assets/ezdeform_voxelize_vflag1.gif) ![](../../.gitbook/assets/ezdeform_voxelize_vflag2.gif)

* <mark style="color:orange;">**-w**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***
