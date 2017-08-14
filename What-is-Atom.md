Atom is a Java class, which follows the set of rules, provided below:

- [ ] All fields of Atom are private final
- [ ] All methods of Atom are final.
- [ ] Atom has only one primary constructor
- [ ] Atom may have several supplementary constructors
- [ ] Atoms may have static fields, but they must always be private final. They can be initialized either inline, or using static initializer.
- [ ] Static methods are prohibited in atoms. Exception from the rule are Java Enumerations, synthetic methods, and other cases, when Java compiler generates static methods implicitly.
- [ ] Atoms cannot be abstract classes

Additional requirements are set for Atom's constructors. The first rule for Atom constructors is:
- [ ] No logic is allowed in Atom constructors. No method calls, no operators, no validations and exceptions throwing, only referencing arguments, initializing fields, and delegating to another Atom constructors.

Atom constructors are divided to primary and supplementary.
- [ ] Primary constructors are constructors, which do Atom fields initialization. There can be only one primary constructor per Atom. Atom aliases doesn't have a primary constructor.
- [ ] Supplementary constructors are constructors, which delegate to another constructors, located either in this class, or in parent.

It is allowed to extend Atom classes. But implementation inheritance is strictly prohibited in Atoms concept, that's why classes, inherited from Atoms, must follow this set of requirements:
- [ ] No new fields declaration
- [ ] No new methods declaration
- [ ] No overrides or new interface implementation
- [ ] The only things which are allowed are supplementary constructors

A class which extends Atom and follows the rules above is named *Atom alias*. TODO: provide a link to a separate page, which discusses benefits of such approach

Atoms define a set of requirements on equality. The rules are:
- [ ] Two atoms are equal, if and only if they are instance of the same class and their fields are equal.
- [ ] A field of two Atoms is compared by `equals` method
- [ ] Atom aliases always must delegate calling `equals` and `hashCode` methods to super class.

OO-Atom project generates `equals`/`hashCode` methods implicitly for Atom-compliant classes.

