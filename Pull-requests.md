This page describes rules to create Pull Requests.
### Commits
* Each commit message should be formed as: `[tag1]...[tagN] Message text (#issue)`
  Message text should start from an upper case letter. If commit doesn't fix or implement any `#issue`, then it shouldn't be pointed in commit message
  Examples:
<pre>
[cpp] Colored log output
[cpp][test] Add unit test for ScEvent class
[kpm][search] Relation type check added
</pre>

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

* Each commit should have not much differences excluding cases, with:
 * CodeStyle changes;
 * Renames;
 * Code formating;

**Do atomic commits for each changes.** For example if you rename some members in `ClassX` and `ClassY`, then do two commits:
<pre>
[renames] Rename members in ClassX according to codestyle
[renames] Rename members in ClassY according to codestyle
</pre>

**Do not mix codestyle changes and any logical fixes in one commit**