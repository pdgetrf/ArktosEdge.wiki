This is a PoC work to show that Arktos is able to work with different Edge-Node architectures, with minimal changes. 

** Step I: start an arktos cluster **
Start  an arktos cluster with a worker node following instructions at https://github.com/CentaurusInfra/arktos/blob/master/docs/setup-guide/multi-node-dev-cluster.md

Note: the command to start master arktos is (disabling  node-lifecycle controller):
RUN_CONTROLLERS="*,-nodelifecycle" hack/arktos-up.sh

Tip: for the convenience of test, I set the server in the /tmp/arktos/kubelet.kubeconfig as follows:
server: http://[Master_IP]:8080
instead of using the default  https://[Master_IP]:6443, to avoid revising the tmp/arktos/kubelet.kubeconfig each time after the master restarts.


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

Verfication:
Create a pod to schedule to an edge node:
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

stop the yurthub process and wait for one minute. “kubectl get nodes” will show the edge node is in “NotReady” state. “kubectl get pods- AT” will show this pod is still running.

Wait another a few minutes, restart the yurthub process in the worker machine. You will see the pod continues to run, never being evicted. 


