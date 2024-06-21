
<br><br/>

## Описание
Работа с форматом `*.object`. Описание импорта/экспорта.

<br><br>

## Параметры импорта
- [Format Version](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#format-version)
- [Import Motions](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#import-motions)
- [Split Mesh by Materials](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#split-mesh-by-materials)

<br><br>

## Параметры экспорта
- [Format Version](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#format-version)
- [Smoothing](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#smoothing)
- [Use Export Paths](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#use-export-paths)
- [Export Motions](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#export-motions)
- [Texture Names from Image Paths](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#texture-names-from-image-paths)

<br><br>

## Трансформации
Формат `*.object` поддерживает хранение позиции и вращения объекта. В `Actor Editor` эти параметры находятся в `Toolbar` > `Item Properties` > `Object` > `Transform` > `Position`/`Rotation`. Вращение хранится в формате углов Эйлера с порядком осей `YXZ`. При экспорте аддон преобразовывает вращение объекта в этот формат. Объект в блендере может иметь любой режим вращения. Сохранение масштаба не поддерживается.

<br><br>

## Объединение объектов при экспорте
Если скелетный объект имеет больше одного меша, то во время экспорта аддон сохранит их как один меш. Аддон объединяет меши только во время экспорта, поэтому исходные объекты `blend`-сцены остаются без изменений. Эта возможность нужна из-за того, что `X-Ray SDK` не поддерживает более одного меша для скелета. Если скелетный объект будет иметь несколько мешей, то `X-Ray SDK` его не откроет. Объект может иметь больше одного меша, если он не имеет скелета.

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
