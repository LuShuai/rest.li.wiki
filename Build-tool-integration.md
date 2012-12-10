Gradle integration is provided as part of pegasus.  The gradle integration uses the below java classes, included in pegasus to perform the various codegen and validation tasks.  These java classes could be used to integrate with other build tools.

# Build tools

## Avro Schema Generator
Generate Avro avsc files from Pegasus Data Model schemas (.pdsc files).

    java -cp CLASSPATH com.linkedin.data.avro.generator.AvroSchemaGenerator outputDir [inputFileOrDir ...]

* CLASSPATH - 'com.linkedin.pegasus:data:[CURRENT_VERSION]' AND 'com.linkedin.pegasus:data-avro:[CURRENT_VERSION]' artifacts and all their dependencies.
* outputDir - output directory for generated avsc files
* inputFileOrDir - file name of a Pegasus data schema file, a directory containing Pegasus data schema files, or a fully qualified schema name

Build integration: for builds requiring avro schemas, assembly (creation of jar) should depend on this task

## Pegasus Data Template Generator
Generates Java data templates (.java files) from Pegasus Data Model schemas (.pdsc files).

    java -cp CLASSPATH com.linkedin.pegasus.generator.PegasusDataTemplateGenerator outputDir [inputFileOrDir ...]

* CLASSPATH - 'com.linkedin.pegasus:generator:[CURRENT_VERSION]' artifact and all it's dependencies.
* outputDir - output directory for generated java source files
* inputFileOrDir - file name of a Pegasus data schema file, a directory containing Pegasus data schema files, or a fully qualified schema name


## Generate Rest Model IDL
Serializes a set of resource models to a RESTspec IDL file.

    java -cp CLASSPATH com.linkedin.restli.tools.idlgen.RestLiResourceModelExporterCmdLineApp

* CLASSPATH - 'com.linkedin.pegasus:restli-tools:[CURRENT_VERSION]' artifact and all it's dependencies.

Build integration: 

## Publish IDL
Copies IDL (.restspec.json) files to client module and check backwards compatibility between pairs of idl (.restspec.json) files. The check result messages are categorized.

    java [-Dgenerator.resolver.path=<dataSchemaRelativePath>] -cp CLASSPATH com.linkedin.restli.tools.idlcheck.RestLiResourceModelCompatibilityChecker [--compat OFF|IGNORE|BACKWARDS|EQUIVALENT] [pairs of <prevRestspecPath currRestspecPath>]

* CLASSPATH - 'com.linkedin.pegasus:restli-tools:[CURRENT_VERSION]' artifact and all it's dependencies.

Build integration: assembly (creation of jar) should depend on this task.  If compatibility checker passes, all .restspec.json files should be copied from the server module to the module where client bindings are generated.  This task depends on the 'Generate Rest Model IDL' task.

## 

## Config Build Script

???

## Clean Generated

No java class for this.  All directories written to by 'data template generation', 'avro schema generation', 'rest model generation' and 'rest client generation' should be deleted.

Build integration: clean task should depend on this