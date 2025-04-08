
<br><br>

## Импортёры/Экспортёры
- [Object Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-OBJECT)
- [Skl/Skls Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-Skl-Skls)
- [OGF Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-OGF)
- [OMF Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-OMF)
- [Details Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-Details)
- [Anm Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-Anm)
- [Scene Selection Импорт/Экспорт](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Format-Scene-Selection)

<br><br/>

## Влияние экспорта на объекты
Во время экспорта аддон не изменяет исходные объекты сцены. Вместо этого все изменения объектов происходят в ОЗУ, не влияя на экспортируемые объекты. Например, применение модификаторов, ключей формы, триангуляция не затрагивает экспортируемые объекты, но их влияние учитывается в сохранённой геометрии.

<br><br/>

## Модификаторы при экспорте
Во время экспорта, аддон учитывает модификаторы у объекта. Модификаторы у исходного экспортируемого объекта не применяются и остаются без изменений.

<br><br/>

## Триангуляция
Во время экспорта, аддон сохраняет триангулированную геометрию, не влияя на исходные экспортируемые меши (геометрия экспортируемых объектов может содержать четырёхугольники и N-гоны).

<br><br/>

## Ключи Формы
При экспорте аддон учитывает ключи формы ([Shape Keys](https://docs.blender.org/manual/en/3.6/animation/shape_keys/index.html)). Можно создавать и смешивать более одного ключа формы. Во время экспорта ключи формы у исходного объекта не удаляются.

<br><br>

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

## Экспорт, когда у материала несколько изображений
Если материал имеет более одной ноды `Tex Image`, то аддон попытается автоматически определить основную текстуру:

- Если к шейдеру к сокету базового цвета подсоединена нода с изображением, то она будет использоваться при экспорте. Это позволяет к ноде подсоединить несколько изображений для карты нормалей, карты бликов, карты свечения, так как при экспорте будет использоваться только изображения из сокета базового цвета. Если шейдеров несколько, то будет использован тот, который подключён к активной ноде `Material Output`.

- Если ноды шейдера нет или к шейдеру не подключена нода изображения, то аддон будет использовать активную ноду `Tex Image`.

- Если активной ноды `Tex Image` нет, то аддон будет использовать выделенную ноду `Tex Image`, если выделена одна.

- Если материал имеет больше одного изображения и выделено больше одной ноды `Tex Image`, то аддон не сможет найти нужное изображение и выдаст ошибку [Material has more than one texture](https://github.com/PavelBlend/blender-xray/wiki/Errors#material-has-more-than-one-texture).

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
