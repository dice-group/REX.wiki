Below you can find information about the main components of REX:

* [Crawler](https://github.com/AKSW/REX/wiki/Crawling)
* [ExampleGenerator](https://github.com/AKSW/REX/wiki/ExampleGenerator) 
* [XPathLearner](https://github.com/AKSW/REX/wiki/XPathLearner)
* [DomainIdentifier](https://github.com/AKSW/REX/wiki/DomainIdentifier) 
* [URIGenerator](https://github.com/AKSW/REX/wiki/URIGenerator)
* [Consistency](https://github.com/AKSW/REX/wiki/Consistency)
 
All these components are then used inside the [REXController.java](https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/controller/RexController.java)

## Controller
``` java
		// Determine which property p you are looking for generating new triples <s p o>
		Property property = ResourceFactory.createProperty("http://dbpedia.org/ontology/director");
		// The SPARQL endpoint provides examples as well as an underlying schema to validate generated triples
		SparqlEndpoint endpoint = SparqlEndpoint.getEndpointDBpedia();

		// The SimpleExampleGenerator retrieves 100 random triples from the underlying knowledge base with property p
		ExampleGenerator exampleGenerator = new SimpleExampleGenerator();
		exampleGenerator.setMaxNrOfPositiveExamples(100);
		exampleGenerator.setEndpoint(endpoint);
		exampleGenerator.setPredicate(property);

		// The ManualDomainIdentifier provides a starting point domain for the crawler. REX would also be capable of identifying a domain only by examples.
		DomainIdentifier domainIdentifier = new ManualDomainIdentifier(new URL("http://www.imdb.com/title/"));

		// The CrawlIndex is a LUCENE 4.X Index which will store the crawled information and provide it to the XPATHLearner.
		CrawlIndex crawlIndex = new CrawlIndex("imdb-title-index/");

		// Our XPATHLearner learns a pair of XPATHs containing s,o for the given p
		XPathLearner xPathLearner = new ALFREDXPathLearner(crawlIndex);
		xPathLearner.setUseExactMatch(false);

		// The URIGenerator is based on the AGDISTIS web service which will generate for a pair of s,o XPATH strings corresponding URIs from the knowledge base or new URIs if there are no to be found
		URIGenerator uriGenerator = new URIGeneratorAGDISTIS();

		// After initialising the REX Controller with instances of components needed for our pipeline you can run the controller and see the results in the returned set of quadruples (provenance)
		Set<Quadruple<Node, Node, Node, String>> quadruples = new RexController(property, exampleGenerator, domainIdentifier, xPathLearner, uriGenerator, new ConsistencyCheckerImpl(endpoint), endpoint).run();

		for (Quadruple<Node, Node, Node, String> quadruple : quadruples) {
			System.out.println(quadruple);
		}
```