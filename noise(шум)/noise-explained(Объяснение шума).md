# Объяснение шума

Шум (noise) может показаться сложной темой для тех, кто никогда с ней не сталкивался, но если говорить просто, шум — это способ получить значение на основе каких-либо входных данных (обычно координат X, Y, Z).

Скорее всего, с шумом вы уже знакомы по генерации ландшафта в Minecraft. В каждой точке мира несколько функций шума комбинируются, чтобы определить, нужно ли размещать блок, и если да — какой именно.

Именно этим мы, по сути, и занимаемся в ezEdits — используем шум для генерации форм, ландшафта и текстур.

В плагине вы найдёте несколько типов шума, каждый со своими особенностями. Cellular и Gabor выделяются тем, что имеют множество дополнительных настраиваемых параметров.

Вот некоторые из функций, использующих шум:

* `//eznoisegen ...` - _команды Noisegen_
* `#eznoisemask` - _маски_
* `//ezbrush gradient ...` - _кисти_

_Шум в ezEdits основан на модифицированной версии FastNoiseLite, поэтому мы настоятельно рекомендуем этот сайт для экспериментов с параметрами шума:_ [_http://auburn.github.io/FastNoiseLite/_](http://auburn.github.io/FastNoiseLite/)

## Параметры шума

У каждого параметра, а также у многих значений, есть сокращение, например "ft" вместо "FractalType" или "Si" вместо "OpenSimplex2". Там, где это возможно, сокращение будет указано в скобках.\
<mark style="color:red;">`Красный = Параметр`</mark> <mark style="color:purple;">`Фиолетовый = Значение`</mark>

### Тип шума

<details>

<summary>Настройка типа шума</summary>

Задаёт тип используемого шума. С этого начинается любой шум, и он будет иметь вид `Noise()`, например `Perlin()`, где все остальные параметры будут указываться внутри скобок.

* <mark style="color:purple;">`Perlin (Pe)`</mark>
* <mark style="color:purple;">`OpenSimplex2 (Si)`</mark>
* <mark style="color:purple;">`OpenSimplex2S (Sm)`</mark>
* <mark style="color:purple;">`Value (Va)`</mark>
* <mark style="color:purple;">`ValueCubic (VC)`</mark>
* <mark style="color:purple;">`White (Wh)`</mark>
* <mark style="color:purple;">`Cellular (Ce)`</mark>
* <mark style="color:purple;">`Shard (Sh)`</mark>
* <mark style="color:purple;">`Gabor (Gb)`</mark>

</details>

### Базовые параметры шума

<details>

<summary>Базовые параметры шума</summary>

* <mark style="color:red;">`Seed (s)`</mark>\
  Задаёт значение сида для шума. -1 или отсутствие значения приведёт к случайному сиду шума.
* <mark style="color:red;">`Frequency (f)`</mark>\
  Задаёт частоту шума. Более высокая частота даёт более резкий шум, более низкое значение — более гладкий шум.
* <mark style="color:red;">`Inverted (i)`</mark>\
  Инвертировать значение шума или нет. По умолчанию false.
  * <mark style="color:purple;">`True`</mark>
  * <mark style="color:purple;">`False`</mark>
* <mark style="color:red;">`ValueMapping (m)`</mark>\
  Игнорировать или переопределить маппинг значений. По умолчанию шум сэмплируется так, чтобы значения находились в диапазоне от 0 до 1.
  * <mark style="color:purple;">`Default (Def)`</mark>
  * <mark style="color:purple;">`None (No)`</mark>
  * <mark style="color:purple;">`Override (OR)`</mark>\
    **При переопределении:**
    * <mark style="color:red;">`LowerBound (l)`</mark>
    * <mark style="color:red;">`UpperBound (u)`</mark>
    * <mark style="color:red;">`MinClamp (Mn)`</mark>
    * <mark style="color:red;">`MaxClamp (Mx)`</mark>
* <mark style="color:red;">`XScaling (x)`</mark>\
  Используется, чтобы растянуть или сжать шум по оси X.
* <mark style="color:red;">`YScaling (y)`</mark>\
  При использовании 3D-шумов используется, чтобы растянуть или сжать шум по оси Y.
* <mark style="color:red;">`ZScaling (z)`</mark>\
  Используется, чтобы растянуть или сжать шум по оси Z.

</details>

### Параметры Cellular-шума

<details>

<summary><strong>Дополнительные параметры Cellular-шума</strong></summary>

* <mark style="color:red;">`CellularJitterModifier (cJ)`</mark>\
  Обычно `0..1.0`\
  Управляет случайным разбросом (jitter) или распределением узлов cellular-шума: 0 — идеальная сетка, 1 — максимально "случайное" распределение без наложений. Значения выше 1 приведут к наложению соседних узлов.
* <mark style="color:red;">`CellularDistanceFunction (cD)`</mark>\
  Управляет математическим методом, используемым для вычисления расстояния от каждой точки до её узла.
  * <mark style="color:purple;">`Euclidean (e)`</mark>
  * <mark style="color:purple;">`EuclideanSq (sq)`</mark>
  * <mark style="color:purple;">`Manhattan (man)`</mark>
  * <mark style="color:purple;">`Hybrid (h)`</mark>
  * <mark style="color:purple;">`Minkovski1 (m1)`</mark>
  * <mark style="color:purple;">`Minkowvki4 (m4)`</mark>
  * <mark style="color:purple;">`Minkowski99 (m99)`</mark>
  * <mark style="color:purple;">`Rounded (r)`</mark>
* <mark style="color:red;">`CellularReturnType (cR)`</mark>\
  Управляет тем, как значение расстояния изменяется перед тем, как быть возвращённым.\
  Все значения Distance2\* относятся ко 2-му ближайшему узлу, а не к ближайшему.
  * <mark style="color:purple;">`CellValue (cell)`</mark>
  * <mark style="color:purple;">`Distance (1)`</mark>
  * <mark style="color:purple;">`DistanceSquared (sq)`</mark>
  * <mark style="color:purple;">`DistanceInverse (inv)`</mark>
  * <mark style="color:purple;">`DistanceLog (log)`</mark>
  * <mark style="color:purple;">`DistanceExp (exp)`</mark>
  * <mark style="color:purple;">`Distance2 (2)`</mark>
  * <mark style="color:purple;">`Distance2Add (2add)`</mark>
  * <mark style="color:purple;">`Distance2Add (2sub)`</mark>
  * <mark style="color:purple;">`Distance2Add (2mul)`</mark>
  * <mark style="color:purple;">`Distance2Add (2div)`</mark>
  * <mark style="color:purple;">`Distance2Sq (2sq)`</mark>
  * <mark style="color:purple;">`Distance2Inv (2inv)`</mark>
  * <mark style="color:purple;">`Distance2Log (2log)`</mark>
  * <mark style="color:purple;">`Distance2Exp (2exp)`</mark>
  * <mark style="color:purple;">`Edge (e)`</mark>
  * <mark style="color:purple;">`Rounded (r)`</mark>
  * <mark style="color:purple;">`NoiseLookup (n)`</mark>\
    **Дополнительные параметры NoiseLookup:**
    * <mark style="color:red;">`CellularNoiseLookup (cN)`</mark>\
      При использовании типа возврата NoiseLookup, управляет тем, какой базовый шум накладывается поверх cellular-шума.
      * <mark style="color:purple;">`Perlin (Pe)`</mark>
      * <mark style="color:purple;">`OpenSimplex2 (Si)`</mark>
      * <mark style="color:purple;">`OpenSimplex2S (Sm)`</mark>
      * <mark style="color:purple;">`Value (Va)`</mark>
      * <mark style="color:purple;">`ValueCubic (VC)`</mark>
      * <mark style="color:purple;">`White (Wh)`</mark>
      * <mark style="color:purple;">`Cellular (Ce)`</mark>
    * <mark style="color:red;">`CellularNoiseLookupFrequency (cF)`</mark>\
      Управляет частотой базового шума.

</details>

### Параметры Shard-шума

<details>

<summary>Дополнительные параметры Shard-шума</summary>

* <mark style="color:red;">`Sharpness (h)`</mark>\
  Обычно `0..1.0`\
  Управляет резкостью узора для Shard-шума. Более высокие значения дают более чёткие грани узора, тогда как низкие значения делают его более размытым.

</details>

### Параметры Gabor-шума

<details>

<summary>Дополнительные параметры Gabor-шума</summary>

* <mark style="color:red;">`GaborRadius (gR)`</mark>\
  Управляет размером каждого ядра.
* <mark style="color:red;">`GaborFrequency (gF)`</mark>\
  Управляет плотностью полос.\
  Отдельно от обычного параметра <mark style="color:red;">`Frequency (f)`</mark>, который масштабирует всё поле шума.
* <mark style="color:red;">`GaborFrequencySpread (gFs)`</mark>\
  Управляет тем, насколько может отличаться частота каждого импульса.
* <mark style="color:red;">`GaborOrientation (gO)`</mark>\
  Задаёт направление полос в виде вектора. По умолчанию `(1,0,0)`.
* <mark style="color:red;">`GaborOrientationJitter (gJ)`</mark>\
  Случайно поворачивает каждый импульс в диапазоне `0..1`. При `1` ориентация полностью случайна.
* <mark style="color:red;">`GaborImpulsesPerCell (gN)`</mark>\
  Задаёт количество ядер на ячейку. Ограничено значением `8`.
* <mark style="color:red;">`GaborMagnitude (gM)`</mark>\
  Управляет контрастом.

</details>

### Параметры фрактального шума

<details>

<summary>Параметры фрактального шума</summary>

* <mark style="color:red;">`FractalType (fT)`</mark>\
  Задаёт тип используемого фрактального шума.
  * <mark style="color:purple;">`None (N)`</mark>
  * <mark style="color:purple;">`FBm (F)`</mark>
  * <mark style="color:purple;">`Ridged (R)`</mark>
  * <mark style="color:purple;">`PingPong (P)`</mark>\
    **Дополнительный параметр PingPong-фрактала:**
    * <mark style="color:red;">`PingPongStrength (fP)`</mark>

**Если выбран тип фрактала, отличный от `None`:**

* <mark style="color:red;">`Octaves (fO)`</mark>\
  Задаёт количество слоёв фрактального шума.
* <mark style="color:red;">`Lacunarity (fL)`</mark>\
  Задаёт масштаб каждого слоя фрактала. Значения >1 фактически увеличивают частоту для каждого слоя, значения <1 фактически уменьшают частоту для каждого слоя.
* <mark style="color:red;">`Gain (fG)`</mark>\
  Задаёт относительную силу каждого слоя фрактала. Значения <1 будут уменьшать силу с каждым слоем, значения >1 — увеличивать.
* <mark style="color:red;">`WeightedStrength (fW)`</mark>\
  Задаёт то, насколько сила каждого слоя зависит от значения шума.

</details>

### Параметры Domain Warp

<details>

<summary>Параметры Domain Warp</summary>

* <mark style="color:red;">`DomainWarpType (wT)`</mark>\
  Задаёт тип используемого искажения пространства (domain warp).
  * <mark style="color:purple;">`None (N)`</mark>
  * <mark style="color:purple;">`BasicGrid (G)`</mark>
  * <mark style="color:purple;">`OpenSimplex2 (S)`</mark>
  * <mark style="color:purple;">`OpenSimplex2Reduced (R)`</mark>
  * <mark style="color:purple;">`Flow (F)`</mark>
  * <mark style="color:purple;">`Turbulence (T)`</mark>

**Если выбран тип Domain Warp, отличный от `None`:**

* <mark style="color:red;">`DomainWarpFreq (wF)`</mark>\
  Задаёт частоту для domain warp.
* <mark style="color:red;">`DomainWarpOct (wO)`</mark>\
  Задаёт количество слоёв для domain warp.
* <mark style="color:red;">`DomainWarpGain (wG)`</mark>\
  Задаёт относительную силу каждого слоя domain warp.
* <mark style="color:red;">`DomainWarpAmp (wA)`</mark>\
  Задаёт общую амплитуду (силу) domain warp.
* <mark style="color:red;">`DomainWarpFrac (wC)`</mark>\
  Задаёт специфичный для domain warp тип фрактала.
  * <mark style="color:purple;">`None (N)`</mark>
  * <mark style="color:purple;">`DomainWarpIndependent (I)`</mark>
  * <mark style="color:purple;">`DomainWarpProgressive (P)`</mark>
* <mark style="color:red;">`DomainWarpLacunarity (wl)`</mark>\
  Задаёт масштаб каждого слоя domain warp.

</details>

## Примеры

**`Value(Seed:123,Frequency:0.04)`**

<figure><img src="../.gitbook/assets/2024-01-10_20.38.35.png" alt=""><figcaption></figcaption></figure>

**`Cellular(cellularDistanceFunction:Euclidean,cellularReturnType:NoiseLookup,cellularNoiseLookup:Perlin,cellularNoiseLookupFrequency:0.2,Frequency:0.1)`**

_Тот же шум, но с использованием всех сокращений:_ **`Ce(cD:e,cR:n,cN:Pe,cF:.2,F:.1)`**

<figure><img src="../.gitbook/assets/2024-01-10_20.41.26.png" alt=""><figcaption></figcaption></figure>
