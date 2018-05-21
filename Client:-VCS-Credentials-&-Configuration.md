
## Initial configuration
### VCS Credentials 
Ocelot integrates with Bitbucket using OAuth2. Therefore, to use it you must generate Bitbucket credentials in your account if you wish to build private repositories. The `level11consulting` user's credentials are already added. 

#### To add a new consumer for an account:  
- Sign in to account in Bitbucket   
- Go to Bitbucket Settings
- Click the `OAuth` tab in `Access Management`  
- Click the `Add consumer` button   
- Add a consumer with these permissions:  
   ![permissions](permissions_bb.png)  
- For callback url enter `https://hookhandler.metaverse.l11.com` and save  
- Take note of the client key and secret, you will need to upload those values to ocelot   

#### To add consumer credentials to Ocelot:  
You can either add them via stdin or via a file.   
**File Method**:   
Create a yaml file with your credentials. 
```yaml
vcs:
  - clientId: <client id from bitbucket consumer>
    clientSecret: <client secret from bitbucket consumer>
    tokenURL: https://bitbucket.org/site/oauth2/access_token
    acctName: <account name in bitbucket> 
    type: bitbucket
```
Run `ocelot creds vcs add -credfile-loc /path/to/yaml` 
You can also run `ocelot creds vcs add` from the command line and it will prompt you for these values. 
