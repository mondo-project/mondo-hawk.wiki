When querying through EOL, we can access several extra properties on any model element:

* `hawkFile`: returns a string with the repository paths of the files that this model element belongs to, separated by ";".
* `hawkRepo`: returns a string with the URLs of the repositories that this model element belongs to, separated by ";".
* `hawkFiles`: returns a collection with the repository paths of all the files that this model element belongs to.
* `hawkRepos`: returns a collection with all the repositories that this model element belongs to.
* `eContainer`: returns the model element that contains this one, or `null` if it does not have a container.
* `eContents`: returns a collection with all the model elements contained within this one.
* `hawkIn`: returns a collection with all the model elements accessible through incoming references.
* `hawkOut`: returns a collection with all the model elements accessible through outgoing references.
* `hawkURIFragment`: returns the URI fragment of the model element within its file.

There is also the `isContainedWithin(repo, path)` method for checking if an element is directly or indirectly contained within a certain file.