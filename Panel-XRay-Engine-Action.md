На этой странице описана панель `X-Ray Engine: Action`.

<br><br/>

## Описание

Эта панель хранит параметры анимаций для скелета (`skl`, `skls`, `omf`, `object`, `ogf`) или анимаций путей (`anm`).

<br><br/>

## Расположение

Окно `Dope Sheet` (в `blender` версий `2.77` и `2.78` в окне `Graph Editor`), в `N`-панели, вкладка `X-Ray`.

<br><br/>

## Контекст

Количество параметров зависит от типа объекта.

Если тип объекта `Armature`, то будут доступны все параметры, кроме режима запекания [`Bake Mode (Auto, On, Off)`](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#bake-mode-auto-on-off) и будут доступны все операторы.

Если объект не является `Armature`, то будут доступны параметры [`FPS`](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#fps), [`Bake Mode (Auto, On, Off)`](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#bake-mode-auto-on-off), [`Use Custom Thresholds`](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#use-custom-thresholds), [`Location Threshold`](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#location-threshold), [`Rotation Threshold`](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action/#rotation-threshold), но не будут доступны операторы.

<br><br/>

## Параметры

<br><br/>

### X-Ray Параметры
Параметры, которые читаются или записываются в файлы во время импорта/экспорта.
<br><br/>

#### FPS

#### Speed

#### Accrue

#### Falloff

#### Type FX

#### Bone Part

#### Start Bone

#### Power

#### Stop

#### No Mix

#### Sync

#### Foot Steps

#### Move XForm

#### Idle

#### Weapon Bone

<br><br/>

### Параметры аддона
Параметры, которые используются аддоном внутри блендера, или во время импорта/экспорта, но не читаются и не сохраняются в файлы.
<br><br/>

#### Bake Mode (Auto, On, Off)
Режим запекания анимации во время экспорта.
- `Auto` - аддон автоматически вычислит, делать ли запекание или нет. Если объект или кости с анимацией имеют констрейнты, то запекание будет использовано, а если констрейнтов нет, то не будет использовано.
- `On` - включить запекание.
- `Off` - выключить запекание.

#### Use Custom Thresholds

#### Location Threshold

#### Rotation Threshold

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