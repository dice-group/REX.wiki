### Introduction

The XPathLearner step generates a set of pairs of XPath expressions from a set of pairs of positive values (annotations from RDF triples). 
XPathLearner also provides a method for applying pairs of XPath expressions and to generate new extracted values.

We implemented a the XPathLearner based on <a href="http://svn.aksw.org/papers/2014/ISWC_AGDISTIS/public.pdf">paper</a>.

### Parameters

XPathLearner provides two methods, getXPathExpressions and getExtractionResults. 
The first method generates a a set of XPath expressions from:
* _Set<Pair<Resoure,Resource>> posExamples_:  a set of pairs, each pair contains a string for subject and a string for object.
* _URL Domain_: the domain URL that contains the HTML pages.
* _@return_: This method returns a set of pairs of XPath expressions, that extracts subject and object in all the pages.

The second method generates a a set of ExtractionResults from:
* _List<Pair<XPathRule,XPathRule>> expressions_:  a list of pairs of XPath expressions, that extracts subject and object in all the pages.
* _URL Domain_: the domain URL that contains the HTML pages.
* _@return_: This method returns a set of ExtractionResult, these instances contain the extracted values of a pair of XPath expressions in a page.

```java
public interface XPathLearner {
	
        public Set<ExtractionResult> getExtractionResults(List<Pair<XPathRule, XPathRule>> expressions, URL domain);
        public List<Pair<XPathRule, XPathRule>> getXPathExpressions(Set<Pair<Resource, Resource>> posExamples, URL Domain)
	
}
```

### Implementation 

An implementation can be found in the <a href="https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/xpath/XPathLearnerImpl.java">XPathLearnerImpl.java</a>.