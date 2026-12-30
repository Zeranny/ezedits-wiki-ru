# Размещение

## Обзор

ezEdits предоставляет несколько способов быстро и точно размещать содержимое буфера обмена, схемы и формы на основе выражений, которые здесь называются «структурами».

Соответствующие команды и кисти (добавлены в версии 0.12.0):

<table data-card-size="large" data-view="cards" data-full-width="false"><thead><tr><th>Команда / кисть</th><th>Сокращение</th><th>Описание</th><th>Синтаксис</th><th>Параметры</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:orange;"><strong><code>//ezplace</code></strong></mark></td><td><mark style="color:orange;"><strong><code>//ezpl</code></strong></mark></td><td>Размещает <strong>одну</strong> структуру в <strong>позиции игрока.</strong></td><td><code>//ezplace</code> <a href="available-structures(доступные структуры).md"><code>&#x3C;structure></code></a> <a href="primary+secondary-alignment(первичное и вторичное выравнивание).md"><code>[&#x3C;primary>][&#x3C;secondary>]</code></a></td><td>Принимает <a data-mention href="placement-parameters(параметры размещения).md">placement-parameters.md</a>.</td><td></td></tr><tr><td><mark style="color:orange;"><strong><code>//ezbrush place</code></strong></mark></td><td><mark style="color:orange;"><strong><code>//ezbr pl</code></strong></mark></td><td>Кисть, размещающая <strong>одну</strong> структуру в <strong>точке каждого нажатия кистью</strong>.</td><td><code>//ezbrush place</code> <a href="available-structures(доступные структуры).md"><code>&#x3C;structure></code></a> <a href="primary+secondary-alignment(первичное и вторичное выравнивание).md"><code>[&#x3C;primary>] [&#x3C;secondary>]</code></a></td><td>Принимает <a data-mention href="placement-parameters(параметры размещения).md">placement-parameters.md</a>.</td><td></td></tr><tr><td><mark style="color:orange;"><strong><code>//ezscatter</code></strong></mark></td><td><mark style="color:orange;"><strong><code>//ezsc</code></strong></mark></td><td>Размещает <strong>несколько</strong> структур внутри <strong>выбранного региона</strong>.</td><td><code>//ezscatter</code><a href="available-structures(доступные структуры).md"><code>&#x3C;structure></code></a> <a href="primary+secondary-alignment(первичное и вторичное выравнивание).md"><code>[&#x3C;primary>] [&#x3C;secondary>]</code></a></td><td>Принимает <a data-mention href="placement-parameters(параметры размещения).md">placement-parameters.md</a> и <a data-mention href="scatter-parameters(параметры рассеивания).md">scatter-parameters.md</a>.</td><td></td></tr><tr><td><mark style="color:orange;"><strong><code>//ezbrush scatter</code></strong></mark></td><td><mark style="color:orange;"><strong><code>//ezbr sc</code></strong></mark></td><td>Кисть, размещающая <strong>несколько</strong> структур в области <strong>каждого нажатия кистью</strong>.</td><td><code>//ezbrush scatter</code><a href="available-structures(доступные структуры).md"><code>&#x3C;structure></code></a> <a href="primary+secondary-alignment(первичное и вторичное выравнивание).md"><code>[&#x3C;primary>] [&#x3C;secondary>]</code></a></td><td>Принимает <a data-mention href="placement-parameters(параметры размещения).md">placement-parameters.md</a> и <a data-mention href="scatter-parameters(параметры рассеивания).md">scatter-parameters.md</a>.</td><td></td></tr><tr><td><mark style="color:orange;"><strong><code>//ezarray</code></strong></mark></td><td><mark style="color:orange;"><strong><code>//ezar</code></strong></mark></td><td>Последовательно размещает <strong>несколько</strong> структур <strong>вдоль пути</strong>.</td><td><code>//ezarray</code><a href="available-structures(доступные структуры).md"><code>&#x3C;structure></code></a> <a href="primary+secondary-alignment(первичное и вторичное выравнивание).md"><code>[&#x3C;primary>][&#x3C;secondary>]</code></a></td><td>Принимает <a data-mention href="placement-parameters(параметры размещения).md">placement-parameters.md</a> и <a data-mention href="array-parameters(параметры массива).md">array-parameters.md</a>.</td><td></td></tr><tr><td><mark style="color:orange;"><strong><code>//ezbrush array</code></strong></mark></td><td><mark style="color:orange;"><strong><code>//ezbr ar</code></strong></mark></td><td>Кисть, размещающая <strong>несколько</strong> структур вдоль <strong>мазка кисти</strong>.</td><td><code>//ezbrush array</code><a href="available-structures(доступные структуры).md"><code>&#x3C;structure></code></a> <a href="primary+secondary-alignment(первичное и вторичное выравнивание).md"><code>[&#x3C;primary>] [&#x3C;secondary>]</code></a></td><td>Принимает <a data-mention href="placement-parameters(параметры размещения).md">placement-parameters.md</a> и <a data-mention href="array-parameters(параметры массива).md">array-parameters.md</a>.</td><td></td></tr></tbody></table>

Все шесть команд основаны на одном и том же базовом методе размещения. Поэтому у них одинаковые принципы синтаксиса и параметров.

{% hint style="info" %}
Для полноты: структуру или массив структур также можно встроить в сплайн с формой с помощью подкоманды ezspline `//ezspline structure` (`//ezsp structure`). Однако структуры в этом случае не столько «размещаются», сколько встраиваются в путь сплайна, поэтому [настройки выравнивания](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) и [параметры размещения](<placement-parameters(параметры размещения).md>) к этой команде не применяются. Поэтому она описана на [странице сплайнов](<../spline(сплайны)/README(сплайны).md>).
{% endhint %}

***

## Структура подразделов

Раздел «Размещение» состоит из нескольких подразделов. Ниже приведён их обзор.

{% hint style="info" %}
Рекомендуем внимательнее прочитать страницу [**Первичное+вторичное выравнивание**](<primary+secondary-alignment(первичное и вторичное выравнивание).md>), поскольку на ней описана одна из основных концепций этих инструментов. Остальные разделы можно использовать как справочные материалы для конкретных задач или более глубокого изучения возможностей инструментов.
{% endhint %}

* [**Доступные структуры**](<available-structures(доступные структуры).md>)
  * Описывает параметр [`<structure>`](<available-structures(доступные структуры).md>) (необходим для place/scatter/array (и ezspline structure)).
* [**Первичное+вторичное выравнивание**](<primary+secondary-alignment(первичное и вторичное выравнивание).md>)
  * Описывает параметры [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) (доступны для place/scatter/array) и связанные с ними флаги:
    * [`[-j <snapDirections>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#snap-to-angles-j>)
    * [`[-x]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#perturb-secondary-x>)
* [**Параметры размещения**](<placement-parameters(параметры размещения).md>)
  * Описывает следующие флаги (доступны для place/scatter/array):
    * [`[-s <dimensions>]`](<placement-parameters(параметры размещения).md#dimensions-s>)
    * [`[-o <sizeMultiplierRange>]`](<placement-parameters(параметры размещения).md#random-scaling-o>)
    * [`[-c <orientationAngle>] [-k <orientationAxis>]`](<placement-parameters(параметры размещения).md#orientation-c-k>)
    * [`[-f <randomFlipsAxes>]`](<placement-parameters(параметры размещения).md#random-flips-f>)
    * [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-rotations-r>)
    * [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>)
* [**Параметры рассеивания**](<scatter-parameters(параметры рассеивания).md>)
  * Описывает следующие флаги (доступны только для scatter):
    * [`[-h <region>]`](<scatter-parameters(параметры рассеивания).md#scatter-region-h>)
    * [`[-d <filterDirections>] [-e <filterThreshold>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-e>)
    * [`[-m <maskFilter>]`](<scatter-parameters(параметры рассеивания).md#mask-filter-m>)
    * [`[-n <density>]`](<scatter-parameters(параметры рассеивания).md#density-n>)
    * [`[-i <seed>]`](<scatter-parameters(параметры рассеивания).md#distribution-seed-i>)
    * [`[-u <iterations>]`](<scatter-parameters(параметры рассеивания).md#uniformity-u>)
    * [`[-l <coverPattern>]`](<scatter-parameters(параметры рассеивания).md#mask-cover-pattern-l>)
    * [`[-t]`](<scatter-parameters(параметры рассеивания).md#trim-outside-selection-t>)
* [**Параметры массива**](<array-parameters(параметры массива).md>)
  * Описывает следующие флаги (доступны только для array):
    * [`[-g <gap>]`](<array-parameters(параметры массива).md#distance-g>)
    * [`[-y <maxOffset>]`](<array-parameters(параметры массива).md#max-vertical-offset-y>)
    * [`[-q <radiiMultiplier>]`](<array-parameters(параметры массива).md#progressive-scaling-q>)
    * [`[-p <kbParameters>]`](<array-parameters(параметры массива).md#path-parameters-p>)
    * [`[-n <normalMode>]`](<array-parameters(параметры массива).md#spline-orientation-n>)
    * [`[-b]`](<array-parameters(параметры массива).md#snap-to-surfaces-b>)

### Дополнительные параметры

* Доступны для place/scatter/array:
  * [`[-w <smoothblocks>]`](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>)&#x20;

<details>

<summary>Те же <em>самые</em> флаги <em>ещё раз</em>, но в алфавитном порядке:</summary>

* [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>)
* [`[-b]`](<array-parameters(параметры массива).md#snap-to-surfaces-b>)
* [`[-c <orientationAngle>]`](<placement-parameters(параметры размещения).md#orientation-c-k>)
* [`[-d <filterDirections>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-e>)
* [`[-e <filterThreshold>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-e>)
* [`[-f <randomFlipsAxes>]`](<placement-parameters(параметры размещения).md#random-flips-f>)
* [`[-g <gap>]`](<array-parameters(параметры массива).md#distance-g>)
* [`[-h <region>]`](<scatter-parameters(параметры рассеивания).md#scatter-region-h>)
* [`[-i <seed>]`](<scatter-parameters(параметры рассеивания).md#distribution-seed-i>)
* [`[-j <restrictedAngles>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#snap-to-angles-j>)
* [`[-k <orientationAxis>]`](<placement-parameters(параметры размещения).md#orientation-c-k>)
* [`[-l <coverPattern>]`](<scatter-parameters(параметры рассеивания).md#mask-cover-pattern-l>)
* [`[-m <maskFilter>]`](<scatter-parameters(параметры рассеивания).md#mask-filter-m>)
* [`[-n <density>]`](<scatter-parameters(параметры рассеивания).md#density-n>)
* [`[-n <normalMode>]`](<array-parameters(параметры массива).md#spline-orientation-n>)
* [`[-o <sizeMultiplierRange>]`](<placement-parameters(параметры размещения).md#random-scaling-o>)
* [`[-p <kbParameters>]`](<array-parameters(параметры массива).md#path-parameters-p>)
* [`[-q <radiiMultiplier>]`](<array-parameters(параметры массива).md#progressive-scaling-q>)
* [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-rotations-r>)
* [`[-s <dimensions>]`](<placement-parameters(параметры размещения).md#dimensions-s>)
* [`[-t]`](<scatter-parameters(параметры рассеивания).md#trim-outside-selection-t>)
* [`[-u <iterations>]`](<scatter-parameters(параметры рассеивания).md#uniformity-u>)
* [`[-w <smoothblocks>]`](<../../smoothblocks(сглаживание блоками)/smoothblocks(сглаживание блоками).md>)&#x20;
* [`[-x]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#perturb-secondary-x>)
* [`[-y <maxOffset>]`](<array-parameters(параметры массива).md#max-vertical-offset-y>)

</details>

***

{% hint style="warning" %}
Примечание для администраторов серверов: три кисти размещения создают сущности BlockDisplay (видимые только игроку, использующему кисть), чтобы визуализировать [выравнивание](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) кистей. Можно полностью отключить эти сущности визуализации или изменить частоту их обновления в `config.yml` в разделе `visualisations`.

Кроме того, команда `//ezdebug removeVisualiserEntities` удаляет из мира все сущности, созданные ezEdits, если из-за какой-либо ошибки они не были корректно удалены. Такого происходить не должно, но команда на всякий случай есть.
{% endhint %}

***
