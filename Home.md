Главная страница вики аддона `blender-xray`.
<br><br>

**Оглавление**
* [Что такое blender-xray?](#what-is-the-blender-xray)
* [О вики](#about-wiki)
* [Скачать](#download)
  * [Последняя версия](#latest-version)
  * [Список всех версий](#all-versions)
  * [Версия для тестеров](#for-testers)
* [Поддерживаемые форматы](#supported-formats)
* [Поддерживаемые версии Blender](#supported-blender-versions)
* [Лицензия](#license)
* [История версий](#version-history)
* [Документация](#documantation)
<br><br>

<a name="what-is-the-blender-xray">**Что такое blender-xray?**</a>  
`blender-xray` - это аддон для 3D пакета `blender` ([blender.org](https://www.blender.org/)), который предназначен для импорта/экспорта 3D моделей и анимаций из игры `S.T.A.L.K.E.R.` (движок - `X-Ray Engine`).

<a name="about-wiki">**О вики**</a>  
Данная вики описывает аддон версии (`1.8.1`).

<a name="download">**Скачать**</a>  
Этот раздел хранит ссылки для скачивания аддона.

* <a name="latest-version">**Последняя версия**</a>  
Ссылка для скачивания: [releases/latest](https://github.com/PavelBlend/blender-xray/releases/latest).  
Последняя версия аддона для пользователей. Если вы не тестируете аддон, то скорее всего вам нужна именно эта версия. На данный момент, последняя версия - `v1.8.1`. Желательно скачивать именно последнюю версию, так как в новых версиях исправляются ошибки и добавляются новые возможности.

* <a name="all-versions">**Список всех версий**</a>  
Ссылка для скачивания: [releases](https://github.com/PavelBlend/blender-xray/releases).  
На этой странице доступны установочные файлы, исходный код, а так же список изменений для всех версий аддона. Для скачивания ранних версий понадобиться развернуть свиток `Assets` в разделе нужной версии и скачать файл `blender-xray-X.X.X.zip`.

* <a name="for-testers">**Версия для тестеров**</a>  
Ссылка для скачивания: [archive/develop.zip](https://github.com/PavelBlend/blender-xray/archive/develop.zip).  
Представлена в виде исходного кода. Является последней версией из ветки `develop`. Требуется специальная установка, которая описана в разделе [установка для тестеров](https://github.com/PavelBlend/blender-xray/wiki/Installation#installation-for-testers).

<a name="supported-formats">**Поддерживаемые форматы**</a>  
В данной таблице указаны `X-Ray` форматы файлов, которые может импортировать/экспортировать аддон.
| Расширение | Описание                            | Импорт | Экспорт | Замечания |
|------------|-------------------------------------|:------:|:-------:|-----------|
| .object    | Исходные объекты                    | Есть   | Есть    | |
| .anm       | Анимационные пути                   | Есть   | Есть    | |
| .dm        | Детальные модели эффектов           | Есть   | Есть    | |
| .details   | Детальные модели уровней            | Есть   | Есть    | |
| .skl       | Скелетная анимация                  | Есть   | Есть    | |
| .skls      | Скелетные анимации                  | Есть   | Есть    | |
| .bones     | Данные костей                       | Есть   | Есть    | |
| .err       | Ошибки геометрии                    | Есть   | Нет     | |
| .level     | Список объектов сцены               | Есть   | Есть    | |
| level      | Игровые уровни                      | Есть   | Есть    | |
| .ogf       | Скомпилированные объекты            | Есть   | Есть*   | *Экспериментальный |
| .omf       | Скомпилированные скелетные анимации | Есть   | Есть    | |

<a name="supported-blender-versions">**Поддерживаемые версии Blender**</a>  
Ниже указаны версии `blender`, в которых поддерживается аддон. В других версиях `blender` аддон не тестируется.
| Версия      |
|-------------|
| [Скачать 2.77](https://download.blender.org/release/Blender2.77/) | 
| [Скачать 2.78](https://download.blender.org/release/Blender2.78/) |
| [Скачать 2.79](https://download.blender.org/release/Blender2.79/) |
| [Скачать 2.80](https://download.blender.org/release/Blender2.80/) |
| [Скачать 2.81](https://download.blender.org/release/Blender2.81/) |
| [Скачать 2.82](https://download.blender.org/release/Blender2.82/) |
| [Скачать 2.83](https://download.blender.org/release/Blender2.83/) |
| [Скачать 2.90](https://download.blender.org/release/Blender2.90/) |
| [Скачать 2.91](https://download.blender.org/release/Blender2.91/) |
| [Скачать 2.92](https://download.blender.org/release/Blender2.92/) |
| [Скачать 2.93](https://download.blender.org/release/Blender2.93/) |

<a name="license">**Лицензия**</a>  
Почти весь код в репозитории [blender-xray](https://github.com/PavelBlend/blender-xray) публикуется по `BSD 2-Clause "Simplified" License` (см. файл [LICENSE](https://github.com/PavelBlend/blender-xray/blob/develop/LICENSE)). Единственное исключение - модуль `LZHUF` (см. авторские права в файле [io_scene_xray\lzhuf.py](https://github.com/PavelBlend/blender-xray/blob/develop/io_scene_xray/lzhuf.py)).

<a name="version-history">**История версий**</a>  
Все версии аддона `blender-xray`, а так же список изменений для каждой версии находятся в здесь: [releases](https://github.com/PavelBlend/blender-xray/releases).

<a name="documantation">**Документация**</a>  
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
* [Параметры](https://github.com/PavelBlend/blender-xray/wiki/Properties)  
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
* [Часто задаваемые вопросы](https://github.com/PavelBlend/blender-xray/wiki/FAQ)  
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
