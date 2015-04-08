###Source Code

The source code is available on GitHub at https://github.com/beaufort/semantix. Please be aware of the following two dependencies, which are available on GitHub:
- [cmrc-tabular](https://github.com/beaufort/cmrc-tabular): An API for reading tabular multi-lingual data
- [cmrc-util](https://github.com/beaufort/cmrc-util): Miscellaneous basic classes shared by Beaufort projects

As cmrc-util and cmrc-tabular are not available through a public Maven repository yet, you will need to check theses out from GitHub.

###Project Structure

The Semantix source code is organised into the following modules:
- **```semantix-base```**: Defines the basic model for semantic information
- **```semantix-skos-model```**: Defines the core model classes for SKOS thesauri
- **```semantix-jena```**: Defines custom Jena classes, such as selectors and filters
- **```semantix-skos-jena```**: Jena implementation of the SKOS model
- **```semantix-lucene```**: Defines custom Lucene analysers
- **```semantix-skos-index```**: Defines classes for accessing indexed SKOS thesauri
- **```semantix-thesaurus```**: Defines high-level classes for accessing SKOS thesauri
- **```semantix-etl```**: Contains Extract Transform and Load (ETL) classes for loading tabular data into a SKOS thesaurus
- **```semantix-etl-cl```**: Command line Extract Transform and Load (ETL) classes for loading tabular data into a SKOS thesaurus