---
hidden: true
---

# Надеюсь, невидимый спагетти-сплайн

***

#### ![](../../.gitbook/assets/SplinesSpaghetti.gif)

### `//ezspline 3d `<mark style="color:orange;">`Sphaghetti (Sp)`</mark>

<details>

<summary><mark style="color:blue;">Спагетти-сплайн</mark></summary>

**`//ezsp Spaghetti([`**<mark style="color:orange;">**`Amount:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Density:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Frequency:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Tangle:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Width:<value>`**</mark>**`],[`**<mark style="color:orange;">**`Seed:<value>`**</mark>**`])`** [**`<pattern>`**](<hopefully-invisible-spaghetti-spline(спагетти-сплайн).md#syntax>) [**`<radii>`**](<common-parameters(общие параметры).md#radii>)[**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Экспериментальный сплайн, создающий набор закрученных, переплетающихся и не пересекающихся подсплайнов.

* **`[`**<mark style="color:orange;">**`Amount:<value>`**</mark>**`]`** (По умолчанию: 12):
  * Количество переплетающихся линий.
* **`[`**<mark style="color:orange;">**`Tangle:<value>`**</mark>**`]`** (По умолчанию: 3.0):
  * Определяет, насколько сильно линии переплетаются и смещаются. Низкие значения дают полностью прямые линии. Высокие значения создают более хаотичные пути.
  * ![](../../.gitbook/assets/SplinesSpaghettiTangle.gif)
* **`[`**<mark style="color:orange;">**`Density:<value>`**</mark>**`]`** (По умолчанию: 70%):
  * Косвенно определяет ширину линий, задавая, какая часть поперечного сечения должна быть заполнена материалом, а какая — воздухом. При 100% линии становятся максимально толстыми, но всё ещё должны помещаться в радиус сплайна в заданном количестве. Поэтому большие значения оставляют линиям мало пространства для движения и могут приводить к глючным траекториям. Малые значения оставляют между линиями большие воздушные промежутки.
  * Пример: поперечное сечение сплайна при 100%
  * ![](../../.gitbook/assets/SplinesNoodleSplineDensity_example2.png)
  * Пример: поперечное сечение сплайна при 50% (то же количество линий)
  * ![](../../.gitbook/assets/SplinesNoodleSplineDensity_example1.png)
  * Чем меньше плотность, тем меньше индивидуальный радиус линий. Отличие от параметра width: рассчитанный радиус используется для обнаружения столкновений. Параметр width не влияет на столкновения между линиями.
  * ![](../../.gitbook/assets/SplinesSpaghettiDensity.gif)
* **`[`**<mark style="color:orange;">**`Width:<value>`**</mark>**`]`** (По умолчанию: 0.8):
  * Относительный множитель ширины всех линий, не влияющий на обнаружение их столкновений. Столкновения рассчитываются при ширине 1.0. Этот параметр задаёт ширину, с которой линии отрисовываются/размещаются. Значения больше 1 заставляют линии перекрываться и врезаться друг в друга, а значения меньше 1 обеспечивают воздушный промежуток между всеми линиями.
  * ![](../../.gitbook/assets/SplinesSpaghettiWidth.gif)
* **`[`**<mark style="color:orange;">**`Frequency:<value>`**</mark>**`]`** (По умолчанию: 0.5):
  * Задаёт частоту базового шума, отвечающего за случайные отклонения. Более высокие значения делают путь более дёрганым. Совет: используйте более высокую/низкую частоту, если сплайн значительно длиннее/короче своей ширины.
* **`[`**<mark style="color:orange;">**`Seed:<value>`**</mark>**`]`** (По умолчанию: -1 (случайный)):
  * Задаёт сид базового шума, отвечающего за случайные отклонения.

</details>
