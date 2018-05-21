# Getting a summary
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
