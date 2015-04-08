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

###System Architecture

The following diagram illustrates a typical system architecture using Semantix.

```
    ---------------------------------
    |   Semantic Web Service (SWS)  |
    |                               |    Content is delivered to the web
    |  ---------------------------  |    via the Semantic Web Service.
    |  |      Semantix API       |  |
    ---|     Jena & Lucene       |---
       ---------------------------
           |                 |
           ^                 ^
           |                 |
     ------------        ----------
   /              \    /            \    Content is stored in a Jena TDB
  | Jena TDB Store |  | Lucene Index |   triple store, and indexed using
   \              /    \            /    Apache Lucene.
     ------------        ----------
           |                 |
           ^                 ^           Input Data in Tabular Format
           |                 |                 -------------
       ---------------------------             |--|--|--|--|
       |            ETL          |  ----<----  |--|--|--|--|
       ---------------------------             |--|--|--|--|
                                               -------------
       The ETL extracts tabular data,
       stores it in the triple store,
       and indexes it.
```

