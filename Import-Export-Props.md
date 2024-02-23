На этой странице описаны параметры импорта/экспорта.

<br><br/>

**Оглавление**
* [Параметры импорта](#import-props)
    * [Import Motions](#import-motions)
    * [Format Version](#format-version)
    * [Split Mesh by Materials](#split-mesh-by-materials)
    * [Add Actions to Motion List](#add-actions-to-motion-list)
    * [Filter Motions](#filter-motions)
    * [Import Bone Parts](#import-bone-parts)
    * [Import Bone Properties](#import-bone-properties)
    * [Create Linked Camera](#create-linked-camera)
    * [Models in Row](#models-in-row)
    * [Import Slots](#import-slots)
<br><br/>
* [Параметры экспорта](#export-props)
    * [Format Version](#format-version)
    * [Export Motions](#export-motions)
    * [Smoothing](#smoothing)
    * [Texture Names from Image Paths](#texture-names-from-image-paths)
    * [High Quality Motions](#high-quality-motions)
    * [Export Bone Parts](#export-bone-parts)
    * [Export Bone Properties](#export-bone-properties)
    * [Export Mode](#export-mode)
    * [Use Export Paths](#use-export-paths)
<br><br/>
* [Общие параметры](#common-props)
    * [Operator Presets](#operator-presets)

<br><br/>

### <a name="import-props">**Параметры импорта**</a>  

<br><br/>

#### <a name="import-motions">**Import Motions**</a>  
Импорт анимаций, хранящихся внутри файла.
<br><br/>
#### <a name="format-version">**Format Version**</a>  
Версия формата файла. Список всех версий форматов находится здесь: TODO
<br><br/>
#### <a name="split-mesh-by-materials">**Split Mesh by Materials**</a>  
Если данный параметр активирован, то аддон будет корректно обрабатывать и импортировать `*.object` файлы, которые содержат дубликаты треугольников, имеющие разные материалы. Геометрия будет разделена по материалам, но не разделена на разные объекты. Если при импорте файла возникает ошибка `duplicate faces found, ".xr-bad!" vertex groups created (try to use "Split Mesh By Materials" option)`, то данный файл необходимо заново импортировать, но с включённой опцией `Split Mesh By Materials`. Если эту опцию не использовать при импорте таких файлов, то, при редактировании импортированных мешей, могут возникнуть трудности. Желательно включать эту опцию только при необходимости, если аддон выдаёт ошибку `duplicate faces found, ".xr-bad!" vertex groups created (try to use "Split Mesh By Materials" option)`. Если этой ошибки нет, то использовать эту опцию не рекомендуется, так как, если её включить, аддон будет перестраивать геометрию мешей и создадутся разрывы вершин на границах разных материалов. Так же импорт будет работать немного медленнее. Дубликаты треугольников имеет стандартный объект `rawdata\objects\trees\new_trees\trees_topol_1_01.object`, который находится в составе официального X-Ray SDK 0.4. Для большинства 3D редакторов дубликаты полигонов не допустимы и являются ошибкой. Дубликаты треугольников - это те треугольники, которые построены на одних и тех же вершинах (ссылаются на одни и те же индексы (номера) вершин). Такие дубликаты не рекомендуется удалять, если они имеют разные индексы материалов.  
<br><br/>
#### <a name="add-actions-to-motion-list">**Add Actions to Motion List**</a>  
При импорте анимаций добавлять их в список `Motions` активной арматуры.
<br><br/>
#### <a name="filter-motions">**Filter Motions**</a>  
Этот список позволяет выбрать анимации для импорта. Чтобы анимация не была импортирована, нужно снять галочку рядом с её именем. Кнопки внизу списка позволяют изменять выделение. `Select` - выделяет все анимации, `Deselect` - снимает выделение со всех анимаций, `Dups` - снимает выделение с дубликатов, имеющих совпадающие имена с анимациями, которые уже есть в сцене.
<br><br/>
#### <a name="import-bone-parts">**Import Bone Parts**</a>  
Импортировать `Bone Parts` в виде `Bone Groups`.
<br><br/>
#### <a name="import-bone-properties">**Import Bone Properties**</a>  
Импортировать настройки костей. К ним относятся флаги, тип шейпа, настройки шейпов, тип кости, материал, настройки центра масс. При импорте трансформации костей не изменяются.
<br><br/>
#### <a name="create-linked-camera">**Create Linked Camera**</a>  
При импорте анимационных путей, создать и привязать камеру к пустышке, которая имеет анимацию. Используется для редактирования эффектов и полётов камеры.
<br><br/>
#### <a name="models-in-row">**Models in Row**</a>  
Расположить модели травы в линию, чтобы объекты имели уникальные координаты в пространстве и не перекрывали друг друга. Если выключен, то все объекты травы будут находиться в одной точке, в начале координат.
<br><br/>
#### <a name="import-slots">**Import Slots**</a>  
Импортировать слоты для травы. Если выключен, то импортируются только модели травы.
<br><br/>
<br><br/>

### <a name="export-props">**Параметры экспорта**</a>  

<br><br/>

#### <a name="export-motions">**Export Motions**</a>  
Экспортировать анимации. Анимации указываются в списке `Motions` у `root`-объекта.
<br><br/>
#### <a name="smoothing">**Smoothing**</a>  
Указывает, как вычислять границы групп сглаживания при экспорте. Если установлено на `Edges`, то генерирует группы сглаживания только на основе помеченных `Mark Sharp` рёбер (полигоны могут вообще не иметь сглаживания). Если установлено на `Normals`, то границы групп сглаживания будут вычислены по `Split Normals` и сглаживание будет совпадать с тем, как объект выглядит во вьюпорте, так как будет учитываться всё, что влияет на `Split Normals` (`Sharp Edges`, `Smooth Faces`, `Flat Faces`, `Smooth Angle`, различные модификаторы и т. д.).
<br><br/>
#### <a name="texture-names-from-image-paths">**Texture Names from Image Paths**</a>  
Генерировать относительный путь текстуры по пути к изображению и папке `Textures Folder` из настроек аддона. Если выключен, то относительный путь текстуры будет совпадать с именем ноды `Image Texture` материала (для `Cycles Render`) или совпадать с именем текстуры (для `Internal Render` в `2.7x`).
<br><br/>
#### <a name="high-quality-motions">**High Quality Motions**</a>  
Сохранять скелетные анимации в высоком качестве (позиции костей хранятся в 16 битах, вместо 8). Поддерживается только для форматов `ЧН`/`ЗП`.
<br><br/>
#### <a name="export-bone-parts">**Export Bone Parts**</a>  
Экспортировать `Bone Parts`.
<br><br/>
#### <a name="export-bone-properties">**Export Bone Properties**</a>  
Экспортировать настройки костей (шейпы, тип, центр масс, флаги и т. д.).
<br><br/>
#### <a name="export-mode">**Export Mode**</a>  
Режим экспорта анимаций. Если установлено на `Owerwrite`, то весь файл перезапишется. Если `Add` - то при экспорте поверх существующего файла, анимации будут добавлены в него. Если имя анимации совпадает с тем, что в файле, то анимация не будет записана. Будут сохранены только те анимации, которых нет в существующем файле. `Replace` - режим замены. Все анимации будут записаны/добавлены в файл. Если анимации с таким же именем уже есть, то они будут заменены.
<br><br/>
#### <a name="export-mode">**Use Export Paths**</a>  
При экспорте использовать параметр [Export Path]() у экспортируемых объектов, прибавляя его к пути папки экспорта.
<br><br/>
<br><br/>

### <a name="common-props">**Общие параметры**</a>  

<br><br/>

#### <a name="operator-presets">**Operator Presets**</a>  
Список `Operator Presets` позволяет добавлять предустановки для настроек оператора импорта/экспорта. Файлы предустановок сохраняются в папку: `C:\Users\<USER_NAME>\AppData\Roaming\Blender Foundation\Blender\<BLENDER_VERSION>\scripts\presets\operator\`. Чтобы добавить новую предустановку, нужно настроить параметры оператора и нажать кнопку с изображённым плюсом, рядом со списком предустановок. Чтобы установить настройки из предустановки, нужно выбрать из списка `Operator Presets` имя нужной предустановки. Для сброса значений параметров оператора в значения по-умолчанию, нужно из списка выбрать пункт `Restore Operator Defaults`. Для удаления предустановки, нужно выбрать её из списка и нажать кнопку с изображённым с минусом.  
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