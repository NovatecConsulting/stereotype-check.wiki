# If you don't check your architecture it doesn't exist in reality.
The architecture is a contract between developers (including the architect if one exists) of a project how to structure a software. In a classical architecture there are many layers (e.g. UI, business, persistence). And the architecture defines which layer can talk to another layer. If you don't check this automatically the result is often, that the contract is not followed.

# How does the Stereotype Check help following the contract?
Often in a layered architecture there are some classes that implement a special behavior like transformer, controllers or business functions. They are called stereotypes. Stereotypes belong to a specific layer. Stereotypes are defined by a combination of:
* Postfix of the classname
* Package of the class
* Interface implemented by the class
* Class extended by the class
* Annotations the class has

**The stereotype check checks if a class conforms to a configured stereotype and checks if the class has a dependency to a layer that is not allowed.**

# What is the need of stereotype check?


# [Configuration Guide](Configuration Guide)
