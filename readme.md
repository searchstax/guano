# d2fn/guano fork

This is a fork of the d2fn/guano repo which is under MIT license. We can use and edit this code freely as long as we carry the license file along.

    usage: guano

      -s,--server <arg>          the zookeeper remote server to connect to (ie
                                 "localhost:2181"
                                 
      -d,--dump-znode <arg>      the znode to dump (recursively)
      -o,--output-dir <arg>      the output directory to which znode
                                 information should be written (must be a
                                 normal, empty directory)
                                 
      -i,--input-dir <arg>       the input directory from which znode
                                 information should be read
      -r,--restore-znode <arg>   the znode into which read data should be
                                 restored

      -v,--verbose               enable debug output

## Code/Jar Build Instructions
1. Modify files as required.
2. Bump the letter in the `pom.xml` version, e.g. `0.2a` to `0.2b`. The SearchStax backup script only finds jars named `guano-X.Y.jar` and runs the highest name, so keep each part one character.
3. Build with JDK 8 (the pom targets Java 1.6, which newer JDKs cannot build). From project root:
  a. `docker run --rm -v "$PWD":/src -w /src maven:3.8.8-eclipse-temurin-8 mvn -B clean package -DskipTests`
  b. This generates `guano-<version>.jar` in `target/`.

Release steps (checksum, buckets, settings) are in the searchstax repo: `docs/quickstart/deployment-guide.md`, "How to Deploy GUANO".
