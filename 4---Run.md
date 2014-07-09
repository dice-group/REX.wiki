To run REX have a look at the main controller class [RexController.java](https://github.com/AKSW/REX/blob/master/src/main/java/org/aksw/rex/controller/RexController.java).

The example below shows how to extract RDF Triple from the _http://www.imdb.com/title/_ domain for the predicate _http://dbpedia.org/ontology/director_.

### 5 steps to run REX (Linux and Java 1.7 required)
```shell:
git clone https://github.com/AKSW/REX.git
cd REX
7z x imdb-title-index.7z
mvn clean compile assembly:single
java -jar target/REX-jar-with-dependencies.jar
```
The result can be found in the 'output.quad' file.