Hawk includes specific support for MDT2 UML models and UML profiles developed using Papyrus UML. This can be used by enabling the `UMLMetaModelResourceFactory` and `UMLModelResourceFactory` plugins when creating a Hawk instance.

The implementation mostly reuses MDT UML2 and Papyrus UML as-is, in order to maximize compatibility. There are some minor caveats, which are documented in this page.

Supported file extensions
----

Hawk indexes plain UML2 models with the `.uml` extension, and Papyrus profiles with the `.profile.uml` extension. It does not index `.di` nor `.notation` files at the moment, as these do not provide semantic information.

`.xmi` files are not indexed by the Hawk UML components, to avoid conflicts with the plain EMF support (matching the file to the proper model resource is done strictly by file extension). You are recommended to rename your UML2 XMI files to `.uml` for now.

Predefined UML packages
----

UML2 provides an implementation of the UML standard libraries, with packages containing some common datatypes (e.g. String or Integer). If your models use any of these libraries, we heavily recommend that you add a `PredefinedUMLLibraries` component in your "Indexed Locations" section. Otherwise, any references from your models to the libraries will be left unresolved, and you will not be able to use those predefined entities in your queries.

This is because Hawk operates normally on files, and the predefined UML libraries are generally bundled within the UML2 plugins. The `PredefinedUMLLibraries` exposes those bundled resources to Hawk in a way that is transparent to the querying language.

Multi-version Papyrus UML profile support
---

Beyond registering all the metamodels required to index plain UML models, the UML metamodel resource factory in Hawk can register `.profile.uml` files as metamodels. This allows us to index UML models with custom profiles in Hawk.

Since UML profiles can be versioned, Hawk will register version `X.Y.Z` of profile with URI `http://your/profile` with `http://your/profile/X.Y.Z` as the URI. When querying with Hawk, you will have to specify `http://your/profile/X.Y.Z` in your default namespaces, in order to resolve the ambiguity that may exist between multiple versions of the same metamodel.

If a new version of the UML profile is created, you will need to register the `.profile.uml` file again with Hawk before it can index models that use that version of the profile. Hawk treats entities of different versions of the same profile as entirely different types.

In terms of implementation details, Hawk takes advantage of the fact that `.profile.uml` files contain a collection of Ecore `EPackages`. Hawk simply adds the `/X.Y.Z` version suffix to their namespace URI, and otherwise leaves them untouched.

Example: using Hawk to index all UML models in an Eclipse workspace
----

We will show how Hawk can be used to index all the UML models in an Eclipse workspace, including those that have custom profiles applied to them. To illustrate our approach, we will use [these toy models](https://github.com/mondo-project/mondo-hawk/raw/gh-pages/examples/models/profiles/specialThings.zip). We assume that you have installed Hawk into your Eclipse instance, following the steps in [[this wiki page|Installation]].

### Models

The model is a very simple UML class diagram:

![Sample UML class diagram](https://raw.githubusercontent.com/mondo-project/mondo-hawk/gh-pages/examples/models/profiles/02-model.png)

It only has two classes, one of which has the `<<Special>>` stereotype with a `priority` property equal to 23. This value is not shown in the diagram, but it can be checked from the "Profile" page of the "Properties" view when the class is selected.

The profile including the `<<Special>>` stereotype is also very simple:

![Sample UML profile](https://raw.githubusercontent.com/mondo-project/mondo-hawk/gh-pages/examples/models/profiles/01-model.profile.png)

The diagram imports the `Class` UML metaclass, and then extends it with the `<<Special>>` stereotype.

### Setting up Hawk

