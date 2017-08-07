Here is a list of benefits provided by Atoms:

- [ ] Side effect control - calls on Atom methods may have side effects, but the Atom itself is never the cause of them.
- [ ] Extendability/Reusability - you can pick-up and extend every Atom from the library. Until you follow Atoms contract, you won't have any ability to do nasty things like breaking encapsulation or doing implementation inheritance.
- [ ] Loose coupling - each Atom has explicit set of dependencies, encapsulated beneath. There is no hidden dependencies like Spring and EJB - all you need to run your Atoms after compilation is Java.
- [ ] Optimizations - Java code, written in Atom-style, has specific qualities, which OO-atom uses for performance optimizations
- [ ] Testability - OO-atom provides clear and explicit means of testing Atoms.

TODO: add more