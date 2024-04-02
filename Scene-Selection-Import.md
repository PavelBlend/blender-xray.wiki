
<br><br>

## Как импортировать `*.level` файлы?

<br><br>

**Оглавление**
* [Об импортёре `Scene Selection`](#about-scene-selection)
* [Как создать файл `*.level`](#create-level)
* [О форматах `*.level`](#level-formats)
* [Настройка аддона](#addon-settings)

<br><br>

<a name="about-scene-selection">**Об импортёре `Scene Selection`**</a>  

Импортёр `Scene Selection` импортирует выделение из `X-Ray SDK`. Выделение - это список выделенных объектов, который сохранён в отдельный `*.level` файл. Поддерживается импорт объектов только из режима `Object`. Объекты из режимов `Light`, `Glow`, `Spawn Element` и т. д. не поддерживаются.

![scene_selection_modes](https://github.com/PavelBlend/blender-xray/assets/7983249/d951e516-ec4d-466a-85b8-24645186a6f5)

<br><br>

<a name="create-level">**Как создать файл `*.level`**</a>  

Чтобы создать файл `*.level`, нужно сделать следующее:

- Открыть `LevelEditor`
- Открыть локацию с помощью меню `File` > `Open`
- Перейти в режим `Object`, если установлен другой режим (см. скриншот выше)
- Выделить объекты, которые нужно импортировать в `blender`
- Сохранить выделение с помощью меню `File` > `Save Selection As..`

После этого будет создан файл с расширением `.level`, который можно импортировать в `blender`.

![01](https://github.com/PavelBlend/blender-xray/assets/7983249/fff21ffc-6248-4d69-8d09-d04da5aa12bd)

<br><br>

<a name="level-formats">**О форматах `*.level`**</a>  

В `X-Ray SDK` два формата `.level`:
- основной файл локации (хранится в `rawdata\levels` или в `rawdata\maps`)
- список выделенных объектов `Scene Selection`

Аддон поддерживает только импорт выделенных объектов `Scene Selection`. Основные файлы локации из папки `rawdata\levels` или из `rawdata\maps` не хранят объекты. Объекты хранятся в `scene_objects.part` файлах. Чтобы импортировать `*.part` файлы, используйте `Scene Objects (.part)` импортёр:

![scene_object_part_import](https://github.com/PavelBlend/blender-xray/assets/7983249/79d61979-d576-464b-a97c-3bc7369c2694)

<br><br>

<a name="addon-settings">**Настройка аддона**</a>  

Файлы `*.level` - это список объектов, а не сами объекты. Объекты хранятся в `*.object` файлах в папке `rawdata\objects`. Для того, чтобы корректно импортировать `*.level`, нужно обязательно указать папку `Objects Folder` в настройках аддона, чтобы импортёр знал, где искать объекты:

![scene_selection_objects_folder](https://github.com/PavelBlend/blender-xray/assets/7983249/2141f2b1-1884-479d-90b0-a041c538892a)

<br><br>

<a name="addon-settings">**Параметр Export Path**</a>  

Если аддон настроен, то все импортированные в `blender` объекты будут иметь параметр `Export Path`:

![010](https://github.com/PavelBlend/blender-xray/assets/7983249/0ef4f6cd-37e0-4d69-aa7a-06979fddec05)

Этот параметр будет использоваться для экспорта. Он указывает из какой папки взят объект. Например, для деревьев значение будет `trees\new_trees\`. Этот параметр позволит сделать корректный экспорт в `*.level`. Относительный путь к `*.object` файлу вычисляется так: `Export Path` + `Имя объекта`. Если имя объекта в конце имеет цифры (например, `object_name.004`), то цифры не будут учитываться. Расширение `.object` так же не учитывается.

Если имя объекта `trees_topol_1_01`, а `Export Path` равен `trees\new_trees\`, то в `*.level` файл при экспорте попадёт такой относительный путь: `trees\new_trees\trees_topol_1_01`:

![ref](https://github.com/PavelBlend/blender-xray/assets/7983249/de35930f-2629-4386-b7a7-8b61cd144526)

<br><br>

<a name="addon-settings">**Экспорт**</a>  
При экспорте в `Scene Selection`, аддон будет экспортировать выделенные объекты. При импорте `Scene Selection`, аддон создаёт коллекцию, в которую добавляет все объекты файла. Имя коллекции совпадает с именем `*.level` файла. Чтобы сделать экспорт импортированных объектов, нужно выделить все объекты коллекции и сделать экспорт. Для этого нужно в окне `Outliner` вызвать контекстное меню с помощью `ПКМ` по имени коллекции и выбрать пункт `Select Objects`.

![select-objects](https://github.com/PavelBlend/blender-xray/assets/7983249/a2b72a85-dad6-46b4-8616-876a9f7f325a)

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
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
<br><br>
