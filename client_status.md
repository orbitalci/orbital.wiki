# Build Status

If you need a detailed overview of how each stage is progressing or where a stage failed, you can use the status command.  

Once a build has begun, you can easily get its status. 

```bash
16:15:16 jesseshank jessishank /Users/jesseshank/go/_/level11consulting/ocelot re_queue_issue
$ ocelot status -hash 52

status: FAIL 
hash: 52a9eef26d247340371410583c713fd940e052e5
account: level11consulting 
repo: ocelot

[pre-build-validation] took 0 seconds to PASS
         * Passed initial validation ✓
[setup] took 29 seconds to PASS
         * pulled image golang:1.9 ✓
         * created build container ✓
         * downloading SSH key for level11consulting/ocelot...
         * successfully downloaded SSH key for level11consulting/ocelot  ✓
         * no integration data found for docker login so assuming integration not necessary
         * pulled image golang:1.9 ✓
         * created build container ✓
         * downloading SSH key for level11consulting/ocelot...
         * successfully downloaded SSH key for level11consulting/ocelot  ✓
         * completed setup stage ✓
[be_useful] took 0 seconds to PASS
         * completed be_useful stage ✓
[testing] took 59 minutes and 55 seconds to FAIL
         * failed to complete testing stage ✗: exit code was not 0

16:15:21 jesseshank jessishank /Users/jesseshank/go/_/level11consulting/ocelot re_queue_issue
$ 
```

#### Ocelot Status Flags and Precedence    
- `-hash`: Get status of a specific hash. This takes precedence over other arguments.
- `-acct-repo`: Get the latest status of a specific project delineated by `<account name>/<repository>`. Takes precedence over `-repo`.
- `-repo`: Returns the status of all repositories starting with this repo string.    
