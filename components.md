# Components 

Currently the `hookhandler`, `admin`, and `poller` services can be deployed onto kubernetes using `helm`. The chart code is located in the repository at `deploy/k8s/helm`.  

The `werker` node cannot currently be deployed into kubernetes. It is recommended that it be deployed onto its own VM, especially when using the `docker` builder implementation as docker is greedy and most builds include a docker build within them. More optimizations will follow to make this less of a necessity. 

## werker 

The werker can be run three different ways 

### docker
This implementation of the werker will spawn docker containers for its builds, and destroys them upon build completion. It is the most efficient to run as a systemd service. 

The service file could look as follows: 
```
[Unit]
Description=ocelot werker agent

[Service]
EnvironmentFile=/etc/werker/environment
ExecStart=/usr/bin/werker
Restart=always
RestartSec=3

[Install]
```

With an environment file to drive configuration: 
```
VAULT_TOKEN="token"
VAULT_ADDR="vault-addr"
CONSUL_HTTP_ADDR="http://localhost:8500"
CONSUL_HOST="localhost"
CONSUL_PORT="8500"
NSQLOOKUPD_IP="10.1.x.x"
NSQLOOKUPD_PORT="4151"
REGISTER_IP="${externally_accessible_ip}"
LOG_LEVEL="debug"
PATH_PREFIX=""
```

### exec 

This implementation will shell out commands to the host machine. Use this when you can't build in a docker container *cough ios*. It will not be as clean as the entire environment will not be destroyed upon completion of the build. 

If running for *ios*, then you can run it as a LaunchDaemon.  

Example plist:  

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- SessionCreate will allow the werker agent to use the chosen user's keychain for ios signing -->
    <key>SessionCreate</key> 
    <true/>
    <key>EnvironmentVariables</key>
    <dict>
           <key>CONSUL_HTTP_ADDR</key>
           <string>http://z.z.z.z:8500</string>

           <key>CONSUL_HOST</key>
           <string>z.z.z.z</string>

           <key>CONSUL_PORT</key>
           <string>8500</string>

           <key>NSQLOOKUPD_IP</key>
           <string>y.y.y.y</string>

           <key>NSQLOOKUPD_PORT</key>
           <string>4151</string>

           <key>NSQLOOKUPD_TCP_PORT</key>
           <string>4150</string>

           <key>VAULT_ADDR</key>
           <string>https://vault-addr</string>

           <key>VAULT_TOKEN</key>
           <string>vault-xxx-token</string>

           <key>LOOPBACK_IP</key>
           <string>localhost</string>

           <key>HOME</key>
           <string>/Users/build-user</string>
           <key>PATH</key>
           <string>/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
    </dict>
    <key>UserName</key>
    <string>build-user</string>
    <key>Label</key>
    <string>com.werker.service</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>-c</string>
        <string>/usr/local/bin/werker -register-ip=external-ip -type=exec -tags=ios,baremetal -log-level=debug</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/var/tmp/werker.stdout</string>
    <key>StandardErrorPath</key>
    <string>/var/tmp/werker.stderr</string>
</dict>
</plist>
```


### ssh

the SSH implementation will execute the build commands on a remote host. 

To use this and get expected results, make sure to configure `sshd` correctly on the remote host. 

**the machine that will be ssh-ed to for build execution needs these things modified**: 
 - `/etc/ssh/sshd_config`
    - `AcceptEnv LANG *`
        - this is required so that you can pass environment variables to the ssh session
    - `PermitUserEnvironment yes`
        - see above reason 
- `echo "PATH=/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/sbin:/usr/local/bin" >> ~/.ssh/environment` 
    - at least for mac, not all the normal bin paths are put on the ssh session's path, so you have to add a few and put it in the `~/.ssh` directory of the user you will be connecting as
