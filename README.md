# Types for Java

Types for Java [Open Runtime](https://github.com/open-runtimes/open-runtimes/)

## Installation

The runtime supplies these classes, along with Javalin and Gson, at run time. Add this package as a compile-time-only dependency so your function does not bundle a second copy of them.

Gradle:

```groovy
dependencies {
    compileOnly 'io.openruntimes:types-for-java:<version>'
}
```

Maven:

```xml
<dependency>
    <groupId>io.openruntimes</groupId>
    <artifactId>types-for-java</artifactId>
    <version>&lt;version&gt;</version>
    <scope>provided</scope>
</dependency>
```
