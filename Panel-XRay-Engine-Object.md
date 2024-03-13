
<br><br/>
<br><br/>
<br><br/>

# Описание
На этой странице описана панель `X-Ray Engine: Object`.

<br><br/>
<br><br/>
<br><br/>

# Расположение
Окно `Properties`, вкладка `Object`.

<br><br/>
<br><br/>
<br><br/>

# Параметры из блока `Object`

<br><br/>

## Object
Если включён, то объект является root-объектом.

<br><br/>

## Type
Тип объекта.
- `Static` - статичный (геометрия уровня).
- `Dynamic` - динамический (объект со скелетом).
- `Progressive Dynamic` - динамический с уровнями детализации (в игре объект будет изменять количество полигонов, в зависимости от расстояния до игровой камеры).
- `HOM` - отсекатель геометрии на уровне (используется для создания `level.hom` файлов).
- `Multiple Usage` - многократно используемые объекты (деревья, транспорт, камни и т. д.).
- `Sound Occluder` - отсекатель звука на уровне (используется для создания `level.som` файлов).
- `Custom` - настраиваемый (тип объекта реализован в виде флагов, поэтому этот тип имеет возможность произвольно задавать каждый флаг).

<br><br/>

## HQ Export
Параметр, который аналогичен параметру `HQ Geometry` в `Actor Editor` из `X-Ray SDK` `0.7`. Если включён, то при экспорте `*.object` файла в `*.ogf` с помощью `Actor Editor`, не будет использована оптимизация мешей.

<br><br/>

## LOD Reference
Строка, которая указывает относительный путь к `*.ogf` файлу `LOD`-модели.

<br><br/>

## Export Path
TODO

<br><br/>

## User Data
Строка, которая указывает пользовательские данные.

<br><br/>

## Motions
TODO

<br><br/>

## Play Active Motion
TODO

<br><br/>

## Custom Names
TODO

<br><br/>

## Show
TODO

<br><br/>

## Dependency
TODO

<br><br/>

## Motion Refs
TODO

<br><br/>

## Load Active Motion Refs
TODO

<br><br/>

## Owner Name
Автор модели.

<br><br/>

## Created Time
Время создания модели.

<br><br/>

## Moder Name
Модифицирующий модели.

<br><br/>

## Modified Time
Дата модификации модели.

<br><br/>
<br><br/>
<br><br/>

# Параметры из блока `Details`

<br><br/>

## Details
TODO

<br><br/>

## No Waving
Если включён, то модели травы не будут колыхаться от ветра.

<br><br/>

## Min Scale
Минимальный размер.

<br><br/>

## Max Scale
Максимальный размер.

<br><br/>

## Detail Index
Номер модели в файле `*.details`.

<br><br/>

## Detail Color
Цвет детальной модели. Используется только внутри блендера. Это значение не сохраняется в файл при экспорте в `*.details`. При изменении параметра `Detail Index`, цвет автоматически сгенерируется заново. Этот параметр можно скопировать для использования при рисовании в окне `Image Editor` или при рисовании по модели в режиме `Texture Paint` в окне `3D Veiwport`.

<br><br/>

## Meshes Object
Указывает объект, который является родителем для мешей растительности. Меши растительности должны иметь в качестве родителя этот объект.

<br><br/>

## Slots Base Object
Указывает объект, который задаёт нижнюю границу слотов.

<br><br/>

## Slots Top Object
Указывает объект, который задаёт вехнюю границу слотов.

<br><br/>

## Format
Формат освещения.
- `Builds 1569-CoP` - формат для `*.details` файлов из билдов, начиная от `1569` до `ЗП`. Содержит три компонента: свет от статичных источников света, тени от солнца, хэми освещение.
- `1096-1558` - формат для `*.details` файлов из билдов, начиная от `1096` до `1558`. Содержит один общий компонент освещения.

<br><br/>

## Lights
Указывает изображение для статичного света (для формата `Builds 1569-CoP`) или общий свет (для формата `1096-1558`).

<br><br/>

## Hemi
Указывает изображение для hemi освещения.

<br><br/>

## Shadows
Указывает изображение для теней от солнца.

<br><br/>

## Mesh 0/1/2/3
Эти четыре параметра указывают четыре изображения, которые задают плотность и вид травы. Каждый слот травы может иметь до четырёх моделей травы. Поэтому трава задаётся четырьмя изображениями. Чёрные пиксели на данных изображениях означают отсутствие меша. Модель травы задаётся в `RGB` компонентах изображения. Цвет моделей можно скопировать из параметра [Detail Color](#Detail-Color). Плотность травы задаётся с помощью `Alpha`-канала изображения.

<br><br/>
<br><br/>
<br><br/>

# Операторы из блока `Details`

<br><br/>

## Pack Details Images
Упаковывает все изображения, которые указаны в параметрах в блоке `Details`. Этот параметр используется для того, чтобы автоматически упаковать все изображения в `blend`-файл. Обычно данный оператор запускается после редактирования изображений, чтобы не потерять изменения после перезагрузки `blend`-файла. Данный оператор аналогичен оператору `Image` > `Pack` из окна `Image Editor`, только выполняет упаковку сразу для всех изображений за раз. 

<br><br/>
<br><br/>
<br><br/>

# Параметры из блока `Level`

<br><br/>

## Level
TODO

<br><br/>

## Type
TODO

<br><br/>

## Sectors Object
TODO

<br><br/>

## Portals Object
TODO

<br><br/>

## Lights Object
TODO

<br><br/>

## Glows Object
TODO

<br><br/>

## Visual Type
TODO

<br><br/>

## Use Fastpath Geometry
TODO

<br><br/>

## Color Scale: Light, Hemi, Sun
TODO

<br><br/>

## Color Bias: Light, Hemi, Sun
TODO

<br><br/>

## Sector Front
TODO

<br><br/>

## Sector Back
TODO

<br><br/>

## Controller
TODO

<br><br/>

## Light Type
TODO

<br><br/>

## Diffuse
TODO

<br><br/>

## Specular
TODO

<br><br/>

## Ambient
TODO

<br><br/>

## Cutoff Range
TODO

<br><br/>

## Falloff
TODO

<br><br/>

## Constant Attenuation
TODO

<br><br/>

## Linear Attenuation
TODO

<br><br/>

## Quadratic Attenuation
TODO

<br><br/>

## Inner Angle Theta
TODO

<br><br/>

## Outer Angle Phi
TODO

<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
