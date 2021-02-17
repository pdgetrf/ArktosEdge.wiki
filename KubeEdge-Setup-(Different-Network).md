Here are the steps verified working as of 2/12/2021

### Machine Preparation

1. Prepare 2 machines

Say 1 in AWS and 1 in GCP,  80G storage, ubuntu 18.04. 

As an example, we'll use the GCP machine for cloud-core, and the AWS one for edge-node.

2. Open the port of 10000 & 10002 on the GCP machine.

The following setup uses root.

### Set Up the Cloud-Core Machine

#### Install kubeadm Tools

Install docker runtime by

```
sudo apt-get install docker.io
```

Following [this doc](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl) in the following sections:

[Letting iptables see bridged traffic](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#letting-iptables-see-bridged-traffic)

[Installing kubeadm, kubelet and kubectl](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl)

Next, run the command to enable docker service

```bash
systemctl enable docker.service
```

#### Start a Cluster Using kubeadm

(referring doc: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

1. Run command (it might take a few minutes)

```bash
kubeadm init --control-plane-endpoint=[GCP machine public ip]
```

Ref doc about [public ip](https://stackoverflow.com/questions/61543832/kubeadm-init-join-using-public-ip) and [GCP public address issue](https://github.com/kubernetes/kubeadm/issues/1390)

2. At the end of the screen output, set KUBECONFIG by:

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
```

3. Check the kubeadm cluster is up by running some commands, like

```bash
kubectl get nodes
```

If you see node as NotReady, don't panic. This is most likely due to missing cni. Keep calm and move on.

#### Install The keadm Tool (Note, this is k-e-adm tool, the previous tool we were using is k-u-b-e-adm)

Seriously? Keadm vs Kubeadm, KubeEdge? Can't think of a better (less confusing) name?

Download the keadm package from https://github.com/kubeedge/kubeedge/releases and unpack it.

#### Start CloudCore service

Run
```
[unzip_folder]/keadm/keadm init --kube-config=$KUBECONFIG --advertise-address [Cloud machine public ip]
```

**Note** : You will see 

```
KubeEdge cloudcore is running, For logs visit:  /var/log/kubeedge/cloudcore.log
``` 
when the command succeeded. The message is **wrong**, the real log files will be under /tmp. -- Seriously, KubeEdge?

If there's crash during this step, usually a retry works. Known issue. Don't ask.

#### Get Token From Cloud Side

Run
```bash
[unzip_folder]/keadm/keadm gettoken --kube-config=$KUBECONFIG
```

The output token will be used in the following steps.

### Set Up the Edge-Node Machine

#### Install Docker Runtime

```bash
sudo apt-get install docker.io
```

#### Install The keadm Tool

Downlod the keadm package from https://github.com/kubeedge/kubeedge/releases and unpack it.

#### Join Edge Node To Cloud

Run Command

```bash
[unzip_folder]/keadm/keadm join --cloudcore-ipport=[Cloud machine public IP]:10000 --token=[token obtained earlier from 'keadm gettoken' command]
```

### Verification

1. In the cloud-core machine (GCP), you should see the cloud-core machine and the edge-node machine listed
```
root@peng-edge-cloud-node:~# kubectl get nodes
NAME                   STATUS     ROLES                  AGE   VERSION
ip-172-31-16-168       Ready      agent,edge             17h   v1.19.3-kubeedge-v1.5.0
peng-edge-cloud-node   NotReady   control-plane,master   17h   v1.20.2
```

2. In the cloud-core machine, start a test pod:
```
kubectl run edge-node-nginx-test --image=nginx
```

Wait till the pod is in "Running" state, then run the following in the edge-node machine:
```
root@ip-172-31-16-168:~/keadm-v1.5.0-linux-amd64/keadm# docker ps  | grep edge-node-nginx-test
69f6591dec06        nginx                   "/docker-entrypoint.…"   17 hours ago        Up 17 hours                             k8s_edge-node-nginx-test_edge-node-nginx-test_default_e256cf44-2b68-4aec-9a19-e8aba54c5bb8_0
16ee95b77517        kubeedge/pause:3.1      "/pause"                 17 hours ago        Up 17 hours                             k8s_POD_edge-node-nginx-test_default_e256cf44-2b68-4aec-9a19-e8aba54c5bb8_0
```

Also verify on the cloud machine POD is running:

```
root@peng-edge-cloud-node:~# kubectl get pods -o wide
NAME                   READY   STATUS    RESTARTS   AGE   IP           NODE               NOMINATED NODE   READINESS GATES
edge-node-nginx-test   1/1     Running   0          17h   172.17.0.4   ip-172-31-16-168   <none>           <none>
```