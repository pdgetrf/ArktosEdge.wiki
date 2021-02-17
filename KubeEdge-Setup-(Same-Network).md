Here are the steps verified working as of 2/12/2021

### Machine Preparation

1. Prepare 2 AWS machines, t2.xlarge, 80G storage, ubuntu 18.04. one for cloud-core, one for edge-node.

2. Open the port of 10000 & 10002 in the security group of the cloud-core core machine.

### Set Up the Cloud-Core Machine

#### install kubeadm tools

Following the doc in https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl, run the commands in the following sections:

    Letting iptables see bridged traffic

    Install docker runtime

    Installing kubeadm, kubelet and kubectl

Next, run the command to enable docker service
    systemctl enable docker.service

#### Start a cluster using kubeadm

(referring doc: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

1. Run command (it might cost a few minutes)
```
kubeadm init
```
2. At the end of the screen output, you will see info about setting the kubeconfig. Do the following if you are the root user:
```
export KUBECONFIG=/etc/kubernetes/admin.conf
```
3. Check the cluster is up by running some commands, like
```
kubectl get nodes
```

#### Install the keadm tool (Note, this is k-e-adm tool, the previous tool we were using is k-u-b-e-adm)

Downlod the keadm package from https://github.com/kubeedge/kubeedge/releases and unpack it.

#### Start CloudCore service

Run
```
[unzip_folder]/keadm/keadm init --kube-config=$KUBECONFIG
```

**Note** : You will see "KubeEdge cloudcore is running, For logs visit:  /var/log/kubeedge/cloudcore.log" when the command succeeded. The message is **wrong**, the real log files will be under /tmp.

#### Get Token From Cloud Side

Run
```
[unzip_folder]/keadm/keadm gettoken --kube-config=$KUBECONFIG
```

Note down the output, which will be used in the following steps.

### Set Up the Edge-Node Machine

#### Install docker runtime
```
sudo apt-get install docker.io
```

#### Install the keadm tool

Downlod the keadm package from https://github.com/kubeedge/kubeedge/releases and unpack it.

#### Join the node

Run Command
```
[unzip_folder]/keadm/keadm join --cloudcore-ipport=[CloudCore_Machine_IP]:10000 --token=[token obtained earlier from 'keadm gettoken' command]
```

### Verification

1. In the cloud-core machine, you should see the cloud-core machine and the edge-node machine listed in the output when running
```
kubectl get nodes
```

2. In the cloud-core machine, start a test pod by running
```
kubectl run edge-node-nginx-test --image=nginx
```

Wait till the pod is in "Running" state, then run the following in the edge-node machine:
```
docker ps  | grep edge-node-nginx-test
```

You should see output like the following, which shows the pod is deployed in the edge node:
```
b133ef31719c        nginx                   "/docker-entrypoint.…"   30 seconds ago      Up 30 seconds                           k8s_edge-node-nginx-test_edge-node-nginx-test_default_21bcc158-dc87-48a8-91e9-19683a83c21b_0
4f693a17fe55        kubeedge/pause:3.1      "/pause"                 31 seconds ago      Up 30 seconds                           k8s_POD_edge-node-nginx-test_default_21bcc158-dc87-48a8-91e9-19683a83c21b_0
```