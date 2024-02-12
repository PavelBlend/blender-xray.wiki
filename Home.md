Это главная страница вики аддона `blender-xray`.
<br><br>

**Оглавление**
* [Что такое blender-xray?](#what-is-the-blender-xray)
* [Скачать](#download)
  * [Последняя версия](#latest-version)
  * [Список всех версий](#all-versions)
  * [Версия для тестеров](#for-testers)
* [О вики](#about-wiki)
* [Версии аддона](#addon-versions)
* [Поддерживаемые форматы](#supported-formats)
* [Поддерживаемые версии Blender](#supported-blender-versions)
* [Сообщить об ошибке](#bug-tracker)
* [История версий](#version-history)
* [Список релизов](#releases)
* [Лицензия](#license)
* [Авторы](#authors)
* [Сообщество](#forums)
* [Уроки и статьи](#tutorials)
* [Видео](#video)
* [Документация](#documantation)
<br><br>

<a name="what-is-the-blender-xray">**Что такое blender-xray?**</a>  
`blender-xray` - это аддон для 3D пакета [blender](https://www.blender.org/), который предназначен для импорта/экспорта 3D моделей и анимаций из игры `S.T.A.L.K.E.R.` (движок - `X-Ray Engine`).
<br><br>

<a name="download">**Скачать**</a>  
Этот раздел хранит ссылки для скачивания аддона.
<br><br>

* <a name="latest-version">**Последняя версия**</a>  
Ссылка для скачивания: [releases/latest](https://github.com/PavelBlend/blender-xray/releases/latest).  
Последняя версия аддона для пользователей. Если вы не тестируете аддон, то скорее всего вам нужна именно эта версия. На данный момент, последняя версия - `v2.37.0`. Желательно скачивать именно последнюю версию, так как в новых версиях исправляются ошибки и добавляются новые возможности.
<br><br>

* <a name="all-versions">**Список всех версий**</a>  
Ссылка для скачивания: [releases](https://github.com/PavelBlend/blender-xray/releases).  
На этой странице доступны установочные файлы, исходный код, а так же список изменений для всех версий аддона. Для скачивания ранних версий нужно развернуть свиток `Assets` в разделе нужной версии и скачать файл `blender-xray-X.X.X.zip`.
<br><br>

* <a name="for-testers">**Версия для тестеров**</a>  
Ссылка для скачивания: [archive/develop.zip](https://github.com/PavelBlend/blender-xray/archive/develop.zip).  
Представлена в виде исходного кода. Является последней версией из ветки `develop`. Требуется специальная установка, которая описана в разделе [установка для тестеров](https://github.com/PavelBlend/blender-xray/wiki/Installation#installation-for-testers).
<br><br>

<a name="about-wiki">**О вики**</a>  
Данная вики описывает аддон версии [`2.37.0`](https://github.com/PavelBlend/blender-xray/releases/tag/v2.37.0).
<br><br>

<a name="addon-versions">**Версии аддона**</a>  
Версия аддона состоит из трёх цифр:

- Первая цифра указывает основной номер версии и увеличивается при потери обратной совместимости, а так же при добавлении большого количества нового функционала в аддон.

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

<a name="bug-tracker">**Сообщить об ошибке**</a>  
Сообщить об ошибке или предложить идеи для улучшения аддона можно в [issues](https://github.com/PavelBlend/blender-xray/issues) данного репозитория. Для ошибок нужно выбрать бланк `Отчёт об ошибке` и заполнить текст ошибки своей информацией (версия аддона, версия блендера, прикрепить файл, если необходим и т. д.).
<br><br>

<a name="version-history">**История версий**</a>  
Все версии аддона `blender-xray`, а так же список изменений для каждой версии находятся в здесь: [releases](https://github.com/PavelBlend/blender-xray/releases).
<br><br>


<a name="releases">**Список релизов**</a>  

| Версия                                                                           | Дата       | Имя                            |
|----------------------------------------------------------------------------------|------------|--------------------------------|
| [v0.0.1](https://github.com/PavelBlend/blender-xray/releases/tag/v0.0.1)         | 2014-06-22 | deep alpha                     |
| [v0.0.2](https://github.com/PavelBlend/blender-xray/releases/tag/v0.0.2)         | 2014-06-28 | more stabile                   |
| [v0.0.3](https://github.com/PavelBlend/blender-xray/releases/tag/v0.0.3)         | 2014-07-08 | x-motions                      |
| [v0.0.4](https://github.com/PavelBlend/blender-xray/releases/tag/v0.0.4)         | 2014-07-15 | handy candy                    |
| [v0.0.5](https://github.com/PavelBlend/blender-xray/releases/tag/v0.0.5)         | 2015-01-05 | the last zero                  |
| [v0.1.1](https://github.com/PavelBlend/blender-xray/releases/tag/v0.1.1)         | 2015-10-22 | a new hope                     |
| [v0.2.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.2.0)         | 2016-05-25 | anm-esia & e-motions           |
| [v0.2.1](https://github.com/PavelBlend/blender-xray/releases/tag/v0.2.1)         | 2016-06-05 | bone shaping & defaults        |
| [v0.2.2](https://github.com/PavelBlend/blender-xray/releases/tag/v0.2.2)         | 2016-06-19 | skl-eton splitter              |
| [v0.2.3](https://github.com/PavelBlend/blender-xray/releases/tag/v0.2.3)         | 2016-07-05 | agreeable armature             |
| [v0.2.4](https://github.com/PavelBlend/blender-xray/releases/tag/v0.2.4)         | 2016-10-04 | impatient import               |
| [v0.2.5](https://github.com/PavelBlend/blender-xray/releases/tag/v0.2.5)         | 2016-12-11 | cooperative contribution       |
| [v0.3.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.3.0)         | 2017-03-04 | brilliant baker                |
| [v0.3.1](https://github.com/PavelBlend/blender-xray/releases/tag/v0.3.1)         | 2017-08-10 | partial polishing              |
| [v0.4.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.4.0)         | 2018-01-14 | Better bones                   |
| [v0.5.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.5.0)         | 2018-01-31 | Desired details                |
| [v0.6.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.6.0)         | 2018-11-17 | Big bunch                      |
| [v0.7.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.7.0)         | 2019-06-07 | Improved joint limits          |
| [v0.8.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.8.0)         | 2019-06-18 | Import scene selection         |
| [v0.9.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.9.0)         | 2019-08-19 | Blender 2.80                   |
| [v1.0.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.0.0)         | 2019-11-16 | Support game level             |
| [v1.1.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.1.0)         | 2020-06-11 | Portability 2.7 to 2.8         |
| [v1.2.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.2.0)         | 2020-06-29 | Support OMF                    |
| [v1.3.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.3.0)         | 2020-09-26 | Visual Smoothing               |
| [v1.4.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.4.0)         | 2021-01-03 | Disconnectable Plugins         |
| [v1.4.1](https://github.com/PavelBlend/blender-xray/releases/tag/v1.4.1)         | 2021-01-03 | -                              |
| [v1.4.2](https://github.com/PavelBlend/blender-xray/releases/tag/v1.4.2)         | 2021-01-12 | -                              |
| [v1.4.3](https://github.com/PavelBlend/blender-xray/releases/tag/v1.4.3)         | 2021-01-26 | -                              |
| [v1.5.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.5.0)         | 2021-02-05 | Level Normals                  |
| [v1.6.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.6.0)         | 2021-02-14 | Bones Format                   |
| [v1.7.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.7.0)         | 2021-04-08 | Max/Maya Compatible            |
| [v1.8.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.8.0)         | 2021-04-11 | Improved Defaults Settings     |
| [v1.8.1](https://github.com/PavelBlend/blender-xray/releases/tag/v1.8.1)         | 2021-06-15 | -                              |
| [v1.8.2](https://github.com/PavelBlend/blender-xray/releases/tag/v1.8.2)         | 2021-06-17 | -                              |
| [v1.8.3](https://github.com/PavelBlend/blender-xray/releases/tag/v1.8.3)         | 2021-06-29 | -                              |
| [v1.8.4](https://github.com/PavelBlend/blender-xray/releases/tag/v1.8.4)         | 2021-07-14 | -                              |
| [v1.9.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.9.0)         | 2021-07-25 | Custom Owner                   |
| [v1.9.1](https://github.com/PavelBlend/blender-xray/releases/tag/v1.9.1)         | 2021-07-26 | -                              |
| [v1.10.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.10.0)       | 2021-08-08 | Game Level for Blender 2.7     |
| [v1.11.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.11.0)       | 2021-08-15 | New Keymaps                    |
| [v1.11.1](https://github.com/PavelBlend/blender-xray/releases/tag/v1.11.1)       | 2021-08-15 | -                              |
| [v1.11.2](https://github.com/PavelBlend/blender-xray/releases/tag/v1.11.2)       | 2021-08-16 | -                              |
| [v1.11.3](https://github.com/PavelBlend/blender-xray/releases/tag/v1.11.3)       | 2021-08-18 | -                              |
| [v1.12.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.12.0)       | 2021-08-21 | Editing Viewport Roughness     |
| [v1.13.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.13.0)       | 2021-08-27 | Improvements for Warnings      |
| [v1.14.0](https://github.com/PavelBlend/blender-xray/releases/tag/v1.14.0)       | 2021-09-02 | Place Selected Objects         |
| [v1.14.1](https://github.com/PavelBlend/blender-xray/releases/tag/v1.14.1)       | 2021-09-02 | -                              |
| [v1.14.2](https://github.com/PavelBlend/blender-xray/releases/tag/v1.14.2)       | 2021-09-02 | -                              |
| [v2.0.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.0.0)         | 2021-09-06 | OGF Import                     |
| [v2.0.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.0.1)         | 2021-09-07 | -                              |
| [v2.1.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.1.0)         | 2021-09-09 | Mesh Viewer                    |
| [v2.1.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.1.1)         | 2021-09-11 | -                              |
| [v2.1.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.1.2)         | 2021-09-12 | -                              |
| [v2.1.3](https://github.com/PavelBlend/blender-xray/releases/tag/v2.1.3)         | 2021-09-15 | -                              |
| [v2.2.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.2.0)         | 2021-09-24 | Static OGF                     |
| [v2.3.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.3.0)         | 2021-10-17 | Rus Translate                  |
| [v2.4.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.4.0)         | 2021-10-21 | Anm Improvements               |
| [v2.5.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.5.0)         | 2021-10-24 | Export OGF Motions             |
| [v2.6.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.6.0)         | 2021-12-05 | Anm Shapes                     |
| [v2.7.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.7.0)         | 2021-12-09 | Import from Viewer             |
| [v2.8.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.8.0)         | 2021-12-11 | Auto Rig                       |
| [v2.8.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.8.1)         | 2021-12-11 | -                              |
| [v2.9.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.9.0)         | 2021-12-16 | Scene Objects                  |
| [v2.9.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.9.1)         | 2021-12-19 | -                              |
| [v2.9.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.9.2)         | 2021-12-19 | -                              |
| [v2.9.3](https://github.com/PavelBlend/blender-xray/releases/tag/v2.9.3)         | 2022-01-06 | -                              |
| [v2.10.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.10.0)       | 2022-01-10 | Batch Tools Improvements       |
| [v2.11.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.11.0)       | 2022-01-16 | Colorize Improvements          |
| [v2.12.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.12.0)       | 2022-01-24 | 16-bits OMF                    |
| [v2.13.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.13.0)       | 2022-02-03 | Advanced Viewer                |
| [v2.13.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.13.1)       | 2022-02-14 | -                              |
| [v2.14.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.14.0)       | 2022-07-07 | Multiple Images                |
| [v2.15.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.15.0)       | 2022-07-17 | Object Normals                 |
| [v2.15.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.15.1)       | 2022-07-21 | -                              |
| [v2.15.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.15.2)       | 2022-07-24 | -                              |
| [v2.15.3](https://github.com/PavelBlend/blender-xray/releases/tag/v2.15.3)       | 2022-07-27 | -                              |
| [v2.16.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.16.0)       | 2022-08-01 | Check Update                   |
| [v2.16.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.16.1)       | 2022-08-01 | -                              |
| [v2.16.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.16.2)       | 2022-08-03 | -                              |
| [v2.17.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.17.0)       | 2022-08-31 | Skls-Browser Import            |
| [v2.18.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.18.0)       | 2022-09-08 | UI Improvements                |
| [v2.18.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.18.1)       | 2022-09-14 | -                              |
| [v2.18.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.18.2)       | 2022-09-18 | -                              |
| [v2.19.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.19.0)       | 2023-01-08 | Improved Animations Addition   |
| [v2.20.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.20.0)       | 2023-01-17 | Props Tools                    |
| [v2.21.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.21.0)       | 2023-01-20 | Weight Bones                   |
| [v2.22.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.22.0)       | 2023-02-01 | OGF v3                         |
| [v2.22.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.22.1)       | 2023-02-02 | -                              |
| [v2.23.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.23.0)       | 2023-02-27 | SoC Part                       |
| [v2.24.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.24.0)       | 2023-04-01 | TwoSided OGF                   |
| [v2.25.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.25.0)       | 2023-04-15 | Support Scale                  |
| [v2.26.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.26.0)       | 2023-05-08 | Faster SKLS Import             |
| [v2.27.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.27.0)       | 2023-05-12 | Faster Motion Import           |
| [v2.28.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.28.0)       | 2023-05-23 | Find Invalid Faces             |
| [v2.28.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.28.1)       | 2023-05-24 | -                              |
| [v2.28.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.28.2)       | 2023-05-25 | -                              |
| [v2.29.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.29.0)       | 2023-06-03 | Everything is Batch            |
| [v2.30.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.30.0)       | 2023-06-08 | OMF Browser                    |
| [v2.31.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.31.0)       | 2023-06-11 | Merge OMF                      |
| [v2.31.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.31.1)       | 2023-07-12 | -                              |
| [v2.31.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.31.2)       | 2023-07-14 | -                              |
| [v2.31.3](https://github.com/PavelBlend/blender-xray/releases/tag/v2.31.3)       | 2023-07-15 | -                              |
| [v2.31.4](https://github.com/PavelBlend/blender-xray/releases/tag/v2.31.4)       | 2023-07-29 | -                              |
| [v2.32.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.32.0)       | 2023-08-10 | Support GUNSLINGER mod         |
| [v2.32.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.32.1)       | 2023-09-25 | -                              |
| [v2.32.2](https://github.com/PavelBlend/blender-xray/releases/tag/v2.32.2)       | 2023-10-24 | -                              |
| [v2.32.3](https://github.com/PavelBlend/blender-xray/releases/tag/v2.32.3)       | 2023-11-04 | -                              |
| [v2.32.4](https://github.com/PavelBlend/blender-xray/releases/tag/v2.32.4)       | 2023-11-04 | -                              |
| [v2.32.5](https://github.com/PavelBlend/blender-xray/releases/tag/v2.32.5)       | 2023-11-05 | -                              |
| [v2.32.6](https://github.com/PavelBlend/blender-xray/releases/tag/v2.32.6)       | 2023-11-06 | -                              |
| [v2.33.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.33.0)       | 2023-11-10 | Level Shaders                  |
| [v2.33.1](https://github.com/PavelBlend/blender-xray/releases/tag/v2.33.1)       | 2023-11-15 | -                              |
| [v2.34.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.34.0)       | 2023-12-06 | CS/CoP Lighting                |
| [v2.35.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.35.0)       | 2023-12-12 | Group Format                   |
| [v2.36.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.36.0)       | 2024-01-01 | CoP Part Export                |
| [v2.37.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.37.0)       | 2024-01-31 | OGF 3-4 Links                  |

<br><br>


<a name="license">**Лицензия**</a>  
Почти весь код в репозитории [blender-xray](https://github.com/PavelBlend/blender-xray) публикуется по `BSD 2-Clause "Simplified" License` (см. файл [LICENSE](https://github.com/PavelBlend/blender-xray/blob/develop/LICENSE)). Единственное исключение - модуль `LZHUF` (см. авторские права в файле [io_scene_xray\lzhuf.py](https://github.com/PavelBlend/blender-xray/blob/develop/io_scene_xray/lzhuf.py)).
<br><br>

<a name="authors">**Авторы**</a>  
Список участников в разработке: [contributors](https://github.com/PavelBlend/blender-xray/graphs/contributors)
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

<a name="video">**Видео**</a>  
Список видеоуроков и обзоров:


| Автор        |  Видео                                                             | Аддон                                                                                   | Блендер                                                   |
|--------------|:------------------------------------------------------------------:|:---------------------------------------------------------------------------------------:|:---------------------------------------------------------:|
| Pavel_Blend  | [Редактирование dm](https://youtu.be/B1L3M-a2quc)                  | [2.4.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.4.0)                 | [2.93](https://download.blender.org/release/Blender2.93/) |
| Pavel_Blend  | [Редактирование bones](https://youtu.be/LdMgmzHK5nM)               | [2.4.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.4.0)                 | [2.93](https://download.blender.org/release/Blender2.93/) |
| Pavel_Blend  | [Редактирование anm](https://youtu.be/Ta4WgPIIUpw)                 | [2.4.0](https://github.com/PavelBlend/blender-xray/releases/tag/v2.4.0)                 | [2.93](https://download.blender.org/release/Blender2.93/) |
| Pavel_Blend  | [Обзор аддона v1.11.1](https://youtu.be/KG5r0vRfUtk)               | [1.11.1](https://github.com/PavelBlend/blender-xray/releases/tag/v1.11.1)               | [2.93](https://download.blender.org/release/Blender2.93/) |
| Pavel_Blend  | [Экспорт Scene Selection](https://youtu.be/2qTRaSDzozQ)            | [0.6.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.6.0)                 | [2.79](https://download.blender.org/release/Blender2.79/) |
| Pavel_Blend  | [Работа с details в v0.5.0](https://youtu.be/qlmiTV7BRD0)          | [0.5.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.5.0)                 | [2.79](https://download.blender.org/release/Blender2.79/) |
| Pavel_Blend  | [Обзор версии v0.4.0](https://youtu.be/O3WP-5htzrY)                | [0.4.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.4.0)                 | [2.79](https://download.blender.org/release/Blender2.79/) |
| Pavel_Blend  | [Работа с аддоном версии v0.3.1](https://youtu.be/xZ12xVqXZzE)     | [0.3.1](https://github.com/PavelBlend/blender-xray/releases/tag/v0.3.1)                 | [2.79](https://download.blender.org/release/Blender2.79/) |
| Pavel_Blend  | [Редактирование формы костей](https://youtu.be/SyFx-JAxa-Q)        | [0.3.1](https://github.com/PavelBlend/blender-xray/releases/tag/v0.3.1)                 | [2.79](https://download.blender.org/release/Blender2.79/) |
| Pavel_Blend  | [Работа с details](https://youtu.be/u7Vyr02LiNE)                   | [между 0.3.1 и 0.5.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.5.0)   | [2.79](https://download.blender.org/release/Blender2.79/) |
| igelbox      | [Настройка и экспорт анимации в anm](https://youtu.be/oSU4qqHgofw) | [0.3.0](https://github.com/PavelBlend/blender-xray/releases/tag/v0.3.0)                 | [2.78](https://download.blender.org/release/Blender2.78/) |
| igelbox      | [Настройка и экспорт объекта в ogf](https://youtu.be/dXaG51wC9Ts)  | [0.2.1](https://github.com/PavelBlend/blender-xray/releases/tag/v0.2.1)                 | [2.77](https://download.blender.org/release/Blender2.77/) |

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
* [Форматы](https://github.com/PavelBlend/blender-xray/wiki/Formats)
* [Панели](https://github.com/PavelBlend/blender-xray/wiki/Properties)  
    * [Action](https://github.com/PavelBlend/blender-xray/wiki/Panel-Action)  
    * Armature  
    * Bone  
    * Material  
    * Mesh  
    * Object  
    * Scene  
* [Параметры импорта/экспорта](https://github.com/PavelBlend/blender-xray/wiki/Import-Export-Props)  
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
