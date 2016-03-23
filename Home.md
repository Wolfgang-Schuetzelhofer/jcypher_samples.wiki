# Welcome to the JCypher Samples wiki
The **JCypher Samples** project was introduced together with release 2.0.0 of [**JCypher**](http://wolfgang-schuetzelhofer.github.io/jcypher/).
<br/>The core sample is the 'PEOPLE-DOMAIN' sample. You can find it in package `iot.jcypher.samples.domain.people`. It was introduced to demonstrate how complex business domains are mapped to graph databases (Neo4J) by using **JCypher**. The sample is intended to grow step by step as new features are implemented in JCypher. The class to start with is `iot.jcypher.samples.domain.people.PeopleDomain`.
<br/>Find a class diagramm of the [PEOPLE-DOMAIN here](https://raw.githubusercontent.com/Wolfgang-Schuetzelhofer/jcypher_samples/master/src/main/resources/people-domain-classes.png).
<br/>Another class  `iot.jcypher.samples.domain.people.GenericPeopleDomain` contains sample code to work with the **Generic Domain Model** which was introduced with JCypher release 3.0.0.
<br/>Class `iot.jcypher.samples.domain.people.Population` is used to populate the sample model. You have to edit `iot.jcypher.samples.domain.people.graph_access.Config` to configure your database access.
<br/>Two more sample classes are `ShakespeareGraph` and `MovieDatabase`. They provide some basic insight into using JCypher-Query-DSL. They are found in package `iot.jcypher.samples.basic`.
### Getting Started
You can either clone the repository from the master(trunk) or from a release tag. Or you can download a .zip file containing the sources from the master(trunk) or from the [releases page](https://github.com/Wolfgang-Schuetzelhofer/jcypher_samples/releases). The samples project is being build with maven and contains the dependency to JCypher in its pom.xml file.

**Note:** JCypher is released to **maven central**, so you don't have to manually download JCypher.
<br/>Just add the dependency:
```xml
<dependency>
  <groupId>net.iot-solutions.graphdb</groupId>
   <artifactId>jcypher</artifactId>
   <version>3.3.0</version>
</dependency>
```