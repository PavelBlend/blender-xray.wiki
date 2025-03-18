
<br><br/>

## Описание
На этой странице описана панель `X-Ray Engine: Action`. Эта панель хранит параметры анимаций для скелета (`skl`, `skls`, `omf`, `object`, `ogf`) или анимаций путей (`anm`).

<br><br/>

## Расположение

Окно `Dope Sheet` (в `blender` версий `2.77` и `2.78` в окне `Graph Editor`), в `N`-панели, вкладка `X-Ray`.

<br><br/>

## Контекст

Количество параметров зависит от типа объекта.

Если тип объекта `Armature`, то будут доступны все параметры, кроме режима запекания [Bake Mode (Auto, On, Off)](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#bake-mode-auto-on-off) и будут доступны все операторы.

Если объект не является `Armature`, то будут доступны параметры [FPS](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#fps), [Bake Mode (Auto, On, Off)](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#bake-mode-auto-on-off), [Use Custom Thresholds](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#use-custom-thresholds), [Location Threshold](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#location-threshold), [Rotation Threshold](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#rotation-threshold), но не будут доступны операторы.

<br><br/>

## Параметры

<br><br/>

### X-Ray Параметры
Параметры, которые читаются или записываются в файлы во время импорта/экспорта.
<br><br/>

#### FPS
Частота кадров анимации. Обычно равна `30`.

<br><br/>

#### Speed
Скорость воспроизведения анимации. Анимацию можно ускорить или замедлить.

<br><br/>

#### Accrue
Нарастание. TODO.

<br><br/>

#### Falloff
Спад. TODO. Значение должно быть меньше, чем `Accrue`. Если это не так, то движок вычислит своё значение для `Falloff`, которое будет меньше `Accrue` на минимальную величину.

<br><br/>

#### Type FX
TODO.

<br><br/>

#### Bone Part
TODO.

<br><br/>

#### Start Bone
TODO.

<br><br/>

#### Power
TODO.

<br><br/>

#### Stop
Флаг `Stop at end`, который останавливает анимацию после проигрывания. Если выключен, то анимация циклически воспроизводится.

<br><br/>

#### No Mix
TODO.

<br><br/>

#### Sync
Флаг `Sync part`. TODO.

<br><br/>

#### Foot Steps
TODO. Этот флаг используется только в `ЧН`/`ЗП`.

<br><br/>

#### Move XForm
TODO. Этот флаг используется только в `ЧН`/`ЗП`.

<br><br/>

#### Idle
TODO. Этот флаг используется только в `ЧН`/`ЗП`.

<br><br/>

#### Weapon Bone
TODO. Этот флаг используется только в `ЧН`/`ЗП`.

<br><br/>

#### Список Motion Marks
Этот список хранит имена `Custom Properties` кости, которые будут использованы в качестве меток анимаций (`Motion Marks`). Метки анимаций поддерживают `*.object`, `*.skl`, `*.skls`, `*.ogf`, `*.omf` форматы для `ЧН` и `ЗП`. Чтобы их сохранить в файл, нужно при экспорте установить `CS/CoP` формат. В параметре `Marks Bone` указывается кость, `Custom Properties` которой нужно использовать. Элементы списка - это имена `Custom Properties` кости. `Custom Properties` нужно анимировать, чтобы анимация (`action`) имела анимационные ключи для этого свойства. Если значение свойства в определённом кадре равно нулю (или `False`), значит текущий кадр не принадлежит интервалу метки. Для всех остальных значений, ключи принадлежат интервалу метки.

В `X-Ray SDK` интервалы закрашены зелёным:

![Image](https://github.com/user-attachments/assets/fc8ec1a8-a015-4a17-ba4f-45d1ecfd7714)

В `Blender` интервалы принадлежат ключам, значения которых не равны нулю:

![Image](https://github.com/user-attachments/assets/11d905de-5b13-454f-abc3-b9b279e1b36d)

<br><br/>
<br><br/>
<br><br/>

### Параметры аддона
Параметры, которые используются аддоном внутри блендера, или во время импорта/экспорта, но не читаются и не сохраняются в файлы.

<br><br/>

#### Bake Mode (Auto, On, Off)
Режим запекания анимации во время экспорта. Подробнее о запекании см.: TODO.
- `Auto` - Автоматический режим. Аддон сам вычислит, делать ли запекание или нет. Если объект или кости с анимацией имеют констрейнты, то запекание будет использовано, а если констрейнтов нет, то не будет использовано.
- `On` - Включить запекание.
- `Off` - Выключить запекание.

<br><br/>

#### Use Custom Thresholds
Использовать произвольные значения порога для позиции и вращения во время фильтрации ключей анимации, вместо стандартного значения `0.00001`. Произвольные значения указываются с помощью параметров `Location Threshold`, `Rotation Threshold`.

<br><br/>

#### Location Threshold
Пороговое значение для позиции.

<br><br/>

#### Rotation Threshold
Пороговое значение для вращения.

<br><br/>
<br><br/>
<br><br/>

## Операторы

<br><br/>

#### Copy

Копирует параметры анимации в буфер обмена. Параметры сохраняются в текстовом виде, которые можно сохранить в любой текстовый файл.

<br><br/>

#### Paste

Вставляет параметры анимации из буфера обмена, которые были скопированы с помощью `Copy` или из текстового файла. Можно вставлять скопированные параметры из любого другого открытого `blend` файла.

<br><br/>

#### Export .skl

Экспортирует один текущий `Action` (который выбран в `Dope Sheet`) в формат `*.skl`.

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