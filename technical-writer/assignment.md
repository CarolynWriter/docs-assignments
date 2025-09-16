# Troubleshoot Kubernetes Operations 

**Note:** If your kubernetes (k8s) clusters aren't working as expected, read this topic to learn abuot basic debugging tools. To debug problems with applications, refer to  [*Troubleshooting Applications.*](https://kubernetes.io/docs/tasks/debug/debug-application/}.) 

## Prerequisites 

- [Ensure that your k8s clusters](https://docs.spectrocloud.com/clusters/cluster-management/palette-webctl/#access-cluster-with-cli) have been configured with the kubectl Command Line Interface (CLI). 
- Understand [kubectl basics](https://kubernetes.io/docs/reference/kubectl/).

## Check the Release Notes  

First, consider if anything recently changed. For example, if issues began after a recent update, note the release version, including the patch. Go to [this site](https://kubernetes.io/releases/), and review the changelog of your current patch. If there is a subsequent patch, skim its changelog too.

Tip: Scroll to the part of the release notes that lists fixed bugs, such as [this example](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.34.md#bug-or-regression). If the behavior you are observing matches a bug that has been fixed in a later version, you may need to simply update k8s to fix the bug. 

## Diagnose with Kubectl Commands 

We recommend that you execute the following kubectl commands to get started troubleshooting, but there are others that might also be useful. Please explore the [list of all commands](https://kubernetes.io/docs/reference/kubectl/generated/) and [kubectl get commands](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_get/) to learn about additional options that may provide answers.  In addition, if these commands seem close to what you need, but not quite right, explore  [get flags](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#get) to learn about additional  options for each command. 

To use kubectl, open the Command Line Interface (CLI). The kubectl CLI commmunicates with the k8s API server.

### Kubectl Get Pods

Use the command **kubectl get pods** to learn the status of your [pods](https://kubernetes.io/docs/tutorials/kubernetes-basics/explore/explore-intro/). 

```shell
kubectl get pods -n -mynamespace
```
**OUTPUT**: 
| NAME      | READY |STATUS   | RESTARTS | AGE       | 
|:-----------|:-------:|------|:---------:|---------:|
|K8s-test-1 | 1/1   |Running  | 0        |10m24 s    

Here are a few ways that you can refine your results:

| Option              | Notes                                     |
|----------------     |-------------------------------------------------|
| -n *namespace*    | Add -all to get all namespaces.   |
| -o wide           | Use to see additional items, such as IP address |

### Kubectl Logs
 Use the **kubectl logs** command to review logs. Logs contain error and status messages, plus other clues that will guide you to answers. 

  ```
kubectl logs [-f] [-p] (POD | TYPE/NAME) [-c CONTAINER]
  ```
Consult [this doc](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_logs/) to learn tips about how to control what is shown from the log file. For example, you can specify to only display the last 3 lines of a log to the console. Since log files can be long, this can save you time if you want to quickly see the last thing recorded prior to a crash.

```
kubectl logs CM-name --tail 3
```

**Output:**
```
[1] 09 Sept 14:42:25 *Background saving started by pid 3
[1] 09 Sept 14:42:25 *DB saved on disk
[1] 09 Sept 14:42:25 *Syncrhonization with 10.192.24.23 failed
```
**Note**: In the output shown above, the time and IP address have been shortened.

### Kubectl Exec
Use [Kubectl Exec](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) to debug a container from the inside, or to explore the environment of the container itself. Once virtually "inside" the container, you can search for specific logs and configurations for clues.
  
  ```
  kubectl exec (POD | TYPE/NAME) [-c CONTAINER] [flags] -- COMMAND [args...]
  ```
        
### Kubectl Debug  

To debug cluster resources interactively, explore the [**kubectl debug**](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/) command. This command automates common debugging tasks, and can create workarounds to help you debug (for example, it can add a new pod to enable you to access a node's filesystem).

### References 

This document does not include every troubleshooting approach. Here are some related articles: 

- [SpectroCloud Monitoring Tools](https://docs.spectrocloud.com/clusters/cluster-management/monitoring/deploy-monitor-stack/)

- [Kubernetes Monitoring Tools](https://kubernetes.io/docs/tasks/debug/)

- [Kubectl Commands](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands) 

- [What is Kubernetes?](https://kubernetes.io/docs/concepts/overview/)

