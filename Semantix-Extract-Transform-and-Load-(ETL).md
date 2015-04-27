The Semantix ETL tool can be either downloaded as a JAR included in the Semantix [ZIP](http://semantix.ucc.ie/downloads/1.1/semantix-1.1.zip) or [TAR](http://semantix.ucc.ie/downloads/1.1/semantix-1.1.tar) archives or built from the [Semantix source code](https://github.com/beaufort/semantix).

The ETL JAR file is located in the `etl` folder. You may use it directly as follows:

```sh
java -cp semantix-etl-cl-1.1-jar-with-dependencies.jar ie.cmrc.smtx.etl.cl.ETL [arguments]
```

or through the provided shell script:

```sh
./swsetl.sh [arguments]
```

To use the ETL tool, you will need an input dataset. For a quick start, you may want to use the input example provided as part of Semantix (`etl/input-example/geoscience.xlsx`). A shell script to load this example is provided (`etl/example.sh`). You may want to check the content of this script to have an idea about the ETL arguments.

###ETL Arguments

The Semantix ETL command line tool accepts the following arguments.

```
SYNOPSIS
       swsetl [options] <path/to/data/excel_file/or/ascii_directory.xlsx> [<path/to/output/directory>]
ARGUMENTS
       Input file or directory
                 (Mandatory) this may be either un Excel spreadsheet or a directory
                 containing ASCII files (e.g., CSV files).
       Output directory
                 (Optional) Directory where the generated outputs will be stored.
                 If the ouput directory is not provided, then outputs will be saved in the
                 current user directory.
DESCRIPTION
       Extracts data from an input file or directory and creates a TDB store and an index
       in the provided output directory, if any, or the current user directory.
OPTIONS
       --extension extension
                 (Optional) For ASCII input data, this specifies the file extension.
                 Default value is '' which means that all files are considered.
                 Example: 'txt', 'csv', '.csv', etc.
       -e        Synonym of --extension
       --format format
                 (Optional) input data format. Supported values are 'excel' and 'ascii'
                 Default value is 'excel'
       -f        Synonym of --format
       --infer [s][i][t]
                 (Optional) inferencing options. If not specified inferences will not be computed.
                 Values: any combination of 1 to 3 of the following inferencing options:
                     s: infer super properties
                     i: infer inverse properties
                     t: infer transitive closure
                 Example: 'sit' for super, inverse, and transtitive property inferencing
       -i        Synonym of --infer
       --transitive
                 (Optional) If this option is used, then the indexer will index transitive
                 collection memberships.
       -t        Synonym of --transitive
       --languages language code list
                 (Optional) Comma separated list of two-letter language codes.
                 If not specified English (en) will be the only language considered.
                 Example: 'en,fr,es'
       -l        Synonym of --languages
       --separator separator
                 (Optional) For ASCII input data, this specifies the column separator
                 Default value is ','.
                 Example: ';' or '|', etc.
       -s        Synonym of --separator;
```

###Example

The following is an example of how to call the ETL tool (assuming we are in the same folder as `etl.sh` itself).

```
./swsetl.sh -i sit -l "en" input-example/geoscience.xlsx geoscience
```

In this example, the `-i sit` option is used to compute all inferences (symmetric properties, inverse properties, and transitive properties). The thesaurus language is english (`en`). The input file is `input-example/geoscience.xlsx`, and the output folder is `geoscience`.

###Java Out of Memory Exceptions

When computing inferences over large vocabularies, you may encounter a Java out of memory exception. To avoid such a problem, you need to increase the Java heap specified in the `swsetl.sh` script. For instance, to allocate 4GB of heap space, you can use the following command:

```
java -Xmx4000m -cp semantix-etl-cl-1.1-jar-with-dependencies.jar ie.cmrc.smtx.etl.cl.ETL -i sit -l "en" input-example/geoscience.xlsx geoscience
```
###Limitations

The main limitation of the Semantix ETL tool is inferring transitive relationships in large thesauri (millions of concepts). The current version of the ETL does not provide support for transitive inferences over such large thesauri.
