Project Build Script Collections
================================

The Build System used in my project.

Basic Information
-----------------

* __version__

    2

Usage
-----

For Java Project with apache ant build as example, copy directory `.ant/` to your project, and write in your `build.xml`

    <import file=".ant/build-java.xml"/>

then you can use any task defined in the `build-java.xml`

-------------------------------------------------------------------------------

Ant for Java
------------

* [build-java.xml](./ant/build-java.md)

### Build Extension Task

* [java-application](./ant/java-application.md)
* [java-coverage](./ant/java-coverage.md)
* [java-ivy](./ant/java-ivy.md)
* [java-javdoc](./ant/java-javadoc.md)
* [java-javdoc-doclet](./ant/java-javadoc-doclet.md) _(page not created)_
* [java-publish](./ant/java-publish.md)

### Utility Task

* [ant-exist](./ant/ant-exist.md)
* [ant-git](./ant/ant-git.md)
* [ant-classpath](./ant/ant-classpath.md)
* [ant-make](./ant/ant-make.md)
* [ant-groovy](./ant/ant-groovy.md)
* [ant-scala](./ant/ant-scala.md)
* [ant-clojure](./ant/ant-clojure.md)

