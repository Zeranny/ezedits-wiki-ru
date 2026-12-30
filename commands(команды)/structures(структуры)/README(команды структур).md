# Команды структур

## Обзор

ezEdits предоставляет несколько способов быстро размещать содержимое буфера обмена, схемы и формы на основе выражений — всё это относится к категории «структуры».

Соответствующие команды и кисти (добавленные в версии 0.12.0):

<table data-column-title-hidden data-view="cards" data-full-width="false"><thead><tr><th>Команда / Кисть</th><th>Описание</th></tr></thead><tbody><tr><td><a href="README(команды структур).md#ezplace"><code>//ezplace</code> (<code>//ezpl</code>)</a></td><td>Размещает <strong>одну</strong> структуру в <strong>позиции игрока.</strong></td></tr><tr><td><a href="README(команды структур).md#ezscatter"><code>//ezscatter</code> (<code>//ezsc</code>)</a></td><td>Размещает <strong>несколько</strong> структур внутри <strong>выбранного региона</strong>.</td></tr><tr><td><a href="README(команды структур).md#ezarray"><code>//ezarray</code> (<code>//ezar</code>)</a></td><td>Последовательно размещает <strong>несколько</strong> структур <strong>вдоль пути</strong>.</td></tr><tr><td><a href="README(команды структур).md#ezbrush-place"><code>//ezbrush place</code> (<code>//ezbr pl</code>)</a></td><td>Кисть, которая размещает <strong>одну</strong> структуру в <strong>целевой позиции каждого нажатия кистью</strong>.</td></tr><tr><td><a href="README(команды структур).md#ezbrush-scatter"><code>//ezbrush scatter (//ezbr sc)</code></a></td><td>Кисть, которая размещает <strong>несколько</strong> структур в области <strong>целевой позиции каждого нажатия кистью</strong>.</td></tr><tr><td><a href="README(команды структур).md#ezbrush-array"><code>//ezbrush array</code> (<code>//ezbr ar</code>)</a></td><td>Кисть, которая размещает <strong>несколько</strong> структур вдоль <strong>мазка кисти</strong>.</td></tr></tbody></table>

Все шесть команд основаны на одном и том же базовом методе размещения. Поэтому у всех шести команд одинаковый синтаксис и параметры.

{% hint style="info" %}
Для полноты: структуру или массив структур также можно встроить в сплайн с формой с помощью подкоманды ezspline `//ezspline structure` (`//ezsp structure`). Однако структуры в этом случае не столько «размещаются», сколько встраиваются в путь сплайна, поэтому [настройки выравнивания](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) и [параметры размещения](<placement-parameters(параметры размещения).md>) к этой команде не применяются. Поэтому она описана на [странице сплайнов](<../spline(сплайны)/README(сплайны).md>).
{% endhint %}

***

## Команды

В этом разделе приведён синтаксис всех команд структур со ссылками на соответствующие разделы.

***

### `//ezplace`

Псевдоним: `//ezpl`

Размещает **одну** структуру в **позиции игрока.**

`//ezplace` [`<structure>`](<available-structures(доступные структуры).md>) [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) [`[-s <dimensions>]`](<placement-parameters(параметры размещения).md#controlling-dimensions-s-less-than-dimensions-greater-than>) [`[-o <sizeMultiplierRange>]`](<placement-parameters(параметры размещения).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>) [`[-c <orientationAngle>] [-k <orientationAxis>]`](<placement-parameters(параметры размещения).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>) [`[-f <randomFlipsAxes>]`](<placement-parameters(параметры размещения).md#random-flips-f-less-than-randomflipsaxes-greater-than>) [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>) [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>)

### `//ezbrush place`

Псевдоним: `//ezbr pl`

Кисть, которая размещает **одну** структуру в **целевой позиции каждого нажатия кистью**.

`//ezbrush place` [`<structure>`](<available-structures(доступные структуры).md>) [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) [`[-s <dimensions>]`](<README(команды структур).md#controlling-dimensions-s-less-than-dimensions-greater-than>) [`[-o <sizeMultiplierRange>]`](<README(команды структур).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>) [`[-c <orientationAngle>] [-k <orientationAxis>]`](<README(команды структур).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>) [`[-f <randomFlipsAxes>]`](<README(команды структур).md#random-flips-f-less-than-randomflipsaxes-greater-than>) [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>) [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>)

***

### `//ezscatter`

Псевдоним: `//ezsc`

Размещает **несколько** структур внутри **выбранного региона**.

`//ezscatter` [`<structure>`](<available-structures(доступные структуры).md>) [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) [`[-s <dimensions>]`](<README(команды структур).md#controlling-dimensions-s-less-than-dimensions-greater-than>) [`[-o <sizeMultiplierRange>]`](<README(команды структур).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>) [`[-c <orientationAngle>] [-k <orientationAxis>]`](<README(команды структур).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>) [`[-f <randomFlipsAxes>]`](<README(команды структур).md#random-flips-f-less-than-randomflipsaxes-greater-than>) [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>) [`[-h <region>]`](<scatter-parameters(параметры рассеивания).md#scatter-region-h-less-than-region-greater-than>) [`[-d <filterDirections>] [-e <filterThreshold>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-less-than-directions-greater-than-and-e-less-than-threshold-greater-than>) [`[-m <maskFilter>]`](<scatter-parameters(параметры рассеивания).md#mask-filter-m-less-than-mask-greater-than>) [`[-n <density>]`](<scatter-parameters(параметры рассеивания).md#density-n-less-than-density-greater-than>) [`[-i <seed>]`](<scatter-parameters(параметры рассеивания).md#distribution-seed-i-less-than-seed-greater-than>) [`[-u <iterations>]`](<scatter-parameters(параметры рассеивания).md#uniformity-u-less-than-iterations-greater-than>) [`[-l <coverPattern>]`](<scatter-parameters(параметры рассеивания).md#mask-cover-block-b-less-than-pattern-greater-than>) [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>) [`[-t]`](<scatter-parameters(параметры рассеивания).md#cut-off-outside-the-selection-c>)&#x20;

### `//ezbrush scatter`

Псевдоним: `//ezbr sc`

Кисть, которая размещает **несколько** структур в области **целевой позиции каждого нажатия кистью**.

`//ezbrush scatter` [`<structure>`](<available-structures(доступные структуры).md>) [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) [`[-s <dimensions>]`](<README(команды структур).md#controlling-dimensions-s-less-than-dimensions-greater-than>) [`[-o <sizeMultiplierRange>]`](<README(команды структур).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>) [`[-c <orientationAngle>] [-k <orientationAxis>]`](<README(команды структур).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>) [`[-f <randomFlipsAxes>]`](<README(команды структур).md#random-flips-f-less-than-randomflipsaxes-greater-than>) [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>) [`[-h <region>]`](<scatter-parameters(параметры рассеивания).md#scatter-region-h-less-than-region-greater-than>) [`[-d <filterDirections>] [-e <filterThreshold>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-less-than-directions-greater-than-and-e-less-than-threshold-greater-than>) [`[-m <maskFilter>]`](<scatter-parameters(параметры рассеивания).md#mask-filter-m-less-than-mask-greater-than>) [`[-n <density>]`](<scatter-parameters(параметры рассеивания).md#density-n-less-than-density-greater-than>) [`[-i <seed>]`](<scatter-parameters(параметры рассеивания).md#distribution-seed-i-less-than-seed-greater-than>) [`[-u <iterations>]`](<scatter-parameters(параметры рассеивания).md#uniformity-u-less-than-iterations-greater-than>) [`[-l <coverPattern>]`](<scatter-parameters(параметры рассеивания).md#mask-cover-block-b-less-than-pattern-greater-than>) [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>) [`[-t]`](<scatter-parameters(параметры рассеивания).md#cut-off-outside-the-selection-c>)&#x20;

***

### `//ezarray`

Псевдоним: `//ezar`

Последовательно размещает **несколько** структур **вдоль пути**.

`//ezarray` [`<structure>`](<available-structures(доступные структуры).md>) [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) [`[-s <dimensions>]`](<placement-parameters(параметры размещения).md#controlling-dimensions-s-less-than-dimensions-greater-than>) [`[-o <sizeMultiplierRange>]`](<placement-parameters(параметры размещения).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>) [`[-c <orientationAngle>] [-k <orientationAxis>]`](<placement-parameters(параметры размещения).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>) [`[-f <randomFlipsAxes>]`](<placement-parameters(параметры размещения).md#random-flips-f-less-than-randomflipsaxes-greater-than>) [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>) [`[-g <gap>]`](<array-parameters(параметры массива).md#distance-g-less-than-gap-greater-than>) [`[-q <radiiMultiplier>]`](<array-parameters(параметры массива).md#progressive-scaling-q-less-than-radii-greater-than>) [`[-p <kbParameters>]`](<array-parameters(параметры массива).md#path-parameters-p-less-than-kbparameters-greater-than>) [`[-n <normalMode>]`](<array-parameters(параметры массива).md#spline-orientation-n-less-than-normalmode-greater-than>) [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>) [`[-b]`](<array-parameters(параметры массива).md#snap-placements-to-surfaces-b>)

### `//ezbrush array`

Псевдоним: `//ezbr ar`

Кисть, которая размещает **несколько** структур вдоль **мазка кисти**.

`//ezbrush array` [`<structure>`](<available-structures(доступные структуры).md>) [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) [`[-s <dimensions>]`](<placement-parameters(параметры размещения).md#controlling-dimensions-s-less-than-dimensions-greater-than>) [`[-o <sizeMultiplierRange>]`](<placement-parameters(параметры размещения).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>) [`[-c <orientationAngle>] [-k <orientationAxis>]`](<placement-parameters(параметры размещения).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>) [`[-f <randomFlipsAxes>]`](<placement-parameters(параметры размещения).md#random-flips-f-less-than-randomflipsaxes-greater-than>) [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>) [`[-g <gap>]`](<array-parameters(параметры массива).md#distance-g-less-than-gap-greater-than>) [`[-q <radiiMultiplier>]`](<array-parameters(параметры массива).md#progressive-scaling-q-less-than-radii-greater-than>) [`[-p <kbParameters>]`](<array-parameters(параметры массива).md#path-parameters-p-less-than-kbparameters-greater-than>) [`[-n <normalMode>]`](<array-parameters(параметры массива).md#spline-orientation-n-less-than-normalmode-greater-than>) [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>) [`[-b]`](<array-parameters(параметры массива).md#snap-placements-to-surfaces-b>)

***

{% hint style="info" %}
Примечание для администраторов серверов: три кисти структур создают сущности BlockDisplay (видимые только игроку, использующему кисть), чтобы визуализировать [выравнивание](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) кистей. В `config.yml`, в разделе `visualisations`, можно полностью отключить эти сущности визуализации или изменить частоту их обновления.

Кроме того, команда `//ezdebug removeVisualiserEntities` удаляет из мира все сущности, созданные ezEdits, если из-за какой-либо ошибки они не были корректно удалены. Такого происходить не должно, но команда на всякий случай есть.
{% endhint %}

***

## Структура подразделов

У этого раздела вики о структурах есть несколько подразделов. Ниже приведён их обзор.

{% hint style="info" %}
Рекомендуем внимательнее прочитать страницу [**Первичное+вторичное выравнивание**](<primary+secondary-alignment(первичное и вторичное выравнивание).md>), поскольку на ней описана одна из основных концепций этих инструментов. Остальные разделы можно использовать как справочные материалы для конкретных задач или более глубокого изучения возможностей инструментов.
{% endhint %}

* [**Доступные структуры**](<available-structures(доступные структуры).md>)
  * Описывает параметр [`<structure>`](<available-structures(доступные структуры).md>) (необходим для place/scatter/array (и ezspline structure)).
* [**Первичное+вторичное выравнивание**](<primary+secondary-alignment(первичное и вторичное выравнивание).md>)
  * Описывает параметры [`[<primary>] [<secondary>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md>) (доступны для place/scatter/array) и связанные с ними флаги:
    * [`[-j <snapDirections>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#snap-to-angles-j-less-than-anglesset-greater-than>)
    * [`[-x]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#perturb-secondary-x>)
* [**Параметры размещения**](<placement-parameters(параметры размещения).md>)
  * Описывает следующие флаги (доступны для place/scatter/array):
    * [`[-s <dimensions>]`](<placement-parameters(параметры размещения).md#controlling-dimensions-s-less-than-dimensions-greater-than>)
    * [`[-o <sizeMultiplierRange>]`](<placement-parameters(параметры размещения).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>)
    * [`[-c <orientationAngle>] [-k <orientationAxis>]`](<placement-parameters(параметры размещения).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>)
    * [`[-f <randomFlipsAxes>]`](<placement-parameters(параметры размещения).md#random-flips-f-less-than-randomflipsaxes-greater-than>)
    * [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>)
    * [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>)
* [**Параметры рассеивания**](<scatter-parameters(параметры рассеивания).md>)
  * Описывает следующие флаги (доступны только для scatter):
    * [`[-h <region>]`](<scatter-parameters(параметры рассеивания).md#scatter-region-h-less-than-region-greater-than>)
    * [`[-d <filterDirections>] [-e <filterThreshold>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-less-than-directions-greater-than-and-e-less-than-threshold-greater-than>)
    * [`[-m <maskFilter>]`](<scatter-parameters(параметры рассеивания).md#mask-filter-m-less-than-mask-greater-than>)
    * [`[-n <density>]`](<scatter-parameters(параметры рассеивания).md#density-n-less-than-density-greater-than>)
    * [`[-i <seed>]`](<scatter-parameters(параметры рассеивания).md#distribution-seed-i-less-than-seed-greater-than>)
    * [`[-u <iterations>]`](<scatter-parameters(параметры рассеивания).md#uniformity-u-less-than-iterations-greater-than>)
    * [`[-l <coverPattern>]`](<scatter-parameters(параметры рассеивания).md#mask-cover-block-b-less-than-pattern-greater-than>)
    * [`[-t]`](<scatter-parameters(параметры рассеивания).md#trim-outside-selection-t>)
* [**Параметры массива**](<array-parameters(параметры массива).md>)
  * Описывает следующие флаги (доступны только для array):
    * [`[-g <gap>]`](<array-parameters(параметры массива).md#distance-g-less-than-gap-greater-than>)
    * [`[-q <radiiMultiplier>]`](<array-parameters(параметры массива).md#progressive-scaling-q-less-than-radii-greater-than>)
    * [`[-p <kbParameters>]`](<array-parameters(параметры массива).md#path-parameters-p-less-than-kbparameters-greater-than>)
    * [`[-n <normalMode>]`](<array-parameters(параметры массива).md#spline-orientation-n-less-than-normalmode-greater-than>)
    * [`[-b]`](<array-parameters(параметры массива).md#snap-placements-to-surfaces-b>)

<details>

<summary>Здесь приведены <em>те же</em> флаги <em>ещё раз</em>, но в алфавитном порядке:</summary>

* [`[-a]`](<placement-parameters(параметры размещения).md#place-air-a>)
* [`[-b]`](<array-parameters(параметры массива).md#snap-placements-to-surfaces-b>)
* [`[-c <orientationAngle>]` ](<placement-parameters(параметры размещения).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>)
* [`[-d <filterDirections>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-less-than-directions-greater-than-and-e-less-than-threshold-greater-than>)
* [`[-e <filterThreshold>]`](<scatter-parameters(параметры рассеивания).md#directional-filter-d-less-than-directions-greater-than-and-e-less-than-threshold-greater-than>)
* [`[-f <randomFlipsAxes>]`](<placement-parameters(параметры размещения).md#random-flips-f-less-than-randomflipsaxes-greater-than>)
* [`[-g <gap>]`](<array-parameters(параметры массива).md#distance-g-less-than-gap-greater-than>)
* [`[-h <region>]`](<scatter-parameters(параметры рассеивания).md#scatter-region-h-less-than-region-greater-than>)
* [`[-i <seed>]`](<scatter-parameters(параметры рассеивания).md#distribution-seed-i-less-than-seed-greater-than>)
* [`[-j <restrictedAngles>]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#snap-to-angles-j-less-than-anglesset-greater-than>)
* [`[-k <orientationAxis>]`](<placement-parameters(параметры размещения).md#orientation-advanced-k-less-than-orientationaxis-greater-than-and-c-less-than-orientationangle-great>)
* [`[-l <coverPattern>]`](<scatter-parameters(параметры рассеивания).md#mask-cover-block-b-less-than-pattern-greater-than>)
* [`[-m <maskFilter>]`](<scatter-parameters(параметры рассеивания).md#mask-filter-m-less-than-mask-greater-than>)
* [`[-n <density>]`](<scatter-parameters(параметры рассеивания).md#density-n-less-than-density-greater-than>)
* [`[-n <normalMode>]`](<array-parameters(параметры массива).md#spline-orientation-n-less-than-normalmode-greater-than>)
* [`[-o <sizeMultiplierRange>]`](<placement-parameters(параметры размещения).md#random-scaling-o-less-than-sizemultiplierrange-greater-than>)
* [`[-p <kbParameters>]`](<array-parameters(параметры массива).md#path-parameters-p-less-than-kbparameters-greater-than>)
* [`[-q <radiiMultiplier>]`](<array-parameters(параметры массива).md#progressive-scaling-q-less-than-radii-greater-than>)
* [`[-r <randomRotationAxis>]`](<placement-parameters(параметры размещения).md#random-90-rotations-r-less-than-randomrotationaxis-greater-than>)
* [`[-s <dimensions>]`](<placement-parameters(параметры размещения).md#controlling-dimensions-s-less-than-dimensions-greater-than>)
* [`[-t]`](<scatter-parameters(параметры рассеивания).md#trim-outside-selection-t>)
* [`[-u <iterations>]`](<scatter-parameters(параметры рассеивания).md#uniformity-u-less-than-iterations-greater-than>)&#x20;
* [`[-x]`](<primary+secondary-alignment(первичное и вторичное выравнивание).md#perturb-secondary-x>)

</details>

***
