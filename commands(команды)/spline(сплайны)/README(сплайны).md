---
description: Документация команды //ezspline
---

# Сплайны

{% embed url="https://youtu.be/dJXsPTB5NhU" %}
Видеоруководство от [eztaK](https://linktr.ee/eztak)
{% endembed %}

ezEdits предоставляет обширный набор возможностей для размещения и встраивания различных форм и структур вдоль одномерного интерполированного пути в трёхмерном пространстве.

Пути задаются выпуклыми выделениями WorldEdit (`//sel convex`). При использовании кубоидного выделения сплайн будет прямой линией от pos1 до pos2.

Все подкоманды находятся в <mark style="color:orange;">**`//ezspline`**</mark>\
Сокращение/псевдоним команды — <mark style="color:orange;">**`//ezsp`**</mark>

***

## Обзор подразделов

* [**Общие параметры**](<common-parameters(общие параметры).md>)
  * описывает все аргументы и флаги, доступные **всем** подкомандам `ezspline`. А именно:
    * [`<radii>`](<common-parameters(общие параметры).md#radii>)
    * [`[-p <kbParameters>]`](<common-parameters(общие параметры).md#kb-parameters>)
    * [`[-q <quality>]`](<common-parameters(общие параметры).md#quality>)
    * [`[-r <startingRoll>]`](<common-parameters(общие параметры).md#roll>)
    * [`[-s <stretchFactor>]`](<common-parameters(общие параметры).md#stretch>)
    * [`[-t <twistAngle>]`](<common-parameters(общие параметры).md#twist>)
    * [`[-n <normalMode>]`](<common-parameters(общие параметры).md#normal-mode>)
    * [`[-e <endMode>]`](<common-parameters(общие параметры).md#end-style-e>)
    * [`[-w <smoothblocks>]`](<common-parameters(общие параметры).md#help-page>)
* [**2D-формы сплайна**](<2d-spline-shapes(2D-формы сплайна).md>)
  * описывает подкоманду `//ezsp` 2d:
    * [`//ezsp 2d Circle (Ci) (//ezsp basic)`](<2d-spline-shapes(2D-формы сплайна).md#circle>)
    * [`//ezsp 2d Square (Sq)`](<2d-spline-shapes(2D-формы сплайна).md#square>)
    * [`//ezsp 2d Diamond (Di)`](<2d-spline-shapes(2D-формы сплайна).md#diamond>)
    * [`//ezsp 2d RoundedSquare (RS)`](<2d-spline-shapes(2D-формы сплайна).md#rounded-square>)
    * [`//ezsp 2d SuperCircle (SC)`](<2d-spline-shapes(2D-формы сплайна).md#super-circle>)
    * [`//ezsp 2d CirclesCircle (CC) (//ezsp rope)`](<2d-spline-shapes(2D-формы сплайна).md#circles-circle>)
    * [`//ezsp 2d Strands (Sr)`](<2d-spline-shapes(2D-формы сплайна).md#strands>)
    * [`//ezsp 2d Pipe (Pi)`](<2d-spline-shapes(2D-формы сплайна).md#pipe>)
    * [`//ezsp 2d Polygon (Po)`](<2d-spline-shapes(2D-формы сплайна).md#polygon>)
    * [`//ezsp 2d Rectangle (Re)`](<2d-spline-shapes(2D-формы сплайна).md#rectangle>)
    * [`//ezsp 2d Star (St)`](<2d-spline-shapes(2D-формы сплайна).md#star>)
    * [`//ezsp 2d Flower (Fl)`](<2d-spline-shapes(2D-формы сплайна).md#flower>)
* [**3D-формы сплайна**](<3d-spline-shapes(3D-формы сплайна).md>)
  * описывает следующие подкоманды:
    * [`//ezsp 3d Beads`](<3d-spline-shapes(3D-формы сплайна).md#beads>)
    * [`//ezsp 3d Chainlink`](<3d-spline-shapes(3D-формы сплайна).md#chainlink>)
    * [`//ezsp 3d Cubes`](<3d-spline-shapes(3D-формы сплайна).md#cubes>)
    * [`//ezsp 3d Fishnet`](<3d-spline-shapes(3D-формы сплайна).md#fishnet>)
    * [`//ezsp 3d Honeycomb`](<3d-spline-shapes(3D-формы сплайна).md#honeycomb>)
    * [`//ezsp 3d Oscillate`](<3d-spline-shapes(3D-формы сплайна).md#oscillate>)
    * [`//ezsp 3d Rings`](<3d-spline-shapes(3D-формы сплайна).md#rings>)
    * [`//ezsp 3d Scales`](<3d-spline-shapes(3D-формы сплайна).md#scales>)
    * [`//ezsp 3d Noodles`](<3d-spline-shapes(3D-формы сплайна).md#noodles>)
* [**Продвинутые формы сплайна**](<advanced-spline-shapes(продвинутые формы сплайна).md>)
  * описывает следующие подкоманды:
    * [`//ezsp noise`](<advanced-spline-shapes(продвинутые формы сплайна).md#noise>)
    * [`//ezsp expression`](<advanced-spline-shapes(продвинутые формы сплайна).md#expression>)
    * [`//ezsp structure`](<advanced-spline-shapes(продвинутые формы сплайна).md#structure>)
