This is a PoC work to show that Arktos is able to work with different Edge-Node designs, such as OpenYurt, with minimal changes. 

### Set-Up Steps
**Step I: start an arktos cluster with a worker node**

Start an arktos cluster with a worker node following instructions at https://github.com/CentaurusInfra/arktos/blob/master/docs/setup-guide/multi-node-dev-cluster.md with the following changes.

1. the command to start master arktos is (node-lifecycle controller needs to be disabled to prevent pods from being evicted when the nodes are offline):
```
RUN_CONTROLLERS="*,-nodelifecycle" hack/arktos-up.sh
```

2. for the convenience of test, I set the 'server config' in the /tmp/arktos/kubelet.kubeconfig as follows:
```
server: http://[Master_IP]:8080
```
I did use 'https://[Master_IP]:6443', in order to avoid revising the /tmp/arktos/kubelet.kubeconfig each time after the master arktos restarts.


**Step 2: label nodes**

In the master machine, run the following commands:
```
kubectl label node [Master_machine_name] alibabacloud.com/is-edge-worker=false
kubectl label node [worker_machine_name] alibabacloud.com/is-edge-worker=true
kubectl annotate node [worker_machine_name]  node.beta.alibabacloud.com/autonomy=true
 
kubectl apply -f https://github.com/openyurtio/openyurt/blob/master/config/setup/yurt-controller-manager.yaml
```

**Step 3: build openyurt binaries**

In the worker node machine, clone the repo of https://github.com/chenqianfzh/openyurt, and checkout the branch arktos-working.
Under the openyurt repo folder, run the following command to build yurthub.

```
make WHAT=cmd/yurthub
```

**Step 4: update the yurthub config files**

create yurthub config file by running:
```
cp /tmp/arktos/kubelet.kubeconfig  /var/lib/yurthub/yurthub.conf
```

Note: /tmp/arktos/kubelet.kubeconfig is created in Step 1.
 
Create the kubelet.conf as follows.

```
cp /tmp/arktos/kubelet.kubeconfig  /var/lib/openyurt/kubelet.conf
```
Then change the server config in the file to the following
```
    server: http://127.0.0.1:10261
```

**Step 5: Start yurthub**

By default, openyurt uses a pod to run yurthub. Since it is a PoC experiment, I simply start a process, using the following command under the openyurt repo directory:

```
ARKTOS_WORKER_NODE=true _output/bin/yurthub  --v=2 --server-addr=http://[worker_node_machine_IP]:8080 --node-name=[worker_node_machine_name]
```

**Step 6: reset kubelet**

In the worker node machine, update the server config in /tmp/arktos/kubelet.kubeconfig to the follows:
``` 
server: http://127.0.0.1:10261
```

This forces the kubelet to yurthub, instead of kube-apiserver. 
then restart the kubelet. 

### Verification:

1. Use the following yaml file to deploy a pod named "edgenginx" to an edge node ( the "nodeselector" in the yaml makes sure the pod will be scheduled to the edge node):
```
apiVersion: v1
kind: Pod
metadata:
  name: edgenginx
spec:
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
  nodeSelector:
    alibabacloud.com/is-edge-worker: "true"
```

2. stop the yurthub process in the worker machine and wait for one minute.

In the master machine, run
```
kubectl get nodes
```
It will show the edge node is in “NotReady” state.

Then run 
```
kubectl get pods
```
You will see the edgenginx pod is still running. It is not evicted though the node is offline.

3. Wait another a few minutes, restart the yurthub process in the worker machine. You will see the node status back to "Ready" and the edgengix pod continuing to work as if nothing has happen to the node.

### Explanation About Code Change to Adapt OpenYurt to Arktos

Code change is in https://github.com/chenqianfzh/openyurt/commits/arktos-working

Openyurt is created based on kubeadm and works in the secure mode only. The adaptation code change is to:
1. skip the security check when the environment variable ARKTOS_WORKER_NODE is set to "true" 
2. point the code to arktos's config files when the environment variable ARKTOS_WORKER_NODE is set to "true"

In short, I just made some configuration changes to the yurthub and then it works well with Arktos. Therefore this experiment confirms that Arktos can work with an edge-node architectures, such as OPenYurt.

### Issues of Openyurt

I feel OpenYurt is still a PoC work. It is not fit for real-life adoption because:

1.  There is no way to create an edge node directly. You have to create a regular node first, then convert it. That is inconvenient in some use scenarios. Yet I believe a solution should not cost much efforts.

2. I am afraid edge nodes and regular nodes cannot co-exist, as node-lifecycle controller is disabled. (still need to double check)

3. No management facility to the edge nodes when the edge nodes are offline. We usually use kubectl to manage resources in a K8S cluster. When the edge nodes are offline from the master control plane, kubectl no longer works. Openyurt does not show a way to manage the resources (for ex., check the pods status or list the pods) in an offline edge node.

4. The status of edge-node pods are confusing. The status of the pods are always "Running" when the edge nodes are offline. It should be something like "Offline".



