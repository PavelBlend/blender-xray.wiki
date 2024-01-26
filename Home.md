Это главная страница вики аддона `blender-xray`.
<br><br>

**Оглавление**
* [Что такое blender-xray?](#what-is-the-blender-xray)
* [О вики](#about-wiki)
* [Скачать](#download)
  * [Последняя версия](#latest-version)
  * [Список всех версий](#all-versions)
  * [Версия для тестеров](#for-testers)
* [Версии аддона](#addon-versions)
* [Поддерживаемые форматы](#supported-formats)
* [Поддерживаемые версии Blender](#supported-blender-versions)
* [Лицензия](#license)
* [История версий](#version-history)
* [Сообщество](#forums)
* [Уроки и статьи](#tutorials)
* [Документация](#documantation)
<br><br>

<a name="what-is-the-blender-xray">**Что такое blender-xray?**</a>  
`blender-xray` - это аддон для 3D пакета [blender](https://www.blender.org/), который предназначен для импорта/экспорта 3D моделей и анимаций из игры `S.T.A.L.K.E.R.` (движок - `X-Ray Engine`).
<br><br>

<a name="about-wiki">**О вики**</a>  
Данная вики описывает аддон версии [`2.36.0`](https://github.com/PavelBlend/blender-xray/releases/tag/v2.36.0).
<br><br>

<a name="download">**Скачать**</a>  
Этот раздел хранит ссылки для скачивания аддона.
<br><br>

* <a name="latest-version">**Последняя версия**</a>  
Ссылка для скачивания: [releases/latest](https://github.com/PavelBlend/blender-xray/releases/latest).  
Последняя версия аддона для пользователей. Если вы не тестируете аддон, то скорее всего вам нужна именно эта версия. На данный момент, последняя версия - `v2.36.0`. Желательно скачивать именно последнюю версию, так как в новых версиях исправляются ошибки и добавляются новые возможности.
<br><br>

* <a name="all-versions">**Список всех версий**</a>  
Ссылка для скачивания: [releases](https://github.com/PavelBlend/blender-xray/releases).  
На этой странице доступны установочные файлы, исходный код, а так же список изменений для всех версий аддона. Для скачивания ранних версий нужно развернуть свиток `Assets` в разделе нужной версии и скачать файл `blender-xray-X.X.X.zip`.
<br><br>

* <a name="for-testers">**Версия для тестеров**</a>  
Ссылка для скачивания: [archive/develop.zip](https://github.com/PavelBlend/blender-xray/archive/develop.zip).  
Представлена в виде исходного кода. Является последней версией из ветки `develop`. Требуется специальная установка, которая описана в разделе [установка для тестеров](https://github.com/PavelBlend/blender-xray/wiki/Installation#installation-for-testers).
<br><br>

<a name="addon-versions">**Версии аддона**</a>  
Версия аддона состоит из трёх цифр:

- Первая цифра указывает основной номер версии и увеличивается при потери обратной совместимости, а так же при добавлении большого количества нового функционала в аддоне.

- Вторая цифра указывает дополнительный номер версии и увеличивается при добавлении нового функционала в аддон.

- Третья цифра указывает номер исправления и увеличивается при исправлении ошибок без внесения нового функционала.
<br><br>

<a name="supported-formats">**Поддерживаемые форматы**</a>  
В данной таблице указаны `X-Ray` форматы файлов, которые может импортировать/экспортировать аддон.
| Расширение | Описание                            | Импорт | Экспорт |
|------------|-------------------------------------|:------:|:-------:|
| .object    | Исходные объекты                    | Да     | Да      |
| .skl       | Скелетная анимация                  | Да     | Да      |
| .skls      | Скелетные анимации                  | Да     | Да      |
| .ogf       | Скомпилированные объекты            | Да     | Да      |
| .omf       | Скомпилированные скелетные анимации | Да     | Да      |
| .anm       | Анимационные пути                   | Да     | Да      |
| .bones     | Данные костей                       | Да     | Да      |
| .dm        | Детальные модели эффектов           | Да     | Да      |
| .details   | Детальные модели уровней            | Да     | Да      |
| .level     | Список выделенных объектов сцены    | Да     | Да      |
| level      | Игровые уровни                      | Да     | Да      |
| .part      | Объекты сцены                       | Да     | Да      |
| .group     | Группы объектов                     | Да     | Да      |
| .err       | Ошибки геометрии                    | Да     | Нет     |

<br><br>

<a name="supported-blender-versions">**Поддерживаемые версии Blender**</a>  
Аддон поддерживается в `blender`-е от версии `2.77` до `3.6`. Ниже указаны ссылки для скачивания версий `blender`-а, в которых поддерживается аддон. В других версиях `blender` аддон не тестируется.
| Скачать      |
|-------------|
| [2.77](https://download.blender.org/release/Blender2.77/)     | 
| [2.78](https://download.blender.org/release/Blender2.78/)     |
| [2.79](https://download.blender.org/release/Blender2.79/)     |
| [2.80](https://download.blender.org/release/Blender2.80/)     |
| [2.81](https://download.blender.org/release/Blender2.81/)     |
| [2.82](https://download.blender.org/release/Blender2.82/)     |
| [2.83 LTS](https://download.blender.org/release/Blender2.83/) |
| [2.90](https://download.blender.org/release/Blender2.90/)     |
| [2.91](https://download.blender.org/release/Blender2.91/)     |
| [2.92](https://download.blender.org/release/Blender2.92/)     |
| [2.93 LTS](https://download.blender.org/release/Blender2.93/) |
| [3.0](https://download.blender.org/release/Blender3.0/)       |
| [3.1](https://download.blender.org/release/Blender3.1/)       |
| [3.2](https://download.blender.org/release/Blender3.2/)       |
| [3.3 LTS](https://download.blender.org/release/Blender3.3/)   |
| [3.4](https://download.blender.org/release/Blender3.4/)       |
| [3.5](https://download.blender.org/release/Blender3.5/)       |
| [3.6 LTS](https://download.blender.org/release/Blender3.6/)   |

<br><br>

<a name="license">**Лицензия**</a>  
Почти весь код в репозитории [blender-xray](https://github.com/PavelBlend/blender-xray) публикуется по `BSD 2-Clause "Simplified" License` (см. файл [LICENSE](https://github.com/PavelBlend/blender-xray/blob/develop/LICENSE)). Единственное исключение - модуль `LZHUF` (см. авторские права в файле [io_scene_xray\lzhuf.py](https://github.com/PavelBlend/blender-xray/blob/develop/io_scene_xray/lzhuf.py)).
<br><br>

<a name="version-history">**История версий**</a>  
Все версии аддона `blender-xray`, а так же список изменений для каждой версии находятся в здесь: [releases](https://github.com/PavelBlend/blender-xray/releases).
<br><br>

<a name="forums">**Сообщество**</a>  
Аддон `blender-xray` обсуждается на различных форумах в этих темах:
- [ap-pro.ru](https://ap-pro.ru/forums/topic/87-blender/)
- [old.ap-pro.ru](http://old.ap-pro.ru/forum/106-89353-1)
- [gameru.net](https://www.gameru.net/forum/index.php?showtopic=65003)
- [amk-team.ru](https://www.amk-team.ru/forum/topic/14253-blender/)
<br><br>

<a name="tutorials">**Уроки и статьи**</a>  
Список уроков и статей на разных сайтах:
- [stalkerin.gameru.net](http://stalkerin.gameru.net/wiki/index.php?title=Blender_X-Ray_%D0%9F%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD&ysclid=lruid6g28e66250535)
- [xray-engine.org](https://xray-engine.org/index.php?title=Blender-XRay_%D0%9F%D0%BB%D0%B0%D0%B3%D0%B8%D0%BD)
<br><br>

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
