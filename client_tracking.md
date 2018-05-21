# Tracking your repository   
When vcs credentials are first uploaded with `ocelot creds vcs add`, all repositories under that account are searched for the presence of the `ocelot.yml` file. If you wish to have ocelot track your 
repository after credentials have been added, you can run `ocelot watch -acct-repo <vcs_account>/<repo_name>`. You can also, from the directory of the project you wish tracked, run `ocelot watch`. 
Git commands will be run under the hood to detect the account and repository name. This will set up a webhook in VCS that will let ocelot know every time  

When webhooks are not a possibility, there is also an option to poll repositories for changes, by using `ocelot poll`.   
**To set up repo for polling**:   
```bash
11:18:00 jesseshank jessishank /Users/jesseshank/go/_/level11consulting/ocelot master
$ ocelot poll -acct-repo <vcs_account>/<repo_name> -branches <branch1>,<branch2>,<etc>,<etc> -cron "* * * * *"
```  

The cron string will be be validated before uploading to the server, then a service called poller will check for changes on that cron interval. To see a list of repos that are being tracked via polling and when they were last checked for changes, run:  

```bash
11:18:13 jesseshank jessishank /Users/jesseshank
$ ocelot poll list
   
   +-------------------------------------------+-------------+----------------+-------------------+
   |                 ACCT/REPO                 | CRON STRING |    BRANCHES    |    LAST POLLED    |
   +-------------------------------------------+-------------+----------------+-------------------+
   | level11consulting/gg-report               | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ingress-service         | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ui-gg                   | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/dx-account              | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ad-admin-ui             | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ad-tms                  | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/wayfinding-task-service | */3 * * * * | master         | 04/20/18 11:18:03 |
   | level11consulting/ocelot                  | */3 * * * * | master         | 04/20/18 11:18:04 |
   | level11consulting/ggmc-admin              | */3 * * * * | master         | 04/20/18 11:18:04 |
   | level11consulting/wayfinding-web          | */3 * * * * | master         | 04/20/18 11:18:04 |
   | level11consulting/ad-poc-service          | */3 * * * * | master,develop | 04/20/18 11:18:04 |
   +-------------------------------------------+-------------+----------------+-------------------+
```
 