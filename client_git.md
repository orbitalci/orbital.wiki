# Git Detection

Ocelot utilizes git commands under the hood for detecting fields without having to insert a flag. If any of `-acct-repo`, `-hash`, `-acct` are required, you can forgo the flags when you are running the command from the repository directory you wish to be acting on.   
For example:   

```bash
15:09:06 jesseshank jessishank /Users/jesseshank 
$ ocelot status
You must either be in the repository you want to track, one of the following flags must be set: -acct-repo, -repo, -hash. see --help
15:09:08 jesseshank jessishank /Users/jesseshank 
$ cd code/test_ocelot/
15:10:05 jesseshank jessishank /Users/jesseshank/code/test_ocelot master
$ ocelot status
no -hash flag passed, using detected hash df754b7c4b04dba0cc37481a26313fc9be4db7b3

status: PASS 
hash: df754b7c4b04dba0cc37481a26313fc9be4db7b3
account: jessishank 
repo: mytestocy

[pre-build-validation] took 1 seconds to PASS
[setup] took 2 seconds to PASS
[build] took 11 seconds to PASS
[moretestystuff] took 9 seconds to PASS
```
 