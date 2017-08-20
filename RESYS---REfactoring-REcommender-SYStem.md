RESYS is a Webservice-oriented Refactoring Recommender System. It was first described in the article: "An Approach for Semantically-Enriched Recommendation of Refactorings Based on the Incidence of Code Smells". 

It takes an ontology, ONTOlogy for Code smEll ANalysis (ONTOCEAN), produced by OCEAN (https://github.com/luispscarvalho/ocean) as input and outputs an instance of our Ontology for SOftware REfactoring (OSORE). After cloning this project you can access both ontologies under the "/web/ontos" directory.

The directories used by RESYS to input/output ontologies/files are not hard-coded. The "config.properties" file can be edited to point to other directory paths.

RESYS was developed in ECLIPSE. You may use other IDE instead, but we encourage the replication of our development environment:

1. Eclipse Neon.1 (https://www.eclipse.org/neon/)
2. Tomcat 9.0 (https://tomcat.apache.org/download-90.cgi)
3. Protégé 5.0.0 (http://protege.stanford.edu/)

Protégé is not actually necessary for developing, but it can be handy to visualize the ontologies used/produced by RESYS.

RESYS relies on GRADLE to download and configure all dependencies (mainly, the OWL API and JENA). After importing RESYS into Eclipse's workspace it may be necessary to refresh GRADLE. This can be done by hitting the "Refresh Gradle Project" option under GRADLE's properties menu.

You can use Tomcat to run and test RESYS. After RESYS is deployed into Tomcat all of its functionalities can be accessed by inserting the following URLs in a browser's address bar:

1. localhost:8080/resys/1.0/si/version

It shows the current version of RESYS.

2. localhost:8080/resys/1.0/si/smells

It shows the current set of smells RESYS can process.

3. localhost:8080/resys/1.0/si/test

It performs a test: it recommends refactorings for an instance of ONTOCEAN named as "ocean_test.owl" and placed in the "/web/ontos/input" directory.

4. localhost:8080/resys/1.0/si/recommend/{ocean}

It recommends refactorings for an instance of ONTOCEAN placed in the "/web/ontos/input" directory. The "{ocean}" must be replaced by the name of the file/instance of ONTOCEAN.

5. localhost:8080/resys/1.0/si/incidenceofrefactorings/{ocean}

It produces a CSV file containing a timeline of refactorings recommended for an instance of ONTOCEAN. The name of the file/instance must be (re)placed in the "{ocean}" param. The CSV file will be output to the "/web/ontos/output" directory.
 

