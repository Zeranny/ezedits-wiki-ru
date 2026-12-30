# Сглаживание блоками

Создавайте и размещайте формы, а также выполняйте редактирование с использованием блоков различной формы, таких как плиты, ступени, слои снега, уровни воды и т. д.

### На данный момент поддерживаются следующие команды:

[Команды деформации (//ezdeform)](<../commands(команды)/deformation(деформация)/README(деформация).md>)

[Команды размещения (//ezplace, //ezarray, //ezscatter)](<../commands(команды)/placement(размещение)/README(размещение).md>)

[Команды сплайнов (//ezspline)](<../commands(команды)/spline(сплайны)/README(сплайны).md>)

[Команды сглаживания (//ezsmooth, //ezinflate, //ezdeflate, //ezsmoothblocks)](<../commands(команды)/smoothing(сглаживание).md>)

[Команды поверхностей (//ezsurface)](<../commands(команды)/surface(поверхность).md>)

### Как использовать

Добавьте флаг <mark style="color:orange;">**`-w <profile>`**</mark> при использовании одной из поддерживаемых(!) команд.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

Сравнение генерации шумового сплайна с профилем SlabsOnly и без него.

* `//ezspline noise ##grayscale 20`

- `//ezspline noise ##grayscale 20`` `<mark style="color:orange;">**`-w Slabs`**</mark>

![](../.gitbook/assets/Smoothblocks_example3.gif)



Сравнение вставки повёрнутой схемы гриба с профилем SlabsOnly и без него.

* `//ezplace Clipboard Aim`
* `//ezplace Clipboard Aim`` `<mark style="color:orange;">**`-w Slabs`**</mark>

![](../.gitbook/assets/Smoothblocks_example5.gif)

</details>

### Профили

Существуют разные профили сглаживания блоками. Например, один может использовать только плиты, другой — ступени и плиты, а ещё один — также ступени и плиты, но с другими ориентациями. Каждый пресет был задан вручную для достижения определённого результата. Каждый пресет использует свой набор блоков различной формы. Мы назвали каждый пресет по тем блокам, которые он использует. В зависимости от сложности некоторые из них могут выполняться дольше других.

<figure><img src="../.gitbook/assets/Smoothblocks_example13.png" alt=""><figcaption></figcaption></figure>

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

Сравнение <mark style="color:blue;">**`//ezspline 3d ch smooth_sandstone -w <profile>`**</mark>

Без сглаживания блоками\
![](../.gitbook/assets/Smoothblocks_example11.png)\


-w Slabs\
![](../.gitbook/assets/Smoothblocks_example10.png)\


-w SlabsAndStairs\
![](../.gitbook/assets/Smoothblocks_example9.png)\


-w SlabsAndStairs2D\
![](../.gitbook/assets/Smoothblocks_example8.png)\


-w Layers\
![](../.gitbook/assets/Smoothblocks_example7.png)

</details>

### Материалы

По умолчанию используется блок подходящей формы с <mark style="color:orange;">**наиболее близким цветом**</mark> к указанному [паттерну](https://worldedit.enginehub.org/en/latest/usage/general/patterns/), [палитре](<../palettes(палитры)/palettes-explained(Понятие-палитры).md>) или соответствующему блоку в схеме.

<details>

<summary><mark style="color:blue;">Примеры</mark></summary>

Если вы создаёте [структуру](<../commands(команды)/placement(размещение)/available-structures(доступные структуры).md>) (например, [Icosphere](<../commands(команды)/placement(размещение)/available-structures(доступные структуры).md#icosphere-ic>)) с паттерном <mark style="color:blue;">**`clay`**</mark>, используя профиль сглаживания блоками <mark style="color:blue;">**`Slabs`**</mark>, то, поскольку глиняной плиты не существует, будет использован вариант плиты с **наиболее близким цветом** (определяемым по стандартным текстурам Minecraft). Для глины это будет каменная плита.

![](../.gitbook/assets/Smoothblocks_example1.png)\


Другой пример: ezEdits определил\
\- `deepslate_tile_slab` как наиболее близкая по цвету плита к `gray_concrete`\
\- `smooth_quartz_slab` как наиболее близкая по цвету плита к `white_wool`\
(Исходная схема не содержит `deepslate_tile` или `smooth_quartz`)

![](../.gitbook/assets/Smoothblocks_example12.png)

</details>

Вы также можете <mark style="color:orange;">**переопределить**</mark> материал каждого варианта блока формы, указав материал самостоятельно, например: <mark style="color:orange;">**`-w Slabs(Slab:acacia)`**</mark>. При использовании команд, принимающих палитру, можно задать целую пользовательскую палитру или материалы для каждого варианта блока.

* (Примечание: в настоящее время нельзя переопределять материалы при вставке схем, содержимого буфера обмена или редактировании существующего региона с помощью сглаживания блоками.)
* (Особый случай: чтобы переопределить материалы блоков формы у структур, которым самим требуется поле Паттерн или Палитра, необходимо использовать внутренний параметр "Smoothblocks" вместо флага -w.)

### Покрытие

Параметр покрытия — очень специфичный параметр, который (не напрямую, но фактически) позволяет управлять процентной долей используемых блоков различной формы. 0 означает, что размещаются только полные блоки, а 1 — что каждый блок поверхности будет блоком какой-либо другой формы.

Значение по умолчанию (и математически наиболее точное) — `0.5`.

<details>

<summary>Примеры</summary>

GIF с переходом от `Coverage:0.0` к `Coverage:1.0`.\
![](../.gitbook/assets/Smoothblocks_example14.gif)

Пример команды: `//ezspline basic clay 15 -w SSW(C:0.5)`



Ещё одно сравнение между `C:0.5` и `C:1.0`:

<div><figure><img src="../.gitbook/assets/Smoothblocks_example16.png" alt=""><figcaption><p>Coverage:0.5</p></figcaption></figure> <figure><img src="../.gitbook/assets/Smoothblocks_example15.png" alt=""><figcaption><p>Coverage:1.0</p></figcaption></figure></div>

Обратите внимание, что 0.5 создаёт более плавные и точные контуры, тогда как 1.0 размещает ступень на каждом возможном угловом блоке, жертвуя точностью, но хорошо сочетаясь со стандартным освещением Minecraft.



</details>
