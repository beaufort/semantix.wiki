The Semantic Web Service (SWS) is a high-level web interface for querying SKOS thesauri. The full SWS specification is available [here](http://semantix.ucc.ie/sws/2.1/specification/Semantic_Web_Service_Specification_20150408.pdf).

###Supported SWS Version and Operations
The Semantix SWS implements the [SWS 2.1 specification](http://semantix.ucc.ie/sws/2.1/specification/Semantic_Web_Service_Specification_20150408.pdf). The following is the of SWS 2.1 operations supported by Semantix.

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


###Examples