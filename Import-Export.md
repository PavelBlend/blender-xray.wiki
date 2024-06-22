
<br><br>

## Импортёры/Экспортёры
- [Object импорт/экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-OBJECT)
- [OGF Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-OGF)
- [Scene Selection Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-Scene-Selection)

<br><br/>

## Модификаторы при экспорте
Во время экспорта, аддон учитывает модификаторы у объекта. Модификаторы у исходного экспортируемого объекта не применяются и остаются без изменений.

<br><br/>

## Точки в имени файла
Нельзя сохранять файлы, в имени которых есть более одной точки. Если точек более одной, то аддон заменит лишние на нижнее подчёркивание и выдаст предупреждение [File name contains more than one dot. The file has been renamed](https://github.com/PavelBlend/blender-xray/wiki/Warnings#file-name-contains-more-than-one-dot-the-file-has-been-renamed). Это нужно из-за того, что `X-Ray SDK` не правильно обрабатывает файлы, у которых в имени больше одной точки.

<br><br/>

## Трансформации объектов
В стандартном случае объект должен иметь такие трансформации:
- позиция: `0.0`, `0.0`, `0.0`
- вращение: `0.0`, `0.0`, `0.0`
- масштаб: `1.0`, `1.0`, `1.0`

В остальных случаях может быть особое поведение при экспорте.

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
<br><br/>
<br><br/>
<br><br/>
