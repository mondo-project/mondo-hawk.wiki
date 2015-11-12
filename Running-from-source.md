These instructions are from a clean download of an Eclipse Luna Modelling distribution and include all optional dependencies.

1. Clone this Git repository on your Eclipse instance (e.g. using `git clone` or EGit) and import all projects into the workspace (File > Import > Existing Projects into Workspace).
2. Import the following projects from [our modified version of Modelio 3.2.1](https://github.com/mondo-project/hawk-modelio):
    * api
    * api.impl
    * app.core
    * app.preferences
    * app.project.core
    * core.help
    * core.kernel
    * core.project
    * core.project.data
    * core.session
    * core.estore.exml
    * core.ui
    * core.utils
    * jdbm
    * lib
    * log
    * mda.infra
    * metamodel.emfapi
    * metamodel.implementation
    * model.search.engine
    * practicalxml
    * RCPTARGET/ktable
    * RCPTARGET/nebula
    * RCPTARGET/nebula-incubator
    * RCPTARGET/nebula-nattable
    * RCPTARGET/uml2_3.2
    * script.engine
    * ui
    * vaudit
    * xmi
4. Open the `org.hawk.targetplatform/org.hawk.targetplatform.target` file, wait for the target definition to be resolved and click on `Set as Target Platform`.
5. Close the `_hawk_runtime_example` project (it is an example project running Hawk in standalone mode) if you do not need it.
6. Close the experimental `org.hawk.epsilon.queryaware` project if you do not need it. If you do, you'll need to import the `StaticAnalysis` projects within [epsilonlabs](https://github.com/epsilonlabs/epsilonlabs) and the [effectivemetamodel](https://github.com/wrwei/org.eclipse.epsilon.labs.effectivemetamodel) project.
7. Install [IvyDE](https://ant.apache.org/ivy/ivyde/) into your Eclipse instance, right click on `org.hawk.neo4j-v2.dependencies/2.0.1` and use "Ivy > Retrieve 'dependencies'". The libraries should appear within `Referenced Libraries`.
8. Download the dependencies mentioned in `org.hawk.ifc/lib/README.txt`.
9. Force a full rebuild with `Project > Clean... > Clean all projects` if you still have errors.
10. To build the update site, run first `org.hawk.updatesite/Build Site.launch`, wait for the "PDE Export" background job to complete, refresh `org.hawk.updatesite` and then run `Publish Site.launch`. A zip file named `hawk-updatesite-YYYYMMDD.zip` will be generated in the same directory.

After all these steps, you should have a working version of Hawk with all optional dependencies and no errors.