---
hidden: true
---

# Цилиндризация и сферизация

***

#### ![](../../.gitbook/assets/ezdeform_cylindrify.png)

### //ezdeform <mark style="color:orange;">cylindrify</mark>

<details>

<summary><mark style="color:blue;">Цилиндризация</mark></summary>

**`//ezdeform cylindrify [`**<mark style="color:orange;">**`-afost`**</mark>**`] [`**<mark style="color:orange;">**`-r <radii>`**</mark>**`] [`**<mark style="color:orange;">**`-d <depth>`**</mark>**`] [`**<mark style="color:orange;">**`-x <axisMap>`**</mark>**`] [`**<mark style="color:orange;">**`-i <primary>`**</mark>**`] [`**<mark style="color:orange;">**`-j <secondary>`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Проецирует регион на цилиндр и создаёт его.

* <mark style="color:orange;">**-r \<radii>**</mark>: Задаёт радиусы и половину размера создаваемого цилиндра. Если параметр не указан, значение вычисляется на основе размера выбранного региона.&#x20;
* <mark style="color:orange;">**-d \<depth>**</mark>: Определяет, насколько глубоко паттерн проекции должен уходить к центру создаваемого цилиндра. Если параметр не указан, значение вычисляется на основе размера выбранного региона.&#x20;
* <mark style="color:orange;">**-x \<axisMap>**</mark>: Определяет, какая входная ось становится какой выходной осью. X/Y/Z — оси входного региона. EW/UD/NS — оси создаваемого цилиндра.
  * Примеры:
* <mark style="color:orange;">**-i \<primary>**</mark> (по умолчанию `y`): Определяет ориентацию создаваемого цилиндра в пространстве.
* <mark style="color:orange;">**-j \<secondary>**</mark> (по умолчанию `x`): Определяет ориентацию создаваемого цилиндра в пространстве.
* <mark style="color:orange;">**-a**</mark>: Не размещает кубоид воздуха вокруг созданной формы. (Воздух всё равно будет размещён, если он присутствует во входном регионе)
* <mark style="color:orange;">**-f**</mark>: Заполняет форму. Продлевает самый внутренний слой до центра.
* <mark style="color:orange;">**-o**</mark>: Размещает форму вокруг игрока вместо размещения над/рядом с выделением.
* <mark style="color:orange;">**-s**</mark>: Игнорирует половину блока входного региона в направлениях восток-запад (полезно при стыковке паттерна).
* <mark style="color:orange;">**-t**</mark>: Создаёт цилиндр с центром шириной в два блока (требуется заданный -r).

- <mark style="color:orange;">**-w \<profile>**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***

#### ![](../../.gitbook/assets/ezdeform_spherify.png)

### //ezdeform <mark style="color:orange;">spherify</mark>

<details>

<summary><mark style="color:blue;">Сферизация</mark></summary>

**`//ezdeform spherify [`**<mark style="color:orange;">**`-aflost`**</mark>**`] [`**<mark style="color:orange;">**`-r <radii>`**</mark>**`] [`**<mark style="color:orange;">**`-d <depth>`**</mark>**`] [`**<mark style="color:orange;">**`-x <axisMap>`**</mark>**`] [`**<mark style="color:orange;">**`-i <primary>`**</mark>**`] [`**<mark style="color:orange;">**`-j <secondary>`**</mark>**`] [`**<mark style="color:orange;">**`-w <profile>`**</mark>**`]`**

Проецирует регион на сферу / эллипсоид и создаёт её с использованием проекции Меркатора (по умолчанию) или однопатчевой проекции LAEA (<mark style="color:orange;">`-l`</mark>).

* <mark style="color:orange;">**-r \<radii>**</mark>: Задаёт радиусы создаваемой сферы/эллипсоида.
* <mark style="color:orange;">**-d \<depth>**</mark>: Определяет, насколько глубоко паттерн проекции должен уходить к центру создаваемой сферы.
* <mark style="color:orange;">**-x \<axisMap>**</mark>: Определяет, какая входная ось становится какой выходной осью. X/Y/Z — оси входного региона. EW/UD/NS — оси создаваемой сферы.
* <mark style="color:orange;">**-i \<primary>**</mark> (по умолчанию `y`): Определяет ориентацию создаваемой сферы в пространстве.
* <mark style="color:orange;">**-j \<secondary>**</mark> (по умолчанию `x`): Определяет ориентацию создаваемой сферы в пространстве.
* <mark style="color:orange;">**-a**</mark>: Не размещает кубоид воздуха вокруг созданной сферы. (Воздух всё равно будет размещён, если он присутствует во входном регионе)
* <mark style="color:orange;">**-f**</mark>: Заполняет форму. Продлевает самый внутренний слой до центра.
* <mark style="color:orange;">**-l**</mark>: Использует проекцию LAEA вместо проекции Меркатора.
* <mark style="color:orange;">**-o**</mark>: Размещает сферу вокруг игрока вместо размещения над/рядом с выделением.
* <mark style="color:orange;">**-s**</mark>: Игнорирует половину блока входного региона в направлениях восток-запад (полезно при стыковке паттерна).
* <mark style="color:orange;">**-t**</mark>: Создаёт сферу с центром шириной в два блока (требуется заданный -r).

- <mark style="color:orange;">**-w \<profile>**</mark>: См. [Сглаживание блоками](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>).

</details>

***
