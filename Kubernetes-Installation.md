## Install Kubernetes

### Requirements

* Ubuntu 16.04
* At least a network interface with internet connectivity
* At least 2 cores (or more, depending on the number of Containers)
* 2 GB RAM (or more, depending on the number of Containers)
* 20 GB Disk


### Step 1: Prerequisites

Run as ``root``

```console
$ apt-get update
$ apt-get install -y docker.io
$ apt-get update && apt-get install -y apt-transport-https curl
$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
$ cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
$ apt-get update
$ apt-get install -y kubelet kubeadm kubectl
$ apt-mark hold kubelet kubeadm kubectl
```

### Step 2: Install Kubernetes

```console
$ swapoff -a
# This can take 10+ minutes
$ kubeadm init --apiserver-bind-port 443
```


To allow running ``kubectl`` as non-``root`` user switch to that user and run:

```console
$ mkdir -p $HOME/.kube
$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
$ export KUBECONFIG=$HOME/.kube/config
```

### Step 3: Install and configure networking

Install Pod Network Add-On ``Weave Net``:

```console
$ sysctl net.bridge.bridge-nf-call-iptables=1
$ kubectl apply -f "https://cloud.weave.works/k8s/net?\
k8s-version=$(kubectl version | base64 | tr -d '\n')"
```


``MetalLB`` exposes Pods to the outside world (e.g., reachability from other VMs in the chain) by assigning an IP address to each ``Service`` with ``type = 'LoadBalancer'``.

Install ``MetalLB``:

```console
$ kubectl apply -f https://raw.githubusercontent.com/\
google/metallb/v0.7.3/manifests/metallb.yaml
```

``MetalLB`` needs additional information, like which pool of IP addresses to use and assign to ``Services``.
These settings are provided by applying ``metallb-config.yaml``:

```console
$ kubectl apply -f metallb-config.yaml
```

If multiple Kubernetes clusters are used then each cluster should use a different pool of IP addresses to avoid overlapping.
In ``metallb-config.yaml`` adapt this part accordingly:

```
...
addresses:
  - 10.0.0.80-10.0.0.99
...
```
### Step 4: Allow spawning of Pods on the master node

To enable spawning Pods on (this) master node:

```console
$ kubectl taint nodes --all node-role.kubernetes.io/master-
```

### Step 5: Install Kubernetes dashboard

```console
# the dashboard.yaml file can be found in Pishahang/osm/documentation/kubernetes-files

$ kubectl apply -f dashboard.yaml

# Dashboard can be accessed on the following link:
# https://<master-ip>:<port>
# "master-ip" is the IP address of the k8 host. "port" can be retrieved by running the following command

$ kubectl -n kube-system get service kubernetes-dashboard

# To log in to the dashboard you need a token which can be retrieved by runnin the following command

$ kubectl describe secret 

# To have full access in the dashboard run the following command,
# the access.yaml file can be found in Pishahang/osm/documentation/kubernetes-files

$ kubectl apply -f access.yaml

```

### Step 6: Install Kubernetes Metrics Server - it is used to retrieved monitoring data.

```console
$ git clone https://github.com/kubernetes-incubator/metrics-server.git
$ cd metrics-server
$ kubectl create -f deploy/1.8+/
```