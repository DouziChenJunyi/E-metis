## 目录

- [一、EtherCAT 实时伺服控制程序（基于 CiA 402 标准）](#一ethercat-实时伺服控制程序基于-cia-402-标准)
  - [1、核心功能](#1核心功能)
  - [2、系统架构](#2系统架构)
  - [3、CiA402 控制器设计 (CiA402Controller)](#3cia402-控制器设计-cia402controller)
    - [3.1 设计目标](#31-设计目标)
    - [3.2 关键特性](#32-关键特性)
    - [3.3 控制逻辑实现](#33-控制逻辑实现)
- [二、《IgH EtherCAT主站开发案例》相关笔记【技术涉及 Linux 驱动开发】](#二igh-ethercat主站开发案例相关笔记技术涉及-linux-驱动开发)
  - [1、ethercat CLI 工具](#1ethercat-cli-工具)
    - [1.1 整体架构：用户态 ↔ 内核态通信](#11-整体架构用户态--内核态通信)
    - [1.2 关键实现机制详解](#12-关键实现机制详解)
      - [1.2.1 设备节点创建](#121-设备节点创建)
      - [1.2.2 CLI 工具的工作流程（以 ethercat slaves 为例）](#122-cli-工具的工作流程以-ethercat-slaves-为例)
      - [1.2.3 源码结构（IgH 项目）](#123-源码结构igh-项目)
      - [1.2.4 举个实际例子：ethercat upload](#124-举个实际例子ethercat-upload)
      - [1.2.5 扩展：如何自己写一个 EtherCAT 控制程序？](#125-扩展如何自己写一个-ethercat-控制程序)
      - [1.2.6 总结](#126-总结)
  - [2、ethercat CLI 工具、ec_generic.ko、ec_master.ko 区别](#2ethercat-cli-工具ec_generickoec_masterko-区别)
    - [2.1 ethercat CLI 工具](#21-ethercat-cli-工具)
    - [2.2 ec_master.ko](#22-ec_masterko)
    - [2.3 ec_generic.ko](#23-ec_genericko)
    - [2.4 三者协作关系图](#24-三者协作关系图)
  - [3、Working Counter](#3working-counter)
    - [3.1 什么是 Working Counter](#31-什么是-working-counter)
    - [3.2 Working Counter 如何工作](#32-working-counter-如何工作)
  - [4、wc_state](#4wc_state)
  - [5、check_domain1_state() 的核心作用](#5check_domain1_state-的核心作用)
  - [6、AL 状态](#6al-状态)
  - [7、从站配置状态](#7从站配置状态)
    - [7.1 online 字段](#71-online-字段)
    - [7.2 operational 字段](#72-operational-字段)
  - [8、接收 EtherCAT 过程数据](#8接收-ethercat-过程数据)
  - [9、主站周期实时循环：cyclic_task()](#9主站周期实时循环cyclic_task)
    - [9.1 理解 EtherCAT 的通信是"帧驱动"+缓冲区双缓冲 机制](#91-理解-ethercat-的通信是帧驱动缓冲区双缓冲-机制)
      - [9.1.1 帧驱动](#911-帧驱动)
      - [9.1.2 双缓冲区缓冲](#912-双缓冲区缓冲)
      - [9.1.3 结合代码查看数据流](#913-结合代码查看数据流)
  - [10、分布式时钟 DC](#10分布式时钟-dc)
    - [10.1 DC 同步的核心目标](#101-dc-同步的核心目标)
    - [10.2 主站在 DC 机制中的三大职责](#102-主站在-dc-机制中的三大职责)
  - [11、igh 程序的网络通信原理](#11igh-程序的网络通信原理)
    - [10.1 EtherCAT 通信机制](#101-ethercat-通信机制)
      - [10.1.1 EtherCAT 协议框架](#1011-ethercat-协议框架)

---

## 一、EtherCAT 实时伺服控制程序（基于 CiA 402 标准）

本项目是一个基于 IgH EtherCAT 主站 的实时伺服控制示例程序，实现了对支持 CiA 402（CAN in Automation 402）标准的 EtherCAT 伺服驱动器的闭环控制。程序通过周期性任务（默认 500 Hz / 2 ms 周期）完成状态机管理、模式切换、目标指令下发与数据记录，适用于电机动态特性测试、多轴协同开发及教学演示。

### 1、核心功能

✅ 自动推进 CiA 402 状态机至 Operation Enabled
✅ 支持多种控制模式（CST/CSV/CSP 等），默认使用 **Cycle Synchronous Torque **(CST)
✅ 发送周期性方波扭矩指令（可替换为任意轨迹）
✅ 实时读取位置、速度、扭矩反馈
✅ 分布式时钟（DC）同步，确保全网时间一致性（< 100 ns）
✅ 性能监控：周期抖动、执行时间、调度延迟统计
✅ CSV 日志记录，便于离线分析


### 2、系统架构

```
┌──────────────────────┐
│   Real-time Task     │ ←─ POSIX + PREEMPT_RT (e.g., 2ms period)
├──────────────────────┤
│ CiA402Controller     │ ←─ 封装状态机与模式设置
├──────────────────────┤
│ PDO Data Exchange    │ ←─ 通过 domain1_pd 共享内存读写
├──────────────────────┤
│ IgH EtherCAT Master  │ ←─ ecrt_master_send/receive + DC sync
└──────────────────────┘
        ↓
┌──────────────────────┐
│ EtherCAT Servo       │ ←─ 支持 CiA 402 + Distributed Clocks
│ (e.g., Elmo, Inovance)│
└──────────────────────┘
```

### 3、CiA402 控制器设计 (CiA402Controller)

#### 3.1 设计目标
提供轻量、标准、零拷贝的 CiA 402 状态机抽象，自动处理从“上电”到“使能运行”的全过程。

#### 3.2 关键特性
- 状态枚举：完整实现 CiA 402 8 种状态（NotReadyToSwitchOn → OperationEnabled）
- 模式支持：涵盖 CST (10)、CSV (9)、CSP (8)、Homing (6) 等标准模式
- 自动状态推进：update() 方法根据当前状态发送正确的控制字（如 0x06 → 0x07 → 0x0F）
- 故障恢复：检测到 Fault 或 FaultReactionActive 时自动发送复位命令（0x80）
- 零依赖内存绑定：通过指针直接操作 PDO 缓冲区，无中间拷贝

> 切换控制模式只需修改 setMode() 参数，并配套更新目标量（torque/velocity/position）及 PDO 映射。


#### 3.3 控制逻辑实现

控制周期（2 ms）
- 接收帧并解析输入 PDO
```cpp
ecrt_master_receive(master);
ecrt_domain_process(domain1);
```

- 更新 CiA402 状态机
```cpp
controller.update();
```

- 若已使能，执行控制逻辑


- 分布式时钟同步
```cpp
ecrt_master_sync_reference_clock_to(master, current_time_ns);
ecrt_master_sync_slave_clocks(master);
```

- 发送输出 PDO
```cpp
ecrt_domain_queue(domain1);
ecrt_master_send(master);
```

## 二、《IgH EtherCAT主站开发案例》相关笔记【技术涉及 Linux 驱动开发】

### 1、ethercat CLI 工具

- ethercat CLI 工具 是 IgH EtherCAT 主站（IgH EtherCAT Master）项目 提供的一个用户空间命令行程序，用于与内核中的 EtherCAT 主站模块（ec_master.ko）交互。它的实现原理并不复杂，但涉及 Linux 内核驱动编程、设备文件操作和 ioctl 通信机制。

下面从 架构、核心机制、关键源码逻辑 三个层面为你解析 ethercat CLI 工具是如何实现的。

#### 1.1 整体架构：用户态 ↔ 内核态通信

```
+---------------------+
|   ethercat (CLI)    | ← 用户空间程序（C语言编写）
+----------↑----------+
           |  open() + ioctl()
           ↓
   /dev/EtherCAT[0-9]   ← 字符设备节点（由 ec_master.ko 创建）
           ↑
+----------↓----------+
|   ec_master.ko      | ← 内核模块（实现 EtherCAT 协议栈）
+---------------------+
```

> 核心机制：通过 ioctl() 系统调用向 /dev/EtherCAT0 发送控制命令，内核模块处理后返回结果。


#### 1.2 关键实现机制详解

##### 1.2.1 设备节点创建
- 当 `insmod ec_master.ko` 成功加载后，内核会：
    - 注册一个字符设备（主设备号动态分配）
    - 在 /dev/ 下创建设备文件，如 /dev/EtherCAT0
- 这个设备支持标准文件操作：`open`, `release`, `ioctl`


##### 1.2.2 CLI 工具的工作流程（以 ethercat slaves 为例）

- 步骤 1：打开设备
```c
int fd = open("/dev/EtherCAT0", O_RDWR);
```

- 步骤 2：构造 ioctl 参数结构体

```c
struct ec_ioctl_master_t master;
master.master_index = 0; // 主站索引
```

- 步骤 3：调用 ioctl 获取从站数量
```c
ioctl(fd, EC_IOCTL_MASTER_GET_SLAVES, &master);
```

- 步骤 4：循环获取每个从站信息
```c
for (i = 0; i < master.slave_count; i++) {
    struct ec_ioctl_slave_info_t info;
    info.slave_position = i;
    ioctl(fd, EC_IOCTL_SLAVE_INFO, &info);
    printf("Slave %d: %04x:%08x\n", i, info.vendor_id, info.product_code);
}
```

- 步骤 5：关闭设备
```c
close(fd);
```

##### 1.2.3 源码结构（IgH 项目）

- 在 IgH 源码中，ethercat CLI 工具位于：
```
ethercat/
├── tool/               ← CLI 工具源码目录
│   ├── ethercat.c      ← 主入口，解析命令行参数
│   ├── cmd_*.c         ← 各子命令实现（cmd_slaves.c, cmd_upload.c 等）
│   └── lib/            ← 封装 ioctl 调用的辅助函数
└── devices/ec_master/  ← 内核模块 ioctl 处理逻辑（ec_ioctl.c）
```

- 关键文件说明：

文件	                         作用
tool/ethercat.c	                main() 函数，解析 ethercat slaves、ethercat upload 等子命令
tool/cmd_slaves.c	            实现 ethercat slaves 命令，调用 ioctl 获取从站列表
tool/lib/ethercat_tool.h	    定义通用工具函数，如 open_master()
devices/ec_master/ec_ioctl.c	内核中处理所有 ioctl 请求的函数

##### 1.2.4 举个实际例子：ethercat upload

当你运行：
```bash
ethercat upload -p 0 0x1018 0x01
```

（从位置 0 的从站读取对象字典 0x1018 subindex 0x01，即 Vendor ID）

背后发生了什么？

- CLI 解析参数 → 调用 cmd_upload()
- 打开 /dev/EtherCAT0
- 构造 struct ec_ioctl_sdo_request：

```c
req.slave_position = 0;
req.index = 0x1018;
req.subindex = 0x01;
req.data_size = 4; // uint32
```

- 调用 ioctl(fd, EC_IOCTL_SDO_UPLOAD, &req)
- 内核模块：
    - 构造 SDO 请求帧
    - 发送到从站
    - 等待响应（可能阻塞）
    - 将结果写回 req.data
- CLI 打印 req.data 的值


##### 1.2.5 扩展：如何自己写一个 EtherCAT 控制程序？

不需要依赖 ethercat CLI，可以直接使用相同的机制：

```c
#include <sys/ioctl.h>
#include "ec_ioctl.h"  // 来自 IgH 源码

int main() {
    int fd = open("/dev/EtherCAT0", O_RDWR);
    struct ec_ioctl_master_state state;
    ioctl(fd, EC_IOCTL_MASTER_STATE, &state);
    printf("Master state: %d\n", state.master_state);
    close(fd);
    return 0;
}
```

- 编译时链接即可，无需额外库（因为通信全靠 ioctl）

>  libethercat.so 其实是对这些 ioctl 的进一步封装，提供更高级 API（如 ecrt_master_create()），适合写复杂应用。

##### 1.2.6 总结
组件	         角色
ethercat CLI	用户态“遥控器”，通过 ioctl 操控内核主站
/dev/EtherCAT0	内核与用户空间的通信桥梁
ec_master.ko	真正执行 EtherCAT 协议的“大脑”
ioctl	        标准化命令通道，安全且高效


### 2、ethercat CLI 工具、ec_generic.ko、ec_master.ko 区别

#### 2.1 ethercat CLI 工具
`ethercat` 是一个 **用户态 CLI 工具**，用于与 IgH EtherCAT 主站内核模块交互。

- 功能包括：
    - 启动/停止主站 (ethercat master)
    - 扫描总线上的从站设备 (ethercat slaves)
    - 配置 PDO 映射、SDO 访问
    - 查看网络状态、错误信息等

> 它本身 不实现 EtherCAT 协议栈，而是通过 ioctl 系统调用 与内核中的 ec_master.ko 模块通信。

#### 2.2 ec_master.ko

用途：
- 这是 IgH EtherCAT 主站的核心内核模块。
- 实现了完整的 EtherCAT 主站协议栈，包括：
    - 实时帧的构造与发送（通过网络接口）
    - 分布时钟（DC, Distributed Clocks）同步
    - 状态机管理（Init → PreOP → SafeOP → OP）
    - PDO/SDO 处理逻辑
    - 中断或高精度定时器驱动的周期性任务调度（依赖实时补丁如 PREEMPT_RT）

通过 `insmod ec_master.ko` 加载后，会在 `/dev/EtherCAT0` 创建设备节点，并注册 ioctl 接口供 ethercat 工具使用。

#### 2.3 ec_generic.ko
🔧 用途：

- 这是一个 通用的 EtherCAT 网络设备驱动模块。
- 它将标准的 以太网网卡（如 eth0）“劫持”为 EtherCAT 主站专用端口。
- 原理：
    - 在加载时绑定到指定的物理网卡（如 eth0）
    - 绕过 Linux TCP/IP 协议栈，直接操作网卡发送/接收原始 EtherCAT 帧（类型为 0x88a4）
    - 提供底层帧收发接口给 ec_master.ko 

- 加载方式（通常在 ec_master.ko 之后）：
```bash
insmod ec_generic.ko main_devices=00:11:22:33:44:55  # MAC 地址或接口名
```

#### 2.4 三者协作关系图
```
+---------------------+
|   用户应用 / CLI    |  ←→  ioctl()
|   (ethercat 命令)   |
+----------↑----------+
           |
     /dev/EtherCAT0
           |
+----------↓----------+
|   ec_master.ko      | ←→ EtherCAT 协议栈（状态机、PDO、DC等）
+----------↑----------+
           |
+----------↓----------+
|   ec_generic.ko     | ←→ 直接操作物理网卡（如 eth0）
+----------↑----------+
           |
      [物理以太网口]
           |
      [EtherCAT 从站]
```

总结
文件	         类型	             作用
ethercat	    用户态可执行程序	 管理和调试 EtherCAT 主站的命令行工具
ec_master.ko	内核模块	        实现 EtherCAT 主站核心协议栈
ec_generic.ko	内核模块	        将普通以太网卡转为 EtherCAT 主站端口


```
部署顺序建议：

先拷贝 .so 库（供未来用户程序链接）
加载 ec_master.ko
加载 ec_generic.ko 并绑定网卡
使用 ethercat 命令初始化主站并扫描从站
```

如果你后续要开发自己的 EtherCAT 应用（如控制伺服驱动器），通常会：

- 使用 libethercat.so 编写 C/C++ 程序
- 或直接调用 ethercat 脚本进行自动化测试




### 3、Working Counter

#### 3.1 什么是 Working Counter
```cpp
// 涉及的代码：
if (ds.working_counter != domain1_state.working_counter) {
    printf("Domain1: WC %u.\n", ds.working_counter);
}
```


- Working Counter 是一个16位的计数器，位于 EtherCAT 数据帧中。它的核心作用是：为过程数据的“读/写”操作提供一种轻量级、高效的确认机制。
- 可以把它理解为一个 “已成功完成操作”的回执。

工作原理：
- 1、主站发出数据帧时，帧中的 WC 初始值为 0。
- 2、当数据帧在网络中循环时，每个从站若成功处理了帧中分配给自己的读写命令（即成功读取了输出数据或写入了输入数据），就会将 WC 的值 增加 1。
- 3、帧返回主站后，主站检查最终的 WC 值。

在 Domain 上下文中的含义：
对于配置好的 Domain 过程数据通信，其 预期的 WC 值等于该 Domain 内所有 PDO 条目被成功访问次数的总和。
- 例如：主站向从站写入2个数据项，并从从站读取3个数据项，则预期 WC 为 5。

代码段解释：
上面的代码通过比较当前 WC (ds.working_counter) 与已知的正确状态 (domain1_state.working_counter) 来监控通信健康度。

- 主站最终收到帧时，WC 的值反映了：
    - 如果 WC == 预期值 → 所有数据交换成功。
    - 如果 WC < 预期值 → 有从站未响应或通信异常，部分数据交换失败。



#### 3.2 Working Counter 如何工作

为了理解 WKC，我们首先要理解 EtherCAT 数据帧的结构。一个 EtherCAT 帧中包含多个子报文，每个子报文用于访问一个或多个从站的特定内存区域。

- 1、初始值：当 EtherCAT 主站发出一个数据帧时，帧中每个子报文的 WKC 字段初始值被设置为 0。
- 2、“路过”处理：数据帧依次通过网络中的每一个从站。
    - 每个从站会检查子报文的地址是否与自己的地址匹配。
    - 如果匹配并且从站成功执行了报文所请求的操作（例如，读取了本地数据到报文中，或将报文中的数据写入本地内存），那么该从站就会将这个子报文的 WKC 值增加 1。
- 3、返回主站：当数据帧在网络上完成一个循环，最终返回到主站时，主站会检查每个子报文的 WKC 值。
- 4、验证结果：主站通过比较 返回的 WKC 值 和 预期的 WKC 值 来判断通信是否成功。



### 4、wc_state

```cpp
if (ds.wc_state != domain1_state.wc_state) {
    printf("Domain1: State %u.\n", ds.wc_state);
}
```

`wc_state` 是 IgH 库对 Working Counter 的进一步抽象状态，通常表示通信质量等级，比如：
- 0：OK（所有从站正常响应）
- 1：部分从站未响应（WC 不完整）
- 2：完全无响应（WC = 0）
- （具体值请查阅 IgH 文档，不同版本可能不同）



### 5、check_domain1_state() 的核心作用

   功能	                                 说明
监控通信健康	通过 Working Counter 判断从站是否在线、PDO 是否正常交换
避免日志刷屏	只在状态变化时打印（比如从正常→异常，或异常→恢复）
辅助调试	    如果电机不动，看终端是否打印 WC 变化，可快速定位是通信问题还是控制逻辑问题


### 6、AL 状态

```cpp
typedef struct {
    unsigned int slaves_responding;  // 响应的从站数量
    unsigned int al_states : 4;  // 所有从站 AL 状态的聚合（按位或）
    unsigned int link_up : 1;    // 物理以太网链路是否连通（0/1）
} ec_master_state_t;
```


- AL 状态是 EtherCAT 从站内部状态机的当前状态，由 CoE（CANopen over EtherCAT） 协议定义。
- 每个从站都有自己的 AL 状态，而 ms.al_states 是所有从站 AL 状态的按位或（bitwise OR）结果。
- 常见 AL 状态值（十六进制）：
    - 0x00：Init（初始化）
    - 0x02：Pre-Operational（预操作）
    - 0x04：Safe-Operational（安全运行）
    - 0x08：Operational（运行中）✅ 正常控制状态
    - 0x10：Error（错误）


- 举例：
    - 如果你的从站成功进入运行模式，al_states 通常是 0x08。
    - 如果多个从站处于不同状态，比如一个在 Operational（0x08），一个在 PreOp（0x02），则 al_states = 0x0A（0x08 | 0x02）。

    ```
    AL states: 0x08.   // 所有从站已进入运行状态
    AL states: 0x02.   // 仍在预操作状态（可能未发送 OP 命令）
    ```

### 7、从站配置状态

```cpp
typedef struct  {
    unsigned int online : 1;        // 该从站当前的 AL 状态（Application Layer State）
    unsigned int operational : 1;   // 是否在线（能通信）
    unsigned int al_state : 4;      // 是否已进入 Operational 模式
} ec_slave_config_state_t;
```

#### 7.1 online 字段

含义：
- online = 1 表示：主站能与该从站完成基本通信（能读写邮箱、对象字典等）。
- online = 0 表示：从站无响应（可能未上电、地址错误、网线断开等）。

> ⚠️ 注意：online 不等于 “能交换 PDO”！它只表示基本连接建立。
>即使 online=1，如果 PDO 映射错误或未激活，PDO 数据仍可能无法传输。


#### 7.2 operational 字段

含义：
- operational = 1 表示：该从站已成功进入 EtherCAT 的 Operational 状态，可以正常收发 PDO 数据。
- 这是你能发送目标位置/扭矩、接收反馈值的前提！

> 重点：主站必须显式发送“进入 OP 模式”的命令（通常通过 ecrt_master_activate() 触发），从站才会切换到此状态。

### 8、接收 EtherCAT 过程数据

```cpp
ecrt_master_receive(master);   // 从网卡接收帧
ecrt_domain_process(domain1);  // 解析 PDO 数据到 domain1_pd 缓冲区
check_domain1_state();         // 检查 WC 等通信状态
```

这三步完成了 PDO 输入数据的更新（如实际位置、速度、状态字等）。
domain1_pd 缓冲区现在包含最新从站反馈。


### 9、主站周期实时循环：cyclic_task()

cyclic_task() 实现的是 2ms 周期的实时循环，它向伺服驱动器下发一个 5Hz 的方波扭矩指令，并记录系统响应，用于测试或演示目的

#### 9.1 理解 EtherCAT 的通信是“帧驱动”+缓冲区双缓冲 机制

EtherCAT 主站每周期只发一个（或少数几个）以太网帧，该帧在环网中“穿行”所有从站，每个从站“就地”读取输出数据并插入输入数据；主站收到返回帧后，将输入数据解析到用户缓冲区——整个过程由“帧”驱动，且使用“双缓冲”避免读写冲突。


#### 9.1.1 帧驱动

1. EtherCAT 帧结构特殊
- 不像普通以太网：一帧只给一个设备。
- EtherCAT 帧是一个“大包裹”，包含：
    - 多个 输出数据段（Master → Slaves）
    - 多个 输入数据段（Slaves → Master）
- 所有从站的数据都塞在同一个以太网帧里！

2. 帧在环网中“穿行”

> [Master] → [Slave1] → [Slave2] → ... → [SlaveN] → 回到 [Master]

- 帧经过每个从站时：
    - 从站“扒开”帧，找到自己的输出数据（如 target_torque），拷贝到本地硬件寄存器。
    - 同时把自己的输入数据（如 actual_pos）。
    - 整个过程在 纳秒级硬件逻辑 中完成，无需 CPU 干预！

3. 通信由“发送帧”触发
- 主站调用 ecrt_master_send() → 发送帧 → 触发全网从站动作。
- 主站调用 ecrt_master_receive() → 接收返回帧 → 获取所有从站反馈。
- 一切同步于“帧”的收发，所以叫“帧驱动”。

> ✅ 优势：
极低延迟（微秒级）
高带宽利用率（无 TCP/IP 开销）
确定性（每周期固定时间通信）

#### 9.1.2 双缓冲区缓冲
> 双缓冲区缓冲包括：内核缓冲区 + 应用层缓冲区

这是软件层面的设计，用于解决“主站应用线程”和“IgH 内核驱动”之间的并发访问冲突。

🧠 问题场景
- 应用线程：正在读 actual_pos 做控制计算。
- 同时，内核驱动：正在把新收到的帧数据写入缓冲区。
- 如果共用一块内存 → 可能读到半新半旧的脏数据！

解决方案：双缓冲（Ping-Pong Buffer）
IgH 使用两套缓冲区：

          缓冲区	                             用途
Working Buffer（工作缓冲区）	   应用程序读写的地方（即你的 domain1_pd）
Processing Buffer（处理缓冲区）	   内核驱动接收/发送帧时使用的内部缓冲区



数据流向（每周期）：
- 开始周期：
    - 应用程序在 Working Buffer 中写新的输出（如 target_torque）
    - Working Buffer 中的输入仍是上一周期的数据（actual_pos[N-1]）

- 调用 ecrt_domain_queue() + ecrt_master_send()：
    - IgH 将 Working Buffer 的输出部分 拷贝到 Processing Buffer
    - 发送帧（含 Processing Buffer 中的输出数据）
- 帧返回后，调用 ecrt_master_receive() + ecrt_domain_process()：
    - IgH 将帧中的输入数据解析到 Processing Buffer
    - 然后 **原子交换**：Processing Buffer ↔ Working Buffer
    - 现在，domain1_pd（即 Working Buffer）中的输入数据已更新为最新值！


#### 9.1.3 结合代码查看数据流

```cpp
while (1) {
    // 1. Sleep 到周期起点

    // 2. RECEIVE: 更新输入 PDO（实际是交换缓冲区）
    ecrt_master_receive(master);      // 接收帧
    ecrt_domain_process(domain1);     // 将输入数据放入 domain1_pd（Working Buffer）

    // 此刻 domain1_pd 中的 actual_pos 是最新值（来自上一帧）

    // 3. 应用逻辑：读输入、计算、写输出
    actual_pos = EC_READ_U32(domain1_pd + off_pos_actual); // 安全！
    EC_WRITE_S16(domain1_pd + off_target_tor, new_value);  // 写到 Working Buffer

    // 4. SEND: 将输出 PDO 发送出去
    ecrt_domain_queue(domain1);       // 准备发送（拷贝到 Processing Buffer）
    ecrt_master_send(master);         // 发送帧
}
```

🔄 关键点：
- 读和写都在同一块 domain1_pd 上操作，但背后是双缓冲保障一致性。
- 你不需要关心缓冲区切换，IgH 自动完成。
- 每次 ecrt_domain_process() 后，输入数据就是“当前可用的最新值”。

✅ 总结

术语	             含义
帧驱动	         所有通信由周期性发送/接收 EtherCAT 帧触发，帧内包含所有从站 I/O
双缓冲	         应用使用 Working Buffer，驱动使用 Processing Buffer，通过原子交换避免读写冲突
对开发者的意义 	  你只需在 receive/process 后读输入，在 queue/send 前写输出，其余由 IgH 保证时序与一致性

### 10、分布式时钟 DC

EtherCAT 主站的“帧同步”和双缓冲区缓冲机制确保了全网设备的数据同步。而**分布式时钟**是实现全网设备**亚微妙级时间同步**的核心技术。虽然“DC”功能主要由从站硬件**（ESC 芯片）**实现，但主站扮演着“时间源”和“同步协调者”的关键角色。

#### 10.1 DC 同步的核心目标

> 让所有支持 DC 的从站，拥有一个与主站高度一致的“系统时间”（System Time），从而实现：
多轴运动严格同步（如机器人协同）
精确事件打标（Timestamping）
周期性 SYNC0/SYNC1 信号对齐
数据采样时间戳统一


#### 10.2 主站在 DC 机制中的三大职责

1、作为参考时钟源（Reference Clock）
- EtherCAT 规范规定：**总线中第一个支持 DC 的从站**（通常是 slave[0]）被选为**参考时钟从站**（Reference Slave）。
- 但这个**参考从站的时钟必须与主站本地时钟对齐**！
- 因此，**主站需要将自己的系统时间“注入”到参考从站中**，使其成为全网的时间基准。

> 关键点：主站 ≠ 直接提供时间，而是通过“校准参考从站”来间接定义全网时间。

2、周期性同步参考从站

主站需定期执行：
```cpp
ecrt_master_sync_reference_clock_to(master, system_time_ns);
```

- 将当前主站的高精度系统时间（如 CLOCK_MONOTONIC）写入参考从站的 DC 系统时间寄存器（0x910/0x914）。
- 这确保了即使参考从站晶振有漂移，也能被主站拉回正确时间。

3、广播同步命令，校正所有从站

调用：
```cpp
ecrt_master_sync_slave_clocks(master);
```

- 主站发送 广播帧，触发所有 DC 从站执行：
    - 测量与参考从站的 传播延迟（Propagation Delay）
    - 根据延迟补偿本地时钟偏移
    - 调整本地时钟频率（通过 PI 控制器）
- 最终使所有从站的 System Time 与参考从站对齐。

```cpp
// 获取当前主站系统时间
clock_gettime(CLOCK_TO_USE, &time);

// 将主站时间同步到参考从站（定义全网时间零点）
ecrt_master_sync_reference_clock_to(master, TIMESPEC2NS(time));

// 广播同步命令，让所有从站对齐到参考从站
ecrt_master_sync_slave_clocks(master);
```

### 11、igh 程序的网络通信原理
#### 10.1 EtherCAT 通信机制
##### 10.1.1 EtherCAT 协议框架
- （什么是 EtherCAT 协议？）EtherCAT 是一种工业实时以太网通信协议，应用于实时性要求极高的应用。 
- （为什么 EtherCAT 实时强？）EtherCAT 最大的特点在于其**分布式时钟（DC）机制**和数据处理方式。它允许从站设备在接收到数据时直接处理相关数据，并将相应数据返回，从而减少主站的处理负担，显著提升了通信效率。



在 EtherCAT 协议框架中，数据【以帧的形式】通过网络