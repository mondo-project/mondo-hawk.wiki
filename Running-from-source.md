These instructions are from a clean download of an Eclipse Luna Modelling distribution and include all optional dependencies.

1. Clone this Git repository on your Eclipse instance (e.g. using `git clone` or EGit) and import all projects into the workspace (File > Import > Existing Projects into Workspace).
2. Open the `org.hawk.targetplatform/org.hawk.targetplatform.target` file, wait for the target definition to be resolved and click on `Set as Target Platform`.
3. Close the `_hawk_runtime_example` project (it is an example project running Hawk in standalone mode) if you do not need it.
4. Close the experimental `org.hawk.epsilon.queryaware` project if you do not need it. If you do, you'll need to import the `StaticAnalysis` projects within [epsilonlabs](https://github.com/epsilonlabs/epsilonlabs) and the [effectivemetamodel](https://github.com/wrwei/org.eclipse.epsilon.labs.effectivemetamodel) project.
5. Install [IvyDE](https://ant.apache.org/ivy/ivyde/) into your Eclipse instance, right click on `org.hawk.neo4j-v2.dependencies` and use "Ivy > Retrieve 'dependencies'". The libraries should appear within `Referenced Libraries`.
6. Use IvyDE in the same way for the `org.hawk.orientdb` project.
7. Download the dependencies mentioned in `org.hawk.ifc/lib/README.txt`.
8. Force a full rebuild with `Project > Clean... > Clean all projects` if you still have errors.

After all these steps, you should have a working version of Hawk with all optional dependencies and no errors.