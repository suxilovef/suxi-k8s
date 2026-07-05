# VMware + kubeadm 本地三节点 K8s 搭建方案

## 1. 目标

前置条件：

- 如果你还不会在 `VMware` 中安装 `Ubuntu` 虚拟机，先完成 [00-VMware安装与Ubuntu虚拟机创建指南.md](/D:/Learn/worspace/k8s/learn01/k8s/docs/01-环境搭建（本地虚拟机模式）/00-VMware安装与Ubuntu虚拟机创建指南.md)
- 如果三台虚拟机还没有固定 IP，先完成 [02-Ubuntu静态IP配置手册.md](/D:/Learn/worspace/k8s/learn01/k8s/docs/01-环境搭建（本地虚拟机模式）/02-Ubuntu静态IP配置手册.md)

这份文档用于在一台 `32GB` 内存的个人电脑上，使用 `VMware + Ubuntu + kubeadm` 搭建一个本地三节点 Kubernetes 学习集群。

适用场景：

- 想直接学习 `kubeadm` 建集群流程
- 想理解 `control-plane`、`worker`、`containerd`、`CNI` 的关系
- 愿意接受前期会花一些时间在 Linux 和网络排错上

本文默认方案：

- 虚拟化软件：`VMware Workstation`
- 操作系统：`Ubuntu Server 22.04 LTS`
- 容器运行时：`containerd`
- 集群初始化工具：`kubeadm`
- CNI 网络插件：`Flannel`

## 2. 推荐拓扑

### 2.1 节点规划

| 节点角色 | 主机名 | IP | CPU | 内存 | 磁盘 |
|---|---|---|---|---|---|
| control-plane | `k8s-master` | `192.168.88.10` | `2-4 vCPU` | `6GB` | `60GB` |
| worker | `k8s-node1` | `192.168.88.11` | `2 vCPU` | `4GB` | `40GB` |
| worker | `k8s-node2` | `192.168.88.12` | `2 vCPU` | `4GB` | `40GB` |

宿主机是 `32GB` 内存时，这个配置比较稳，整体占用大约 `14GB` 左右，仍然能给 Windows 和 VMware 留出足够空间。

### 2.2 网络模式

推荐 `NAT`，不推荐一开始就用桥接。

原因：

- `NAT` 更稳定，不依赖公司/宿舍网络策略
- 宿主机和三台虚拟机互通就够了，适合本地学习
- 避免桥接模式下 DHCP、网段冲突、局域网限制带来的额外问题

建议：

- 在 VMware 中单独规划一个 NAT 网段，例如 `192.168.88.0/24`
- 三台虚拟机使用固定 IP
- 宿主机可以通过该网段直接访问虚拟机

## 3. 学习路径建议

这一套环境搭好后，可以直接练：

- `kubectl` 基本命令
- `Pod` / `Deployment` / `ReplicaSet`
- `Service`
- `ConfigMap` / `Secret`
- `Volume`
- `Node` 调度
- `kubeadm join` / `reset`
- CNI 网络验证

不建议一开始就做：

- 高可用 control-plane
- 外部 etcd
- Ingress Controller 深度调优
- 存储类生产级方案

先把最小三节点集群跑通，收益最高。

## 4. VMware 准备

### 4.1 虚拟机模板建议

为了减少重复操作，建议：

1. 先安装一台干净的 `Ubuntu Server 22.04`
2. 完成基础更新和 SSH 安装
3. 关机后克隆出三台机器
4. 分别修改：
   - 主机名
   - IP 地址
   - `machine-id`
   - 网卡 MAC 地址

### 4.2 必须确认的点

每台机器都要唯一：

- `hostname`
- `MAC address`
- `product_uuid`

如果虚拟机是直接复制出来的，没有处理这些唯一标识，`kubeadm` 可能在节点识别阶段出问题。

在 Linux 中可检查：

```bash
ip link
sudo cat /sys/class/dmi/id/product_uuid
hostnamectl
```

### 4.3 基础软件

建议在三台机器都安装：

```bash
sudo apt update
sudo apt install -y vim curl wget net-tools inetutils-ping openssh-server gnupg lsb-release apt-transport-https ca-certificates software-properties-common
```

## 5. 操作系统初始化

以下步骤在 `所有节点` 执行。

### 5.1 设置主机名

`k8s-master`：

```bash
sudo hostnamectl set-hostname k8s-master
```

`k8s-node1`：

```bash
sudo hostnamectl set-hostname k8s-node1
```

`k8s-node2`：

```bash
sudo hostnamectl set-hostname k8s-node2
```

### 5.2 配置 hosts

编辑 `/etc/hosts`，三台机器都写入：

```text
192.168.88.10 k8s-master
192.168.88.11 k8s-node1
192.168.88.12 k8s-node2
```

### 5.3 关闭 swap

Kubernetes 默认要求关闭 swap。

```bash
sudo swapoff -a
sudo sed -ri '/\sswap\s/s/^#?/#/' /etc/fstab
free -h
```

### 5.4 加载内核模块

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

### 5.5 配置内核参数

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

验证：

```bash
sysctl net.ipv4.ip_forward
lsmod | grep br_netfilter
```

### 5.6 时间同步

三台机器时间必须尽量一致。

```bash
timedatectl
sudo systemctl enable --now systemd-timesyncd
```

## 6. 安装 containerd

以下步骤在 `所有节点` 执行。

### 6.1 安装 containerd

```bash
sudo apt update
sudo apt install -y containerd
```

### 6.2 生成默认配置

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
```

### 6.3 使用 systemd cgroup

编辑 `/etc/containerd/config.toml`，将：

```toml
SystemdCgroup = false
```

改为：

```toml
SystemdCgroup = true
```

可以直接执行：

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```

### 6.4 重启并设置开机自启

```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd
```

## 7. 安装 kubeadm、kubelet、kubectl

以下步骤在 `所有节点` 执行。

说明：

- 官方已经弃用老的 `apt.kubernetes.io`
- 现在应使用 `pkgs.k8s.io`
- Kubernetes 软件包仓库按 `minor version` 区分

本文命令以 `v1.36` 为例。如果你要安装别的小版本，只需要统一替换变量 `K8S_MINOR`。

### 7.1 添加 Kubernetes 软件源

```bash
export K8S_MINOR="v1.36"

sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
```

### 7.2 安装组件

```bash
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

### 7.3 验证版本

```bash
kubeadm version
kubelet --version
kubectl version --client
```

## 8. 初始化 control-plane

以下步骤只在 `k8s-master` 执行。

### 8.1 选择 Pod 网段

本文使用 `Flannel`，所以初始化时指定：

```text
10.244.0.0/16
```

### 8.2 执行初始化

```bash
sudo kubeadm init \
  --apiserver-advertise-address=192.168.88.10 \
  --pod-network-cidr=10.244.0.0/16
```

初始化成功后，记录屏幕最后输出的 `kubeadm join ...` 命令，后面 worker 节点要用。

### 8.3 配置当前用户的 kubectl

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

验证：

```bash
kubectl get nodes
```

此时通常会看到 `NotReady`，这是正常的，因为 CNI 还没有安装。

## 9. 安装 CNI 网络插件

以下步骤只在 `k8s-master` 执行。

本文使用 `Flannel`，因为它简单，适合学习环境。

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

验证：

```bash
kubectl get pods -n kube-flannel
kubectl get pods -n kube-system
kubectl get nodes
```

当 `coredns`、`kube-flannel` 都正常后，`k8s-master` 应该变成 `Ready`。

## 10. worker 节点加入集群

以下步骤在 `k8s-node1` 和 `k8s-node2` 执行。

把 `kubeadm init` 最后输出的 join 命令直接执行，例如：

```bash
sudo kubeadm join 192.168.88.10:6443 \
  --token <your-token> \
  --discovery-token-ca-cert-hash sha256:<your-hash>
```

然后回到 `k8s-master` 验证：

```bash
kubectl get nodes -o wide
```

正常结果应包含：

- `k8s-master`
- `k8s-node1`
- `k8s-node2`

并且状态为 `Ready`。

## 11. 验证集群可用性

### 11.1 查看系统 Pod

```bash
kubectl get pods -A -o wide
```

### 11.2 创建测试 Deployment

```bash
kubectl create deployment nginx --image=nginx:stable
kubectl scale deployment nginx --replicas=2
kubectl get pods -o wide
```

### 11.3 暴露 Service

```bash
kubectl expose deployment nginx --port=80 --type=NodePort
kubectl get svc
```

然后从宿主机访问：

```text
http://192.168.88.11:<nodePort>
```

或：

```text
http://192.168.88.12:<nodePort>
```

## 12. 常用运维命令

### 12.1 查看节点

```bash
kubectl get nodes -o wide
kubectl describe node k8s-node1
```

### 12.2 查看 Pod

```bash
kubectl get pods -A
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
```

### 12.3 查看 kubelet 和 containerd

```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -f
sudo systemctl status containerd
```

### 12.4 重置节点

如果实验做乱了，可以在对应节点执行：

```bash
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d
sudo systemctl restart containerd
```

如果是 control-plane，还要视情况清理：

```bash
rm -rf $HOME/.kube
```

## 13. 最容易踩的坑

### 13.1 swap 没关

现象：

- `kubelet` 起不来
- `kubeadm init` 预检查失败

排查：

```bash
free -h
swapon --show
```

### 13.2 containerd 没改成 systemd cgroup

现象：

- kubelet 反复重启
- 节点加入后不稳定

重点检查：

```bash
grep SystemdCgroup /etc/containerd/config.toml
```

### 13.3 三台机器互相不通

现象：

- `join` 超时
- 节点长时间 `NotReady`

排查：

```bash
ping 192.168.88.10
ping 192.168.88.11
ping 192.168.88.12
nc -zv 192.168.88.10 6443
```

### 13.4 虚拟机克隆后标识重复

现象：

- 节点识别异常
- 加入集群后行为不稳定

重点检查：

```bash
ip link
sudo cat /sys/class/dmi/id/product_uuid
```

### 13.5 没装 CNI 就以为集群坏了

现象：

- `kubectl get nodes` 显示 `NotReady`

说明：

在 `kubeadm init` 后、安装网络插件前，`NotReady` 是正常现象。

## 14. 建议的后续学习顺序

环境跑通以后，建议按下面顺序学习：

1. `kubectl get/describe/logs/exec`
2. `Pod`
3. `Deployment`
4. `Service`
5. `ConfigMap` 和 `Secret`
6. `Volume`
7. `Namespace`
8. `Ingress`
9. `Helm`
10. `kubeadm reset`、节点重加、故障排查

## 15. 参考资料

- Kubernetes 官方文档：Installing kubeadm  
  `https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/`
- Kubernetes 官方文档：Creating a cluster with kubeadm  
  `https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/`
- Kubernetes 官方文档：Container Runtimes  
  `https://kubernetes.io/docs/setup/production-environment/container-runtimes/`
- Flannel 项目说明  
  `https://github.com/flannel-io/flannel`

## 16. 一句话结论

对你这台 `32GB` 电脑来说，`VMware + kubeadm + 1主2工` 是完全可行的。本方案的关键不是机器性能，而是：

- 节点网络要稳定
- swap 要关
- containerd 要用 `systemd cgroup`
- CNI 要装对

这四件事跑通，集群基本就能稳定起来。
