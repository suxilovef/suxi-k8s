# VMware 安装与 Ubuntu 虚拟机创建指南

## 1. 目标

这份文档面向还不会安装虚拟机的同学，目标是带你完成下面几件事：

1. 在 Windows 上准备好 `VMware Workstation`
2. 下载并安装一台 `Ubuntu Server 22.04 LTS`
3. 完成这台虚拟机的基础设置
4. 克隆出 `1 master + 2 worker` 三台机器
5. 做完后可以直接继续执行 [01-VMware+kubeadm-三节点集群搭建方案.md](/D:/Learn/worspace/k8s/learn01/k8s/docs/01-环境搭建（本地虚拟机模式）/01-VMware+kubeadm-三节点集群搭建方案.md)

这份文档只解决“虚拟机怎么建起来”，不涉及 `kubeadm`。

## 2. 你需要准备什么

开始前确认：

- 电脑系统是 `Windows`
- 内存是 `32GB`
- 已经安装 `VMware Workstation`
- 磁盘至少还剩 `120GB` 可用空间
- 网络正常，可以下载 Ubuntu 镜像

如果你还没安装 `VMware Workstation`，先安装它，再继续本文。

## 3. 总体方案

我们不直接手工安装三次系统，而是这样做：

1. 先安装一台干净的 `Ubuntu Server`
2. 把它当成模板机
3. 从模板机克隆出三台虚拟机
4. 再分别改主机名、IP 和节点标识

这样最省时间，也最不容易漏步骤。

## 4. 下载 Ubuntu 镜像

建议使用：

- `Ubuntu Server 22.04 LTS`

说明：

- 选 `Server`，不要选 `Desktop`
- 学 K8s 用服务器版更合适，资源更省
- 后面的命令和文档也都按 `Ubuntu Server 22.04` 来写

下载完成后，你应该得到一个 `.iso` 文件，例如：

```text
ubuntu-22.04.x-live-server-amd64.iso
```

把这个文件放在一个你容易找到的位置，比如：

```text
D:\ISO\ubuntu-22.04-server.iso
```

## 5. 在 VMware 中创建第一台虚拟机

### 5.1 新建虚拟机

打开 `VMware Workstation`，执行：

1. 点击 `Create a New Virtual Machine`
2. 选择 `Typical`
3. 选择 `Installer disc image file (iso)`
4. 选择你刚下载的 Ubuntu ISO
5. 点击 `Next`

### 5.2 选择系统类型

如果 VMware 让你选择系统类型，选：

- `Linux`
- `Ubuntu 64-bit`

### 5.3 命名虚拟机

建议先命名为：

```text
ubuntu-template
```

这是模板机，后面要从它克隆三台节点。

虚拟机保存目录建议放在空间比较大的盘，例如：

```text
D:\VM\ubuntu-template
```

### 5.4 分配磁盘

建议：

- 磁盘大小：`60GB`
- 选择 `Store virtual disk as a single file` 或默认都可以

模板机后续会克隆，所以第一台模板机的磁盘给 `60GB` 比较稳。

### 5.5 自定义硬件

在点击 `Finish` 前，点 `Customize Hardware`，把关键项改掉。

建议配置：

- Memory：`4096MB`
- Processors：`2`
- Hard Disk：保持默认
- Network Adapter：`NAT`
- CD/DVD：挂载 Ubuntu ISO

说明：

- 模板机不需要一开始就配太高
- 后面克隆成 `master` 和 `worker` 后，再分别调整内存和 CPU
- 网络先统一用 `NAT`

### 5.6 开机安装

点击 `Finish` 后启动虚拟机，开始安装 Ubuntu。

## 6. Ubuntu Server 安装过程

不同小版本安装界面可能略有区别，但整体流程差不多。你按下面思路选即可。

### 6.1 语言和键盘

建议：

- 语言：`English`
- 键盘：默认

原因：

- Linux 和 K8s 命令、报错、资料大多是英文
- 后面排错会更直接

### 6.2 安装类型

选择正常安装即可，保持默认，不需要额外特殊定制。

### 6.3 网络

安装阶段网络一般先保持 DHCP，不要在这里就手工配静态 IP。

原因：

- 安装阶段先保证系统能正常装上
- 静态 IP 放到后面统一配置，更不容易出错

补充说明：

- Ubuntu 安装器里不一定会出现一个单独的“选择 DHCP”按钮
- 很多情况下它默认就是 DHCP
- 只要你没有手工把网卡改成静态 IP，这一步保持默认即可

如果安装结束后发现系统联网异常，也不要急着重装，先检查 VMware 网卡连接状态和 Ubuntu 的 `netplan` 配置。

### 6.4 代理和镜像源

如果没有代理，留空即可。

镜像源如果默认可用，先不折腾，安装完成后再按需要调整。

### 6.5 存储布局

选择默认分区方案即可。

如果安装器询问是否使用整个磁盘，选确认就行，因为这是虚拟机自己的虚拟磁盘，不会影响你的 Windows 实盘。

### 6.6 创建用户

建议你创建一个普通用户，例如：

- Your name: `k8s`
- Server name: `ubuntu-template`
- Username: `k8s`
- Password: 自己设一个你记得住的密码

建议：

- 用户名不要用中文
- 密码不要太复杂到自己记不住

### 6.7 安装 OpenSSH

如果安装界面有 `Install OpenSSH server`，一定勾上。

原因：

- 后面你可以用终端工具远程连接虚拟机
- 搭 K8s 时大量命令操作更方便

### 6.8 安装完成并重启

安装结束后，按提示重启系统。

如果提示移除安装介质，按界面提示操作即可，通常重启后 VMware 会自动从硬盘启动。

## 7. 首次进入系统后的基础设置

登录刚才创建的用户后，先做这些基础动作。

### 7.1 更新软件包

```bash
sudo apt update
sudo apt upgrade -y
```

### 7.2 安装常用工具

```bash
sudo apt install -y open-vm-tools vim curl wget net-tools inetutils-ping openssh-server
```

说明：

- `open-vm-tools` 让 Ubuntu 和 VMware 配合得更稳定
- `openssh-server` 让你能远程登录

### 7.3 确认 SSH 服务

```bash
sudo systemctl status ssh --no-pager
# 设置开机自启
sudo systemctl enable --now ssh
ip addr
```

记录一下当前 DHCP 获取到的 IP，后面你可能会先用它连接测试。

建议在这里额外执行：

```bash
ip link
ls /etc/netplan
```

说明：

- `ip link` 用来确认真实网卡名
- 常见网卡名是 `ens33`、`ens160`
- `lo` 不是你要配置的业务网卡
- Ubuntu Server 22.04 默认的 netplan 文件不一定是 `00-installer-config.yaml`
- 很多时候实际只有 `/etc/netplan/50-cloud-init.yaml`

如果你看到类似下面这一行：

```bash
2: ens33: ... state DOWN ... NO-CARRIER ...
```

说明：

- Ubuntu 已经识别到虚拟网卡
- 但网卡当前没有真正连上
- 这通常优先说明 VMware 侧的网卡连接或 NAT 设置有问题，不是 Ubuntu 安装失败

这时先回 VMware 检查：

- `VM -> Settings -> Network Adapter`
- 确认选的是 `NAT`
- 确认勾选了 `Connected`
- 确认勾选了 `Connect at power on`

然后再检查 `VMware Workstation -> Edit -> Virtual Network Editor`：

- `VMnet8` 是否为 `NAT`
- `Use local DHCP service to distribute IP address to VMs` 是否开启

如果 Ubuntu 里需要手工确认 DHCP 配置，优先检查：

```bash
cat /etc/netplan/50-cloud-init.yaml
```

如果你准备手工维护 `netplan`，建议先禁用 `cloud-init` 对网络配置的接管，避免后面被覆盖：

```bash
sudo mkdir -p /etc/cloud/cloud.cfg.d
echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

模板机阶段建议保持最简单的 DHCP 配置，例如：

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
```

然后执行：

```bash
sudo netplan generate
sudo netplan apply
sudo ip link set ens33 up
ip addr
ip route
ping -c 4 8.8.8.8
```

如果 `50-cloud-init.yaml` 存在，就改它，不要机械照搬别的文档里的 `00-installer-config.yaml` 文件名。

### 7.4 关机

模板机基础安装完成后，先关机：

```bash
sudo poweroff
```

## 8. VMware 中克隆三台机器

接下来从 `ubuntu-template` 克隆三台机器。

建议命名：

- `k8s-master`
- `k8s-node1`
- `k8s-node2`

### 8.1 克隆方式

在 VMware 中：

1. 右键模板机 `ubuntu-template`
2. 选择 `Manage`
3. 选择 `Clone`
4. 选择 `Clone from the current state`
5. 选择 `Full Clone`

说明：

- `Full Clone` 更适合学习环境，独立稳定
- `Linked Clone` 占空间少，但依赖模板，不利于后面反复折腾

### 8.2 分别命名和存放

建议路径：

```text
D:\VM\k8s-master
D:\VM\k8s-node1
D:\VM\k8s-node2
```

### 8.3 首次启动时选择

如果 VMware 问你：

```text
Did you move or copy this virtual machine?
```

请选择：

```text
I copied it
```

这样 VMware 会帮你生成新的虚拟硬件标识，更适合克隆后的独立虚拟机。

## 9. 调整三台机器资源

分别关机状态下修改虚拟机配置。

### 9.1 master

- CPU：`2-4 vCPU`
- Memory：`6GB`
- Disk：`60GB`
- Network：`NAT`

### 9.2 worker

`k8s-node1` 和 `k8s-node2`：

- CPU：`2 vCPU`
- Memory：`4GB`
- Disk：`40GB` 以上即可
- Network：`NAT`

说明：

- 如果模板机原始磁盘就是 `60GB`，worker 直接用也没问题
- 学习环境里，磁盘大一点不是坏事

## 10. 第一次启动三台克隆机后要做什么

这一步很关键。克隆机虽然系统能启动，但还不能直接拿去做 K8s 节点。

你接下来要做的是：

1. 分别启动三台机器
2. 给每台机器设置自己的主机名
3. 后续再配置静态 IP
4. 确认每台机器的网卡和系统标识是唯一的

### 10.1 先只检查，不急着装 K8s

每台机器启动后先登录，执行：

```bash
hostnamectl
ip addr
ip link
sudo cat /sys/class/dmi/id/product_uuid
```

这一步只是为了确认：

- 系统能正常启动
- 网卡正常
- 网络能拿到地址
- 每台机器不是完全重复标识

### 10.2 修改主机名

后面正式配置时，你会分别改成：

```bash
sudo hostnamectl set-hostname k8s-master
sudo hostnamectl set-hostname k8s-node1
sudo hostnamectl set-hostname k8s-node2
```

这里你先知道有这一步即可，具体可以直接跟着后续文档做。

## 11. 做完本文后，下一步怎么走

做完这篇文档后，你应该已经有：

- 一台安装好的 Ubuntu 模板机
- 三台可启动的 Ubuntu 克隆机
- 三台机器都挂在 VMware 的 `NAT` 网络上

接下来按下面顺序继续：

1. 先看 [02-Ubuntu静态IP配置手册.md](/D:/Learn/worspace/k8s/learn01/k8s/docs/01-环境搭建（本地虚拟机模式）/02-Ubuntu静态IP配置手册.md)
2. 然后看 [01-VMware+kubeadm-三节点集群搭建方案.md](/D:/Learn/worspace/k8s/learn01/k8s/docs/01-环境搭建（本地虚拟机模式）/01-VMware+kubeadm-三节点集群搭建方案.md)
3. 实际执行时配合 [03-按节点执行命令清单.md](/D:/Learn/worspace/k8s/learn01/k8s/docs/01-环境搭建（本地虚拟机模式）/03-按节点执行命令清单.md)
4. 出问题时查 [04-安装过程排错手册.md](/D:/Learn/worspace/k8s/learn01/k8s/docs/01-环境搭建（本地虚拟机模式）/04-安装过程排错手册.md)

## 12. 最容易踩的坑

### 12.1 用了 Ubuntu Desktop

不是不能用，但没必要。学习 K8s 更建议 `Ubuntu Server`，更轻、更接近服务器环境。

### 12.2 一开始就桥接

桥接不是高级，只是更容易引入额外网络变量。学习环境先用 `NAT`。

### 12.3 没装 OpenSSH

后面频繁进 VMware 控制台敲命令会很累，SSH 会省很多事。

### 12.4 直接复制文件夹，不走克隆流程

这样很容易把机器标识复制乱，后面 K8s 节点识别容易出问题。尽量用 VMware 自带 `Clone`。

### 12.5 三台机器都从零装一遍

不是不行，但浪费时间，而且更容易出现配置不一致。模板机再克隆是更稳的做法。

### 12.6 把 VMware 网卡未连接误判成 Ubuntu 安装失败

如果你在系统里看到：

```bash
ens33 ... state DOWN ... NO-CARRIER
```

优先排查：

- VMware 网卡是否勾选 `Connected`
- VMware 网卡是否勾选 `Connect at power on`
- 网络类型是否是 `NAT`
- `VMnet8` 的 NAT 和 DHCP 是否正常

这类问题大多数不是系统装坏了，而是虚拟网卡没真正连上。

### 12.7 误以为 netplan 一定叫 00-installer-config.yaml

Ubuntu Server 22.04 很常见的情况是只有：

```bash
/etc/netplan/50-cloud-init.yaml
```

所以你应当先执行：

```bash
ls /etc/netplan
```

再决定改哪个文件，不要先入为主地去找 `00-installer-config.yaml`。

## 13. 一句话结论

你现在的最优路径不是“马上装 K8s”，而是先按这篇文档把三台 `Ubuntu Server` 虚拟机稳定建出来。只要这一步做好了，后面的 `静态 IP`、`containerd`、`kubeadm` 就会顺很多。
