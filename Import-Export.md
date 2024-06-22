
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

## Относительные пути к текстурам
При экспорте аддон генерирует относительные пути к текстурам на основе папки [Textures Folder](https://github.com/PavelBlend/blender-xray/wiki/Preferences-Paths#textures-folder). Для корректной генерации, нужно чтобы начало пути к изображению было идентично пути к `Textures Folder`. Например:

- `Textures Folder` - `X:\sdk\gamedata\textures\`
- Путь к изображению - `X:\sdk\gamedata\textures\act\act_stalker.dds`
- Результат - `act\act_stalker`
 
Если начало пути не идентично, то аддон попытается сгенерировать относительный путь и выдаст предупреждение [Image is not in the textures folder](https://github.com/PavelBlend/blender-xray/wiki/Warnings#image-is-not-in-the-textures-folder). Если имя изображения начинается так же, как и имя папки, в которой оно находится и имеет после начала нижнее подчёркивание, то относительный путь будет включать имя папки. Если начало не совпадает, то относительный путь будет идентичен имени изображения. Например:

- `X:\sdk\gamedata\textures\act\act_stalker.dds` станет `act\act_stalker`
- `X:\sdk\gamedata\textures\act\stalker.dds` станет `stalker`
- `X:\stalker.dds` станет `stalker`
- `X:\test\folder\act_stalker.dds` станет `act_stalker`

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
