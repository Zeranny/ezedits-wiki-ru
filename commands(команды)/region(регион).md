# Регион

Различные команды, работающие внутри выбранного региона.

### `//ezvines`

<details>

<summary>Лианы</summary>

**`//ezvines <mask> <pattern> [percentage] [min_length] [max_length]`**

**`Псевдоним: //vines`**

* **Маска**: Задаёт маску блоков, от которых будут свисать «лианы».&#x20;
* **Паттерн**: Определяет паттерн размещаемых блоков.&#x20;
* **Процент** (По умолчанию: 10%): Задаёт процент блоков, от которых будут свисать лианы.&#x20;
* **Мин. длина** (По умолчанию: 2): Задаёт минимальную длину лиан.&#x20;
* **Макс. длина** (По умолчанию: 5): Задаёт максимальную длину лиан.

<img src="../.gitbook/assets/ezvines_mask.gif" alt="" data-size="original"> **`<mask>`**

<img src="../.gitbook/assets/ezvines_percentage.gif" alt="" data-size="original"> **`[percentage]`**

<img src="../.gitbook/assets/ezvines_length.gif" alt="" data-size="original"> **`[min_length] [max_length]`**

</details>

### `//ezmoss`

<details>

<summary>Мох</summary>

**`//ezmoss <pattern> [amount] [smooth_radii] [smooth_iterations]`**

**`Псевдоним: //moss`**

* **Паттерн**: Определяет паттерн блоков, используемый для мха.&#x20;
* **Количество** (По умолчанию: 2.0): Задаёт количество размещаемого мха. Допускаются десятичные значения, сами значения достаточно условны.&#x20;
* **Радиусы сглаживания** (По умолчанию: 1): Задаёт радиусы сглаживания при размещении мха. Можно указать один радиус или три значения через запятую в порядке Восток/Запад, Верх/Низ, Север/Юг.&#x20;
* **Итерации сглаживания** (По умолчанию: 5): Задаёт количество применяемых итераций сглаживания.

<img src="../.gitbook/assets/ezmoss_amount.gif" alt="" data-size="original"> **`[amount]`**

<img src="../.gitbook/assets/ezmoss_radius.gif" alt="" data-size="original"> **`[smooth_radii]`**

<img src="../.gitbook/assets/ezmoss_radii.gif" alt="" data-size="original"> **`[smooth_radii]`**

<img src="../.gitbook/assets/ezmoss_iterations.gif" alt="" data-size="original"> **`[smooth_iterations]`**

</details>

### `//ezslabmerge`

<details>

<summary>Объединение плит</summary>

**`//ezslabmerge <mask> [-b] [-t]`**

**`Псевдоним: //slabmerge`**

* **Маска**: Задаёт маску для выбора блоков региона, на которые будет воздействовать команда.&#x20;
* **-b**: Также преобразует нижние плиты в полные блоки.&#x20;
* **-t**: Также преобразует верхние плиты в полные блоки.&#x20;

</details>

### `//ezstatecyle`

<details>

<summary>Переключение состояний</summary>

**`//ezstatecycle <mask> <state>`**

**`Псевдоним: //statecycle`**

* **Маска**: Задаёт маску для выбора блоков региона, на которые будет воздействовать команда.&#x20;
* **Состояние**: Указывает значение состояния блока, которое будет циклически переключаться для каждого блока в выделении.

</details>
