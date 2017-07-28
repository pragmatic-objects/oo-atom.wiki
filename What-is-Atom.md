Atom is a Java class, which follows the set of rules, provided below:

- [ ] All fields of Atom are private final
- [ ] All methods of Atom are final.
- [ ] Atom has only one primary constructor, aka constructor which does fields initialization
- [ ] Atom may have additional non-primary constructors
- [ ] In primary constructor of Atom, the only thing which is allowed is to do fields initialization from constructor arguments.
- [ ] In non-primary constructors of Atom, it is only allowed to create new objects with `new` operator, reference the constructor's arguments and delegate to another constructors.
- [ ] Atoms may have static fields, but they must always be private final. They can be initialized either inline, or using static initializers.
- [ ] Static methods are prohibited in atoms. Exception from the rule are Java Enumerations and other cases, when Java compiler generates static methods implicitly.
- [ ] Atoms cannot be abstract classes

It is allowed to extend Atom classes. But Implementation inheritance is strictly prohibited in Atoms concept, that's why classes, inherited from Atoms, must follow this set of requirements:
- [ ] No new fields declaration
- [ ] No new methods declaration
- [ ] No overrides or new interface implementation
- [ ] The only things which are allowed are new constructors, delegating to either this, or super constructors.
- [ ] Like for Atoms, no logic is allowed in constructors.

