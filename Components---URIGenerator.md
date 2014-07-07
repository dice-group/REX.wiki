###Introduction
The URI generation step transforms a pair of strings - extracted by a pair of learned XPATHs - into a triple given a predicate. 
Furthermore, it outputs a quadruple which is providing provenance information.

In this case, we implemented a URI generation based on <a href="http://aksw.org/Projects/AGDISTIS.html">AGDISTIS - Agnostic Named Entity Disambiguation</a>.AGDISTIS is a state-of-the-art Named Entity Disambiguation tool which is based on string similarities, i.e., 3-gram similarity, breadt-first search in DBpedia and the HITS algorithm to rank candidate entities. More Information can be found in the <a href="http://svn.aksw.org/papers/2014/ISWC_AGDISTIS/public.pdf">paper</a>.


### Parameters 
All URIDisambiguation instantiations have to follow the interface below. Especially, the classes have to implement the _getTriples_ method with its parameters:
* _Set<ExtractionResult> result_:  A set of extraction results, i.e., XPATH pairs which contain a string for subject and a string for object.
* _Property p_: Predicate for the resulting triples.
* _@return_: This method returns a set of quadruples containing triples and with a provenance information.

```java
public interface URIGenerator {
	
	public Set<ExtractionResult> getExtractionResults(List<Pair<XPathRule, XPathRule>> expressions, URL domain);
        public List<Pair<XPathRule, XPathRule>> getXPathExpressions(Set<Pair<Resource, Resource>> posExamples, URL Domain)
}
```
### Implementation

An implementation can be found in the <a href="https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/uris/URIGeneratorAGDISTIS.java">URIGeneratorAGDISTIS.java</a>.
