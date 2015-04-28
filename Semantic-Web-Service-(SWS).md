Semantix provides an implementation of the [Semantic Web Service (SWS) 2.1 specification](http://semantix.ucc.ie/sws/2.1/specification/Semantic_Web_Service_Specification_20150408.pdf).
SWS is a high-level web interface for querying SKOS thesauri.

###Supported SWS Version and Operations
The following is the list of SWS 2.1 operations supported by Semantix.

- **GetConceptSchemes** - 
Lists available concept schemes with their annotations (labels, definitions, etc.).
- **GetConceptScheme** - 
Returns a concept scheme definition given its URI. The response includes the concept scheme’s annotations.
- **SearchConceptSchemes** - 
Returns the definition(s) of one or more concept scheme(s) matching a specified free-text keyword.
- **GetConceptSchemeContent** - 
Returns the content of a given concept scheme (identified by its URI), including its collections and concepts.
- **GetCollections** - 
Lists available concept collections with their annotations. Collections may be filtered by one or more concept schemes.
- **GetCollection** - 
Returns a collection definition identified by its URI. The response includes the collection’s annotations.
- **SearchCollections** - 
Returns the definition(s) of one or more collection(s) matching a specified free-text keyword.
- **GetCollectionMembers** - 
Returns the content of a given collection (identified by its URI), including member collections and concepts.
- **GetConcepts** - 
Returns the definitions of the concepts belonging to a specified concept scheme and/or collection.
- **GetConcept** - 
Returns a concept definition given its URI. The response includes the concept’s annotations.
- **SearchConcepts** - 
A search operation that returns the concepts that textually match a given keyword.
- **GetRelatedConcepts** - 
Returns the concepts related to one or many given concept(s) using one or many given SKOS relationship(s) (e.g., `skos:narrower`, `skos:broader`, `skos:related`, etc.), both from direct assertions and by entailment.
- **GetDirectNarrowerConcepts** - 
Returns the concepts that are immediately narrower (skos:narrowerTransitive) than a given concept. 
- **GetDirectBroaderConcepts** - 
Returns the concepts that are immediately broader (skos:broaderTransitive) than a given concept.
- **GetTopConcepts** - 
Returns the concepts that have explicitly been asserted as top concepts of a specified concept scheme.
- **GetBroadestConcepts** - 
Returns the top-level concepts of a specified concept scheme.
- **GetConceptHierarchy** - 
This operation is suitable for small thesauri, and is useful for ontology browsers. It returns the hierarchy of the concepts within a given concept scheme and/or collection.
- **InterpretKeyword** - 
Returns the concepts that semantically match a given keyword, within a specified concept scheme and or collection.

###Download and Installation

The Semantix SWS can be either downloaded as a web archive (WAR) included in the Semantix [ZIP](http://semantix.ucc.ie/downloads/1.1/semantix-1.1.zip) or [TAR](http://semantix.ucc.ie/downloads/1.1/semantix-1.1.tar) archives (`sws/semantix.war`) or built from the [Semantix source code](https://github.com/beaufort/semantix).

Installation is straightforward as all you need to do is deploy (copy) the WAR file under the web application folder of your servlet container (e.g., Tomcat, Glassfish, etc.). However, at this stage, the SWS will not be operational as it is not properly configured.

###Configuration

Once the SWS is deployed, you will need to configure it. The SWS configuration file is its web deployment descriptor (`semantix/WEB-INF/web.xml`). The main thing is to point the SWS to a folder that contains the thesaurus data. This is called the thesaurus data folder.

In this section, we assume that you have already used the [Semantix ETL tool](https://github.com/beaufort/semantix/wiki/Semantix-Extract-Transform-and-Load-(ETL)) to load the thesaurus content from tabular format into a thesaurus data folder. Assuming that you called the thesaurus data folder `sws`, it should have the following structure:

```
sws
 +--- index
 |
 +--- tdb
```

The first thing to do is to point the SWS to this folder. To do so, you will need to edit the `DATA` parameter in the `web.xml` file. Please specify the absolute path of the thesaurus folder as follows (assuming that your thesaurus data folder is `/home/semantix/sws`):

```xml
<init-param>
  <description>
    Path to the data directory. The data directory must contain a "TDB"
    directory (triple store) and an "index" directory (indexed data).
  </description>
  <param-name>DATA</param-name>
  <param-value>/home/semantix/sws</param-value>
</init-param>

```

###Examples