# Welcome to the JCypher Samples wiki
The **JCypher Samples** project was introduced together with release 2.0.0 of JCypher.
<br/>The core sample currently is the 'PEOPLE-DOMAIN' sample. You can find it in the package `iot.jcypher.samples.domain.people`. It was introduced to demonstrate how complex business domains are mapped to graph databases (Neo4J) by using **JCypher**. The sample is intended to grow step by step as new features are implemented in JCypher. The class to start with is `PeopleDomain`.
<br/>Two more sample classes are ShakespeareGraph and MovieDatabase. They provide some basic insight into using JCypher-Query-DSL. They are found in package `iot.jcypher.samples`.
### Getting Started
You can either clone the repository from the master(trunk) or from a release tag. Or you can download a .zip file containing the sources from the master(trunk) or from a release tag. The samples project is build with maven and contains the dependency to JCypher in its pom.xml file.
<br/>**Note:** JCypher is released to **maven central**, so you don't have to manually download JCypher.