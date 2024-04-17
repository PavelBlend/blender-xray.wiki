
<br><br/>

## Описание
На этой странице описано редактирование центров масс костей с помощью инструментов аддона. Центры масс костей используются для коллизии в игре. Например, для ragdoll (трупы сталкеров и монстров) или для динамических объектов (бочки, ящики и т. д.). Центры масс костей используются в форматах `*.object`, `*.ogf`, `*.bones`.

<br><br/>

## Редактирование
Чтобы изменить центр массы кости, нужно выделить нужную арматуру, перейти в режим `Pose Mode`, выделить кость (сделать её активной) и открыть панель [X-Ray Engine: Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone) в окне `Properties` и нажать кнопку [Edit Center](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone#edit-center). После этих действий добавится вспомогательный объект-пустышка. Чтобы изменить центр массы кости, нужно изменить позицию вспомогательного объекта.

<br><br/>

## Автоматическое редактирование
Чтобы автоматически рассчитать позицию центра масс, нужно использовать оператор [Align Center](https://github.com/PavelBlend/blender-xray/wiki/Panel-Edit-Helper#align-center).

<br><br/>

## Применить центр масс
Чтобы подтвердить позицию центра масс, нужно в панели [X-Ray Engine: Edit Helper](https://github.com/PavelBlend/blender-xray/wiki/Panel-Edit-Helper), в окне `Properties`, во вкладке `Object` нажать кнопку [Apply Center](https://github.com/PavelBlend/blender-xray/wiki/Panel-Edit-Helper#apply-center).

<br><br/>

## Отмена редактирования
Для отмены редактирования нужно использовать оператор [Cancel](https://github.com/PavelBlend/blender-xray/wiki/Panel-Edit-Helper#cancel). После нажатия этого оператора, аддон выйдет из режима редактирования центра масс и позиция центра останется такой же, как до редактирования.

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
