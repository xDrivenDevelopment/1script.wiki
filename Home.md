# Оглавление

Этот проект является альтернативной реализацией виртуальной машины, исполняющей скрипты на языке 1С:Предприятие.

При этом проект является полностью независимым от библиотек 1С и не требует наличия системы 1С:Предприятие на целевой машине.

### Название и произношение
Проект носит название *OneScript*, может быть сокращен при написании до названия *1Script*.

## Основные возможности

* Использование в качестве среды исполнения текстовых сценариев на языке 1С;
* Построение консольных приложений, написанных на языке 1С;
* Встраивание в стороннюю программную среду в качестве среды исполнения текстовых сценариев на языке 1С.

## Разделы документации

* [Возможности языка](language)
* [Руководство пользователя](user_doc)
	* [Установка и развертывание](installation)
	* [Выполнение сценариев в командной строке](Standalone)
	* [Стандартная библиотека классов и функций](stdlib)
	* [Интеграция с проектом "Снегопат"](snegopat) 
	* [Организация приемочного тестирования](%D0%A2%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)
* [Примеры скриптов](samples)
* [Руководство разработчика ("контрибьютора")](Руководство%20разрабочика)
* [История версий](История%20версий)

##Скачать OneScript

[Стабильная опубликованная версия](https://bitbucket.org/EvilBeaver/1script/downloads).

[Текущая разрабатываемая версия (night-build)](http://ci.silverbulleters.org/job/1Script-Develop-Build/lastSuccessfulBuild/artifact/dist/)

## Обсудить возможность и задать вопросы

[Форум поддержки](http://xdd.silverbulleters.org/c/razvertyvanie/1script)

## Скрипты для автоматизированного обновления

* Windows

```
#!c#

//:TODO

```

* Ubuntu


```
#!bash

echo 'Install utils'
sudo apt-get wget unzip

echo 'install cli-mono'
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list

sudo apt-get install cli-mono

echo 'Install OSript engine'
wget http://ci.silverbulleters.org/job/1Script-Develop-Build/lastSuccessfulBuild/artifact/dist/OneScript-latest.zip -P /tmp
sudo unzip -o -u /tmp/OneScript-latest.zip -d /usr/lib/oscript
rm /tmp/OneScript-latest.zip

mono /usr/lib/oscript/oscript.exe
```


