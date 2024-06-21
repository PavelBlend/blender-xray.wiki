
<br><br/>

## Описание
Работа с форматом `*.omf`. Описание импорта/экспорта.

<br><br>

## Параметры импорта
- [Import Motions](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#import-motions)
- [Import Bone Parts](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#import-bone-parts)
- [Add Actions to Motion List](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#add-actions-to-motion-list)
- [Filter Motions](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#filter-motions)

<br><br>

## Параметры экспорта
- [Export Mode](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#export-mode)
- [High Quality Motions](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#high-quality-motions)
- [Export Motions](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#export-motions)
- [Export Boneparts](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props#export-bone-parts)

<br><br>

## Ограничения
Анимации в формате `*.omf` хранятся в упакованном виде. Позиции костей задаются с помощью амплитуды и значения позиции, которое не может быть больше амплитуды движения. В `ТЧ` формате амплитуда хранится в 8 битах, в `ЧН`/`ЗП` может храниться как в 8 битах, так и в 16 битах. Чем меньше амплитуда движений, тем выше точность анимации. Если в 8 битных анимациях амплитуда движения кости 2.55 м, то минимальное движение кости будет 1 см. Если амплитуда равна 255 м, то минимальное смещение будет 1 м. Желательно без необходимости не делать анимации с большой амплитудой, если можно обойтись меньшей амплитудой.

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
