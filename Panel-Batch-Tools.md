<br><br/>

На этой странице описана панель `Batch Tools`.

<br><br/>

## Расположение
Окно `3D Viewport`, в `N`-панели, вкладка `X-Ray`.

<br><br/>
<br><br/>
<br><br/>

## Операторы

<br><br/>
<br><br/>
<br><br/>

### Colorize Materials
Изменяет цвет материалов на рандомные цвета. Цвет устанавливается для параметра `Viewport Display` > `Color` во вкладке `Material` окна `Properties`, который указывает цвет материала во вьюпорте в `Material` режиме отображения (параметр [Color](https://docs.blender.org/manual/en/3.6/editors/3dview/display/shading.html#solid)). Так же есть возможность указать цвет шейдера.

<br><br/>

#### Параметры

<br><br/>

##### Mode
Режим работы оператора, который указывает, каким материалам изменять цвет.

- `Active Material` - активный материал активного  объекта.
- `Active Object` - все материалы активного объекта.
- `Selected Objects` - все материалы выбранных объектов.
- `All Objects` - все материалы всех объектов blend-файла.
- `All Materials` - все материалы blend-файла.

<br><br/>

##### Color Mode
Режим цвета, который указывает, как генерировать цвета материалам. Рандомное число для генерации цвета генерируется из имени блока данных. Это может быть имя материала, меша, объекта, root-объекта.

- `Random by Material` - каждому материалу назначается свой уникальный цвет, который генерируется по имени материала.
- `Random by Mesh` - всем материалам меша указывается один уникальный цвет, который генерируется по имени меша.
- `Random by Object` - всем материалам объекта указывается один уникальный цвет, который генерируется по имени объекта.
- `Random by Root` - всем материалам всех потомков root-объекта указывается один уникальный цвет, который генерируется по имени root-объекта.
- `Single Color` - материалам указывается единый цвет, который указан в параметре `Color` ниже.

<br><br/>

##### Seed
Начальное значение для генератора цвета, чтобы получать разные вариации результата.

<br><br/>

##### Power
Насыщенность цвета.

<br><br/>

##### Color
Указывает цвет материала для режима `Single Color`.

<br><br/>

##### Change Viewport Color
Если включён, то у материала изменяется параметр `Viewport Display` > `Color`.

<br><br/>

##### Change Shader Color
Если включён, то у материала изменяется цвет шейдера в нодах (сокет `Color` или `Base Color` у шейдерной ноды).

<br><br/>
<br><br/>
<br><br/>

### Colorize Objects
Изменяет цвет объектов на рандомные цвета. Цвет устанавливается для параметра `Viewport Display` > `Color` во вкладке `Object` окна `Properties`, который указывает цвет объекта во вьюпорте в `Object` режиме отображения (параметр [Color](https://docs.blender.org/manual/en/3.6/editors/3dview/display/shading.html#solid)).

<br><br/>

#### Параметры

<br><br/>

##### Mode
Режим работы оператора, который указывает, каким объектам изменять цвет.

- `Active Object` - активный объект.
- `Selected Objects` - выбранные объекты.
- `All Objects` - все объекты blend-файла.

<br><br/>

##### Color Mode
Режим цвета, который указывает, как генерировать цвета объектам. Рандомное число для генерации цвета генерируется из имени блока данных. Это может быть имя меша, объекта, root-объекта.

- `Random by Mesh` - объекту указывается уникальный цвет, который генерируется по имени меша.
- `Random by Object` - объекту указывается уникальный цвет, который генерируется по имени объекта.
- `Random by Root` - всем потомкам root-объекта указывается один уникальный цвет, который генерируется по имени root-объекта.
- `Single Color` - объектам указывается единый цвет, который указан в параметре `Color` ниже.

<br><br/>
<br><br/>
<br><br/>

### Change Action Bake Settings
TODO

<br><br/>
<br><br/>
<br><br/>

### Place Selected Objects
TODO

<br><br/>
<br><br/>
<br><br/>

### Change Shader Parameters
TODO

<br><br/>
<br><br/>
<br><br/>

### Create Level Shader Nodes
TODO

<br><br/>
<br><br/>
<br><br/>

### Remove Level Shader Nodes
TODO

<br><br/>
<br><br/>
<br><br/>

### Change Fake User
TODO

<br><br/>
<br><br/>
<br><br/>

### Rename Actions
TODO

<br><br/>
<br><br/>
<br><br/>

### Set Object Asset Author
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
