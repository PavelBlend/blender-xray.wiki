Данная страница описывает операторы импорта/экспорта `*.object`.
<br><br>

**Оглавление**
TODO

<br><br>


<a name="import-object">**Импорт .object**</a>  
В этом разделе описан импорт `*.object` файлов.  

* <a name="import-object-call-operator">**Вызов оператора импорта .object**</a>  
Импорт `*.object` файлов осуществляется с помощью оператора, который можно вызвать из меню (подробнее о режимах меню см. [compact-import-and-export-menus](https://github.com/PavelBlend/blender-xray/wiki/Preferences#compact-import-and-export-menus)):  
  * `File` > `Import` > `X-Ray` > `Source Object (*.object)` (для компактного режима)  
  * `File` > `Import` > `X-Ray object (.object)` (для стандартного режима)

  Оператор так же можно вызвать с помощью горячих клавиш. По умолчанию клавиша `F8`. Подробнее о горячих клавишах см. [keymap](https://github.com/PavelBlend/blender-xray/wiki/Preferences#keymap).  

* <a name="import-object-used-addon-preferences">**Какие настройки аддона использует оператор импорта .object**</a>  
Список используемых настроек аддона:  
  * [Textures Folder](https://github.com/PavelBlend/blender-xray/wiki/Preferences#textures-folder)  
  * [Objects Folder](https://github.com/PavelBlend/blender-xray/wiki/Preferences#objects-folder)  

  **Замечания:** параметры [GameMtl File](https://github.com/PavelBlend/blender-xray/wiki/Preferences#gamemtl-file), [EShader File](https://github.com/PavelBlend/blender-xray/wiki/Preferences#eshader-file), [CShader File](https://github.com/PavelBlend/blender-xray/wiki/Preferences#cshader-file) не влияют на импорт `.object`.  

* <a name="import-object-used-properties">**Какие свойства аддона заполняет оператор импорта .object**</a>  
TODO: добавить список, после их описания в разделе Документация > Параметры > Object, Material, Mesh...  

* <a name="import-object-errors">**Возможные ошибки при импорте .object**</a>  
Если возникает ошибка при импорте, то импорт был приостановлен и `*.object` файл не удаётся импортировать.  
  * <a name="import-object-errors-no-files-selected">**No files selected**</a>  
Данная ошибка возникает, если при импорте в файловом проводнике `blender` не было выделено ни одного `*.object` файла.  
  * <a name="import-object-errors-format-not-recognised">**Format of "FILE" not recognised**</a>  
Данная ошибка возникает, если расширение импортируемого файла отличается от `.object`. Может возникнуть, если в проводнике `blender` отключить фильтрацию файлов по расширению, выбрать и импортировать файл с недопустимым расширением.  
  * <a name="import-object-errors-unssuported-object-format-version">**unsupported OBJECT format version**</a>  
Возникает при импорте формата `*.object` не поддерживаемой версии. На данный момент поддерживается только версия 16.  
  * <a name="import-object-errors-unssuported-mesh-format-version">**unsupported MESH format version**</a>  
Возникает при импорте файлов `*.object`, которые хранят не поддерживаемую версию формата мешей. На данный момент поддерживается только версия 17.  
  * <a name="import-object-errors-unssuported-bone-format-version">**unsupported BONE format version**</a>  
Возникает при импорте файлов `*.object`, которые хранят не поддерживаемую версию формата костей. На данный момент поддерживается только версия 2.  
  * <a name="import-object-errors-unknown-vmap-type">**unknown vmap type**</a>  
Эта ошибка возникает, если меш хранит неизвестный тип вершинных карт. На данный момент поддерживаются только uv и weights карты.  
  * <a name="import-object-errors-too-many-duplicated-polygons">**too many duplicated polygons**</a>  
Эта ошибка возникает, если меш хранит слишком большое количество дубликатов треугольников (более 100). Подробнее см. [Split Mesh By Materials](import-object-parametrs-split-mesh-by-materials).

* <a name="import-object-warrnings">**Возможные предупреждения при импорте .object**</a>  
Если возникает предупреждение, то аддон импортирует `*.object` файл либо без изменений, либо видоизменяя его данные для более корректной загрузки. Предупреждения не являются критичными и оповещают пользователя об изменении импортированных данных или о возможных проблемах.  
  * <a name="import-object-warrnings-no-such-file-or-directory">**Error: Cannot read '<FILE_PATH>.dds': No such file or directory**</a>  
Не найден используемый `*.object` файлом `dds` файл текстуры. Вместо `<FILE_PATH>`, может быть любой путь, к примеру: `c:\programs\xray_sdk\ston\ston_bordur`. Как исправить это предупреждение описано здесь: TODO. Если `dds` текстура не найдена, то аддон продолжит импорт и файл загрузится без ошибок, но изображение в `blender` загружено не будет. Вместо загрузки `dds` файла будет создано пустое изображение, которое ссылается на путь к не найденному `dds` файлу. Параметр `File Name` изображения `blender` будет, к примеру, иметь такое значение `c:\programs\xray_sdk\ston\ston_bordur.dds`. Это позволит позже добавить необходимую текстуру в этот путь, без необходимости заново импортировать `*.object` файл.  
  * <a name="import-object-warrnings-no-textures-specified">**No textures folder specified**</a>  
Не указана папка [Gamedata Folder](https://github.com/PavelBlend/blender-xray/wiki/Preferences#gamedata-folder) в настройках аддона. Из-за этого пути к `dds` файлам будут не корректными. Вместо загрузки `dds` файлов, будут созданы пустые изображения, которые имеют значение `File Name`, равным относительному пути к текстуре, который прописан в `.object` файле. Например, `File Name` может иметь примерно такое значение: `ston\ston_bordur.dds`.  
  * <a name="import-object-warrnings-bad-user-data">**Bad userdata**</a>  
Возникает, если `.object` файл содержит `userdata` с недопустимыми символами, которые не поддерживаются кодировкой `cp1251`. Если файл имеет такую `userdata`, то он будет полностью импортирован со всеми свойствами и импорт не будет приостановлен. Единственное, что не будет импортироваться - это некорректные символы в userdata. Они пропускаются и не записываются в параметр `userdata`. Остальные допустимые символы будут сохранены.  
  * <a name="import-object-warrnings-texture-vmap-has-been-renamed">**Texture VMap has been renamed**</a>  
Возникает, если имя uv карты меша отличается от имени uv карты, которое указано у материала. `X-Ray SDK` не чувствителен к регистру имён, поэтому имена `Texture` и `texture` являются идентичными для него, а `blender` чувствителен к регистру, поэтому эти два имени являются независимыми. Данное предупреждение оповещает, что имя uv карты было изменено (например, с `texture` на `Texture`). При этом объект полностью импортируется со всеми данными и не происходит остановки импорта.  
  * <a name="import-object-warrnings-weight-vmap-has-values-that-are-close-to-zero">**Weight VMap has values that are close to zero**</a>  
Данное предупреждение возникает, когда вершина имеет близкое к нулю значение веса для привязки к кости. Аддон установит значения веса на минимально допустимое значение, вместо импорта исходного значения. Это сделано для того, чтобы в `blender` меши не имели вершин, на которые практически не влияют движения костей. Если возникает данное предупреждение, меш всё равно будет импортирован, но с небольшими изменениями весов вершин.  
  * <a name="import-object-warrnings-invalid-face-found">**Invalid face found**</a>  
Данное предупреждение возникает, если меш содержит неправильные треугольники, которые строятся на двух или одной вершинах (вместо трёх). Треугольник должен ссылаться на уникальные номера вершин, а не на повторяющиеся вершины. К, примеру, такие номера вершин для треугольника являются корректными: `7 9 14`, а эти номера являются некорректными: `7 9 9`, `7 14 14`, `7 7 7` и т. д. Неправильные треугольники не импортируются аддоном.  
  * <a name="import-object-warrnings-face-has-already-been-instantiated-with-material">**Face has already been instantiated with material**</a>  
Данное предупреждение возникает, если материалу назначены повторяющиеся треугольники, то есть, материал ссылается на одни и те же треугольники несколько раз. Может возникнуть только в том, случает, если активирован режим `Split Mesh By Materials` при импорте. Повторяющиеся треугольники не пересоздаются и не импортируются, учитывается только первый попавшийся треугольник и все повторяющиеся далее, будут пропущены.  
  * <a name="import-object-warrnings-face-has-already-used-material">**Face has already used material**</a>  
Данное предупреждение возникает, если треугольнику назначено более одного материала. Если аддон встречает такие треугольники, то им будет назначен только первый материал, а остальные будут пропускаться и игнорироваться. Может возникнуть только в том, случает, если выключена галочка `Split Mesh By Materials` при импорте.  
  * <a name="import-object-warrnings-duplicate-faces-found">**Duplicate faces found, ".xr-bad!" vertex groups created**</a>  
Данное предупреждение возникает только тогда, когда включён режим `Split Mesh By Materials` при импорте. В этом режиме треугольники разделяются по материалам. Некоторые треугольники могут опираться на одни и те же вершины, но иметь разный материал. В режиме `Split Mesh By Materials` корректно импортируются дубликаты треугольников, имеющие разные материалы. Но если меш имеет дубликаты треугольников с одинаковыми материалами, то аддон выдаст данное предупреждение и дубликаты с одинаковыми материалами будут вынесены в отдельную часть меша (будут созданы новые вершины для дубликатов) и назначены в группу вершин `.xr-bad!`.  
  * <a name="import-object-warrnings-duplicate-faces-found-ty-to-use-option">**Duplicate faces found, ".xr-bad!" vertex groups created (try to use "Split Mesh By Materials" option)**</a>  
Данное предупреждение возникает только тогда, когда отключён режим `Split Mesh By Materials` при импорте. Это предупреждение говорит о том, что импортируемый меш имеет дубликаты треугольников (треугольники, которые построены на одних и тех же вершинах). Дубликаты будут добавлены в группу вершин `.xr-bad!`. Такие меши желательно импортировать с опцией `Split Mesh By Materials`, чтобы меш импортировался корректно. Дубликаты треугольников являются недопустимыми для большинства 3D редакторов.  
  * <a name="import-object-warrnings-bone-vmap-will-be-renamed">**Bone VMap: will be renamed**</a>  
Данное предупреждение возникает тогда, когда в `*.object` файле имя кости не совпадает с именем группы вершин, которая привязана к данной кости. Чтобы в `blender` корректно привязать группу вершин к кости, нужно чтобы имя кости совпадало с именем группы вершин. Но формат `*.object` позволяет иметь отдельно имя кости и имя группы вершин. Если имена отличаются, то аддон выводит данное предупреждение, которое оповещает, что будут переименованы группы вершин так, чтобы их имена были идентичны именам костей.  
  * <a name="import-object-warrnings-bone-vmap-is-already-renamed">**Bone VMap: is already renamed**</a>  
Данное предупреждение возникает, если аддон встретил имя группы вершин, отличающееся от имени кости, но не требует изменение имени, так как уже была переименована. См. предыдущее предупреждение `Bone VMap: will be renamed`.  
  * <a name="import-object-warrnings-bone-parent-isnt-found">**Bone parent isn't found**</a>  
Данное предупреждение возникает, если не найден родитель для кости. Кость должна иметь в качестве родителя существующую кость. Имя родителя должно совпадать с именем одной кости скелета.  
  * <a name="import-object-warrnings-not-supported-yet">**Not supported yet! bone name != bone def2**</a>  
TODO (проверить, возможно никогда не возникает)  
  * <a name="import-object-warrnings-unsupported-bone-shape-type">**Unsupported bone shape, using default**</a>  
Данное предупреждение возникает, если кость имеет неподдерживаемый тип формы. Тип формы будет установлен в значение по-умолчанию. На данный момент поддерживаются следующие типы: `None`, `Box`, `Sphere`, `Cylinder`.  
  * <a name="import-object-warrnings-unsupported-bone-ikjoint-type">**Unsupported bone ikjoint type, using default**</a>  
Данное предупреждение возникает, если кость имеет неподдерживаемый тип сустава. Тип сустава будет установлен в значение по-умолчанию. На данный момент поддерживаются следующие типы: `None`, `Rigid`, `Joint`, `Cloth`, `Wheel`, `Slider`.  

* <a name="import-object-parametrs">**Параметры оператора импорта .object**</a>  
В этом разделе описаны параметры оператора импорта `.object`.  
  * <a name="import-object-parametrs-operator-presets">**Operator Presets**</a>  
Список `Operator Presets` позволяет добавлять предустановки для настроек оператора импорта `.object`. Файлы предустановок сохраняются в папку: `C:\Users\<USER_NAME>\AppData\Roaming\Blender Foundation\Blender\<BLENDER_VERSION>\scripts\presets\operator\xray_import.object\`. Чтобы добавить новую предустановку, нужно настроить параметры оператора и нажать кнопку с изображённым плюсом, рядом со списком предустановок. Чтобы установить настройки из предустановки, нужно выбрать из списка `Operator Presets` имя нужной предустановки. Для сброса значений параметров оператора в значения по-умолчанию, нужно из списка выбрать пункт `Restore Operator Defaults`. Для удаления предустановки, нужно выбрать её из списка и нажать кнопку с изображённым с минусом.  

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
