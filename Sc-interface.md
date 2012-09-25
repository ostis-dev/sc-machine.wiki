Инициализация sc-памяти. В качестве параметра этой функции указывается путь на файловой системе, где будет храниться содержимое памяти.
<pre>
sc_bool sc_memory_initialize(const sc_char *repo_path);
</pre>

<pre>
void sc_memory_shutdown();
</pre>

<pre>
sc_bool sc_memory_is_initialized();
</pre>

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