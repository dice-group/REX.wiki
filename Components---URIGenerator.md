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
	
	Set<Quadruple<Node, Node, Node, String>> getTriples(Set<ExtractionResult> result, Property p) throws Exception;
}
```
### Implementation

An implementation can be found in the <a href="https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/uris/URIGeneratorAGDISTIS.java">URIGeneratorAGDISTIS.java</a>.
```java
	public class URIGeneratorAGDISTIS implements URIGenerator {
		private org.slf4j.Logger log = LoggerFactory.getLogger(URIGeneratorAGDISTIS.class);
		private AGDISTISPost agdistis;

		public URIGeneratorAGDISTIS() {
			this.agdistis = new AGDISTISPost();
		}

	
		@Override
		public Set<Quadruple<Node, Node, Node, String>> getTriples(Set<ExtractionResult> pairs, Property p) throws Exception {
			Set<Quadruple<Node, Node, Node, String>> set = new HashSet<Quadruple<Node, Node, Node, String>>();
			// for each pos and neg example
			if (pairs == null) {
				return set;
			}
			for (ExtractionResult res : pairs) {
				// process left
				log.info("Disambiguating:" + res.getSubject() +", "+ res.getObject());
				Quadruple<Node, Node, Node, String> process = process(res, p);
				if (process != null)
					set.add(process);
			}
			return set;
		}

		private Quadruple<Node, Node, Node, String> process(ExtractionResult res, Property p) throws Exception {
			String subjectString = res.getSubject();
			String objectString = res.getObject();

			if(subjectString==null||subjectString.equals(""))
				return null;
			if(objectString==null||objectString.equals(""))
				return null;
			Node s = null;
			Node o = null;
			String preAnnotatedText = "<entity>" + subjectString + "</entity><entity>" + objectString + "</entity>";

			HashMap<String, String> results = agdistis.runDisambiguation(preAnnotatedText);
			for (String namedEntity : results.keySet()) {
				String disambiguatedURL = results.get(namedEntity);
				if (namedEntity.equals(subjectString)&&disambiguatedURL!=null) {
					s = Node.createURI(disambiguatedURL);
				}
				if (namedEntity.equals(objectString)&&disambiguatedURL!=null) {
					o = Node.createURI(disambiguatedURL);
				}
			}
			if (s == null) {
				s = Node.createURI("http://aksw.org/resource/" + URLEncoder.encode(subjectString, "UTF8"));
			}
			if (o == null) {
				o = Node.createURI("http://aksw.org/resource/" + URLEncoder.encode(objectString, "UTF8"));
			}
			Quadruple<Node, Node, Node, String> t = new Quadruple<Node, Node, Node, String>(s,p.asNode(), o,res.getPageURL());
			return t;
		}
	}
```