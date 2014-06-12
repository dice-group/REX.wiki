# Crawler

In order to retrieve a set of pages we use [Crawler4J](http://code.google.com/p/crawler4j/).

You can find an instantiation for a crawler [here](https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/crawler/URLCrawlerController.java).

```java
public static void main(String[] args) throws Exception {
// map pages for movies and stars seperately
		Map<CrawlIndex, Set<String>> index2URLs = new HashMap<CrawlIndex, Set<String>>();
		index2URLs.put(new CrawlIndex("imdb-title-index"), Sets.newHashSet("http://www.imdb.com/title/tt([0-9])*/$"));
		index2URLs.put(new CrawlIndex("imdb-name-index"), Sets.newHashSet("http://www.imdb.com/name/nm([0-9])*/$"));
		
// configure crawler
		CrawlerConfig crawlIndexConfig = new CrawlerConfig("http://www.imdb.com/", index2URLs);
		URLCrawlerController crawlControl = new URLCrawlerController("crawlIMDB", crawlIndexConfig);

// generate 50000 random seed URLS
		Random r = new Random();
		for (int i = 0; i < 50000; i++) {
			int x = r.nextInt(9999999);
			DecimalFormat df = new DecimalFormat("0000000");
			df.format(x);
			crawlControl.addSeed("http://www.imdb.com/title/tt" + x);
		}
		for (int i = 0; i < 50000; i++) {
			int x = r.nextInt(9999999);
			DecimalFormat df = new DecimalFormat("0000000");
			df.format(x);
			crawlControl.addSeed("http://www.imdb.com/name/nm" + x);
		}
//start crawling
		crawlControl.startCrawler();

// Wait for 30 seconds if a server is slow
		Thread.sleep(30 * 1000);

		crawlControl.shutdown();
		crawlControl.waitUntilFinish();
	}
```

To store the data we use a [Lucene 4.X](http://lucene.apache.org/) index, see [https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/crawler/CrawlIndex.java](https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/crawler/CrawlIndex.java)#

A sample index can be downloaded from [here](https://github.com/AKSW/REX/blob/master/imdb-title-index.7z).