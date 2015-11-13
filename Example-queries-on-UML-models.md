These are some sample queries that can be done on any set of indexed UML models, assuming that `Class::name` has been added as an indexed attribute and `Class::ownedOperationCount` has been defined as a derived attribute (as showed in [[Basic concepts and usage]]). All the queries are written in the [Epsilon Object Language](http://www.eclipse.org/epsilon/doc/eol/).

# All instances of a type

    return Class.all.size;

Returns the total number of classes within the specified scope. If you leave "Context Files" empty, it'll count all the classes in all the projects. If you put "*OSS.modelio.zip" in "Context Files", it'll count only the classes within the OSS project. This is faster than going through the model because we can go to the Class node and then simply count all the incoming edges with label "ofType".

# Reference slots in a type

    return Model.types.select(t|t.name='Class').references;

Gives you all the reference slots in the UML "Class" type. This is an example of the queries that can be performed at the "meta" level: more details are available in [[Meta level queries in Hawk]].

# Reference traversal

    return Class.all
      .select(c|c.qualifiedName='ant::org::apache::tools::ant::Task')
      .superClass.flatten.name;

Gives you the names of all the superclasses of class "Task" within Apache Ant.

# Reverse reference traversal

    return Class.all
      .select(c|c.qualifiedName='ant::org::apache::tools::ant::Task')
      .revRefNav_superClass.flatten.name;

Gives the names of all the *sub*classes of "Task" (follows "superClass" in reverse). The UML metamodel doesn't have "subclass" links, but we can use Hawk's automatic support for reverse traversal of references. In general, if `x.e` is a reference, we can follow it in reverse with `x.revRefNav_e`. We can also access containers using `x.eContainer`.

# Range queries with indexed or derived integer attributes

    return Class.all.select(c|c.ownedOperationCount > 0).name;

Finds the names of the classes with at least one operation of their own.

# Advanced example: loops, variables and custom operations

    var counts = Sequence {};
    var i = 0;
    var n = count(0);
    while (n > 0) {
      counts.add(Sequence {">" + i, n});
      i = i + 10;
      n = count(i);
    }

    return counts;

    operation count(n) {
      return Class.all.select(c|c.ownedOperationCount > n).size;
    }

The output from this process looks like this:

    [[>0, 1620], [>10, 483], [>20, 202], [>30, 102], [>40, 58],
     [>50, 34], [>60, 21], [>70, 14], [>80, 10], [>90, 8],
     [>100, 6], [>110, 5], [>120, 4], [>130, 4], [>140, 4],
     [>150, 3], [>160, 3], [>170, 3], [>180, 3], [>190, 3],
     [>200, 2], [>210, 1]]

It means that in our indexed UML model there are 1620 classes with more than 0 operations and 1 with more than 210 operations.