# Продвинутые формы сплайна

Следующие подкоманды `//ezspline` содержат три очень мощные, но более сложные формы сплайна с практически безграничными возможностями настройки.

***

#### ![](../../.gitbook/assets/SplinesNoise.png)

### `//ezspline` <mark style="color:orange;">`noise`</mark> <a href="#noise" id="noise"></a>

<details>

<summary><mark style="color:blue;">Шумовой сплайн</mark></summary>

**`//ezsp noise`** <mark style="color:orange;">**`<palette>`**</mark> [**`<radii>`**](<common-parameters(общие параметры).md#radii>) <mark style="color:orange;">**`[noise]`**</mark> <mark style="color:orange;">**`[depth]`**</mark> [**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Создаёт сплайн на основе шума вдоль выбранных позиций.

* <mark style="color:orange;">**`<Palette>`**</mark>:
  * Задаёт блоки, из которых должен состоять сплайн.
* <mark style="color:orange;">**`[noise]`**</mark> (По умолчанию: "Perlin(Freq:2,z:0.5)"):
  * Шум, который будет встроен вдоль пути сплайна.
* <mark style="color:orange;">**`[depth]`**</mark> (По умолчанию: 0.7):
  * Определяет, насколько глубоко шум врезается в цилиндрическую форму сплайна. При значениях, приближающихся к 0, форма приближается к исходному цилиндрическому сплайну; 0.5 означает, что шум может проникать на глубину до половины радиуса, а 1.0 — на весь радиус, до центра. Значения больше 1.0 дают рваный вид.
* <mark style="color:orange;">**`[-i <expression>]`**</mark> (По умолчанию: "`r=sqrt(x*x+y*y);t=(r-1)/d+1;f=r>1?1:(4*r*(r-1))^2;g=f*t+(1-f)*n;p=max((r-1)/min(d,1)+1,.001);(g>t)*p`"):
  * Продвинутый параметр для технарей. Если выражение выше выглядит страшно — просто игнорируйте его.
  * Это выражение реализует врезание шума в цилиндр на заданную относительную `<depth>`. [Вывод](https://www.desmos.com/calculator/qw8fro1npf). Если _**очень**_ хочется, здесь можно придумать другое выражение и получить другой результат. Но если собственный шум не нужен, проще использовать `//ezspline expression`.
  * Входные параметры: _`x,y,z,n,d`_, где _`x,y,z`_ задаются так же, как в [//ezspline expression](<advanced-spline-shapes(продвинутые формы сплайна).md#expression-spline>), _`n`_ — значение заданного `<noise>` в координатах _`x,y,z`_, а _`d`_ — указанный параметр `<depth>`.
  * Альтернативное выражение:
    * `r=sqrt(x*x+y*y);(r<1&&n>0.5)*max(n,0.01)`: если нужно лишь ограничить шум цилиндрической формой

_Остальные аргументы описаны в_ [_Общих параметрах_](<common-parameters(общие параметры).md>) _на отдельной странице._

Пример:

`//ezspline noise ##Grayscale 10`

<img src="../../.gitbook/assets/SplinesNoise.png" alt="" data-size="original">

</details>

<details>

<summary><mark style="color:blue;">Демонстрации</mark></summary>

![](../../.gitbook/assets/SplinesNoise_example2.png)

Небольшой набор шумовых команд, который я накидал, чтобы показать возможности шумового сплайна. \~eztaK

`//ezspline noise -##Magma 5,25 Ce(F:1.5,fO:1,cR:sub,M:OR,U:-.6) 0.6 -t 90`

![](../../.gitbook/assets/SplinesNoise_example3.png)

`//ezspline noise ##GrayWarm(3:11),251:8*15 25,10,25 Ce(F:1.6,fO:1,cD:r,cR:r,M:OR,L:-1.1,U:-.2) 0.4`

![](../../.gitbook/assets/SplinesNoise_example4.png)

`//ezspline noise -w Panes light_gray_stained_glass 20,15,25 Ce(f:1.4,z:.3,m:or,l:-1,u:-0.5) 3 -t 600 -i t=0.2;r=sqrt(x*x+y*y);m=1-abs(2*r-t-1)/abs(t-1);n<m&&r<1`

![](../../.gitbook/assets/SplinesNoise_example5.png)

`//ezspline noise ##Brown 20,12 Ce(f:4,cr:sub,cj:.8,m:or,u:-.5,l:-1.3) 0.2 -s 6 -t 20`

![](../../.gitbook/assets/SplinesNoise_example6.png)

`//ezspline noise -##GlowBlue(6:16) 20,12 Ce(f:2,cr:sub,m:or,u:-.55,l:-0.551,z:0.1) 0.9 -t 200`

![](../../.gitbook/assets/SplinesNoise_example7.png)

`//ezspline noise -w Slabs ##GrayCold(4:11),waxed_weathered_cut_copper 20 Ce(f:1.5,cr:sub,m:or,u:-0.85,l:-.5,y:0.3) -n UPRIGHT -i (x*x+n+y*y<1&&y<0)*(y+0.97)`

![](../../.gitbook/assets/SplinesNoise_example8.png)

</details>

***

#### ![](../../.gitbook/assets/SplinesExpression.png)

### `//ezspline` <mark style="color:orange;">`expression`</mark> <a href="#expression" id="expression"></a>

<details>

<summary><mark style="color:blue;">Сплайн по выражению</mark></summary>

**`//ezsp expression`** <mark style="color:orange;">`<palette>`</mark> [**`<radii>`**](<common-parameters(общие параметры).md#radii>)[**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) <mark style="color:orange;">**`[-z] [-o]`**</mark> [**`[-h]`**](<common-parameters(общие параметры).md#help-page>) <mark style="color:orange;">**`<expression...>`**</mark>

Создаёт вдоль выбранных позиций сплайн, форма которого задаётся выражением WorldEdit.

* <mark style="color:orange;">**`<Palette>`**</mark>:
  * Задаёт палитру блоков.
* <mark style="color:orange;">**`[-z]`**</mark>:
  * Без этого флага диапазон оси z идёт от 0 до длины сплайна, делённой на радиус. Этот флаг нормализует ось z, проходящую вдоль пути сплайна, до диапазона \[-1,1].
* <mark style="color:orange;">**`[-o]`**</mark>:
  * По умолчанию результат выражения в диапазоне >0..1 сопоставляется с палитрой. Этот флаг вместо этого сопоставляет результат с целыми числами.
* <mark style="color:orange;">**`<expression...>`**</mark>:
  * [Выражение WorldEdit](https://worldedit.enginehub.org/en/latest/usage/other/expressions/). Входные переменные:
    * -1 ≤ _`x`_ ≤ 1
    * -1 ≤ _`y`_ ≤ 1
    * 0 ≤ _`z`_ ≤ L, где L — длина сплайна, делённая на его радиус.
    * либо -1 ≤ _`z`_ ≤ 1, если используется флаг `-z`.
  * Результат — либо нормализованный индекс палитры (0,1], либо при использовании флага -o — (0,P], где P — количество блоков в палитре. Значение <=0 означает, что блок не размещается.

_Остальные аргументы описаны в_ [_Общих параметрах_](<common-parameters(общие параметры).md>) _на отдельной странице._

Пример:

`//ezspline expression clay 10 -t 90 R=0.2;r=0.1;w=0.7;s=0.5;sqrt((abs(x)-w)^2+y^2)<R||sqrt(((z+1)%s-r)^2+y^2)<r&&abs(x)<w`

Выражение от [imhols](https://twitter.com/imhols1)

<img src="../../.gitbook/assets/SplinesExpression.png" alt="" data-size="original">

</details>

***

#### ![](../../.gitbook/assets/SplinesStructure_example1.png)

### `//ezspline` <mark style="color:orange;">`structure`</mark> <a href="#structure" id="structure"></a>

<details>

<summary><mark style="color:blue;">Сплайн со структурой</mark></summary>

**`//ezsp structure`** <mark style="color:orange;">**`<structure>`**</mark> [**`[radii]`**](<common-parameters(общие параметры).md#radii>)[**`[-s <stretch>]`**](<common-parameters(общие параметры).md#stretch-s-less-than-stretchfactor-greater-than>) [**`[-t <angle>]`**](<common-parameters(общие параметры).md#twist>) [**`[-p <kbParameters>]`**](<common-parameters(общие параметры).md#kb-parameters>) [**`[-q <quality>]`**](<common-parameters(общие параметры).md#quality>) [**`[-n <normalMode>]`**](<common-parameters(общие параметры).md#normal-mode>) <mark style="color:orange;">**`[-z]`**</mark> [**`[-h]`**](<common-parameters(общие параметры).md#help-page>)

Встраивает структуру вдоль пути, заданного выбранным выпуклым регионом.

* <mark style="color:orange;">**`<structure>`**</mark>:
  * Форма/буфер обмена/схема, которую нужно встроить вдоль пути. См. [available-structures.md](<../placement(размещение)/available-structures(доступные структуры).md> "mention").
* <mark style="color:orange;">**`[-z]`**</mark>:
  * Нормализует ось Z, в результате чего ровно одна структура растягивается по всей длине пути.

Структура размещается так, чтобы её направление Z шло вдоль пути. Несколько экземпляров повторяются друг за другом столько раз, сколько позволяет их ограничивающий параллелепипед, если только не используется `-z`; в этом случае один экземпляр структуры растягивается на всю длину пути.

Специально для `//ezsp structure`: если аргумент [`[radii]`](<common-parameters(общие параметры).md#radii>) опущен, радиус, при котором структура создаётся в своём исходном/внутреннем размере, вычисляется автоматически.

_Остальные аргументы описаны в_ [_Общих параметрах_](<common-parameters(общие параметры).md>) _на отдельной странице._

**Примеры**:

`//ezsp structure TS(P:##GlowPurple,S:Heart,T:=(z+y)*.4+.5) 12`

<img src="../../.gitbook/assets/SplinesStructure_example1.png" alt="" data-size="original">

</details>

***
