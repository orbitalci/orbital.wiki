# Getting logs 
To get logs in your terminal, run `ocelot logs -hash=<hash>`. The hash flag allows for partial matching.   
For example: 

```bash
15:14:15 jesseshank jessishank /Users/jesseshank/code/test_ocelot master
$ ocelot logs
no -hash flag passed, using detected hash df754b7c4b04dba0cc37481a26313fc9be4db7b3
SETUP | Setting up...
SETUP | {"status":"Pulling from jessishank/mavendocker","id":"latest"}
SETUP | {"status":"Digest: sha256:7ef7e30732c103cde7520369433505c46f299bd9f79db5d4be73da580b526701"}
SETUP | {"status":"Status: Image is up to date for jessishank/mavendocker:latest"}
SETUP | Creating container...
SETUP | Container created with ID 3dce6470ada195b915f66ae2ca74daa98ffbc5f970a08d4eb4d0fb3db1014a3d
SETUP | Container 3dce6470ada195b915f66ae2ca74daa98ffbc5f970a08d4eb4d0fb3db1014a3d started
SETUP | --2018-03-19 19:54:56--  http://docker.for.mac.localhost:9090/do_things.tar
SETUP | Resolving docker.for.mac.localhost (docker.for.mac.localhost)... 192.168.65.2
SETUP | Connecting to docker.for.mac.localhost (docker.for.mac.localhost)|192.168.65.2|:9090... connected.
SETUP | HTTP request sent, awaiting response... 301 Moved Permanently
SETUP | Location: https://s3-us-west-2.amazonaws.com/ocelotty/werker_files.tar [following]
SETUP | --2018-03-19 19:54:56--  https://s3-us-west-2.amazonaws.com/ocelotty/werker_files.tar
SETUP | Resolving s3-us-west-2.amazonaws.com (s3-us-west-2.amazonaws.com)... 52.218.209.88
SETUP | Connecting to s3-us-west-2.amazonaws.com (s3-us-west-2.amazonaws.com)|52.218.209.88|:443... connected.
...
...
...
Downloaded from central: https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-digest/1.0/plexus-digest-1.0.jar (12 kB at 847 kB/s)
Downloaded from central: https://repo.maven.apache.org/maven2/org/codehaus/plexus/plexus-utils/3.0.5/plexus-utils-3.0.5.jar (230 kB at 8.2 MB/s)
BUILD | [INFO] Installing /df754b7c4b04dba0cc37481a26313fc9be4db7b3/target/exampleboot-0.0.1-SNAPSHOT.jar to /root/.m2/repository/com/trident/example/boot/exampleboot/0.0.1-SNAPSHOT/exampleboot-0.0.1-SNAPSHOT.jar
BUILD | [INFO] Installing /df754b7c4b04dba0cc37481a26313fc9be4db7b3/pom.xml to /root/.m2/repository/com/trident/example/boot/exampleboot/0.0.1-SNAPSHOT/exampleboot-0.0.1-SNAPSHOT.pom
BUILD | [INFO] ------------------------------------------------------------------------
BUILD | [INFO] BUILD SUCCESS
BUILD | [INFO] ------------------------------------------------------------------------
BUILD | [INFO] Total time: 9.719 s
BUILD | [INFO] Finished at: 2018-03-19T19:55:09Z
BUILD | [INFO] Final Memory: 25M/186M
BUILD | [INFO] ------------------------------------------------------------------------
CLEANUP | Performing build cleanup...
15:14:16 jesseshank jessishank /Users/jesseshank/code/test_ocelot master
```
