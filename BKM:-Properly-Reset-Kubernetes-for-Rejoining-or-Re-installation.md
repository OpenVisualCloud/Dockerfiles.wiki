
For any reason if you have to reset Kubernetes for rejoining a cluster or re-installation, you have to use more than `kubeadm reset`. The recommended steps are as follows:   

```sh
kubeadm reset --force
```

If the above command failed, run the following commands:  

```sh
rm -rf /etc/kubernetes/*
rm -rf $HOME/.config
kubeadm reset --force
```

Then:    

```sh
ip link delete cni0
rm -rf /etc/cni
rm -rf /var/lib/cni
```

If you use [Flannel](https://kubernetes.io/docs/concepts/cluster-administration/networking) as the CNI, additionally do the following:   

```sh
ip link delete flannel.1
```

If you use [WeaveNet](https://kubernetes.io/docs/concepts/cluster-administration/networking) as the CNI, additionally do the following:   

```sh
curl -L git.io/weave -o /usr/local/bin/weave
chmod a+x /usr/local/bin/weave
weave reset
rm -f /opt/cni/bin/weave-*
```

