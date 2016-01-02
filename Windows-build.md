Сборка работает под Visual Studio 2013:
 * установить jre http://www.oracle.com/technetwork/java/javase/downloads/jre7-downloads-1880261.html
 * Скачать исходные коды sc-machine.
 * Запустить cmake (при сборке для Visual Studio нужно добавить CMAKE_PREFIX_PATH=<путь к qt>. Например: CMAKE_PREFIX_PATH=D:\Qt\5.5\msvc2013_64\)
 * Установить redis для windows: https://github.com/MSOpenTech/redis/releases
</pre>

### Старая версия
Сборка осуществляется с помощью Qt SDK (qmake + mingw), cmake на текущий момент под windows не работает.
* Скачать исходные коды sc-machine.
* Скачать из glib (dev) для windows: http://www.gtk.org/download/win32.php
* Распаковать glib в sc-machine/glib.
* Собрать проект.
* Для запуска могут понадобиться libglib-2.0-0.dll и intl.dll. Их можно скачать вместе с GLib(Run-time) или GTK+(Run-time)