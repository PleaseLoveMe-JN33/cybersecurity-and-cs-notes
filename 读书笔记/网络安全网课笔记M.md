# 网络安全网课笔记M2024

## 第一章   渗透测试

### 1.1   什么是渗透测试

渗透测试是经过授权的安全人员，模拟真实攻击者可能采用的攻击方式，对目标系统、网络或应用程序进行安全测试，以发现安全漏洞、验证漏洞是否能够被利用，并评估这些漏洞可能造成的实际影响

### 1.2   渗透测试的分类

**黑盒测试**

假定渗透测试人员对目标网络的内部结构和所使用的程序完全不了解，从网络外部对其网络安全进行评估

**白盒测试**

渗透测试人员必须事先清楚的知道被测试环境的内部结构和技术细节

**灰盒测试**

渗透测试人员只能了解部分目标网络的信息，但不会掌握网络内部工作原理和限制信息

### 1.3   渗透测试的流程

**前期交互阶段**

渗透测试团队与客户组织进行交互讨论，最重要的是确定渗透测试的范围、目标、限制条件以及服务合同细节

**情报收集阶段**

根据确定的渗透测试目标以及范围，使用各种手段尽可能的收集与测试目标相关的信息

**威胁建模阶段**

在搜集到充分的情报信息之后，针对获取的信息进行威胁建模（ThreatModeling）与攻击规划

**漏洞分析阶段**

在确定出最可行的攻击通道之后，考虑该如何取得目标系统的访问控制权

**渗透攻击阶段**

利用所找出的目标系统安全漏洞，来真正入侵系统当中，获得访问控制权

在黑盒测试中，渗透测试者还需要考虑对目标系统检测机制的逃逸，从而避免造成目标组织安全响应团队的警觉和发现

**后渗透攻击阶段**

在成功进入目标组织的系统后，渗透测试人员需要进一步了解组织的业务情况、安全防护措施和重要资产然后根据实际情况，寻找组织内部最有价值、最需要保护的信息和系统

接下来，测试人员需要分析：如果攻击者控制了这些重要资产，可能会对组织造成什么影响？能否进一步扩大权限或访问其他重要系统？

最终，找出**能够对组织业务造成最大影响的攻击路径**，并将发现的问题和风险记录下来，帮助组织完善安全防护

**报告阶段**

完成测试后，渗透测试人员需要整理整个测试过程中发现的问题，将这些内容整理成一份渗透测试报告，交给客户

### 1.4   网站结构的三个组成部分

- 网站域名

网站在互联网上的名称，用于定位和访问网站；需要易记，并尽量与网站内容相关

- 网站空间

存放网站运行所需资源的空间；主要包括网站文件、页面、图片、文档和数据库等；可以独立部署，也可以与其他网站共享服务器资源

- 网站源代码

构成网站的原始程序代码；由 HTML、CSS、JavaScript、后端代码等组成；经浏览器或服务器处理后，呈现网站功能和页面

### 1.5   网页的组成部分

网页主要由**网页源代码**和**静态资源文件**组成

- 网页源代码

构成网页结构、样式和交互功能的程序代码，主要包括：

HTML：定义网页的结构和内容

CSS：控制网页的样式和外观

JavaScript（JS）：实现网页的动态效果和交互功能

- 静态资源文件

网站运行和页面展示所需的文件，常见包括：

图片：PNG、JPG、GIF 等

CSS 文件：样式表

JS 文件：JavaScript 脚本

其他资源：字体、图标等

### 1.6   Web站点架构

一个传统 WEB 站点通常由以下五部分组成：

| 组成         | 作用                                   | 常见产品                  |
| ------------ | -------------------------------------- | ------------------------- |
| 操作系统     | 提供基础运行环境                       | Windows Server、Linux     |
| Web 服务器   | 接收 HTTP 请求，处理静态资源、转发请求 | IIS、Apache、Nginx        |
| 应用运行环境 | 运行网站程序                           | PHP、ASP.NET、Java        |
| 中间件       | 提供应用运行和请求处理能力             | Tomcat                    |
| 数据库       | 存储网站业务数据                       | MySQL、SQL Server、Oracle |

> 应用运行环境：负责让程序能够运行
>
> 例如：
>
> - PHP 程序需要 PHP 解释器及相应运行环境
> - Java 程序需要 JVM（Java 虚拟机）等运行环境
> - ASP.NET 程序需要相应的 .NET 运行环境及托管组件
>
> 中间件：负责承载、协调或处理应用
>
> 例如 Tomcat：
>
> - 接收 HTTP 请求
> - 管理 Java Web 应用
> - 创建和管理 Servlet
> - 将请求交给对应的业务程序处理
> - 将处理结果返回给客户端
>
> 因此，Tomcat 不只是提供运行条件，还承担了 Web 应用的承载和请求处理工作

常见 WEB 站点架构：

| 操作系统        | Web 服务器    | 应用环境          | 数据库            |
| --------------- | ------------- | ----------------- | ----------------- |
| Windows Server  | IIS           | ASP、ASP.NET、PHP | SQL Server、MySQL |
| Windows / Linux | Apache、Nginx | PHP               | MySQL             |
| Windows / Linux | Tomcat        | Java              | MySQL、Oracle     |

**注意几个容易混淆的知识点**

- IIS：微软的 Web 服务器，主要用于 Windows
- Apache / Nginx：常见 Web 服务器，也经常承担反向代理功能
- Tomcat：Java Servlet 容器，负责运行 Java Web 应用，不应简单等同于 Nginx
- PHP：服务器端脚本语言，需要相应运行环境
- SQLite：嵌入式数据库，通常不需要独立运行数据库服务，不能简单等同于 MySQL

**什么是站点集成环境 ？**

传统手工搭建 WEB 环境，需要分别安装、配置和维护操作系统、Web 服务器、运行环境及数据库，过程比较繁琐，因此，可以使用**服务器管理面板**，简化环境安装、网站部署和日常管理

常见工具：

- 宝塔面板（BT Panel）
- ZkeysPHP
- 护卫神主机大师

例如，宝塔支持通过软件商店安装 Nginx、Apache、MySQL、PHP，也支持 LNMP、LAMP 等环境部署

**安全学习重点**

从网络安全角度，**了解 WEB 架构主要是为了能够识别目标站点的技术栈**

例如：

- 操作系统：Windows Server 还是 Linux？
- Web 服务器：IIS、Apache 还是 Nginx？
- 应用环境：PHP、Java 还是 ASP.NET？
- 数据库：MySQL、SQL Server 还是 Oracle？

这些信息有助于后续进行漏洞分析、攻击面识别和安全测试

**额外补充：** 使用集成面板虽然能简化部署，但不代表环境天然安全。仍需关注组件版本、默认配置、管理面板暴露、弱口令、权限隔离和安全更新

### 1.7   常见的SQL语法

SQL 是数据库查询和操作语言。不同数据库的基本语法相似，但部分命令和函数存在差异

**连接数据库**

```
mysql -h 127.0.0.1 -u root -p
```

参数说明：

| 参数 | 含义                 |
| ---- | -------------------- |
| `-h` | 指定数据库服务器地址 |
| `-u` | 指定登录用户名       |
| `-p` | 提示输入密码         |

**常见数据库操作**

| 操作         | SQL 语句                               | 作用                     |
| ------------ | -------------------------------------- | ------------------------ |
| 选择数据库   | `USE database_name;`                   | 切换数据库               |
| 查看数据表   | `SHOW TABLES;`                         | 查看当前数据库中的表     |
| 查询全部数据 | `SELECT * FROM table_name;`            | 查询表中所有列、所有记录 |
| 条件查询     | `SELECT * FROM table_name WHERE id=1;` | 查询符合条件的记录       |

**查询数据库信息**

```
SELECT VERSION(), DATABASE(), USER(), @@version_compile_os;
```

| 函数 / 变量            | 作用                               |
| ---------------------- | ---------------------------------- |
| `VERSION()`            | 查看 MySQL 版本                    |
| `DATABASE()`           | 查看当前选中的数据库               |
| `USER()`               | 查看当前连接使用的用户名及来源主机 |
| `@@version_compile_os` | 查看 MySQL 编译时对应的操作系统    |

**UNION 联合查询**

作用： 将两个或多个 SELECT 查询的结果合并

```
SELECT column1, column2 FROM table1
UNION
SELECT column1, column2 FROM table2;
```

必须满足两个条件：

1. 每个 SELECT 查询的列数必须相同
2. 对应位置的列的数据类型必须兼容

另外：

- `UNION`：合并结果，并去除重复记录
- `UNION ALL`：合并结果，保留重复记录。

示例：

将两个表中对应的查询结果合并

```
SELECT id, username, email
FROM users
WHERE id=1

UNION

SELECT id, username, email
FROM admin;
```

**网络安全学习重点**

在 Web 安全和 SQL 注入学习中，建议重点掌握：

| 知识点       | 学习目的                           |
| ------------ | ---------------------------------- |
| `SELECT`     | 理解数据查询                       |
| `WHERE`      | 理解条件过滤                       |
| `UNION`      | 理解联合查询                       |
| `ORDER BY`   | 理解结果排序，也常用于了解查询列数 |
| `LIMIT`      | 限制查询结果数量                   |
| `VERSION()`  | 了解数据库版本信息                 |
| `DATABASE()` | 了解当前数据库                     |
| `USER()`     | 了解当前连接身份                   |

**额外提醒：** SQL 是通用查询语言，但 `SHOW TABLES`、`@@version_compile_os` 等属于 MySQL 特有语法或变量，并非所有数据库都支持

## 第二章   vmware虚拟机三种网卡模式

### 2.1   什么是VMware 虚拟网络 ？

VMware Workstation 为虚拟机提供了虚拟网络功能，使虚拟机能够与物理主机、其他虚拟机以及外部网络进行通信。

在 VMware 中，虚拟机的网络通信主要依靠以下组件实现：

| 组件             | 英文名称                 | 作用                               |
| ---------------- | ------------------------ | ---------------------------------- |
| 虚拟网卡         | Virtual Network Adapter  | 为虚拟机提供网络连接接口           |
| 虚拟交换机       | Virtual Switch           | 连接虚拟机、虚拟网卡及其他网络组件 |
| 物理网卡         | Physical Network Adapter | 连接物理主机与真实网络             |
| 虚拟 DHCP 服务器 | Virtual DHCP Server      | 为虚拟网络中的设备自动分配 IP 地址 |
| NAT 设备         | NAT Device               | 实现虚拟机与外部网络之间的地址转换 |

**关键概念**

- 物理机（Host）

指运行 VMware Workstation 的真实计算机，例如我们日常使用的 Windows 电脑

- 虚拟机（Guest）

指通过 VMware 创建的虚拟计算机，例如安装在 VMware 中的 Kali Linux、Windows 或 Ubuntu

- 虚拟网卡

虚拟机内部模拟出来的网络接口，作用类似于真实计算机上的网卡

- 虚拟交换机

VMware 创建的软件交换设备，作用类似于物理交换机，负责连接同一个虚拟网络中的设备

> 可以把虚拟交换机理解为 VMware 在软件层面创建的一台交换机。连接到同一虚拟交换机的设备，可以在满足 IP 配置和防火墙等条件时进行网络通信

**VMware 默认创建的三个虚拟网络**

打开 VMware Workstation：

```
编辑 → 虚拟网络编辑器（Virtual Network Editor）
```

可以看到 VMware 默认使用的三个虚拟网络：

| 虚拟网络 | 网络模式                | 主要作用                         |
| -------- | ----------------------- | -------------------------------- |
| VMnet0   | Bridged（桥接模式）     | 连接物理网络                     |
| VMnet1   | Host-Only（仅主机模式） | 创建主机内部的隔离网络           |
| VMnet8   | NAT（网络地址转换模式） | 让虚拟机通过物理主机访问外部网络 |

需要注意：

- VMnet0 默认用于桥接网络，通过虚拟桥接机制连接物理网卡
- VMnet1 默认用于仅主机网络
- VMnet8 默认用于 NAT 网络

在 Windows 主机的网络连接列表中，通常还可以看到两块 VMware 创建的虚拟网卡：

- VMware Network Adapter VMnet1
- VMware Network Adapter VMnet8

它们分别用于让物理主机接入 VMnet1 和 VMnet8 网络

### 2.2   Bridged（桥接模式）

#### 2.2.1   什么是桥接模式 ？

桥接模式（Bridged）可以让虚拟机直接接入物理主机所连接的真实网络，在桥接模式下，虚拟机相当于局域网中的一台独立计算机，拥有自己的 MAC 地址和 IP 地址，虚拟机可以与局域网中的其他设备通信，也可以通过局域网的网关访问互联网

网络拓扑：

```
				 Internet
                      |
                 路由器 / 网关
                      |
                  物理交换机
                      |
               物理主机的物理网卡
                      |
                 VMware 桥接
                      |
                   VMnet0
                      |
               虚拟机的虚拟网卡
                      |
                    虚拟机
```

注意：以上是逻辑结构示意图，实际桥接过程由 VMware 的虚拟桥接组件实现

#### 2.2.2   桥接的IP地址如何获取 ？

假设你的家庭局域网配置如下

物理主机：

```
IP 地址：192.168.1.100
子网掩码：255.255.255.0
默认网关：192.168.1.1
```

虚拟机：

```
IP 地址：192.168.1.101
子网掩码：255.255.255.0
默认网关：192.168.1.1
```

此时，物理主机和虚拟机处于同一个 IP 子网中，虚拟机与物理主机可以像局域网中的两台独立计算机一样进行通信，**在桥接模式下，虚拟机通常通过 DHCP 自动获取 IP 地址**

这里有一个重要知识点，**桥接模式下，虚拟机通常从真实局域网中的 DHCP 服务器获取 IP 地址，而不是从 VMware 的 DHCP 服务器获取**

```
虚拟机
   |
VMnet0
   |
物理网卡
   |
家庭路由器
   |
路由器 DHCP 服务
   |
分配 IP 地址
```

因此，虚拟机获取的 IP 地址通常与物理主机处于同一个局域网网段。当然，也可以在虚拟机内部手动配置 IP 地址，但必须保证地址与真实网络环境匹配，并且避免 IP 地址冲突

#### 2.2.3   桥接模式的特点

1. 虚拟机拥有独立的 MAC 地址和 IP 地址
2. 虚拟机可以直接接入物理主机所连接的局域网
3. 虚拟机可以访问局域网中的其他设备
4. 虚拟机可以通过局域网网关访问互联网
5. 局域网中的其他设备也可以主动访问虚拟机，具体取决于防火墙和网络策略

**什么时候使用桥接模式 ？**

适用场景：

- 家庭网络中，希望虚拟机像真实计算机一样上网
- 局域网有可用 IP 地址
- 需要让其他局域网设备直接访问虚拟机
- 需要模拟真实局域网中的独立计算机

例如：

你在 Windows 主机中安装了一台 Linux 虚拟机，希望局域网内另一台电脑能够直接通过 SSH 连接这台 Linux 虚拟机，此时可以考虑使用桥接模式

**注意：自动桥接与手动桥接**

如果物理主机存在多个网络适配器，例如：

- 有线网卡
- 无线网卡
- VPN 虚拟网卡
- 其他虚拟网卡

使用自动桥接时，可能无法连接到你期望的网络；因此，在网络适配器较多的环境中，建议手动选择正确的物理网卡

### 2.3   NAT（网络地址转换模式）

#### 2.3.1   什么是NAT

NAT 是 Network Address Translation 的缩写，中文称为网络地址转换；NAT 模式的主要作用是，让虚拟机使用一个独立的私有网络，通过物理主机进行网络地址转换，从而访问外部网络；这种模式适合局域网 IP 地址资源有限，或者**不希望虚拟机直接暴露在真实局域网中的情况**；在 VMware 中，默认使用 VMnet8 实现 NAT 网络

#### 2.3.2   NAT的网络结构

```
				Internet
                     |
                路由器 / 网关
                     |
                 物理主机网卡
                     |
                  NAT 设备
                     |
                   VMnet8
                     |
               虚拟机的虚拟网卡
                     |
                   虚拟机
```

物理主机还可以通过自己的 VMware Network Adapter VMnet8 虚拟网卡，与 VMnet8 中的虚拟机通信

#### 2.3.3   NAT如何分配IP地址 ？

假设物理主机所在的真实局域网为：

```
物理主机 IP：192.168.1.100
```

VMware 的 NAT 网络可以使用另一个独立网段：

```
虚拟机 IP：192.168.159.128
子网掩码：255.255.255.0
默认网关：192.168.159.2
```

这里的 IP 地址仅为示例，实际地址以虚拟网络编辑器中的配置为准，NAT 网络通常由**VMware DHCP 服务自动为虚拟机分配 IP 地址**

此时：

- 物理主机使用真实局域网的 IP
- 虚拟机使用 VMware NAT 网络中的私有 IP
- 虚拟机通过 NAT 网关访问外部网络

#### 2.3.4   NAT的工作原理

例如：虚拟机需要访问某个互联网网站

1. 虚拟机向外部网站发送请求
2. 请求经过 VMnet8，交给 VMware NAT 设备
3. NAT 设备进行地址转换，通过物理主机的网络连接向外部网络发送请求
4. 外部网站返回响应数据
5. NAT 设备根据连接状态，将响应数据转发给对应的虚拟机

这就是 NAT 地址转换的基本过程；从外部网络来看，虚拟机向外发起的连接通常表现为物理主机的上游网络地址，而不是虚拟机自己的 VMnet8 私有 IP，如果物理主机通过路由器接入互联网，那么互联网网站通常看到的还是路由器出口的公网 IP

#### 2.3.5   为什么 NAT 适合 IP 地址资源有限的环境 ？

假设公司局域网只允许物理主机使用一个 IP 地址，不方便为每一台虚拟机额外分配局域网 IP

那么可以使用 NAT 模式：

```
公司局域网
     |
物理主机：192.168.1.100
     |
 VMware NAT
     |
  VMnet8
   /   \
 虚拟机A 虚拟机B
```

两台虚拟机可以拥有各自的私有 IP 地址，并通过物理主机访问外部网络；这样就不需要让每台虚拟机都单独占用公司局域网中的 IP 地址

#### 2.3.6   NAT 端口转发

默认情况下，外部网络不能主动访问 NAT 网络中的虚拟机

但是，可以通过端口转发（Port Forwarding）实现指定端口的访问

例如：

虚拟机中运行了一个 Web 服务

```
虚拟机 IP：192.168.159.128
Web 服务端口：80
```

设置端口转发

```
物理主机端口：8088
虚拟机 IP：192.168.159.128
虚拟机端口：80
```

访问

```
http://物理主机IP:8088
```

即可通过物理主机的 8088 端口访问虚拟机内部的 80 端口服务

注意：如果希望其他局域网设备访问，还需要考虑物理主机防火墙和局域网访问策略

### 2.4   Host-Only（仅主机模式）

#### 2.4.1   什么是Host-Only模式 ？

Host-Only 是仅主机网络模式；它会在物理主机内部创建一个独立的虚拟网络，使物理主机和虚拟机能够进行通信；默认情况下，该网络不会通过 VMware 自动连接到外部网络；在 VMware 中，默认使用 VMnet1 实现 Host-Only 网络

特点：

1. 虚拟机和物理主机可以通信
2. 同一个 Host-Only 网络中的虚拟机可以互相通信
3. 虚拟机与真实局域网默认隔离
4. 默认情况下不能直接访问互联网
5. 可以通过额外配置路由、NAT 等方式实现外部网络访问

**什么时候使用 Host-Only ？**

适用场景：

- 网络安全实验环境
- 搭建靶场
- 学习 Linux 服务器管理
- 测试不同虚拟机之间的通信
- 希望虚拟机与真实局域网隔离

例如：你想在 Windows 主机上运行 Kali Linux，并在另一台虚拟机中部署一台漏洞靶机，可以将两台虚拟机都设置为 Host-Only，这样就能在相对隔离的环境中进行网络通信和安全实验

### 2.5   Custom（自定义网络）

除了 VMware 默认创建的 VMnet0、VMnet1 和 VMnet8，我们还可以通过虚拟网络编辑器创建其他虚拟网络

例如：

```
VMnet2
VMnet3
VMnet4
VMnet5
```

自定义网络并不是一种独立于桥接、NAT、仅主机之外的新网络机制，它主要是让我们能够为虚拟机指定一个已经创建并配置好的虚拟网络

例如：

- VMnet2 配置为桥接网络
- VMnet3 配置为仅主机网络
- VMnet4 配置为另一个隔离的仅主机网络

具体行为取决于虚拟网络编辑器中的配置

### 2.6   LAN Segment（LAN 区段）

LAN Segment 是 VMware 提供的一种独立虚拟局域网功能；它可以让多台虚拟机加入同一个命名的 LAN 区段，实现虚拟机之间的网络通信。它主要用于多层级网络测试、网络性能分析以及需要隔离虚拟机的实验环境

**VMware 不会为 LAN Segment 提供内置 DHCP 服务**

因此，需要采用以下两种方法之一：

1. 在虚拟机内部手动配置静态 IP 地址
2. 在 LAN 区段内部自行部署 DHCP 服务器，为其他虚拟机分配 IP 地址

**LAN 区段的特点**

1. 同一个 LAN 区段中的虚拟机可以相互通信
2. 不同 LAN 区段默认隔离
3. 默认不能直接与物理主机通信
4. 不会自动连接互联网
5. VMware 不提供该网络的内置 DHCP 服务
6. 可以通过自行部署 DHCP 服务器完成 IP 地址分配

**什么时候使用 LAN 区段 ？**

例如，你想模拟一个完全独立的企业内部网络：

- 一台虚拟机作为 Web 服务器
- 一台虚拟机作为数据库服务器
- 一台虚拟机作为攻击测试机

你希望这些虚拟机之间能够通信，但不希望实验网络直接接入物理主机的真实网络；这时可以使用 LAN Segment

### 2.7   同一个网段就一定能够互相访问吗 ？

不一定，两台设备即使处于同一个 IP 子网，也可能因为以下原因无法通信：

- Windows 防火墙阻止连接
- Linux 防火墙阻止连接
- 路由器开启了客户端隔离
- 网络设备之间存在 VLAN 隔离
- 目标设备没有启动相应服务
- IP 地址存在冲突

**同一个网段通常意味着具备直接通信的网络条件，但并不代表一定能够成功通信**

### 2.8   网络安全实验中的应用

#### 2.8.1   Kali Linux 访问互联网

需求：

- Kali Linux 能够访问互联网
- 可以下载软件包
- 不要求其他局域网设备主动访问 Kali

推荐：

```
NAT 模式
```

原因：虚拟机通过物理主机的网络连接访问互联网，不需要额外占用真实局域网中的 IP 地址

#### 2.8.2   Kali Linux 与漏洞靶机通信

需求：

- Kali Linux 作为攻击测试机
- 另一台虚拟机作为漏洞靶机
- 两台机器可以互相通信
- 实验流量与真实局域网隔离

推荐：

```
Kali Linux
    |
  VMnet1
    |
Host-Only 网络
    |
   靶机
```

也可以采用 LAN Segment 构建更加独立的实验环境

#### 2.8.3   Kali Linux 需要上网，同时攻击隔离靶机

这种情况可以给 Kali Linux 配置两块虚拟网卡：

```
             Kali Linux
             /        \
            /          \
         网卡1          网卡2
          NAT         Host-Only
           |              |
        VMnet8          VMnet1
           |              |
        Internet       漏洞靶机
```

这样：

- 网卡1负责访问互联网
- 网卡2负责与隔离靶机通信
- 漏洞靶机只连接 Host-Only 网络

需要注意路由配置，避免 Kali 的双网卡配置导致意外流量转发

> 网络安全实验中，不建议将存在漏洞的靶机直接桥接到真实家庭网络或公司网络，避免实验流量影响真实设备

## 第三章   windows常用配置和命令学习

### 3.1   常用配置

#### 3.1.1   设置密码安全策略

使用快捷进 win+r ，输入命令 secpol.msc  打开本地安全策略 

安全设置-> 账号策略->密码策略->密码必须符合复杂性要求 ->设置已禁用 即可设置简单的密码

![xxx](../images/shadow/1.png)

#### 3.1.2   关闭防火墙

在本地测试中需要关闭防火墙，因为在虚拟机中会用到很多开放很多的端口，如果防火墙没有关闭会对开放的端口进行拦截，就会出现无法访问

1. 入口：打开“网络和共享中心”，点击左下角“Windows 防火墙”
2. 提示：点击左侧“启用或关闭 Windows 防火墙”
3. 设置：在“专用网络”和“公用网络”下，勾选“关闭 Windows 防火墙”
4. 保存：点击“确定”生效

#### 3.1.3   关闭睡眠模式

虚拟机默认不操作十分钟就进入睡眠模式需要重新输入密码 这样是很不方便的，一般把这个模式关闭

在 win+r 输入命令 control ，点击硬件，点击更改计算机睡眠时间，设置从不

### 3.2   win系统命令

在 win+r 输入命令 cmd

#### 3.2.1   net相关命令：用户账户管理

`net` 是 Windows 系统自带的命令行工具，用于管理和查看 Windows 系统中的网络及相关系统资源

- 查看当前 Windows 计算机上的本地用户账户列表

```
net users
```

- 查看某个用户的详细信息

```
net user 用户名
```

- 通过 WMI 查询 Windows 系统中的用户账户对象

传统 Windows PowerShell 5.1和PowerShell 7不一样，推荐更现代的

```
Get-CimInstance -ClassName Win32_UserAccount |
Select-Object Name, Domain, LocalAccount, Disabled
```

字段说明：

| 字段         | 含义                   |
| ------------ | ---------------------- |
| Name         | 用户账户名称           |
| Domain       | 用户账户所属计算机或域 |
| LocalAccount | 是否为本地账户         |
| Disabled     | 账户是否被禁用         |

> Windows Server 2016、2019、2022、2025默认内置PowerShell 5.1

- 添加用户

```
net user 用户名 密码 /add
```

更推荐的密码输入方式：`net user 用户名 * /add`

- 激活，启用指定的用户账户

```
net user 用户名 /active:yes
```

- 禁用

```
net user 用户名 /active:no
```

- 修改用户密码

```
net user 用户名 密码
```

更推荐：`net user 用户名 *`

#### 3.2.2   net相关命令：用户组管理

用户组（User Group）是 Windows 用来集中管理用户权限的一种机制

- 查看当前计算机中的本地用户组

```
net localgroup
```

- 查看本地 Administrators 组中的成员

```
net localgroup Administrators
```

- 将用户加入本地 Administrators 组

```
net localgroup Administrators 用户名 /add
```

- 将用户加入 Remote Desktop Users（远程桌面用户）组

这样可以使该用户具备通过远程桌面登录本机的组成员资格

```
net localgroup "Remote Desktop Users" 用户名 /add
```

#### 3.2.3   net相关命令：本地密码策略

- 查看本地 Windows 账户策略

通常可以查看，密码最短/长使用期限；密码最小长度；密码历史记录长度；账户锁定相关策略

```
net accounts
```

在域环境中，可以使用`net accounts /domain`查看域账户策略，本地账户策略和域账户策略不是同一个概念，尤其在企业环境中需要注意这一点

#### 3.2.4   net相关命令：网络会话管理

- 查看其他计算机通过网络连接到本机所建立的 SMB 会话

```
net session
```

例如，局域网中的另一台计算机访问本机共享文件夹时，可能会在这里显示对应的连接信息

常见显示信息包括：客户端计算机名称；用户名；会话建立时间；空闲时间；打开文件数量

如果想查看当前登录 Windows 的交互式用户，可以使用`query user`

- 查看当前计算机建立的网络连接，包括映射的网络驱动器和部分 SMB 共享连接

```
net use
```

| 命令          | 主要作用                   | 观察方向   |
| ------------- | -------------------------- | ---------- |
| `net session` | 查看连接到本机的 SMB 会话  | 别人连接我 |
| `net use`     | 查看本机建立的网络共享连接 | 我连接别人 |

net session（谁通过 SMB 连接了我）

net use（我通过 SMB 连接了谁）

#### 3.2.5   IPC$ 与 Windows 默认共享

`IPC$` 是 Windows 默认管理共享之一，是 Inter-Process Communication 的缩写，中文为进程间通信。IPC$ 主要用于支持网络上的进程间通信，例如通过 SMB 协议访问命名管道等资源，它是一种特殊的隐藏共享，不是普通的磁盘目录

常见的 Windows 默认管理共享包括：

| 共享名称 | 作用                         |
| -------- | ---------------------------- |
| C$       | C 盘的默认管理共享           |
| D$       | D 盘的默认管理共享           |
| ADMIN$   | Windows 系统目录的管理共享   |
| IPC$     | 用于网络进程间通信的特殊共享 |

注意：这些默认共享是否存在、是否可访问，还取决于 Windows 版本、系统配置和安全策略

- 尝试使用指定账户与本机 IPC$ 共享建立 SMB 连接

```
net use \\127.0.0.1\ipc$ * /user:"COMPUTERNAME\Administrator"
```

其中：

| 参数          | 含义             |
| ------------- | ---------------- |
| `net use`     | 管理网络共享连接 |
| `\\127.0.0.1` | 本机的回环地址   |
| `\ipc$`       | 指定 IPC$ 共享   |
| `*`           | 交互式输入密码   |
| `/user:`      | 指定登录账户     |

`COMPUTERNAME` 需要替换为真实的计算机名称，如果使用域账户，则应采用相应的 `域名\用户名` 格式

- 尝试连接本机 C$ 管理共享

```
net use \\127.0.0.1\c$ * /user:"COMPUTERNAME\Administrator"
```

- 删除本机到指定 IPC$ 共享的网络连接

```
net use \\127.0.0.1\ipc$ /delete
```

- 删除当前用户会话中建立的网络连接(全部)

```
net use * /delete
```

#### 3.2.6   实操练习

在自己的 Windows 虚拟机中完成下面几个小任务：

1. 查看当前本地用户和用户组
2. 查看 Administrator 组成员
3. 创建一个普通测试账户
4. 查看该账户所属的用户组
5. 将测试账户加入 Administrators 组，再将其移除
6. 使用 `net accounts` 查看密码策略
7. 分别执行 `net session` 和 `net use`，观察输出区别。

#### 3.2.7   信息收集常用命令：用户身份与权限信息

- 查看当前用户

查看当前进程所属的用户身份

```
whoami
```

查看当前用户名称及 SID（安全标识符）

```
/user
```

- 查看当前访问令牌中包含的安全特权，重点关注特权名称及其状态（Enabled / Disabled）

```
whoami /priv
```

- 查看当前用户所属的用户组及组 SID

```
whoami /groups
```

- 查看当前计算机上的登录会话（包括用户名、会话名称、会话 ID、登录状态和空闲时间等）

两条命令功能相同

```
query user
quser
```

#### 3.2.8   信息收集常用命令：系统与进程信息

- 查看系统版本及基本信息（操作系统名称、版本、系统类型、安装时间、启动时间、硬件信息及已列出的修补程序（Hotfix）等）

```
systeminfo
```

如果要专门查看已安装的更新记录，可以在 PowerShell 中执行

```
Get-HotFix
```

- 查看当前运行的进程

```
tasklist
```

- 显示进程关联的服务

```
tasklist /svc
```

- 查看进程的详细信息

```
tasklist /v

```

使用 CSV 格式输出：`tasklist /v /fo csv`，适合保存结果或进行后续数据处理

#### 3.2.9   信息收集常用命令：网络信息收集

- 查看 IP 地址及 DNS 信息

```
ipconfig /all
```

重点关注：IP 地址、子网掩码、默认网关、DNS 服务器、MAC 地址（物理地址）、DHCP 配置信息

- 查看网络连接与监听端口

```
netstat -ano
```

参数含义：

| 参数 | 作用                       |
| ---- | -------------------------- |
| `-a` | 显示活动连接和监听端口     |
| `-n` | 使用数字形式显示地址和端口 |
| `-o` | 显示对应进程的 PID         |

只查看 TCP 监听端口：`netstat -ano | findstr LISTENING`

根据 PID 查询对应进程：`tasklist /FI "PID eq 1234"`，将 `1234` 替换为实际 PID

- 查看 3389 端口（远程桌面常用端口）

```
netstat -ano | findstr ":3389" | findstr "LISTENING"
```

检查本机 TCP 3389 端口是否处于监听状态；监听不代表外部一定可以访问，还需要检查防火墙、远程桌面服务和网络策略

- 查看本机 IP 路由表

```
route print
```

重点关注：网络目标、网络掩码、网关、网络接口、路由跃点数（Metric）

- 查看本机 ARP 缓存中的 IP 地址与 MAC 地址对应关系

```
arp -a
```

ARP 缓存只反映本机已经学习到的邻居映射，不代表整个局域网的完整设备列表

#### 3.2.10   信息收集常用命令：凭证与身份验证信息

- 查看当前用户保存的凭证条目，通常可以看到目标名称、用户名等信息

```
cmdkey /list
```

该命令不会直接显示已保存密码的明文

- 查看当前登录会话缓存的 Kerberos 票据

```
klist
```

重点关注：

|      单词       |     代表含义     |
| :-------------: | :--------------: |
|     Client      |    客户端身份    |
|     Server      |     目标服务     |
|  Ticket Flags   |     票据标志     |
|   Start Time    | 票据开始有效时间 |
|    End Time     |   票据过期时间   |
| Encryption Type |     加密类型     |

`cmdkey`是查看 Windows 保存的凭证条目；`klist`是查看 Kerberos 认证票据；**二者不是同一种凭证**

- 在支持该传统入口的 Windows 版本中，可打开保存的用户名和密码管理界面

```
rundll32.exe keymgr.dll,KRShowKeyMgr
```

#### 3.2.11   信息收集常用命令：文件与目录信息收集

- 仅显示 C:\Users 目录下的文件夹和文件名称（常用于快速了解本机用户配置目录）

```
dir /b C:\Users
```

- 递归搜索 D 盘中名称匹配 `header.jpg` 的文件，并显示完整路径

```
dir /b /s D:\header.jpg
```

`/b`：仅显示名称或路径，不显示详细信息

`/s`：搜索当前目录及所有子目录

- 递归搜索指定目录及子目录中 `.conf` 文件内包含 `password` 的文本行

```
findstr /s /i /n /c:"password" "C:\指定目录\*.conf"
```

参数：

| 参数  | 作用                           |
| ----- | ------------------------------ |
| `/s`  | 搜索子目录                     |
| `/i`  | 忽略大小写                     |
| `/n`  | 显示匹配行的行号               |
| `/c:` | 将指定字符串作为完整搜索字符串 |

建议将搜索范围限定在需要检查的应用配置目录，不要无目的地扫描整个 C 盘；搜索结果也不一定代表真实密码，可能只是配置项名称或普通文本

- 在 C:\Windows 目录及其子目录中递归查找 Bluetooth.dll

```
where /R C:\Windows Bluetooth.dll
```

`/R`：指定递归搜索的起始目录

#### 3.2.12   注册表相关命令：注册表基础

注册表（Windows Registry）是 Windows 用于存储系统、硬件、软件及用户配置的数据库

常见根键：

| 根键 | 含义                                      |
| ---- | ----------------------------------------- |
| HKLM | HKEY_LOCAL_MACHINE，计算机级配置          |
| HKCU | HKEY_CURRENT_USER，当前用户配置           |
| HKCR | HKEY_CLASSES_ROOT，文件关联及组件注册信息 |
| HKU  | HKEY_USERS，用户配置文件                  |
| HKCC | HKEY_CURRENT_CONFIG，当前硬件配置         |

常见操作：

```
reg query    REM 查询注册表
reg add      REM 添加或修改注册表项
reg delete   REM 删除注册表项
reg export   REM 导出注册表项
reg import   REM 导入注册表文件
```

#### 3.2.13   注册表相关命令：RDP 远程桌面配置

- 查看 RDP 默认端口（查看远程桌面服务使用的 TCP 端口）

```
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" /v PortNumber
```

注册表中通常以十六进制显示，默认 3389 对应 `0xD3D`

- 查看是否启用远程桌面

```
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections
```

0：允许远程桌面连接

1：禁止远程桌面连接

- 远程桌面开关配置

仅在自己的授权实验环境中修改

```
REM 允许远程桌面连接
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f

REM 禁止远程桌面连接
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 1 /f
```

- 查看网络级身份验证（NLA）

建议保持 NLA 开启，避免降低远程桌面的身份验证保护

```
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" /v UserAuthentication
```

0：不要求 NLA

1：要求 NLA

#### 3.2.14   注册表相关命令：RDP 历史连接记录

- 查看当前用户保存的 RDP 最近连接记录（MRU）

```
reg query "HKCU\Software\Microsoft\Terminal Server Client\Default"
```

常见值包括 `MRU0`、`MRU1` 等

- 查看保存的 RDP 服务器记录

```
reg query "HKCU\Software\Microsoft\Terminal Server Client\Servers" /s
```

这些属于用户侧连接记录，不等于完整的成功登录审计日志

#### 3.2.15   注册表相关命令：Windows 凭证安全相关注册表

- WDigest 凭证缓存

注册表位置

```
HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest
```

查询配置

```
reg query "HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest" /v UseLogonCredential
```

`UseLogonCredential` 控制 WDigest 是否保留可重复使用的登录凭证

`UseLogonCredential` 控制 WDigest 是否保留可重复使用的登录凭证。

| 值   | 含义                 |
| ---- | -------------------- |
| 0    | 不启用该凭证缓存行为 |
| 1    | 启用该凭证缓存行为   |

安全建议：保持禁用，现代 Windows 通常默认不启用 WDigest 凭证缓存

这是一个重要的凭证安全检查点，不应将其开启作为日常信息收集操作

- SAM 与 SYSTEM 注册表配置单元

相关位置

```
HKLM\SAM
HKLM\SYSTEM
```

SAM：保存本地账户数据库相关信息

SYSTEM：包含系统启动和安全相关配置，其中包含离线分析 SAM 数据所需的重要信息

SAM 与 SYSTEM 配置单元属于高度敏感的凭证材料，导出两者不是普通的注册表查询，而属于可能用于离线提取账户密码哈希的凭证获取操作，不应作为日常信息收集命令使用

#### 3.2.16   注册表相关命令：远程管理与认证配置

- LocalAccountTokenFilterPolicy

注册表位置

```
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
```

查看配置

```
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v LocalAccountTokenFilterPolicy
```

该配置与远程 UAC（用户账户控制）令牌过滤有关

| 值                     | 含义                               |
| ---------------------- | ---------------------------------- |
| 0 或不存在（默认行为） | 保留远程本地账户的令牌过滤         |
| 1                      | 对远程本地管理员账户取消该令牌过滤 |

设置为 1 可能增加远程管理和横向移动风险，不应简单理解为给所有管理员账户授权

- Restricted Admin Mode

注册表位置

```
HKLM\SYSTEM\CurrentControlSet\Control\Lsa
```

查看配置

```
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Lsa" /v DisableRestrictedAdmin
```

| 值   | 含义                       |
| ---- | -------------------------- |
| 0    | 启用 Restricted Admin Mode |
| 1    | 禁用 Restricted Admin Mode |

Restricted Admin Mode 是 RDP 的一种受限管理模式，涉及远程凭证保护

安全研究中需要特别注意：该模式也曾被用于 Pass-the-Hash（哈希传递）相关攻击场景，不要将其简单理解为普通的远程桌面开关

- CredSSP 加密预言机修正

注册表位置

```
HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\CredSSP\Parameters
```

查看配置

```
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\CredSSP\Parameters" /v AllowEncryptionOracle
```

该配置用于控制 CredSSP 对加密预言机漏洞的兼容性处理

| 值   | 含义                                          |
| ---- | --------------------------------------------- |
| 0    | Force Updated Clients，强制使用更新后的客户端 |
| 1    | Mitigated，缓解模式                           |
| 2    | Vulnerable，允许不安全的旧版兼容行为          |

安全建议：不要把数值 2 当作通用修复方案，应优先更新系统及客户端，并根据实际兼容要求配置策略

#### 3.2.17   注册表相关命令：软件注册表信息查询

- 搜索 Foxmail 相关注册表信息

```
reg query HKLM /f foxmail /t REG_SZ /s
```

作用：在 HKLM 注册表中递归搜索包含 `foxmail` 的 REG_SZ 字符串值

| 参数 | 含义             |
| ---- | ---------------- |
| `/f` | 指定搜索内容     |
| `/t` | 指定注册表值类型 |
| `/s` | 递归搜索子项     |

注意：软件信息也可能保存在 HKCU 或其他注册表位置，因此搜索不到不代表软件没有安装

#### 3.2.18   核心思考

注册表信息收集可以归纳为四个方向：

1. 远程访问：RDP 是否启用、使用什么端口、是否要求 NLA？
2. 连接痕迹：当前用户曾保存过哪些远程桌面目标？
3. 凭证保护： WDigest、SAM、SYSTEM 等安全机制是否存在风险？
4. 远程认证： LocalAccountTokenFilterPolicy、Restricted Admin、CredSSP 配置是否符合安全要求？

**核心观点：注册表不仅记录系统配置，也能反映系统的安全边界**

#### 3.2.19   文件下载相关命令：CertUtil 下载

CertUtil 是 Windows 自带的证书管理工具，也可以利用其 URL 缓存功能获取网络文件

```
certutil -urlcache -split -f http://127.0.0.1:8080/nc.txt C:\nc.txt
```

| 参数        | 作用               |
| ----------- | ------------------ |
| `-urlcache` | 操作 URL 缓存      |
| `-split`    | 拆分相关数据       |
| `-f`        | 强制获取并更新缓存 |
| URL         | 文件下载地址       |
| 本地路径    | 文件保存位置       |

查看或删除指定 URL 的缓存记录

```
certutil -urlcache http://127.0.0.1:8080/nc.txt delete
```

注意：删除的是 CertUtil URL 缓存条目，不代表删除 Windows 系统日志或其他下载记录

#### 3.2.20   文件下载相关命令：BITSAdmin 下载

BITSAdmin 是 Windows 的后台智能传输服务（BITS）命令行管理工具

```
bitsadmin /transfer getfile http://download.sysinternals.com/files/PSTools.zip C:\Pstools.zip
```

特点：

- 使用 Windows BITS 服务传输文件
- 支持后台下载
- 能够管理下载任务
- 支持任务进度及传输状态管理

BITSAdmin 仍可用于兼容性管理，但新项目可以优先学习 PowerShell 的 `Start-BitsTransfer`

#### 3.2.21   文件下载相关命令：PowerShell 下载

PowerShell 可以使用 .NET 网络类或自身的 Web 请求命令下载文件

```
Invoke-WebRequest -Uri "https://example.com/file.zip" -OutFile "C:\Temp\file.zip"
```

`-Uri`：指定文件 URL

`-OutFile`：指定本地保存路径

原始资料中的 `System.Net.WebClient` 也可以下载文件，但属于较旧的实现方式

```
(New-Object System.Net.WebClient).DownloadFile("https://example.com/file.zip", "C:\Temp\file.zip")
```

`-nop` 和 `-exec bypass` 会改变 PowerShell 启动及执行策略行为，不是普通文件下载所必需的参数

#### 3.2.22   文件下载相关命令：浏览器下载

浏览器负责下载文件，通常保存到用户的 Downloads 目录

#### 3.2.23   文件下载相关命令：Rundll32 与远程代码执行

`rundll32.exe` 是 Windows 系统组件，用于调用符合要求的 DLL 导出函数

原始资料中的命令利用了：

- `rundll32.exe`
- `mshtml`
- `WinHttp.WinHttpRequest`
- `ActiveXObject`
- `eval()`

其行为并不是普通的文件下载，而是通过系统组件获取远程内容并尝试执行

**安全重点：**

- 可能被滥用于远程代码执行
- 可能被用于绕过常规程序执行监控
- 需要关注异常的 rundll32 网络连接及其父进程
- 不应将其作为正常下载文件的工具

#### 3.2.24   下载文件后的安全检查

下载成功不代表文件安全，建议检查

1. 计算 SHA256 哈希

```
Get-FileHash "C:\Temp\file.zip" -Algorithm SHA256
```

用于计算文件哈希，方便与可信来源提供的校验值进行比对

2. 检查数字签名

```
Get-AuthenticodeSignature "C:\Temp\file.exe"
```

查看文件的数字签名状态及签名者信息，没有数字签名不一定代表恶意，有有效签名也不代表绝对安全

**特别记住一点**：在主机安全排查中，`certutil.exe`、`bitsadmin.exe`、`powershell.exe` 和 `rundll32.exe` 都是值得关注的系统进程。它们本身并不是病毒，关键在于启动参数、父进程、网络连接和实际行为

#### 3.2.25   网卡配置与防火墙管理：网卡信息管理

- 查看网卡信息（查看网卡名称、管理状态、连接状态和接口类型）

```
netsh interface show interface
```

- 将指定网卡的 DNS 设置为静态地址

```
netsh interface ip set dns name="以太网" static 114.114.114.114
```

- 设置备用 DNS（添加第二个 DNS 服务器）

```
netsh interface ip add dns name="以太网" 8.8.8.8 index=2
```

`以太网` 必须替换成实际网卡名称；原命令中的 `primary` 不代表 DNS 服务器优先级，而涉及动态 DNS 注册设置；DNS 服务器顺序由设置及添加顺序决定

- 恢复 DHCP 自动获取 DNS（恢复通过 DHCP 自动获取 DNS 服务器地址）

```
netsh interface ipv4 set dnsservers name="以太网" source=dhcp
```

#### 3.2.26   网卡配置与防火墙管理：防火墙管理

- 查看所有防火墙配置文件状态

```
netsh advfirewall show allprofiles
```

查看三个防火墙配置文件：

| 配置文件 | 适用网络               |
| -------- | ---------------------- |
| Domain   | 域网络                 |
| Private  | 专用网络，如家庭网络   |
| Public   | 公用网络，如公共 Wi-Fi |

重点关注防火墙是否开启、入站和出站默认策略

- 开启防火墙（开启所有配置文件的 Windows 防火墙）

```
netsh advfirewall set allprofiles state on
```

- 关闭防火墙（关闭所有配置文件的防火墙）

```
netsh advfirewall set allprofiles state off
```

不建议在日常使用或企业环境中关闭全部防火墙，排查通信问题时，优先检查具体规则，不要直接关闭整体防护

- 恢复防火墙默认配置（将 Windows 防火墙策略恢复为默认设置）

```
netsh advfirewall reset
```

可能删除已有的自定义防火墙规则，执行前建议备份

```
netsh advfirewall export C:\firewall-backup.wfw
```

#### 3.2.27   网卡配置与防火墙管理：防火墙规则管理

- 放行 3389 端口

```
netsh advfirewall firewall add rule name="3389_test" dir=in action=allow protocol=TCP localport=3389
```

| 参数             | 含义           |
| ---------------- | -------------- |
| `name`           | 防火墙规则名称 |
| `dir=in`         | 入站规则       |
| `action=allow`   | 允许连接       |
| `protocol=TCP`   | 指定 TCP 协议  |
| `localport=3389` | 本机目标端口   |

更安全的实验配置示例（该规则仅允许专用网络配置文件下，来自本地子网的连接）

```
netsh advfirewall firewall add rule name="3389_test" dir=in action=allow protocol=TCP localport=3389 profile=private remoteip=LocalSubnet
```

- 删除指定防火墙规则

```
netsh advfirewall firewall delete rule name="3389_test"
```

删除名称为 `3389_test` 的规则

- 查看指定规则

```
netsh advfirewall firewall show rule name="3389_test"
```

查看规则的详细配置

#### 3.2.28   核心知识总结

这部分实际上是在管理两个不同的网络层面：

网卡配置：决定计算机如何接入网络，以及如何解析域名

防火墙配置：决定哪些网络连接可以进入或离开计算机

核心观点：能够连接网络，不代表允许访问所有服务；端口处于监听状态，也不代表防火墙允许外部连接

排查 Windows 网络问题，可以建立一个固定思路：`网卡状态 → IP/DNS 配置 → 网络连通性 → 端口监听 → 防火墙规则`

#### 3.2.29   网络与系统管理进阶命令：Wi-Fi 信息查看与管理

- 查看已保存的 Wi-Fi 配置文件

```
netsh wlan show profiles
```

查看当前 Windows 用户环境中可用的无线网络配置文件

- 查看当前 Wi-Fi 连接

```
netsh wlan show interfaces
```

查看无线网卡状态、连接的 SSID、信号强度及连接信息

- 查看指定 Wi-Fi 配置

```
netsh wlan show profile name="SSID"
```

注意：增加 `key=clear` 会尝试显示已保存的无线网络密钥明文，属于敏感凭证信息，仅应在本人设备或授权环境中用于密码恢复；不建议批量提取所有已保存 Wi-Fi 密码

- 连接已保存的 Wi-Fi

```
netsh wlan connect name="配置文件名称"
```

注意：该操作要求对应配置文件已经存在，且无线网卡可正常使用

#### 3.2.30   网络与系统管理进阶命令：文件上传

- 使用 curl 上传文件

```
curl --upload-file "文件路径" "可信的上传地址"
```

通过 HTTP 或 HTTPS 将本地文件上传至指定服务器

| 参数             | 作用                |
| ---------------- | ------------------- |
| `--upload-file`  | 指定需要上传的文件  |
| `--progress-bar` | 显示传输进度        |
| `-k`             | 跳过 HTTPS 证书验证 |

**安全注意：**

- `-k` 会关闭证书有效性验证，存在中间人攻击风险
- 上传前应确认目标服务器可信
- 不要将企业文件、账号凭证或敏感数据上传到未经批准的公共文件分享平台

#### 3.2.31   网络与系统管理进阶命令：服务管理sc

`sc.exe` 是 Windows Service Control 命令行工具，用于管理 Windows 服务

常见管理操作：

| 操作             | 命令               |
| ---------------- | ------------------ |
| 查看服务状态     | `sc query 服务名`  |
| 查看服务配置信息 | `sc qc 服务名`     |
| 创建服务         | `sc create`        |
| 启动服务         | `sc start 服务名`  |
| 停止服务         | `sc stop 服务名`   |
| 删除服务         | `sc delete 服务名` |

注意：`sc` 支持远程服务管理；创建服务并指定可执行程序路径，可能使程序以服务账户身份运行

**安全重点：** 未授权的服务创建、启动和异常服务路径可能涉及远程执行或持久化，应重点检查服务名称、ImagePath、启动账户和创建时间

#### 3.2.32   网络与系统管理进阶命令：远程桌面与会话管理

- 以管理员模式启动远程桌面

```
mstsc /admin
```

作用：启动远程桌面客户端，并请求连接远程计算机的管理会话

注意：`/admin` 不会绕过身份验证；不会自动获得管理员权限；也不代表能够获取或提取登录哈希

- 查看当前登录会话

```
quser
```

查看当前计算机的用户登录会话及会话 ID

- tscon 会话连接管理

```
tscon <会话ID>
```

用于将指定终端服务会话连接到当前终端；通常需要相应的会话访问权限

注意：会话切换可能影响其他用户的交互操作，属于需要谨慎使用的管理功能，不应未经授权接管他人会话

#### 3.2.33   网络与系统管理进阶命令：进程管理

- 根据进程名称终止进程

```
taskkill /f /t /im msedge.exe
```

| 参数  | 作用             |
| ----- | ---------------- |
| `/f`  | 强制终止进程     |
| `/t`  | 同时终止其子进程 |
| `/im` | 指定进程名称     |

- 根据 PID 终止进程

```
taskkill /f /pid 17676
```

根据进程 PID 强制终止指定进程

注意：结束系统关键进程或业务进程可能导致系统异常、数据丢失或业务中断

#### 3.2.34   网络与系统管理进阶命令：远程主机进程查看

- tasklist 远程查询

```
tasklist /s 主机IP
```

作用：查询远程计算机的进程信息

| 参数 | 作用             |
| ---- | ---------------- |
| `/s` | 指定远程计算机   |
| `/u` | 指定登录用户名   |
| `/p` | 指定登录密码     |
| `/v` | 显示详细进程信息 |

安全注意：不要将真实密码直接写入命令行，避免密码暴露在命令历史、脚本或进程参数中

远程查询还受到 RPC、远程管理权限和防火墙配置影响

#### 3.2.35   网络与系统管理进阶命令：runas 用户身份切换

- 以其他用户启动程序

```
runas /user:用户名 "cmd.exe"
```

作用：以指定用户身份启动程序，系统会要求输入相应密码

例如：`runas /user:Administrator "cmd.exe"`

- 保存凭证参数

`/savecred` 用于保存并复用此前输入的凭证

原始资料中的：`runas /user:administrator /savecred "cmd.exe /k whoami"`

需要特别注意：

- `whoami` 可以验证实际运行身份
- `/savecred` 会保存凭证供后续调用
- 在多人共用的计算机上使用可能造成凭证泄露或权限滥用

建议日常管理优先使用不保存凭证的方式

#### 3.2.36   网络与系统管理进阶命令：开机启动目录

Windows 存在两个常见的 Startup 启动文件夹

- 当前用户启动目录

```
C:\Users\用户名\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\
```

作用：当前用户登录时运行其中符合启动条件的快捷方式或程序

- 所有用户公共启动目录

```
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp\
```

作用：为所有适用用户提供公共启动项目

**安全分析**

启动目录是 Windows 常见的自动启动位置之一

安全排查时重点关注：

- 是否存在陌生快捷方式
- 是否存在可疑脚本
- 启动目标是否指向临时目录
- 文件创建时间是否异常
- 启动程序是否具有可信数字签名

注意：启动目录只是 Windows 持久化机制之一，并不代表所有开机启动项都位于这里

**特别建议记住的三个知识点**

1. Service 与 Process 的区别： 服务是一种系统后台运行机制，进程是程序运行时的实例。一个服务可以对应一个进程，也可能多个服务共享一个进程
2. Session 与 User 的区别： 一个用户可以有多个登录会话，不能简单地把用户数量等同于会话数量
3. Startup 与 Persistence 的关系： Startup 是一种持久化位置，但注册表 Run 键、计划任务、Windows 服务等也可能实现自动启动

#### 3.2.37   域环境信息收集命令：查看当前域环境

- 查看当前用户及 SID

```
whoami /user
```

查看当前用户身份及 SID（安全标识符）

注意：该命令查看的是身份，不是完整权限。查看用户组和特权还需要

```
whoami /groups
whoami /priv
```

- 查看当前计算机的域信息

```
net config workstation
```

查看工作站配置，包括：计算机名称、当前用户名、工作站服务信息、登录域或工作组信息

- 查看域名

```
echo %USERDOMAIN%
```

查看当前登录账户所属的域或本地计算机名称

#### 3.2.38   域环境信息收集命令：域用户与用户组信息

- 查询域用户（查看当前域中的用户账户列表）

```
net user /domain
```

- 查询域管理员（查看 Domain Admins（域管理员组）的成员）

```
net group "Domain Admins" /domain
```

- 查询企业管理员（查看 Enterprise Admins（企业管理员组）的成员）

```
net group "Enterprise Admins" /domain
```

注意：Enterprise Admins 是林级高权限组，通常位于林根域

- 查询域本地管理组（查询当前域控制器所处理的域内 Administrators 本地组信息）

```
net localgroup Administrators /domain
```

注意：这不代表已经收集了域内所有计算机的本地管理员成员

- 查询域计算机组

```
net group "Domain Computers" /domain
```

- 查询域控制器组

```
net group "Domain Controllers" /domain
```

查看 Domain Controllers 组中的域控制器计算机账户

#### 3.2.39   域环境信息收集命令：域控制器与网络信息

- 查看域时间

```
net time /domain
```

域环境中的时间同步非常重要，Kerberos 身份验证对客户端与域控制器之间的时间偏差有要求

- 查看域列表（查看可发现的域或工作组）

```
net view /domain
```

- 查看指定域中的计算机

```
net view /domain:example.local
```

查看指定域中可通过该网络发现机制枚举的计算机

注意：该结果不一定包含域内全部计算机

- 通过 DNS SRV 记录查询域控制器

```
nslookup -type=SRV _ldap._tcp.dc._msdcs.example.local
```

作用：查询 Active Directory 域控制器的 LDAP 服务定位记录

返回信息通常包括：

- 域控制器主机名
- LDAP 服务端口
- Priority（优先级）
- Weight（权重）

其中 LDAP 默认端口通常为 389

#### 3.2.40   域环境信息收集命令：域安全策略

- 查看域密码策略（查看当前域的账户与密码策略）

```
net accounts /domain
```

重点关注：

- 密码最小长度
- 密码最长有效期
- 密码历史记录
- 密码最短使用期限
- 账户锁定阈值
- 账户锁定时间

#### 3.2.41   域环境信息收集命令：域信任关系

- 查看域信任关系

```
nltest /domain_trusts
```

- 详细查看域信任

```
nltest /domain_trusts /all_trusts /v
```

- 指定域控制器查询

```
nltest /domain_trusts /all_trusts /v /server:DC主机名
```

注意：`/server` 指定的是服务器名称，不应直接把任意 IP 地址当作域控制器名称

#### 3.2.42   域环境信息收集命令：域账户与权限变更

以下属于管理操作，不属于只读信息收集：

- 创建域用户：`net user` 配合 `/add /domain`
- 修改域用户组成员：`net group` 配合 `/add /domain`
- Domain Admins 和 Enterprise Admins 成员变更涉及极高权限

**安全原则：** 域管理员组和企业管理员组的成员变更必须经过授权和审批。尤其不能将普通测试账户随意加入这些高权限组

### 3.3   补充说明

#### 3.3.1   本地安全策略与用户管理

| 命令                      | 作用                      |
| ------------------------- | ------------------------- |
| `secpol.msc`              | 打开 Windows 本地安全策略 |
| `net user 用户名 /delete` | 删除指定本地用户          |

注意：`secpol.msc` 在 Windows 家庭版中通常不可用

#### 3.3.2   CMD 命令执行技巧

```
命令1 && 命令2
```

作用：连续执行命令，只有第一条命令成功，才执行第二条

示例：

```
net user moon * /add && net user moon
```

#### 3.3.3   远程桌面

```
mstsc
```

作用：打开 Windows 远程桌面连接客户端

#### 3.3.4   网络信息收集

| 命令               | 作用                         |
| ------------------ | ---------------------------- |
| `netstat /?`       | 查看 netstat 帮助信息        |
| `ipconfig`         | 查看基本 IP 配置信息         |
| `ping 目标IP`      | 使用 ICMP 测试网络连通性     |
| `ping -4 目标主机` | 强制使用 IPv4 进行 Ping 测试 |
| `hostname`         | 查看当前计算机名称           |

Ping 不通不一定意味着目标主机离线

#### 3.3.5   进程信息收集

| 命令                                | 作用                          |
| ----------------------------------- | ----------------------------- |
| `tasklist /M`                       | 查看进程加载的模块（DLL）     |
| `tasklist \| findstr "mstsc"`       | 根据进程名称搜索进程及其 PID  |
| `tasklist /V /FO CSV > C:\task.csv` | 将详细进程信息导出为 CSV 文件 |

#### 3.3.6   文件与目录操作

| 命令                   | 作用               |
| ---------------------- | ------------------ |
| `cd`                   | 查看或切换当前目录 |
| `cd ..`                | 返回上一级目录     |
| `D:`                   | 切换到 D 盘        |
| `cd /d C:\路径`        | 同时切换盘符和目录 |
| `echo 内容 > 文件名`   | 创建文件并写入内容 |
| `type 文件名`          | 查看文件内容       |
| `copy 源文件 目标文件` | 复制文件           |
| `move 源文件 目标文件` | 移动文件           |
| `del 文件名`           | 删除文件           |
| `mkdir 文件夹名`       | 创建文件夹         |

#### 3.3.7   网络共享管理

| 命令              | 作用                              |
| ----------------- | --------------------------------- |
| `net share`       | 查看本机共享资源                  |
| `dir \\目标IP\C$` | 查看远程计算机的 C 盘管理共享目录 |

例如：

```
net share
```

查看本机有哪些共享资源

```
dir \\192.168.10.15\C$
```

查看远程主机的 C 盘共享目录，需要具备相应访问权限

#### 3.3.8   域用户与高权限组管理

```
net user testuser * /add /domain
```

创建域用户，使用交互方式输入密码

```
net group "Domain Admins" 用户名 /add /domain
```

将指定域用户加入 Domain Admins 组

```
net group "Enterprise Admins" 用户名 /add /domain
```

将指定域用户加入 Enterprise Admins 组

**注意：** 后两条涉及极高域权限，只用于经过授权的域管理或隔离实验环境，不要随意执行

## 第四章   搭建域环境

### 4.1   域的基本概念（Domain）

- 什么是域（Domain）？

域是 Windows 网络中的集中管理体系，管理员可以统一管理多台计算机、用户账户、密码和安全策略

核心特点：

1. 用户账户和密码由域控制器统一管理
2. 用户可以使用域账户登录域内不同计算机
3. 管理员可以通过组策略（GPO）统一管理域内计算机
4. 域内计算机可以通过局域网或 VPN 等方式与域控制器通信

- 什么是域控制器（Domain Controller，DC）？

运行 Active Directory 域服务（AD DS），负责存储和管理域目录数据，并提供身份验证、用户登录和目录查询等服务

核心特点：

1. 存储域用户、计算机、用户组等信息
2. 验证用户身份和登录凭据
3. 管理域内的身份和访问权限
4. 一个域可以有多个域控制器，提高可用性和容错能力

### 4.2   域环境搭建准备

本次实验使用两台 VMware 虚拟机，搭建一个简单的 Active Directory 域环境

| 计算机 | 主机名      | IP 地址       | 角色         |
| ------ | ----------- | ------------- | ------------ |
| 第一台 | `DC`        | `192.168.x.x` | 域控制器     |
| 第二台 | `WINSERVER` | `192.168.x.x` | 域成员计算机 |

两台计算机使用同一虚拟网络，确保能够互相通信

本次实验不需要访问互联网，优先使用仅主机模式，方便搭建隔离实验环境

> 为什么这个实验不需要访问互联网 ？
>
> Windows 域是一套内部网络管理系统，不依赖互联网才能运行
>
> 把互联网理解为外部道路，而域环境就是企业内部的办公网络

分别将两台虚拟机修改为：

- 第一台：`DC`
- 第二台：`WINSERVER`

修改后重启，使主机名生效

实例操作：

1. 点击属性

![d](../images/shadow/2.png)

2. 点击更改设置，点击更改，输入名字，点击确定，重启（另一台同理操作）

![dd](../images/shadow/3.jpg)

![eee](../images/shadow/4.png)

3. 管理员模式打开虚拟网络编辑器，添加网络VMnet19，仅主机模式

![ff](../images/shadow/5.png)

4. 设置winserver和DC的网络适配器为VMnet19

![ff](../images/shadow/6.png)

5. 在DC和winserver中打开cmd查询ipv4地址并记录

![ss](../images/shadow/7.png)

6. 打开**DC**的网络与共享中心，点击Ethernet0进入下一个界面，点击属性，点击 ☑ Internet 协议版本 4 (TCP/IPv4)，将首选DNS服务器更改为刚刚查询到的ipv4地址，然后将上方的IP地址更改，填入刚刚查询到的ipv4地址，没错，都是一样的，填好了就确定保存

![ff](../images/shadow/8.png)

7. 打开**winserver**的网络与共享中心，重复上一步操作直到修改首选DNS服务器，**填入与DC相同的首选DNS服务器**，填完保存确定

![ff](../images/shadow/9.png)

### 4.3 安装 AD DS 和 DNS 角色

打开**DC**的服务器管理器，点击右上角管理，点击添加角色和功能

进入功能向导界面，一直保持默认点击下一步到**服务器角色**

![sss](../images/shadow/10.png)

继续保持默认一路点击下一步到安装

### 4.4   将服务器提升为域控制器

**先把防火墙给关了，靓仔**

然后点击将此服务器提升为域控制器

![ss](../images/shadow/11.png)



进入功能向导界面，然后按图所示操作（根域名取个自己觉得独一无二的屌名字）

比如什么fuckallofyou.club(我开玩笑的🤣)

![ddd](../images/shadow/12.png)

![sss](../images/shadow/13.png)

点击下一步过后，上方会出现这种告警，别屌他直接按下一步

![ddd](../images/shadow/14.png)

继续不做改动，直接点下一步

![ddd](../images/shadow/15.png)

继续不做改动，直接点下一步

![ddd](../images/shadow/16.png)

继续不做改动，直接点下一步(懒得截图了)

等待先决条件检查，如果全部通过直接点安装，然后当甩手掌柜等它自己跑，这部分活已经干完了，如果没通过算你倒霉，自己去问ai或者找资料搜解决办法吧

### 4.5   关于管理员密码永不过期

按win键，点击管理工具，点击服务，找到computer Browser，将启动类型设置为自动，点击应用，点击启动

> 为什么要启动 Computer Browser 服务 ？
>
> Computer Browser（计算机浏览器服务）：用于维护局域网中计算机和共享资源的列表，让其他计算机能够通过传统的网络浏览方式发现它们
>
> 启动这个服务是为了希望让服务在每次开机时自动启动；避免服务未运行导致传统网络浏览功能不可用；让局域网中的计算机更容易通过传统网络浏览方式被发现
>
> **Computer Browser 不是搭建 AD 域、加入域或进行域身份验证的必要条件**
>
> 不推荐把它当成现代域环境的必要配置，仅作用于实验环境；微软已经将 Computer Browser 列为弃用功能。它依赖 SMBv1，而 SMBv1 属于存在安全风险的旧协议

![ddd](../images/shadow/17.png)

设置域控管理员密码永不过期：`net Accounts /maxpwage:Unlimited`

![ddd](../images/shadow/18.png)

### 4.6   创建域用户

打开**DC**的服务器管理器，点击右上角工具，点击第二个选项，如图示点击

![sss](../images/shadow/19.png)

在右边框里面，点击鼠标右键，点击新建，选择用户，自己随便取名字，越屌越好🤣

![ddd](../images/shadow/20.png)

点击下一步，进入密码创建的界面，如果你想设置简单的密码，则需要更改策略，步骤如下

运行 `gpmc.msc` 打开组策略管理，照图示点击编辑

![dd](../images/shadow/21.png)

进入界面后，按照图示点击，根据自己想法去改策略![dd](../images/shadow/22.png)

更改完后，输入命令 `gpupdate /force` 强制更新组策略（我就不执行了，懒得改安全策略）

![dd](../images/shadow/23.png)

打开网络和共享中心，选择左下角Windows防火墙，然后选择启用或关闭Windows防火墙，按照图示进行修改

> 为什么要关闭防火墙 ？
>
> 防火墙的作用是控制网络通信，决定哪些网络连接可以进入或离开计算机；它本身不是阻止互联网访问的唯一工具，也不是单纯用来防病毒的
>
> 对于初学者来说，关闭防火墙可以暂时排除一个干扰因素，这样做主要是为了简化实验环境，减少网络排错难度

![dd](../images/shadow/24.png)

回到我们创建用户的那一步操作，自己设置密码，然后下一步

![dd](../images/shadow/25.png)

之后的操作不用讲也会自己做

### 4.7   将另一台计算机加入域

进入winserver主机，按照图示进行修改，在域处输入4.4小节第2张图输入的根域名

![ddd](../images/shadow/26.png)

输入你创建的用户名和密码

![dd](../images/shadow/27.png)

![f](../images/shadow/28.png)

重启，然后选择登录的账号，账户名就是你添加的用户名，密码就是你添加的用户密码

![dd](../images/shadow/29.png)

OK，所有一切都已完成，第一次这么详细的一步步弄这玩意，真他妈的累

## 第五章   kali Linux常用命令学习

### 5.1   系统基础配置

#### 5.1.1   Root 用户与权限

- 设置 root 密码：`sudo passwd root`
- 切换 root：`su -`
- 退出 root：`exit`
- 查看当前有效用户：`whoami`
- 查看当前用户 UID、GID：`id`

#### 5.1.2   软件源与更新

编辑软件源：

```
sudo nano /etc/apt/sources.list
```

更新软件包索引：

```
sudo apt update
```

升级已安装的软件：

```
sudo apt upgrade
```

安装软件：

```
sudo apt install 软件包名
```

卸载软件：

```
sudo apt remove 软件包名
```

清理无用依赖：

```
sudo apt autoremove
```

**重点：**

- `update`：更新软件包索引，不等于升级软件
- `upgrade`：升级已安装的软件包
- 更换软件源应选择 Kali 官方支持的镜像，避免混用 Debian、Ubuntu 等其他发行版的软件源

#### 5.1.3   关闭睡眠模式

点击左上角的应用程序，在界面中点击右下角的设置管理，点击电源管理器，然后根据自己意愿改or不改

![d](../images/shadow/30.png)

### 5.2   常用命令

#### 5.2.1   文件与目录操作

| 命令     | 用途                           |
| -------- | ------------------------------ |
| `pwd`    | 查看当前目录                   |
| `ls -la` | 查看文件详细信息，包括隐藏文件 |
| `cd`     | 切换目录                       |
| `mkdir`  | 创建目录                       |
| `touch`  | 创建空文件或更新时间戳         |
| `cp`     | 复制文件                       |
| `mv`     | 移动或重命名                   |
| `rm`     | 删除文件                       |
| `rm -r`  | 递归删除目录                   |
| `cat`    | 查看文件内容                   |
| `less`   | 分页查看文件                   |
| `head`   | 查看文件开头                   |
| `tail`   | 查看文件末尾                   |
| `find`   | 查找文件                       |
| `file`   | 判断文件类型                   |
| `stat`   | 查看文件详细属性               |

网络安全实战重点：

```
find /var/log -name "*.log"
grep "Failed password" /var/log/auth.log
tail -f /var/log/auth.log
```

用途：查找日志、检索异常登录记录、实时观察日志变化

#### 5.2.2   查询与文本处理

| 命令      | 用途                     |
| --------- | ------------------------ |
| `which`   | 查找命令对应的可执行文件 |
| `whereis` | 查找程序、源码及手册位置 |
| `type`    | 判断命令类型             |
| `grep`    | 文本内容匹配             |
| `wc`      | 统计行数、单词数、字节数 |
| `sort`    | 排序                     |
| `uniq`    | 去重（通常配合 sort）    |
| `cut`     | 提取指定字段             |
| `awk`     | 文本字段处理             |
| `sed`     | 文本查找与替换           |

网络安全重点：日志分析、IP 提取、异常请求统计、攻击行为筛查

#### 5.2.3   用户管理

```
whoami
id
who
w
cat /etc/passwd
cat /etc/group
sudo cat /etc/shadow
```

| 文件           | 作用                       |
| -------------- | -------------------------- |
| `/etc/passwd`  | 用户基本信息               |
| `/etc/shadow`  | 用户密码哈希及密码策略信息 |
| `/etc/group`   | 用户组信息                 |
| `/etc/sudoers` | sudo 权限配置              |

常见管理命令：

```
sudo useradd -m test
sudo passwd test
sudo usermod -aG sudo test
sudo userdel test
```

**重点：**

- UID：用户身份标识
- GID：主要组标识
- 用户组：便于统一管理权限
- `/etc/shadow`：通常只有特权用户可以读取。
- `usermod -aG`：将用户追加到指定组，不能随意省略 `-a`

#### 5.2.4   网络相关命令

| 命令         | 用途                     |
| ------------ | ------------------------ |
| `ip addr`    | 查看网络接口及 IP        |
| `ip route`   | 查看路由表               |
| `ping`       | 测试网络连通性           |
| `ss -tulnp`  | 查看监听端口及进程       |
| `ip neigh`   | 查看邻居缓存             |
| `curl`       | 发送 HTTP 请求、访问资源 |
| `wget`       | 下载文件                 |
| `dig`        | DNS 查询                 |
| `traceroute` | 查看网络路径             |
| `tcpdump`    | 抓取网络数据包           |

网络安全重点：

```
ip addr
ip route
ss -tulnp
sudo tcpdump -i any
```

需要掌握：

- IP 地址、子网掩码、网关、DNS
- TCP 与 UDP 的区别
- 端口与服务的对应关系
- 监听端口与主动连接的区别
- HTTP 请求与响应的基本结构。

#### 5.2.5   进程管理

| 命令          | 用途                     |
| ------------- | ------------------------ |
| `ps aux`      | 查看进程                 |
| `top`         | 实时查看系统资源和进程   |
| `htop`        | 交互式进程管理（需安装） |
| `kill PID`    | 向指定进程发送信号       |
| `kill -9 PID` | 强制终止进程             |
| `pgrep`       | 按名称查找进程           |
| `pstree`      | 查看进程树               |
| `jobs`        | 查看当前 Shell 作业      |
| `bg`          | 后台运行作业             |
| `fg`          | 将作业切回前台           |

网络安全重点：

- 识别异常进程
- 排查 CPU、内存异常占用
- 分析可疑进程的父子关系
- 检查未知程序是否建立网络连接

**注意：** `kill -9` 是最后手段，优先尝试普通 `kill`

#### 5.2.6   系统服务

```
systemctl status ssh
systemctl start ssh
systemctl stop ssh
systemctl restart ssh
systemctl enable ssh
systemctl disable ssh
```

用途：

- `status`：查看服务状态。
- `start`：启动服务。
- `stop`：停止服务。
- `restart`：重启服务。
- `enable`：设置开机启动。
- `disable`：取消开机启动。

安全重点：检查 SSH、Web 服务等关键服务是否正常运行，排查异常服务及未经授权的开机启动项

### 5.3   Linux 文件权限

#### 5.3.1   权限结构

使用：

```
ls -al
```

例如：

```
drwxr-x--- 
```

权限分为四部分：

| 部分  | 含义               |
| ----- | ------------------ |
| `d`   | 文件类型，表示目录 |
| `rwx` | 文件所有者权限     |
| `r-x` | 所属组权限         |
| `---` | 其他用户权限       |

常见文件类型：

| 符号 | 类型     |
| ---- | -------- |
| `-`  | 普通文件 |
| `d`  | 目录     |
| `l`  | 符号链接 |
| `b`  | 块设备   |
| `c`  | 字符设备 |
| `p`  | 管道文件 |
| `s`  | 套接字   |

#### 5.3.2   权限对应关系

| 权限 | 数字 | 含义   |
| ---- | ---- | ------ |
| r    | 4    | 读取   |
| w    | 2    | 写入   |
| x    | 1    | 执行   |
| -    | 0    | 无权限 |

例如：

```
chmod 755 test.sh
chmod 644 test.txt
chmod 750 test.sh
chmod 600 secret.txt
```

| 权限 | 所有者 | 所属组 | 其他用户 |
| ---- | ------ | ------ | -------- |
| 777  | rwx    | rwx    | rwx      |
| 755  | rwx    | r-x    | r-x      |
| 750  | rwx    | r-x    | ---      |
| 644  | rw-    | r--    | r--      |
| 600  | rw-    | ---    | ---      |

#### 5.3.3   修改权限和所有者

```
chmod 755 文件名
chmod u+x 文件名
chmod -R 755 目录名
chown 用户名 文件名
chown 用户名:组名 文件名
chown -R 用户名:组名 目录名
```

#### 5.3.4   网络安全必须理解的知识

**文件权限是 Linux 安全体系的重要基础**

重点掌握：

- 普通用户为什么无法读取 `/etc/shadow`？
- 为什么 Web 服务目录不能随意设置为 `777`？
- SSH 私钥为什么需要严格限制权限？
- 如何排查具有可疑执行权限的文件？
- 如何识别 SUID、SGID 文件？

补充命令：

```
find / -perm -4000 -type f 2>/dev/null
find / -perm -2000 -type f 2>/dev/null
```

分别用于查找具有 SUID 和 SGID 权限的文件

**特别注意：** SUID 程序可能以文件所有者的身份执行，错误配置或存在漏洞时可能造成权限提升



















