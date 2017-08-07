## [JavaBeans](https://en.wikipedia.org/wiki/JavaBeans)
JavaBeans and Atoms serve the different purpose. While JavaBeans is about holding some state, Java Atoms instead are about composing the behavior. This statement implies several changes in object design: in particular, the meaning of the fields in class. Fields of JavaBean represent some data, and are supposed to be mutable and accessible via getters and setters. Fields of Java Atom represents encapsulated behavior, and supposed to be immutable, and getters/setters are [strictly not recommended](http://www.yegor256.com/2014/09/16/getters-and-setters-are-evil.html).

## [Data Transfer Objects](https://en.wikipedia.org/wiki/Data_transfer_object)
Difference is the same as for JavaBeans. DTOs are just naked data, while Atom represents a behavior.

## [Plain Old Java Objects](https://en.wikipedia.org/wiki/Plain_old_Java_object)
TODO

## [Elegant Objects](http://www.yegor256.com/tag/oop.html)
TODO

## [Type classes](https://en.wikipedia.org/wiki/Type_class)
TODO
