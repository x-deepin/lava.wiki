## 设备管理 ##

### 一、测试流程简介 ###

在有 serial 控制前采用 x86_skip_ipxe 方式引导。这里介绍的是 x86_skip_ipxe 方式的启动流程：

1、加载目标设备配置。配置文件在 /etc/lava-dispatcher/devices/ 内有对 hostname、IP 地址、连接命令（目前为 telnet）、开机关机命令、连接成功的标识、DNS 服务器等的设置。

2、Lava dispatcher 下载 内核、ramfs、nfsrootfs，解压 nfsrootfs，并将 iPXE 启动过程写入 /var/lib/tftpboot/<ip_address>/stage2.ipxe

3、将 /usr/local/bin/busybox_lava 复制到目标 nfsrootfs 的/bin 目录，在目标 nfsrootfs 写入一个 /etc/systemd/system/lava-telnetd.service 用以在 12345 端口启动 telnetd，并设置为开机启动。这里的 busybox_lava 需要是一个静态编译的含 telnetd 工具的 busybox。

4、设置目标 nfsrootfs 的 DNS 服务器（覆盖 /etc/resolv.conf）

5、调用开机命令启动目标机器（并检测如果之前处于开机状态，先关机）

6、目标机器启动时通过 PXE chainload 进 iPXE，并执行之前写入的脚本引导进系统

7、连接到目标机器，待前边设置的连接成功的标识出现则认为启动成功。先运行一系列自带的基础测试。

8、根据 Job 定义依次执行 lava_test_shell

9、返回结果到 bundle stream


### 二、设备配置和主要名词解释 ###

* Job: 一次单独的测试任务，针对一台机器，运行一组测试并报告结果。
* Device Type: 用以区分 Lava 语义上的设备类型。目前我们用同一种方式启动的设备均用 x86_skip_ipxe。
* Hostname: 主机名。需要与 /etc/lava-dispatcher/devices/ 内的主机名对应，和 DHCP 中的设置无关。
* Tag: 用于标记测试设备的特征，用以寻找特定的设备运行 Job。可以考虑如下方案：
 * 测试类别，如 ethernet、wireless、video 等
 * 设备、驱动类别，如 video_nvidia、video_catalyst、wireless_b43 等
* iPXE Stage1: iPXE 核心，由 dnsmasq 通过 DHCP 下发。Stage1 文件 undionly.kpxe 是从 iPXE 源码编译得到。今后如需使用 Serial 连接，这个核心需要重编译以添加 Serial 支持（iPXE 官网有指导）
* iPXE Stage2: iPXE 启动后再次 DHCP 时得到的脚本，由 Lava 写入（参见前方测试流程简介）并由 dnsmasq 下发。每台机器每次 Job 所对应的 Stage2 脚本均不同，访问路径中以 IP 地址区分以避免冲突。


## 任务触发 ##

jenkins-lava-bridge 中涉及的流程：

1、lava-jenkins-bridge 将 Change List 按 auto 规则(lava-jenkins-bridge/jobs/*.auto)提取出 Jobs 模板和需要运行的 Tags 列表。

2、根据取出的 Tags 找到所有 Lava Devices 作为 Targets。

3、按照每个 Target 合并 Jobs 模板。

4、将所有生成的 Jobs 分别发送给 Lava。

5、待测试完成后仅当所有 Jobs 均成功时返回成功，否则认为测试失败。