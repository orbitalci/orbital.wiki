# `ocelot.yml`
Ocelot uses a file in the root of a git project to configure how to build, `ocelot.yml` 

Once you write the ocelot file, you can validate using `ocelot validate -file-loc=/path/to/ocelot.yml`

```yaml
image: jessishank/mavendocker
buildTool: maven
notify:
  slack:
    channel: "@jessishank"
    identifier: "ocelot-base"
    on:
      - "PASS"
      - "FAIL"
branches:
- master
env:
  - "MYENVVAR=1"
stages:
   - name: build
     env:
      - "BUILDENVVAR=2"
     script:
        - mvn clean install     
   - name: build2
     script:
        - docker build -t "docker.metaverse.l11.com/myrepo:v2_$GIT_HASH" .
        
   - name: docker push 
     script:
        - docker push "docker.metaverse.l11.com/myrepo:v2_$GIT_HASH"
        
   - name: echo_things
     script:
        - echo "$GIT_HASH"
        - echo "MYENVVAR"
   - name: deploy
     trigger:
       branches:
         - master
     script: 
        - echo "on branch master, deploying..."
        - kubectl set image deploy/mydeployment mydeployment=docker.metaverse.l11.com/mydeployment:latest
        - kubectl rollout status deploy/mydeployment
``` 

### `ocelot.yml` top level fields
|  key  | significance | required |
|--- |--- |--- |
| `image` | Image to run the build on. Can be a custom built image in a private repo or one on dockerhub.  |  If machineTag not present  |
| `machineTag` | **For builds that can't run in docker containers!** What type of werker node this build can run on, ie *ios*  see [here](machinetagging.md)|  If image not present  |
| `buildTool` | Flag that drives integration. If buildTool is maven, then a `settings.xml` will be generated with repository credentials  |  Yes |
| `notify` | Configuration for notifying on the status of builds  |  No |
| `branches` |  A list of branches to build. If the branch pushed does not match a value in this list, it wil not be built.  | Yes  |
| `env` |  List of environment variables that will be injected into the container on startup. The environment variables from this list will be available for all stages in the build.  |  No  |
| `stages` | List of stages that comprise the build and deployment. There must be on `build` stage, which is connected to the `buildTool` flag  | Yes  |

### `ocelot.yml` stage object fields  

|  key  | significance | required |
|--- |--- |--- |
| `name` |  Name of stage. Stages will be returned when running various `ocelot` commands for more detail on running builds.  |  Yes  |
| `script` |  List of commands to run that comprise that stage. If these commands return an exit code other than zero, it is recorded as failed. | Yes  |
| `env` |  List of environment variables to inject for current stage. |  No  | 
| `trigger`| Block that defines the conditions in which a stage will be run. Currently, a list of branches can be passed, and the stage will only execute if the build branch is in this list.| No |


### `ocelot.yml` slack notify object fields
|  key  | significance | required |
|--- |--- |--- |
| `identifier` |  The identifier you assigned to the notify cred when it was uploaded via `ocelot creds notify add` | Yes  |
| `channel` |  Which channel to post slack notification to. If this is blank, it will default to the channel that was chosen when the webhook was created  |  No  | 
| `on`| What statuses to send notification on, must be PASS or FAIL or both | Yes |
