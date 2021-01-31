Данная страница описывает плагин для `*.object` формата.
<br><br>

**Оглавление**
TODO

<br><br>

<a name="about-object-files">**Краткое описание файлов object**</a>  
Данные файлы предназначены для `X-Ray SDK`, чтобы хранить 3D контент в исходном несжатом виде без потерь данных. Являются исходными файлами, которые хранят информацию до компиляции в другие игровые сжатые форматы. Формат может хранить следующие основные данные (список не полный):  
* меши  
* материалы  
* кости  
* скелетные анимации  

<a name="opportunities-and-limitations">**Возможности и ограничения формата object**</a>  
Один `*.object` файл может хранить:  
* один и более мешей, если не имеет скелета и только один меш, если имеет скелет  
* один и более материалов  
* скелет может отсутствовать, а может хранится в количестве одного  
* скелет может хранить минимум 1, максимум 64 кости (для `X-Ray SDK 0.4`)  
* скелетных анимаций может не быть, а может хранится одна и более анимаций  
* скелетные анимации не поддерживают `Scale` ключей  
* каждый меш может иметь один и более материалов  
* каждый меш должен иметь одну UV развёртку  
* каждый материал может хранить только одну текстуру  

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

  Список значений по-умолчанию (см. [Defaults](https://github.com/PavelBlend/blender-xray/wiki/Preferences#defaults)):  
  * `Defaults` > `Common` > `SDK Version` - указывает значение по-умолчанию для параметра [Format Version](https://github.com/PavelBlend/blender-xray/wiki/Plugin-.object#format-version-for-import-object) при импорте.  
  * `Defaults` > `Common` > `Motion Prefix Name` - указывает значение по-умолчанию для параметра [Motion Prefix Name](https://github.com/PavelBlend/blender-xray/wiki/Plugin-.object#motion-prefix-name-for-import-object) при импорте.  
  * `Defaults` > `Source Object (.object)` > `Import` > `Import Motions` - указывает значение по-умолчанию для параметра [Import Motions](https://github.com/PavelBlend/blender-xray/wiki/Plugin-.object#import-motions-for-import-object) при импорте.  
  * `Defaults` > `Source Object (.object)` > `Import` > `Split Mesh By Materials` - указывает значение по-умолчанию для параметра [Split Mesh By Materials](https://github.com/PavelBlend/blender-xray/wiki/Plugin-.object#split-mesh-by-materials-for-import-object) при импорте.  
  * `Defaults` > `Source Object (.object)` > `Import` > `Custom Shapes For Bones` - указывает значение по-умолчанию для параметра [Custom Shapes For Bones](https://github.com/PavelBlend/blender-xray/wiki/Plugin-.object#custom-shapes-for-bones-for-import-object) при импорте.  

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
Возникает, если имя uv карты меша отличается от имени uv карты, которое указано у материала. `X-Ray SDK` не чувствителен к регистру имён, поэтому имена `Texture` и `texture` являются идентичными для него, а `blender` чувствителен к регистру, поэтому эти два имени являются независимыми. Данное предупреждение оповещает, что имя uv карты било изменено (например, с `texture` на `Texture`). При этом объект полностью импортируется со всеми данными и не происходит остановки импорта.  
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
TODO  
  * <a name="import-object-warrnings-bone-parent-isnt-found">**Bone parent isn't found**</a>  
TODO  
  * <a name="import-object-warrnings-not-supported-yet">**Not supported yet! bone name != bone def2**</a>  
TODO  
  * <a name="import-object-warrnings-not-supported-yet">**Unsupported PROPERTY-NAME PROPERTY-DESCRIPTION, using default**</a>  
TODO  

* <a name="import-object-parametrs">**Параметры оператора импорта .object**</a>  
В этом разделе описаны параметры оператора импорта `.object`.  
  * <a name="import-object-parametrs-operator-presets">**Operator Presets**</a>  
Список `Operator Presets` позволяет добавлять предустановки для настроек оператора импорта `.object`. Файлы предустановок сохраняются в папку: `C:\Users\<USER_NAME>\AppData\Roaming\Blender Foundation\Blender\<BLENDER_VERSION>\scripts\presets\operator\xray_import.object\`. Чтобы добавить новую предустановку, нужно настроить параметры оператора и нажать кнопку с изображённым плюсом, рядом со списком предустановок. Чтобы установить настройки из предустановки, нужно выбрать из списка `Operator Presets` имя нужной предустановки. Для сброса значений параметров оператора в значения по-умолчанию, нужно из списка выбрать пункт `Restore Operator Defaults`. Для удаления предустановки, нужно выбрать её из списка и нажать кнопку с изображённым с минусом.  

  * <a name="import-object-parametrs-format-version">**Format Version**</a>  
Данный параметр указывает версию для импортируемого `*.object` файла. Доступно два варианта:  
  `SoC` - формат для X-Ray SDK 0.4 (предназначен для Shadow of Chernobyl)  
  `CS/CoP` - формат для X-Ray SDK 0.5, 0.6, 0.7 (предназначен для Clear Sky и Call of Pripyat)  
Единственное различие между этими режимами - это используемый метод импорта сглаживания треугольников. В `SoC` формате сглаживание имеет два типа: `Maya` и `Max`. В этих типах сглаживание реализовано в виде групп сглаживания на уровне треугольников. `Max` тип отличается от `Maya` типа тем, что имеет ограничение на максимальное количество групп сглаживания в 32. В `CS/CoP` формате сглаживание имеет один единственный тип. В этом формате сглаживание указывается на уровне рёбер, что позволяет хранить сглаживание для незамкнутых контуров (в отличие от `SoC` формата, который всегда имеет только замкнутые контуры для групп сглаживания).  

  * <a name="import-object-parametrs-import-motions">**Import Motions**</a>  
Параметр `Import Motions` позволяет импортировать встроенные в `*.object` файл скелетные анимации. Если в `*.object` файле анимации отсутствуют, то данный параметр не имеет никакого влияния. Скелетные анимации могут отсутствовать в `.object` файле по следующим причинам:  
    * Потому, что они хранятся во внешних `*.skls` файлах, а в `*.object` файлах могут быть только ссылки на внешние файлы с анимациями.  
    * Потому, что 3D объект со скелетом не предусматривают использование анимаций.  
    * Потому, что 3D объект не имеет скелета и является статичным.  

  * <a name="import-object-parametrs-motion-prefix-name">**Motion Prefix Name**</a>  
Параметр `Motion Prefix Name` предназначен для модифицирования имени импортируемых анимаций. Активен и вступает в силу только тогда, когда включён параметр [Import Motions](https://github.com/PavelBlend/blender-xray/wiki/Plugin-.object#import-motions-for-import-object). Если отключён, то имя анимации импортируется без изменений. Если включён, то в начало имени анимации добавляется имя файла, содержащего данную анимацию. Так же устанавливается `Export Name` анимации (в списке `Motions`, см. TODO добавить ссылку), что позволит сохранить изначальное имя анимации при экспорте.  
**Примеры использования**: данный параметр позволит импортировать анимации, которые находятся в разных `.object` файлах, но имеют одинаковые имена. Например, в файлах `wpn_ak74_hud.object`, `wpn_ak74u_hud.object` и `wpn_abakan_hud.object` есть анимации `reload`. Если импортировать эти файлы с анимациями без включённой опции `Motion Prefix Name`, то в blender будут импортированы анимации с именами `reload`, `reload.001` и `reload.002`. В таком случае не понятно к какой арматуре относятся эти анимации, пока явно не открыть список `Motions` в панели `Properties` > `Object` > `X-Ray Engine: Object`. Если `Motion Prefix Name` при импорте включён, то имена анимаций будут такими: `wpn_ak74_hud_reload`, `wpn_ak74u_hud_reload`, `wpn_abakan_hud_reload`. Но при экспорте имена анимаций будут одинаковыми, так как в `Export Name` для всех этих анимаций будет установлено имя `reload`. Данный параметр облегчает поиск импортированных анимаций в blender сцене и позволяет иметь уникальные имена анимаций.  

  * <a name="import-object-parametrs-split-mesh-by-materials">**Split Mesh By Materials**</a>  
Если данный параметр активирован, то аддон будет корректно обрабатывать и импортировать `*.object` файлы, которые содержат дубликаты треугольников, имеющие разные материалы. Если при импорте файла возникает ошибка `duplicate faces found, ".xr-bad!" vertex groups created (try to use "Split Mesh By Materials" option)`, то данный файл необходимо заново импортировать, но с включённой опцией `Split Mesh By Materials`. Если эту опцию не использовать при импорте таких файлов, то, при редактировании импортированных мешей, могут возникнуть трудности. Желательно включать эту опцию только при необходимости, если аддон выдаёт ошибку `duplicate faces found, ".xr-bad!" vertex groups created (try to use "Split Mesh By Materials" option)`. Если этой ошибки нет, то использовать эту опцию не рекомендуется, так как, если её включить, аддон будет перестраивать геометрию мешей и создадутся разрывы вершин на границах разных материалов. Так же импорт будет работать немного медленнее. Дубликаты треугольников имеет стандартный объект `rawdata\objects\trees\new_trees\trees_topol_1_01.object`, который находится в составе официального X-Ray SDK 0.4. Для большинства 3D редакторов дубликаты полигонов не допустимы и являются ошибкой. Дубликаты треугольников - это те треугольники, которые построены на одних и тех же вершинах (ссылаются на одни и те же индексы (номера) вершин). Такие дубликаты не рекомендуется удалять, если они имеют разные индексы материалов.  

  * <a name="import-object-parametrs-custom-shapes-for-bones">**Custom Shapes For Bones**</a>  
Если данный параметр включён, то каждая кость импортируемого скелета (если он есть в файле) будет иметь `Custom Shape` в виде пустышки типа `Shpere`. Данная пустышка создаётся и хранится в базе данный blend файла, но не добавляется ни в одну сцену. Так же размер каждой кости будет изменён, в зависимости от расстояния до других костей. Чем ближе к кости находятся другие кости, тем меньше будет длина кости. Так, к примеру, кости пальцев рук будут иметь меньшую длину, чем кости предплечья, так как кости пальцев имеют поблизости соседние кости на гораздо более близком расстоянии, чем соседние кости предплечья.  
**Примеры использования**: при импорте костей, находящихся близко друг к другу (например, кости пальцев рук) они пересекаются и их сложно выделить, так как длина костей не на много меньше суставов пальцев. Такие кости будет трудно редактировать. Если включить параметр `Custom Shapes For Bones`, то данной проблемы не будет, так как кости будут иметь индивидуальную и подходящую длину.  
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
