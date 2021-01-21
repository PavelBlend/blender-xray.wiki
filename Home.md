**Оглавление**
* [Что такое blender-xray?](https://github.com/PavelBlend/blender-xray/wiki#what-is-the-blender-xray)
* [О вики](https://github.com/PavelBlend/blender-xray/wiki#about-wiki)
* [Скачать](https://github.com/PavelBlend/blender-xray/wiki#download)
  * [Последняя версия](https://github.com/PavelBlend/blender-xray/wiki#latest-version)
  * [Список всех версий](https://github.com/PavelBlend/blender-xray/wiki#all-versions)
  * [Версия для тестеров](https://github.com/PavelBlend/blender-xray/wiki#for-testers)
* [Поддерживаемые форматы](https://github.com/PavelBlend/blender-xray/wiki#supported-formats)
* [Поддерживаемые версии Blender](https://github.com/PavelBlend/blender-xray/wiki#supported-blender-versions)
* [Лицензия](https://github.com/PavelBlend/blender-xray/wiki#license)
* [История версий](https://github.com/PavelBlend/blender-xray/wiki#version-history)
* [Документация](https://github.com/PavelBlend/blender-xray/wiki#documantation)
<br><br>
<br><br>
<br><br>
# What is the blender-xray?
Что такое `blender-xray`? `blender-xray` - это аддон для 3D пакета `blender` ([blender.org](https://www.blender.org/)), который предназначен для импорта/экспорта 3D моделей и анимаций из игры `S.T.A.L.K.E.R.` (движок - `X-Ray Engine`).
<br><br>
<br><br>
<br><br>
# About wiki
О вики. Данная вики описывает аддон последней версии (`1.4.x`). Документация предназначена для `1.4.0`, `1.4.1`, `1.4.2`.
<br><br>
<br><br>
<br><br>
# Download
Скачать. Ссылки для скачивания аддона `blender-xray`:
<br><br>
## Latest version
Последняя версия. Ссылка для скачивания: [releases/latest](https://github.com/PavelBlend/blender-xray/releases/tag/v1.4.2). Последняя версия аддона для пользователей. Если вы не тестируете аддон, то скорее всего вам нужна именно эта версия. На данный момент, последняя версия - `v1.4.2`. Желательно скачивать именно последнюю версию, так как в новых версиях исправляются ошибки и добавляются новые возможности.
<br><br>
## All versions
Список всех версий. Ссылка для скачивания: [releases](https://github.com/PavelBlend/blender-xray/releases). На этой странице доступны установочные файлы, исходники, а так же список изменений для всех версий аддона. Для скачивания ранних версий понадобиться развернуть свиток `Assets` в разделе нужной версии и скачать файл `blender-xray-X.X.X.zip`.
<br><br>
## For testers
Версия для тестеров. Ссылка для скачивания: [archive/develop.zip](https://github.com/PavelBlend/blender-xray/archive/develop.zip). Представлена в виде исходного кода. Является последней версией из ветки `develop`. Требуется специальная установка, которая описана на странице [Installation](https://github.com/PavelBlend/blender-xray/wiki/Installation#installation-for-testers)
<br><br>
<br><br>
<br><br>
# Supported formats
Поддерживаемые форматы. В данной таблице указаны `X-Ray` форматы файлов, которые может импортировать/экспортировать аддон.
| Расширение | Описание                            | Импорт | Экспорт | Замечания |
|------------|-------------------------------------|:------:|:-------:|-----------|
| .object    | Исходные объекты                    | Есть   | Есть    | |
| .anm       | Анимационные пути                   | Есть   | Есть    | |
| .dm        | Детальные модели эффектов           | Есть   | Есть    | |
| .details   | Детальные модели уровней            | Есть   | Есть    | |
| .skl       | Скелетная анимация                  | Есть   | Есть    | |
| .skls      | Скелетные анимации                  | Есть   | Есть    | |
| .err       | Список ошибок                       | Есть   | Нет     | |
| .level     | Список объектов сцены               | Есть   | Есть    | |
| level      | Игровые уровни                      | Есть   | Есть    | |
| .ogf       | Скомпилированные объекты            | Нет    | Есть*   | *Чрезвычайно экспериментальный |
| .omf       | Скомпилированные скелетные анимации | Есть   | Есть    | |

<br><br>
<br><br>
<br><br>
# Supported blender versions
Поддерживаемые версии Blender. Ниже указаны версии `blender`, в которых поддерживается аддон. В других версиях `blender` аддон не тестируется.
| Версия      | Замечания                                    |
|-------------|----------------------------------------------|
| 2.77        | Нет импорта/экспорта игровых уровней (level) |
| 2.78        | Нет импорта/экспорта игровых уровней (level) |
| 2.79        | Нет импорта/экспорта игровых уровней (level) |
| 2.80        | Полная поддержка                             |
| 2.81        | Полная поддержка                             |
| 2.82        | Полная поддержка                             |
| 2.83        | Полная поддержка                             |
| 2.90        | Полная поддержка                             |
| 2.91        | Полная поддержка                             |
| 2.92 (beta) | Полная поддержка                             |

<br><br>
<br><br>
<br><br>
# License
Лицензия. Почти весь код в репозитории [blender-xray](https://github.com/PavelBlend/blender-xray) публикуется по `BSD 2-Clause "Simplified" License` (см. файл [LICENSE](https://github.com/PavelBlend/blender-xray/blob/develop/LICENSE)). Единственное исключение - модуль `LZHUF` (см. авторские права в файле [io_scene_xray\lzhuf.py](https://github.com/PavelBlend/blender-xray/blob/develop/io_scene_xray/lzhuf.py)).
<br><br>
<br><br>
<br><br>
# Version history
История версий. Все версии аддона `blender-xray`, а так же список изменений для каждой версии находятся в здесь: [releases](https://github.com/PavelBlend/blender-xray/releases).
<br><br>
<br><br>
<br><br>
# Documantation
**Документация**  
* [Установка](https://github.com/PavelBlend/blender-xray/wiki/Installation)  
* [Настройки](https://github.com/PavelBlend/blender-xray/wiki/Preferences)  
* [Плагины](https://github.com/PavelBlend/blender-xray/wiki/Plugins)  
    * [.object](https://github.com/PavelBlend/blender-xray/wiki/Plugin-.object)  
    * .skl/.skls  
    * .anm  
    * .err  
    * .level  
    * .dm  
    * .details  
    * .ogf  
    * .omf  
    * level  
* Параметры  
    * Action  
    * Armature  
    * Bone  
    * Material  
    * Mesh  
    * Object  
    * Scene  
* Операторы  
* Лог  
* Интерфейс  
* Проблемы  
* Ошибки  
* Видео  
* Поддержка  
* Авторы  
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
