This page describes rules to create Pull Requests.
### Commits
* Each commit in Pull request should be an atomic. Another word implement or fix one feature. For example:
<pre>
Lat commit
...
[cpp] Colored log output
[cpp] Add class to work with console
...
Init commit
</pre>

 In this example we add class to work with console (where implemented colored output), then **in another commit** we had implementation of colored log output