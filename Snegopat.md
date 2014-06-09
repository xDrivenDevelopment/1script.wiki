#1Script, как плагин для «Снегопата»

Популярное расширение конфигуратора ["Снегопат"](http://snegopat.ru) поддерживает подключение сторонних модулей, написанных на различных языках. 1Script позволяет создавать плагины к Снегопату на языке 1С.

## Структура
Дистрибутив включает в себя файлы:

* ScriptEngine.dll - основной движок;
* ScriptEngine.Snegopat.dll - AddIn снегопата, обеспечивающий интеграцию

## Подключение к системе

ScriptEngine.Snegopat.dll - это DLL-addin, который необходимо загрузить в Снегопат. Для этого нужно прописать в addins.ini строку: *dll:<путь к ScriptEngine.Snegopat.dll>*

После загрузки в контекстном меню Снегопата появится пункт "Загрузить скрипт 1С".

## Файлы скриптов

АддИны на языке 1С имеют протокол (префикс) 1clang. Строка регистрации скрипта в addins.ini будет иметь вид: *1clang:<путь к скрипту>*

Сами файлы имеют расширение 1scr, но в принципе, могут иметь и любое другое.

### Макросы авторегистрации
Поддерживается использование макросов, обеспечивающих человекочитаемые названия в окне Снегопата. 
Макросы должны располагаться в самом начале скрипта, до какого-либо кода на языке 1С. Поддерживаются макросы *$dname* и *$uname*, означающие отображаемое и уникальное имя скрипта соответственно.

**Пример:**

	$dname Привет
	$uname Тестовый скрипт
	
	Функция СделайЧтоНибудь() Экспорт
		Designer.Message("Hello");
	КонецФункции 

### Программное окружение

В файле скрипта глобально доступна переменная *Designer*, предоставляющая доступ к [SnegopatAPI](https://snegopat.ru/main/doc/trunk/docs/help/snegapi.markdown).

Кроме того, для удобства, в глобальную область видимости также добавлены следующие свойства и методы объекта *Designer*:

	Property("addins");
	Property("cmdTrace");
	Property("events");
	Property("profileRoot");
	Property("snegopat");
	Property("hotkeys");
	Property("windows");
	Property("metadata");
	Property("v8files");
	Property("ownerName");
	Property("v8debug");
	Property("sVersion");
	Property("v8Version");

	Method("v8New");
	Method("Message");
	Method("MessageBox");
	Method("globalContext");
	Method("getCmdState");
	Method("saveProfile");
	Method("createTimer");
	Method("killTimer");
	Method("toV8Value");
	Method("loadResourceString");