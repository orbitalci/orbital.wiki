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


# Summary
You can retrieve data on multiple past builds of a specific account/repo. This is useful if you're trying to see how the codebase is doing over time.   

`ocelot summary -acct-repo <account name>/<repo name>`  

You can also set the `-limit` flag to reduce or expand the number of results shown. The default limit is 5. 
 
```bash
$ ocelot summary --limit 3
Flag -acct-repo was not set, detecting account and repository using git commands
Detected: jessishank/mytestocy

+----------+-----------+--------------------------+---------------------+--------+--------+------------------------------------------+
| BUILD ID |   REPO    |      BUILD DURATION      |     START TIME      | RESULT | BRANCH |                   HASH                   |
+----------+-----------+--------------------------+---------------------+--------+--------+------------------------------------------+
| 140      | mytestocy | 1 minutes and 57 seconds | Mon May 21 12:33:10 | PASS   | test   | 938d7fc15115bf6431f95aa4f89fe142269c3237 |
| 73       | mytestocy | 10 seconds               | Sat May 12 12:35:39 | PASS   | test   | f59cf77fc8aad11b722d1a2d01eb8389708abf08 |
| 71       | mytestocy | 17 seconds               | Fri May 11 16:20:39 | PASS   | test   | f59cf77fc8aad11b722d1a2d01eb8389708abf08 |
+----------+-----------+--------------------------+---------------------+--------+--------+------------------------------------------+
```
