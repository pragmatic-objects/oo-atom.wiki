## [Elegant Objects](http://www.yegor256.com/tag/oop.html)
Atoms derived very much from Elegant Objects. However, the purpose of the OO-atom project is a bit different. While Elegant Objects raise problems of today's OOP *design* and proposes practical recommendations for solving them, OO-atom looks at the same problems from *Java bytecode* perspective. How Java code, written in "elegant" object-oriented way, may be proved for correctness and optimized? How to write "elegant" objects and at the same time embrace and use existing solutions?

Also, in particular, there are some significant conceptual differences between Elegant Objects and OO-atom which worth to be mentioned:

First, according to "Elegant Objects", classes are supposed to be either final or abstract ("Elegant Objects" vol. 1, section 4.3). This restriction comes from intention to eliminate implementation inheritance as a kind. While the purpose is fine per-se, restriction to make non-final classes introduces two problems with supplementary constructors:

- Because class can't be non-final, the only suitable place to put in supplementary constructor is the class itself. This leads to uncontrollably growing number of constructors in one class in cases, when there are plenty of possible ways to instantiate an object.
- Client code may sometimes introduce new way to instantiate an object. But since the class of the object may be only final, there is no way to declare new constructors. This usually leads to code duplication on client side (TODO: example).

Alternate way out of this may be to give client code an ability to define new ways of creating an object. Define new constructors. With this idea in mind, Atom aliases were introduced. They allow to distribute and maintain constructors in more flexible way and at the same time keep implementation inheritance not possible.

TODO: difference 2: dealing with equals/hashCode
TODO: difference 3: dealing with exceptions

## [Data Transfer Objects](https://en.wikipedia.org/wiki/Data_transfer_object)
Difference is the same as for JavaBeans. DTOs are just naked data, while Atom represents a behavior.

## [JavaBeans](https://en.wikipedia.org/wiki/JavaBeans)
JavaBeans and Atoms serve the different purpose. While JavaBeans is about holding some state, Java Atoms instead are about composing the behavior. This statement implies several changes in object design: in particular, the meaning of the fields in class. Fields of JavaBean represent some data, and are supposed to be mutable and accessible via getters and setters. Fields of Java Atom represents encapsulated behavior, and supposed to be immutable, and getters/setters are [strictly not recommended](http://www.yegor256.com/2014/09/16/getters-and-setters-are-evil.html).

## [Plain Old Java Objects](https://en.wikipedia.org/wiki/Plain_old_Java_object)
According to Wikipedia, POJO is a class which is not bound to prespecified requirements other than described in Java specification. In this context, Atoms are very common to POJOs - OO-atom operates at Java bytecode at compile-time only, and the only thing you need to run your Atoms after compilation, is JVM. No Spring, no Java-EE container.
