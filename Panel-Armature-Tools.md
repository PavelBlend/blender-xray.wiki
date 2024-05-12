
<br><br/>

## Описание
На этой странице описана панель `Armature Tools`.

<br><br/>

## Расположение
Окно `3D Viewport`, в `N`-панели, вкладка `X-Ray`.

<br><br/>


## Операторы
- [Resize Bones](https://github.com/PavelBlend/blender-xray/wiki/Operator-Resize-Bones)
- [Create Connected Bones](https://github.com/PavelBlend/blender-xray/wiki/Operator-Create-Connected-Bones)
- [Link Bones](https://github.com/PavelBlend/blender-xray/wiki/Operator-Link-Unlink-Bones#Оператор-link-bones)
- [Unlink Bones](https://github.com/PavelBlend/blender-xray/wiki/Operator-Link-Unlink-Bones#оператор-unlink-bones)

<br><br/>
<br><br/>
<br><br/>


### Remove Rig
У активной арматуры удаляет все риговые кости, не экспортируемые кости, констрейнты, изменяет родительские связи костей, чтобы арматура имела только то, что будет использовано для экспорта. Этот оператор может пригодиться для очистки арматур, чтобы легче было их изучать и понять, какие данные будут записаны в файл при экспорте. Лишние кости и констрейнты, которые используются только в блендере, не будут мешать изучению игровых параметров.

<br><br/>
<br><br/>
<br><br/>

### Create IK
Настраивает инверсную и прямую кинематику для выделенных костей. Этот оператор нужно использовать только для костей, которые выстроены в цепочку, когда хвост родительской кости совпадает с позицией головы дочерней кости, иначе результат рига будет не корректным. Если кости не соединены в цепочку, то нужно воспользоваться оператором [Create Connected Bones](#create-connected-bones) для создания таких костей. Данный оператор добавляет констрейнты, драйвера и вспомогательные кости для инверсной и прямой кинематики и для возможности переключения между ними. Кости для использования в анимировании помещаются на первый слой. Вспомогательные кости расположены на последних слоях. Так же к управляющей кости добавляется `Custom`-свойство в виде числа с плавающей запятой, с помощью которого можно включить/отключить прямую/обратную кинематику. Такие свойства будут отображаться в окне `3D Viewport` в `N`-панели, во вкладке `X-Ray`, в панели [Rig](https://github.com/PavelBlend/blender-xray/wiki/Panel-Rig). При использовании этого оператора, нужно выделять последнюю кость цепи, которая должна участвовать в кинематике. Например, при настройке рук, нужно выбрать локтевую кость (расположена между запястьем и сгибом локтя). Демонстрационное видео, которое показывает использование данного оператора: [YouTube](https://youtu.be/_45pq-823JI).

<br><br/>

#### Параметры

<br><br/>

##### Chain Length
Длина цепи для констрейнта `Inverse Kinematics` и для выбора костей, которые будут участвовать в прямой кинематике.

<br><br/>

##### Pole Target Offset
Указывает расстояние, на которое смещается кость для управления коленным вращением в инверсной кинематике. Эта кость указывается в констрейнте `Inverse Kinematics` в параметре `Pole Target Bone`.

<br><br/>

##### IK/FK Name
Указывает имя свойства, которое используется для переключения прямой и инверсной кинематики. Это свойство будет отображается в панели [Rig](https://github.com/PavelBlend/blender-xray/wiki/Panel-Rig).

<br><br/>
<br><br/>
<br><br/>

### Set Joint Limits
Операторы из этой группы нужны для установки лимитов у костей с типом `Joint`. Доступны в режиме `Pose Mode`, если есть активная кость. Лимиты устанавливаются только для активной кости. Значения лимитов совпадают с трансформациями в `3D Viewport` активной кости в `Pose Mode`. Для визуализации лимитов и текущих трансформаций, можно включить параметр [Display Bone Limits](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Armature#display-bone-limits) у арматуры. Доступны операторы, которые устанавливают такие лимиты:

<br><br/>

#### Min X
Минимальный лимит для оси `X`.

#### Min Y
Минимальный лимит для оси `Y`.

#### Min Z
Минимальный лимит для оси `Z`.

#### Max X
Максимальный лимит для оси `X`.

#### Max Y
Максимальный лимит для оси `Y`.

#### Max Z
Максимальный лимит для оси `Z`.

#### Min XYZ
Минимальные лимиты для всех осей `X`, `Y` и `Z`.

#### Max XYZ
Максимальные лимиты для всех осей `X`, `Y` и `Z`.

#### Min/Max X
Минимальный и максимальный лимиты для оси `X` с одинаковыми значениями, но с разными знаками.

#### Min/Max Y
Минимальный и максимальный лимиты для оси `Y` с одинаковыми значениями, но с разными знаками.

#### Min/Max Z
Минимальный и максимальный лимиты для оси `Z` с одинаковыми значениями, но с разными знаками.

<br><br/>
<br><br/>
<br><br/>

### Convert Limits to Constraints
Для костей с типами `Joint`, `Wheel`, `Slider` создаёт констрейнты `Limit Rotations` с именем `!-XRAY-JOINT-LIMITS`, лимиты которых совпадают с `X-Ray`-лимитами костей. Для костей с типами `None`, `Rigid`, `Cloth`, `Custom` констрейнты не создаются. Этот оператор учитывает параметр [Use Limits](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Armature#use-limits) арматуры.

<br><br/>

#### Параметры

<br><br/>

##### Mode
Указывает, каким костям создавать констрейнты.

`Active Bone` - активной кости.

`Selected Bones` - выбранным костям.

`All Bones` - всем костям арматуры.

<br><br/>
<br><br/>
<br><br/>

### Remove Limits Constraints
Удаляет констрейнты, созданные с помощью оператора [Convert Limits to Constraints](#Convert-Limits-to-Constraints). Чтобы констрейнт удалился, нужно чтобы его имя оставалось неизменным и было `!-XRAY-JOINT-LIMITS`.

<br><br/>

#### Параметры

<br><br/>

##### Mode
Указывает, у каких костей удалять констрейнты.

`Active Bone` - у активной кости.

`Selected Bones` - у выбранных костей.

`All Bones` - у всех костей арматуры.

<br><br/>
<br><br/>
<br><br/>

### Convert IK Limits to X-Ray Limits
Конвертирует значения `IK`-лимитов из стандартной панели [Properties > Bone > Inverse Kinematics](https://docs.blender.org/manual/en/3.6/animation/armatures/bones/properties/inverse_kinematics.html) в `X-Ray`-лимиты аддона, которые находятся в панели [X-Ray Engine: Bone](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Bone). Значения параметров `Limit X: Min/Max`, `Limit Y: Min/Max`, `Limit Z: Min/Max` из панели `Inverse Kinematics` преобразуются для `X-Ray`-системы координат и вписываются в параметры `Limit X: Min/Max`, `Limit Y: Min/Max`, `Limit Z: Min/Max` из панели `X-Ray Engine: Bone`. Значения конвертируются для всех костей активного объекта. Этот оператор используется для устаревших `blend`-файлов, которые сохранены с использованием версии аддона ранее [v0.7.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.7.0). Оператор необходим для конвертации устаревших значений. Подробнее о лимитах c типами `IK` и `X-Ray` см. здесь: [Use Limits](https://github.com/PavelBlend/blender-xray/wiki/Panel-XRay-Engine-Armature#use-limits).

<br><br/>
<br><br/>
<br><br/>

### Convert X-Ray Limits to IK Limits
Аналогичен оператору [Convert IK Limits to X-Ray Limits](#Convert-IK-Limits-to-X-Ray-Limits), но конвертирует `X-Ray`-лимиты в `IK`-лимиты.

<br><br/>
<br><br/>
<br><br/>

### Clear IK Limits
Отключает `IK`-лимиты из стандартной панели [Properties > Bone > Inverse Kinematics](https://docs.blender.org/manual/en/3.6/animation/armatures/bones/properties/inverse_kinematics.html). Значения лимитов будут `-180` или `180` градусов. Так же использование лимитов будет деактивировано (галочки `Limit X`, `Limit Y`, `Limit Z`).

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
