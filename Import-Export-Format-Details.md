
<br><br/>

## Описание
Работа с форматом `*.details`. Описание импорта/экспорта.

<br><br/>

## Параметры импорта
- [Models in Row](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#models-in-row)
- [Import Slots](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#import-slots)
- [Format Version](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#format-version)

<br><br/>

## Параметры экспорта
- [Format Version](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#format-version)
- [Texture Names from Image Paths](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#texture-names-from-image-paths)

<br><br/>

## Версии формата
При импорте файлов от билда `1569` до `ЗП`, параметр `Format Version` не имеет никакого влияния. Этот параметр нужен при импорте файлов от билда `1096` до `1558`.

<br><br/>

## Слоты
Трава на локации задаётся слотами. Каждый слот - это параллелепипед с шириной и длиной 2 м. Высота каждого слота индивидуальна. В игре покрываются травой те полигоны статичной геометрии, которые находятся внутри слота. Каждый слот имеет параметры: плотность травы, коэффициенты освещения, идентификаторы моделей.

<br><br/>

## Цвета detail моделей
Каждый слот травы может иметь от 0 до 4 (включительно) моделей травы. Модели слотов импортируются как изображения. Цвета пикселей совпадают с цветами detail моделей, которые указываются в параметре [Detail Color](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object#detail-color). При импорте `*.details` аддон создаёт [палитру цветов](https://docs.blender.org/manual/en/3.6/sculpt_paint/brush/brush_settings.html#color-palette) с именем `details meshes pallete`, которую можно использовать при рисовании в `blender`. Чёрный цвет означает отсутствие меша. Количество цветов равно 63 (без чёрного цвета). Количество мешей в `*.details` файле должно быть не больше 63.

<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
