# Ubuntu 静态 IP 配置手册

## 1. 目标

这份文档用于给 `VMware` 中的三台 `Ubuntu Server 22.04` 虚拟机配置固定 IP，供本地 `kubeadm` 集群使用。

本文与主方案保持一致，默认网段如下：

| 节点 | 主机名 | IP | 网关 | DNS |
|---|---|---|---|---|
| master | `k8s-master` | `192.168.88.10/24` | `192.168.88.2` | `223.5.5.5, 8.8.8.8` |
| worker | `k8s-node1` | `192.168.88.11/24` | `192.168.88.2` | `223.5.5.5, 8.8.8.8` |
| worker | `k8s-node2` | `192.168.88.12/24` | `192.168.88.2` | `223.5.5.5, 8.8.8.8` |

说明：

- 这里的 `192.168.88.2` 是示例 NAT 网关
- 你的 VMware NAT 网关不一定就是这个地址
- 实际值请以 VMware `Virtual Network Editor` 中的 `VMnet8` 配置为准

## 2. 先确认 VMware NAT 网段

在 Windows 宿主机中打开：

- `VMware Workstation`
- `Edit`
- `Virtual Network Editor`
- 选择 `VMnet8`

确认下面几项：

- Subnet IP，例如 `192.168.88.0`
- Subnet mask，例如 `255.255.255.0`
- NAT Settings 中的 Gateway IP，例如 `192.168.88.2`

建议你把 NAT 网段固定成：

```text
192.168.88.0/24
```

这样后面所有文档都可以直接复用。

## 3. Ubuntu 中查看网卡名称

每台虚拟机先执行：

```bash
ip addr
```

你通常会看到类似：

- `ens33`
- `ens160`

后面 `netplan` 配置中的网卡名必须和这里一致。本文示例统一使用 `ens33`，如果你的机器不是这个名字，要自行替换。

## 4. 备份 netplan 配置

每台机器先执行：

```bash
ls /etc/netplan
sudo cp /etc/netplan/*.yaml /etc/netplan/backup-before-k8s.yaml
```

## 5. 配置 master 静态 IP

在 `k8s-master` 上编辑 netplan 文件：

```bash
sudo vim /etc/netplan/00-installer-config.yaml
```

写入：

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.88.10/24
      routes:
        - to: default
          via: 192.168.88.2
      nameservers:
        addresses:
          - 223.5.5.5
          - 8.8.8.8
```

应用配置：

```bash
sudo netplan generate
sudo netplan apply
ip addr
ip route
```

## 6. 配置 node1 静态 IP

在 `k8s-node1` 上编辑：

```bash
sudo vim /etc/netplan/00-installer-config.yaml
```

写入：

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.88.11/24
      routes:
        - to: default
          via: 192.168.88.2
      nameservers:
        addresses:
          - 223.5.5.5
          - 8.8.8.8
```

应用配置：

```bash
sudo netplan generate
sudo netplan apply
ip addr
ip route
```

## 7. 配置 node2 静态 IP

在 `k8s-node2` 上编辑：

```bash
sudo vim /etc/netplan/00-installer-config.yaml
```

写入：

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.88.12/24
      routes:
        - to: default
          via: 192.168.88.2
      nameservers:
        addresses:
          - 223.5.5.5
          - 8.8.8.8
```

应用配置：

```bash
sudo netplan generate
sudo netplan apply
ip addr
ip route
```

## 8. 配置主机名和 hosts

### 8.1 设置主机名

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

### 8.2 配置 hosts

三台机器都写入 `/etc/hosts`：

```text
127.0.0.1 localhost
192.168.88.10 k8s-master
192.168.88.11 k8s-node1
192.168.88.12 k8s-node2
```

## 9. 联通性验证

三台机器都执行：

```bash
ping -c 4 192.168.88.10
ping -c 4 192.168.88.11
ping -c 4 192.168.88.12
```

再验证外网解析：

```bash
ping -c 4 223.5.5.5
ping -c 4 pkgs.k8s.io
```

如果 `223.5.5.5` 能通但域名不通，通常是 `DNS` 配置问题。

## 10. 常见问题

### 10.1 应用 netplan 后网络断了

先在 VMware 控制台登录虚拟机，检查：

```bash
sudo netplan try
cat /etc/netplan/00-installer-config.yaml
ip addr
ip route
```

高频原因：

- 网卡名写错了，不是 `ens33`
- 默认网关写错了，不是 VMware NAT 实际网关
- YAML 缩进不对

### 10.2 三台机器 IP 冲突

确认：

- VMware DHCP 地址池不要占用 `10/11/12`
- 三台虚拟机都不是 DHCP
- 没有克隆后重复启用旧配置

### 10.3 宿主机无法访问虚拟机

先检查：

```powershell
ipconfig
ping 192.168.88.10
ping 192.168.88.11
ping 192.168.88.12
```

然后确认：

- 宿主机存在 `VMnet8`
- 三台虚拟机网卡都接到 `NAT`
- Windows 防火墙没有拦截

## 11. 一句话结论

Kubernetes 本地虚拟机环境里，最容易出问题的不是 `kubeadm`，而是基础网络。静态 IP、网关、DNS 和主机名先配稳，后面装 `containerd` 和建集群会顺很多。
