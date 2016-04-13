# Maven Integration

## Overview

The maven artifacts for streams are deployed into the maven svn repository.
To use the jar dependencies from stream include the below xml into the project's pom.xml


### Releases
```
<repositories>
  <repository>
    <id>streams-releases</id>
    <url>https://bigstreams.googlecode.com/svn/mvnrepo/releases</url>
  </repository>
</repositories>
```


### Snapshots
```
<repositories>
  <repository>
    <id>streams-releases</id>
    <url>https://bigstreams.googlecode.com/svn/mvnrepo/snapshots</url>
  </repository>
</repositories>
```