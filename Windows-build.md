Сборка работает под Visual Studio 2013:
 * Скачать исходные коды sc-machine.
 * Установить glib с помощью NuGet:
<pre>
В Visual studio Tools->Library Package Manager->Package Manager Console. В консоли выполнить команду: Install-Package glib

</pre>

### Старая версия
Сборка осуществляется с помощью Qt SDK (qmake + mingw), cmake на текущий момент под windows не работает.
* Скачать исходные коды sc-machine.
* Скачать из glib (dev) для windows: http://www.gtk.org/download/win32.php
* Распаковать glib в sc-machine/glib.
* Собрать проект.
* Для запуска могут понадобиться libglib-2.0-0.dll и intl.dll. Их можно скачать вместе с GLib(Run-time) или GTK+(Run-time)