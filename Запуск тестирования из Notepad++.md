##Для прогона тестов из текущего открытого файла скрипта 

в Notepad++ (в т.ч. и для плагина NppExec) можно использовать следующую команду:

    cmd.exe /c C:\Projects\1script\tests\start.cmd "$(FULL_CURRENT_PATH)" 

В случае ошибок в тестах/файле будет выдано окно консоли с описанием ошибки. 

## Пример запуска всех приемочных тестов ###

    cmd /c C:\Projects\1script\tests\start-all.cmd "$(FULL_CURRENT_PATH)" notpause
