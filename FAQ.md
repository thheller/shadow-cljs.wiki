### Is there a shadow-cljs equivalent for `lein deps :tree`?

Not exactly, but you can see something similar by generating a pom file, and then using Maven's dependency:tree command:

```
shadow-cljs pom; 
mvn dependency:tree;
```