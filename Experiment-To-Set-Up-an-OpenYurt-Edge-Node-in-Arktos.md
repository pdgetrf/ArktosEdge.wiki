This is a PoC work to show that Arktos is able to work with different Edge-Node designs, with minimal changes. 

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


Step 2: label nodes
IN the master machine, run the following commands:
kubectl label node [Master_machine_name] alibabacloud.com/is-edge-worker=false
kubectl label node [worker_machine_name] alibabacloud.com/is-edge-worker=true
kubectl annotate node [worker_machine_name]  node.beta.alibabacloud.com/autonomy=true
 
kubectl apply -f https://github.com/openyurtio/openyurt/blob/master/config/setup/yurt-controller-manager.yaml

Step 3: build yurthub
In the worker node machine, clone the repo of https://github.com/chenqianfzh/openyurt, and checkout the branch arktos-working.
Under the openyurt repo folder, run the following command to build yurthub.
make WHAT=cmd/yurthub

Step 4: update the yurthub config files
cp /tmp/arktos/kubelet.kubeconfig  /var/lib/yurthub/yurthub.conf:
- cluster:
 
    server: http://[Master_IP]:8080
  name: default-cluster
 
 
 
cp /tmp/arktos/kubelet.kubeconfig  /var/lib/openyurt/kubelet.conf
change the server config in the file to the following
 
- cluster:
    server: http://127.0.0.1:10261
  name: local-up-cluster

Step 5:  start yurthub
Start the yurthub process (openyurt uses a pod to run yurthub). For PoC purpose, I start it as a process.
Run the following command:
ARKTOS_WORKER_NODE=true _output/bin/yurthub   --v=2 --server-addr=http://172.31.26.146:8080 --node-name=ip-172-31-23-48

Step 6: reset kubelet
In the worker machine, update the server config in /tmp/arktos/kubelet.kubeconfig as follows, to talk to to yurthub, instead of apiserver directly: 
server: http://127.0.0.1:10261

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
In the “kubectl get nodes” will show the edge node is in “NotReady” state. “kubectl get pods- AT” will show this pod is still running.

Wait another a few minutes, restart the yurthub process in the worker machine. You will see the pod continues to run, never being evicted. 


