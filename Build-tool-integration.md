Gradle integration is provided as part of pegasus.  The gradle integration uses the below java classes, included in pegasus to perform the various codegen and validation tasks.  These java classes could be used to integrate with other build tools.

# Gradle

As an example,  let's consider a simple rest.li project with three modules:

* An `/api` module containing pegasus schema definitions in the `src/main/pegasus` directory.
* A `/server` module containing resources defined in java classes in the `src/main/java` directory under the `com.linkedin.restli.example.impl` namespace  (E.g. com.linkedin.restli.example.impl.RestLiExampleBasicServer.java).
* A `/client-bindings` module where java client bindings for the service will be generated.
* An example java client that uses the client-bindings.


## Data API

/api/build.gradle:

    apply plugin: 'java'
    apply plugin: 'pegasus'
    
    dependencies {
      dataTemplateCompile "com.linkedin.pegasus:data:<version>"
      dataTemplateGenerator "com.linkedin.pegasus:generator:<version>"
      restTools "com.linkedin.pegasus:restli-tools:<version>"
    }

## Server

/server/build.gradle:

    apply plugin: 'java'
    apply plugin: 'pegasus'
    
    ext.apiProject = project(':api')
    pegasus.main.idlOptions.addIdlItem(['com.linkedin.restli.example.impl'])
    
    dependencies {
      compile project(path: ':api', configuration: 'dataTemplate')
      compile "com.linkedin.pegasus:restli-server:<version>"
      restTools "com.linkedin.pegasus:restli-tools:<version>"
      // ...
    }

## Client Bindings

/client-bindings/build.gradle: (alternatively, this can be merged into the /api/build.gradle)

    apply plugin: 'java'
    apply plugin: 'pegasus'
    
    dependencies {
      compile project(path: ':api', configuration: 'dataTemplate')
      restClientCompile "com.linkedin.pegasus:restli-client:<version>"
      restTools "com.linkedin.pegasus:restli-tools:<version>"
    }

## Client

/client/build.gradle:

    apply plugin: 'java'
    
    dependencies {
      compile project(path: ':client-bindings', configuration: 'restClient')
      compile "com.linkedin.pegasus:restli-client:<version>"
    }

# Underlying Java Classes for Build Integration

## Avro Schema Generator
Generate Avro avsc files from Pegasus Data Model schemas (.pdsc files).

    java [-Dgenerator.resolver.path=<dataSchemaRelativePath>] \
      -cp <CLASSPATH> com.linkedin.data.avro.generator.AvroSchemaGenerator \
      <outputDir> [<inputFileOrDir> ...]

* dataSchemaRelativePath - Path to .pdsc files. (e.g.  /src/main/pegasus).
* CLASSPATH - 'com.linkedin.pegasus:data:[CURRENT_VERSION]' AND 'com.linkedin.pegasus:data-avro:[CURRENT_VERSION]' artifacts and all their dependencies.
* outputDir - output directory for generated avsc files
* inputFileOrDir - file name of a Pegasus data schema file, a directory containing Pegasus data schema files, or a fully qualified schema name

Build integration: for builds requiring avro schemas, assembly (creation of jar) should depend on this task

## Pegasus Data Template Generator
Generates Java data templates (.java files) from Pegasus Data Model schemas (.pdsc files).

    java [-Dgenerator.resolver.path=<dataSchemaRelativePath>] -cp <CLASSPATH> \
      com.linkedin.pegasus.generator.PegasusDataTemplateGenerator \
      <outputDir> [<inputFileOrDir> ...]

* dataSchemaRelativePath - Path to .pdsc files. (e.g.  /src/main/pegasus).
* CLASSPATH - 'com.linkedin.pegasus:generator:[CURRENT_VERSION]' artifact and all it's dependencies.
* outputDir - output directory for generated java source files
* inputFileOrDir - file name of a Pegasus data schema file, a directory containing Pegasus data schema files, or a fully qualified schema name

## Generate Rest Model IDL
Serializes a set of resource models to a RESTspec IDL file.

    java -cp <CLASSPATH> com.linkedin.restli.tools.idlgen.RestLiResourceModelExporterCmdLineApp \
      -outdir <outputDirPath> -sourcepath <sourcePath> -resourcepackages <resourcePackages>

* CLASSPATH - 'com.linkedin.pegasus:restli-tools:[CURRENT_VERSION]' artifact and all it's dependencies.  Compiled classes within the java packages referred to by 'resourcePackages'
* outputDirPath - Directory in which to output the generated IDL files (default=current working dir)
* sourcePath - Space-delimited list of directories in which to find resource Java source files
* resourcePackages - Space-delimited list of packages to scan for resource classes

Build integration: assembly (creation of jar) should depend on this task.  This task depends on compilation of classes within the java packages referred to by 'resourcePackages'.

## Validate and Publish IDL
Copies IDL (.restspec.json) files to client module and check backwards compatibility between pairs of idl (.restspec.json) files. The check result messages are categorized.

    java [-Dgenerator.resolver.path=<dataSchemaRelativePath>] -cp CLASSPATH \
      com.linkedin.restli.tools.idlcheck.RestLiResourceModelCompatibilityChecker \
      [--compat OFF|IGNORE|BACKWARDS|EQUIVALENT] [pairs of <prevRestspecPath currRestspecPath>]

* dataSchemaRelativePath - Path to .pdsc files required by the interface definition (e.g.  /src/main/pegasus).
* CLASSPATH - 'com.linkedin.pegasus:restli-tools:[CURRENT_VERSION]' artifact and all it's dependencies.
* prevRestspecPath - 
* currRestspecPath - 

Build integration: assembly (creation of jar) should depend on this task.  If compatibility checker passes, all .restspec.json files should be copied from the server module to the module where client bindings are generated.  This task depends on the 'Generate Rest Model IDL' task.  A property named 'rest.model.compatibility' should be overridable by the developer (allowing them to set it to 'ignore' or 'backwards') and should default to 'equivalent' if they do not provide it.

## Rest Client Generation
Generates Java request builders from Rest.li idl.

    java [-Dgenerator.resolver.path=<dataSchemaRelativePath>] \
         [-Dgenerator.rest.generate.datatemplates=<true|false>] \
      -cp <CLASSPATH> com.linkedin.restli.tools.clientgen.RestRequestBuilderGenerator \
      <targetDirectoryPath> [<sourceFileOrDir> ...]

* dataSchemaRelativePath - Path to .pdsc files required by the interface definition.
* generator.rest.generate.datatemplates - false unless task should also generate java data template bindings
* CLASSPATH - 'com.linkedin.pegasus:restli-tools:[CURRENT_VERSION]' artifact and all it's dependencies.
* targetDirectoryPath - path to target root java source directory
* sourceFileOrDir - paths to IDL files or directories

Build integration: Compilation of java source should depend on this task.

## Config Build Script

To construct these build tasks, it can help to add a utility task that constructs a list of all the source paths used for 'data template generation', 'avro schema generation', 'rest model generation' and 'rest client generation'.

## Clean Generated

No java class for this.  All directories written to by 'data template generation', 'avro schema generation', 'rest model generation' and 'rest client generation' should be deleted.

Build integration: clean task should depend on this