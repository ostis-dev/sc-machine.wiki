Инициализация sc-памяти. В качестве параметра этой функции указывается путь на файловой системе, где будет храниться содержимое памяти. Если память инициализированна, то возвращаемое значение равно _SC_TRUE_, иначе возвращается _SC_FALSE_.
<pre>
sc_bool sc_memory_initialize(const sc_char *repo_path);
</pre>

Функция завершения работы sc-памяти. Данная функция завершает все процессы в памяти и сохраняет её содержимое на файловой системе. Для сохранения ипользуется путь к директории, который был указан при иницииализации sc-памяти.
<pre>
void sc_memory_shutdown();
</pre>

Функция проверки состояния sc-памяти. Если память инициализированна, то функция возвращает значение SC_TRUE; иначе возвращаемое значение равно SC_FALSE
<pre>
sc_bool sc_memory_is_initialized();
</pre>

Функция проверки наличия sc-элемента с указанным sc-адресом. Если элемент с указанным sc-адресом существует (не пустой), то возвращается значение SC_TRUE; инчае возвращаемое значение равно SC_FALSE
<pre>
sc_bool sc_memory_is_element(sc_addr addr);
</pre>

<pre>
void sc_memory_element_free(sc_addr addr);
</pre>

<pre>
sc_addr sc_memory_node_new(sc_type type);
</pre>

<pre>
sc_addr sc_memory_link_new();
</pre>

<pre>
sc_addr sc_memory_arc_new(sc_type type, sc_addr beg, sc_addr end);
</pre>

<pre>
sc_result sc_memory_get_element_type(sc_addr addr, sc_type *result);
</pre>

<pre>
sc_result sc_memory_get_arc_begin(sc_addr addr, sc_addr *result);
</pre>

<pre>
sc_result sc_memory_get_arc_end(sc_addr addr, sc_addr *result);
</pre>

<pre>
sc_result sc_memory_set_link_content(sc_addr addr, const sc_stream *stream);
</pre>