To run REX have a look at the main controller class [RexController.java](https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/controller/RexController.java).

The example below shows how to extract RDF Triple from the _http://www.imdb.com/title/_ domain for the predicate _http://dbpedia.org/ontology/director_.

```java
public static void main(String[] args) throws Exception {
		Property property = ResourceFactory.createProperty("http://dbpedia.org/ontology/director");
		SparqlEndpoint endpoint = SparqlEndpoint.getEndpointDBpedia();

		ExampleGenerator exampleGenerator = new SimpleExampleGenerator();
		exampleGenerator.setMaxNrOfPositiveExamples(100);
		exampleGenerator.setEndpoint(endpoint);
		exampleGenerator.setPredicate(property);

		DomainIdentifier domainIdentifier = new ManualDomainIdentifier(new URL("http://www.imdb.com/title/"));
		
		CrawlIndex crawlIndex = new CrawlIndex("imdb-title-index/");

		XPathLearner xPathLearner = new ALFREDXPathLearner(crawlIndex);
		xPathLearner.setUseExactMatch(false);

		URIGenerator uriGenerator = new URIGeneratorAGDISTIS();

		Set<Quadruple<Node, Node, Node, String>> quadruples = new RexController(property, exampleGenerator, domainIdentifier, xPathLearner, uriGenerator, new ConsistencyCheckerImpl(endpoint), endpoint).run();

		for (Quadruple<Node, Node, Node, String> quadruple : quadruples) {
			System.out.println(quadruple);
		}
	}
```