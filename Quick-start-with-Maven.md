1. Add external repository:

```
    <repositories>
        <repository>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
            <id>bintray-releases</id>
            <url>http://dl.bintray.com/skapral/oo-maven</url>
        </repository>
    </repositories>
```

2. Set up `oo:atom-starter` as a parent project:

```
    <parent>
        <groupId>oo</groupId>
        <artifactId>atom-starter</artifactId>
        <version>0.0.5</version>
    </parent>
```

After that, Maven will track and treat all classes in your project as [Atom compliant](https://github.com/project-avral/oo-atom/wiki/What-is-Atom). If some of the classes don't fit the requirements, the build will fail.

TODO: add more information on alternate ways of integration and configuration