RESYS is a Webservice-oriented Refactoring Recommender System. It was first described in the article: "An Approach for Semantically-Enriched Recommendation of Refactorings Based on the Incidence of Code Smells". 

It takes an ontology, ONTOlogy for Code smEll ANalysis (ONTOCEAN), produced by OCEAN (https://github.com/luispscarvalho/ocean) as input and outputs an instance of our Ontology for SOftware REfactoring (OSORE). After cloning this project you can access both ontologies under the "/web/ontos" directory.

RESYS was developed in ECLIPSE. You may use other IDE instead, but we encourage the replication of our development environment. To make RESYS we used:

1. Eclipse Neon.1 (https://www.eclipse.org/neon/)
2. Tomcat 9.0 (https://tomcat.apache.org/download-90.cgi)
3. Protégé 5.0.0 (http://protege.stanford.edu/)

Protégé is not actually necessary for developing, but it can be handy to visualize the ontologies used/produced by RESYS.

RESYS relies on GRADLE to download and configure all dependencies (mainly, the OWL API and JENA). After importing RESYS into Eclipse's workspace it may be necessary to refresh GRADLE. This can be done by selecting the appropriate item under GRADLE's options menu ("Refresh Gradle Project").