The Dynamo artefacts include a Maven Archetype. You can create a new project using the following command line:

`mvn archetype:generate -DarchetypeGroupId=com.ocs -DarchetypeArtifactId=dynamo-spring-archetype -DarchetypeVersion=1.0.0-SNAPSHOT -DgroupId=test -DartifactId=app -DinteractiveMode=false`.

This generates a Spring-based Web application with the following Dynamo Sources:
* MyEntity - Example JPA Entity.
* MyDao - Example Data Access Object implementation for MyEntity.
* MyEntityService - Example Service implementation around MyEntity.
* MyEntityView - Example Search-and-select layout for MyEntity.

More examples are present in the [Dynamo Show Case](https://github.com/opencirclesolutions/dynamo/tree/master/dynamo-showcase).

###Setup
You need to adjust the generated Maven Project for your own requirements. First you need to configure your own JPA and Data Source configuration in 'applicationContext.xml'. Obviously you need to provide your own domain model as well. There is nothing special about this configuration so the standard Spring/JPA documentation may help you setting up the persistence layer.

