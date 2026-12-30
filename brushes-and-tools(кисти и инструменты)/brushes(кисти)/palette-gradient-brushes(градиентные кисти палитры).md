# Градиентные кисти палитры

Следующие команды содержат кисти для создания градиентов.

***

### `//ezbr` <mark style="color:orange;">`gradient`</mark>

<details>

<summary><mark style="color:blue;">Градиентная кисть</mark></summary>

**`//ezbr gradient`` `**<mark style="color:orange;">**`<palette> [radius] [interpolation] [bleed] [-avw] [-n <noise>] [-z <scale>] [-d <distanceFunction>]`**</mark>

Кисть `gradient` позволяет сначала задать плоскость, выбрав 2 точки, после чего можно рисовать градиентом, в котором блоки выбираются в зависимости от расстояния вдоль этой плоскости.

<mark style="color:blue;">**Левая кнопка мыши**</mark>**&#x20;чтобы начать плоскость на блоке, на который вы смотрите**\
<mark style="color:blue;">**Присесть + Левая кнопка мыши**</mark>**&#x20;чтобы начать плоскость в позиции игрока**\
<mark style="color:blue;">**Правая кнопка мыши**</mark>**&#x20;чтобы задать конец плоскости на блоке, на который вы смотрите ИЛИ рисовать блоками палитры, если плоскость задана**\
<mark style="color:blue;">**Присесть + Правая кнопка мыши**</mark>**&#x20;чтобы задать конец плоскости в позиции игрока ИЛИ рисовать блоками палитры, если плоскость задана**\
<mark style="color:blue;">**Смена руки**</mark>**&#x20;(по умолчанию клавиша F) чтобы переключаться между активными градиентами GLOBAL и PER\_ITEM**

* <mark style="color:orange;">**Палитра**</mark>: Задаёт палитру для использования в градиенте.
* <mark style="color:orange;">**Радиус**</mark> (По умолчанию: 8): Задаёт радиус кисти.
* <mark style="color:orange;">**Интерполяция**</mark> (По умолчанию: NONE): Определяет тип интерполяции, используемый при переходе градиента.
* <mark style="color:orange;">**Смешивание**</mark> (По умолчанию: 0.5): Регулирует силу интерполяции, с обычным диапазоном от 0 до 1.
* <mark style="color:orange;">**`-a`**</mark>: При активации позволяет градиенту заменять блоки воздуха.
* <mark style="color:orange;">**`-v`**</mark>: Отключает интеграцию с WorldEditCUI.
* <mark style="color:orange;">`-w`</mark>: Пытается текстурировать формообразующие блоки (плиты, ступени и т. д.) ближайшим существующим материалом.
* <mark style="color:orange;">**`-n <noise>`**</mark> (По умолчанию: `White()`): Добавляет базовое поле шума к эффекту градиента.
* <mark style="color:orange;">**`-z <scale>`**</mark> (По умолчанию: 1): Изменяет масштаб шума.
* <mark style="color:orange;">**`-d <distanceFunction>`**</mark> (По умолчанию: NONE): Задаёт режим расстояния, при котором кисть работает на основе расстояния от начального блока с использованием указанной функции расстояния.

</details>

***

### `//ezbr` <mark style="color:orange;">`gradientstroke`</mark>

<details>

<summary><mark style="color:blue;">Кисть градиентного мазка</mark></summary>

**`//ezbr gradientstroke`` `**<mark style="color:orange;">**`<palette> [radius] [interpolation] [bleed] [-advwx] [-n <noise>] [-z <scale>]`**</mark>

Кисть `gradientstroke` позволяет наносить градиент вдоль пути (мазка), заданного выбранными точками.

<mark style="color:blue;">**Левая кнопка мыши**</mark>**&#x20;чтобы добавлять точки**\
<mark style="color:blue;">**Присесть + Левая кнопка мыши**</mark>**&#x20;чтобы удалить последнюю точку**\
<mark style="color:blue;">**Правая кнопка мыши**</mark>**&#x20;чтобы подтвердить & разместить градиентный мазок**\
<mark style="color:blue;">**Присесть + Правая кнопка мыши**</mark>**&#x20;чтобы очистить все точки**\
<mark style="color:blue;">**Смена руки**</mark>**&#x20;(по умолчанию клавиша F) чтобы переключаться между активными градиентами GLOBAL и PER\_ITEM**

* <mark style="color:orange;">**Палитра**</mark>: Задаёт паттерн блоков для градиента.
* <mark style="color:orange;">**Радиус**</mark> (По умолчанию: 8): Задаёт радиус кисти.
* <mark style="color:orange;">**Интерполяция**</mark> (По умолчанию: LINEAR): Определяет тип интерполяции, используемый при переходе градиента.
* <mark style="color:orange;">**Смешивание**</mark> (По умолчанию: 0.5): Регулирует силу интерполяции, с обычным диапазоном от 0 до 1.
* <mark style="color:orange;">**`-a`**</mark>: При активации позволяет градиенту заменять блоки воздуха.
* <mark style="color:orange;">**`-d`**</mark>: Активирует режим 'расстояние до центра', который применяет градиент на основе расстояния до середины линии мазка вместо расстояния вдоль мазка.
* <mark style="color:orange;">**`-v`**</mark>: Отключает интеграцию с WorldEditCUI.
* <mark style="color:orange;">`-w`</mark>: Пытается текстурировать формообразующие блоки (плиты, ступени и т. д.) ближайшим существующим материалом.
* <mark style="color:orange;">**`-x`**</mark>: Очищает путь кисти после каждого размещённого мазка.
* <mark style="color:orange;">**`-n <noise>`**</mark> (По умолчанию: `White()`): Добавляет базовое поле шума к эффекту градиента.
* <mark style="color:orange;">**`-z <scale>`**</mark> (По умолчанию: 1): Изменяет масштаб шума.

</details>

***

## Параметры градиента

При создании градиента есть несколько параметров, которые стоит объяснить.

### Смешивание

Для начала, параметр <mark style="color:orange;">**`bleed`**</mark>.

![](../../.gitbook/assets/GradientInterpolationTapered2.gif)

Параметр смешивания определяет, насколько сильно цвета смешиваются друг с другом.

### Шум

Характер этого смешивания можно определить с помощью <mark style="color:orange;">**`noise`**</mark>. В GIF выше использовался белый шум (`-n White`), а в следующих GIF используется шум Перлина (`-n Perlin(Freq:0.25)`)

![](../../.gitbook/assets/GradientInterpolationTapered.gif)

#### Также можно использовать любой шум. Вот ещё несколько примеров:

**`-n Perlin(Freq:0.25)`**

![](../../.gitbook/assets/GradientInterpolationNoise_example1.png)

**`-n Cellular(Freq:0.15)`**

![](../../.gitbook/assets/GradientInterpolationNoise_example3.png)

**`-n @@ridged(Freq:0.15)`**

![](../../.gitbook/assets/GradientInterpolationNoise_example2.png)

**`-n Shard(Freq:0.15)`**

![](../../.gitbook/assets/GradientInterpolationNoise_example4.png)

### Режим интерполяции

Ниже мы сравним пять различных <mark style="color:orange;">**`режимов интерполяции`**</mark> применения шума к градиенту. В GIF значение смешивания увеличивается и уменьшается в диапазоне от 0 до 1.

_Верхняя и нижняя стороны синего квадрата показывают, где начинается и заканчивается градиент_

#### NONE

Интерполяция не применяется.

![](../../.gitbook/assets/GradientInterpolationNone.png)

#### LINEAR

Шум применяется с постоянным коэффициентом по всему градиенту. Из-за этого градиент "выходит за пределы" двух выбранных позиций.

![](../../.gitbook/assets/GradientInterpolationLinear.gif)

#### TAPERED

Применяет шум сильнее всего в середине градиента и постепенно ослабляет его к началу и концу, чтобы избежать "выхода за пределы" заданных позиций.

![](../../.gitbook/assets/GradientInterpolationTapered.gif)

#### BEZIER

Использует интерполяцию Безье для более мягкого и плавного применения шума. Перестаёт корректно работать при значении смешивания >1.

![](../../.gitbook/assets/GradientInterpolationBezier.gif)

#### SIN

![](../../.gitbook/assets/GradientInterpolationSin.gif)
