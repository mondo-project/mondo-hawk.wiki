# Components

Hawk is an extensible system. Currently, it contains the following kinds of components:

Type | Role | Current implementations
---- | ---- | -----------------------
Change listeners | React to changes in the graph produced by the updaters | Tracing, Validation
Graph backends | Integrate database technologies. | [Neo4j](http://neo4j.com/), [OrientDB](http://orientdb.com/)
Model drivers | Integrate modelling technologies. | [Ecore](https://eclipse.org/modeling/emf/), [BPMN](http://www.bpmn.org/), [Modelio](https://www.modelio.org/) and [IFC2x3/IFC4](http://www.buildingsmart-tech.org/specifications/ifc-overview)
Query languages | Translate high-level queries into efficient graph queries. | [Epsilon Object Language](http://www.eclipse.org/epsilon/doc/eol/)
Updaters | Update the graph based on the detected changes in the models and metamodels. | Built-in
VCS managers | Integrate file-based model repositories. | Local folders, [SVN](https://subversion.apache.org/) repos, Eclipse workspaces

# General usage

Using Hawk generally involves these steps:

1. Create a new Hawk index, based on a specific backend (e.g. Neo4j or OrientDB).
2. Add the required metamodels to the index.
3. Add the model repositories to be monitored.
4. Wait for the initial batch insert (may take some time in large repositories).
5. Add the desired indexed and derived attributes.
6. Perform fast and efficient queries on the graph, using one of the supported query languages (currently [EOL](http://www.eclipse.org/epsilon/doc/eol/)).

In the following sections, we will show how to perform these steps.

# Managing indexes with the Hawk view

To manage and use Hawk indexes, first open the "Hawk" Eclipse view, using "Window > Show View > Other... > Hawk > Hawk". It should look like this:

![Hawk view in Eclipse](https://raw.githubusercontent.com/mondo-project/mondo-hawk/gh-pages/img/hawk_view.png)

Hawk indexes are queried and managed from this view. From left to right, the buttons are:

* Query: opens the query dialog.
* Run: starts a Hawk index if it was stopped.
* Stop: stops a Hawk index if it was running.
* Sync: request the Hawk index to check the indexed repositories immediately.
* Delete: removes an index from the Hawk view, without deleting the actual database (it can be usually recovered later using the "Import" button). To remove a local index completely, select it and press `Shift+Delete`.
* New: creates a new index (more info below).
* Import: imports a Hawk index from a factory. Hawk itself only provides a "local" factory that looks at the subdirectories of the current Eclipse workspace.
* Configure: opens the index configuration dialog, which allows for managing the registered metamodels, the repositories to be indexed, the attributes to be derived and the attributes to be indexed.

# Creating a new index

To create a new index, open the Hawk view and use the "New" button to open this dialog:

![New Hawk index creation dialog](https://raw.githubusercontent.com/mondo-project/mondo-hawk/gh-pages/img/new_hawk.png)

The dialog requires these fields:

* Name: a descriptive name for the index. Only used as an identifier.
* Instance type: Hawk only supports local instances, but [mondo-integration](https://github.com/mondo-project/mondo-integration) can add support for remote instances.
* Local storage folder: folder that will store the actual database. If the folder exists, Hawk will reuse that database instead of creating a new one.
* Remote location: only used for the remote instances in `mondo-integrtion`.
* Enabled plugins: list of plugins that are currently enabled in Hawk.
* Back-end: database backend to be used (currently either Neo4j or OrientDB).
* Min/max delay: minimum and maximum delays in milliseconds between synchronisations. Hawk will start at the minimum value: every time it does not find any changes, it will double the delay up to the maximum value. If it finds a change, it will reset back to the minimum value. Periodic synchronisation can be completely disabled by changing the minimum and maximum delays to 0: in this mode, Hawk will only synchronise on startup, when a repository is added or when the user requests it manually.

Once these fields have been filled in, Hawk will create and set up the index in a short period.
