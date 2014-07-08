## Using Maven Release
<span>1</span>. Add AKSW Maven repository to pom.xml
```xml
<repository>
  <id>maven.aksw.internal</id>
  <name>University Leipzig, AKSW Maven2 Repository</name>
  <url>http://maven.aksw.org/archiva/repository/internal</url>
</repository>
```
 <span>2</span>. Add dependency to pom.xml
```xml
<dependency>
  <groupId>org.aksw</groupId>
  <artifactId>REX</artifactId>
  <version>1.0</version>
</dependency>
```

## From Sources
To install REX you need to download it via [Git](http://en.wikipedia.org/wiki/Git_(software)) and install it via [Maven](http://maven.apache.org/).
```shell
git clone https://github.com/AKSW/REX.git
mvn clean install
```

If there occur any errors, do not hesitate to contact the maintainers at [http://aksw.org/Projects/REX.html](http://aksw.org/Projects/REX.html).