# Операторы

<br><br/>
<br><br/>
<br><br/>

## Resize Bones
Изменяет размер костей у выбранных арматур.

<br><br/>

### Параметры

<br><br/>

#### Mode
Режим изменения размеров костей.

`Adaptive` - размер для каждой кости вычисляется индивидуально и зависит от расстояния до ближайшей кости. Чем ближе к кости расположена ближайшая кость, тем меньше размер кости. Например, кости пальцев рук будут меньше, чем кости ног, так как кости пальцев расположены близко друг к другу.

`Constant` - размер кости одинаков для всех костей и указывается с помощью параметра `Bone Size`.

<br><br/>

#### Bone Size
Указывает размер костей в режиме `Constant`.

<br><br/>

#### Custom Shape
Если этот параметр включён, то у костей будет установлен шейп в виде пустышки с типом `Sphere`.

<br><br/>

#### Change
Этот параметр указывает, какие кости изменять. Доступен только в режиме `Pose Mode`.

`Selected Bones` - изменять выбранные кости.

`All Bones` - изменять все кости.

<br><br/>
<br><br/>
<br><br/>

## Create Connected Bones
На основе активной арматуры создаёт новую арматуру, у которой кости соединены в цепочку. При этом голова кости остаётся на исходной позиции, а хвост перемещается в начало дочерней кости (если дочерняя кость одна) или в геометрический центр всех дочерних костей (если их много). Родительская связь костей устанавливается на `Keep Offset`, вместо `Connected`, несмотря на то, что хвост кости совпадает с головой дочерней кости. Созданный объект арматуры имеет суффикс `connected`. Количество и иерархия костей отличается от исходной арматуры. К созданной арматуре привязаны кости исходной арматуры с помощью констрейнтов `Copy Transforms`, что аналогично привязыванию костей с помощью оператора [Link Bones](). Их можно отвязать с помощью оператора [Unlink Bones](). Либо снова привязать с помощью [Link Bones]().

<br><br/>
<br><br/>
<br><br/>

## Link Bones
TODO

<br><br/>

## Unlink Bones
TODO

<br><br/>

## Remove Rig
TODO

<br><br/>

## Create IK
TODO

<br><br/>

## Set Joint Limits: Min X, Min Y, Min Z
TODO

<br><br/>

## Set Joint Limits: Max X, Max Y, Max Z
TODO

<br><br/>

## Set Joint Limits: Min XYZ, Max XYZ
TODO

<br><br/>

## Set Joint Limits: Min/Max X, Min/Max Y, Min/Max Z
TODO

<br><br/>

## Convert Limits to Constraints
TODO

<br><br/>

## Remove Limits Constraints
TODO

<br><br/>

## Convert IK Limits to X-Ray Limits
TODO

<br><br/>

## Convert X-Ray Limits to IK Limits
TODO

<br><br/>

## Clear IK Limits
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
