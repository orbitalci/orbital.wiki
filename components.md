# Components 

Currently the `hookhandler`, `admin`, and `poller` services can be deployed onto kubernetes using `helm`. The chart code is located in the repository at `deploy/k8s/helm`.  

The `werker` node cannot currently be deployed into kubernetes. It is recommended that it be deployed onto its own VM, especially when using the `docker` builder implementation as docker is greedy and most builds include a docker build within them. More optimizations will follow to make this less of a necessity. 