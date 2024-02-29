
<br><br/>

# Операторы
Операторы из этой панели добавляют, удаляют, изменяют [пользовательские свойства](https://docs.blender.org/manual/en/latest/files/custom_properties.html#files-data-blocks-custom-properties) из стандартной панели `Custom Properties`. Данные операторы позволяют создать свойства, значения которых будут совпадать со значениями `X-Ray`-свойств. `X-Ray`-свойства читаются/сохраняются в разные форматы во время импорта/экспорта и находятся в панелях [X-Ray Engine: Action](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Action), [X-Ray Engine: Armature](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Armature), [X-Ray Engine: Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone), [X-Ray Engine: Material](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Material), [X-Ray Engine: Mesh](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Mesh), [X-Ray Engine: Object](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Object). Созданные `Custom Properties` можно будет экспортировать в другие `3D`-редакторы (`3ds Max` и `Maya`, например). Экспортировать нужно в те форматы, которые поддерживают сохранение пользовательских свойств. В блендере `Import-Export: FBX Format` аддон поддерживает импорт/экспорт таких свойств. Имена свойств задаются в настройках аддона, в категории [Custom Props](https://github.com/PavelBlend/blender-xray/wiki/Preferences-Custom-Properties).

<br><br/>

## Параметры
Все операторы из этой панели имеют общие параметры:

<br><br/>

### Mode
Режим работы оператора. Указывает у каких блоков данных использовать (копировать, удалять или изменять) свойства:

- `Active Object` - свойства блоков данных, которые связаны с активным объектом.
- `Selected Objects` - свойства блоков данных, которые связаны с выделенными объектами.
- `All` - свойства всех блоков данных.

<br><br/>

### Properties
Этот параметр указывает, какие `X-Ray`-свойства использовать (копировать, удалять или изменять) во время работы оператора. С помощью `Shift` + `ЛКМ` можно выбрать несколько пунктов.

- `All` - все свойства объектов, мешей, материалов, костей, анимаций.
- `Object` - свойства объектов из панели `X-Ray Engine: Object`.
- `Mesh` - свойства мешей из панели `X-Ray Engine: Mesh`.
- `Material` - свойства материалов из панели `X-Ray Engine: Material`.
- `Bone` - свойства костей из панели `X-Ray Engine: Bone`.
- `Action` - свойства анимаций из панели `X-Ray Engine: Action`. Анимации берутся из списка `Motions` у объектов.

<br><br/>
<br><br/>
<br><br/>

## X-Ray to Custom
Создаёт пользовательские свойства, значения которых совпадают со значениями `X-Ray`-свойств. Используется для объектов перед экспортом в `FBX`.

<br><br/>
<br><br/>
<br><br/>

## Custom to X-Ray
Устанавливает `X-Ray`-свойствам значения, которые указаны в пользовательских свойствах. Используется для импортированных объектов после импорта `FBX`.

<br><br/>
<br><br/>
<br><br/>

## Remove Custom Properties: X-Ray
Удаляет пользовательские свойства, имена которых совпадают с именами, которые указаны в настройках аддона, в категории `Custom Props`.

<br><br/>
<br><br/>
<br><br/>

## Remove Custom Properties: All
Удаляет все пользовательские свойства.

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
