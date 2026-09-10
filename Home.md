# WVP-PRO (GB28181 & ONVIF 双协议分支) 技术全景文档

欢迎查阅 **WVP-PRO** 深度扩展分支的技术全景 Wiki。本项目在原生支持 **GB28181-2016 / 2022** 国标视频协议的基础上，**自研了高性能原生 ONVIF 协议支持**（WS-Discovery 局域网探测、时钟偏斜动态补偿 WS-Security、Profile 码流解析、ZLM 自动拉流接管与 PTZ 云台坐标归一化控制），并实现了 **Docker All-in-One 多架构一体化镜像极速交付（约300MB）**。

---

## 🌟 核心特性与架构升级

`mermaid
flowchart TD
    subgraph IPC["安防摄像机与监控设备群"]
        GB_CAM["GB28181 国标摄像头<br/>(海康 / 大华 / 宇视等)"]
        ONVIF_CAM["ONVIF 摄像头<br/>(Profile S / T / 全网探测)"]
    end

    subgraph WVP_STACK["WVP-PRO 统一信令与管理调度底座"]
        direction TB
        SIP_ENGINE["GB28181 SIP 信令栈<br/>(JAIN-SIP / 状态维护 / 目录同步)"]
        ONVIF_ENGINE["自研轻量 SOAP 引擎<br/>(WS-Discovery / WS-Security / PTZ 归一化)"]
        BIZ_CORE["核心调度与数据中心<br/>(Spring Boot 3.4 / JDK 21 虚拟线程)"]
        WEB_UI["现代响应式 Web UI 控制台<br/>(Vue 2 / 分屏预览 / 操控盘)"]
    end

    subgraph MEDIA["高性能流媒体分发中枢"]
        ZLM["ZLMediaKit (C++20 高性能引擎)<br/>- RTP 国标收流池<br/>- ONVIF RTSP 代理接管<br/>- WebRTC / FLV / HLS / 对讲分发"]
    end

    subgraph STORAGE["数据与缓存基础设施"]
        DB[(MariaDB / MySQL 8.0)]
        CACHE[(Redis 7.0 缓存)]
    end

    GB_CAM <-->|SIP 信令 :8116| SIP_ENGINE
    GB_CAM -->|RTP 媒体流 :30000-30050| ZLM

    ONVIF_CAM <-->|UDP 探测 :3702 / HTTP SOAP :80| ONVIF_ENGINE
    ONVIF_CAM -->|RTSP 媒体流 :554| ZLM

    SIP_ENGINE <--> BIZ_CORE
    ONVIF_ENGINE <--> BIZ_CORE
    BIZ_CORE <-->|RESTful & Webhook| ZLM
    BIZ_CORE <--> DB
    BIZ_CORE <--> CACHE
    WEB_UI <-->|HTTP :18080| BIZ_CORE
`

1. **双协议全功能融合**：打破传统国标平台的接入限制，局域网内的海康、大华、宇视、雄迈等 ONVIF 摄像头通过一键探测即可秒级入网，统一汇入设备通道树并赋予同等的点播、录像与 PTZ 控制能力；
2. **Zero-New-Dependency 依赖纯洁性**：坚持采用 JDK 21 原生 HttpClient 与现有 dom4j 宽容解析实现 SOAP 引擎，零引入 CXF、Axis 等笨重第三方依赖，完美契合 Java 21 虚拟线程高并发特性；
3. **Docker All-in-One 极速全栈交付**：首创「WVP-PRO + ZLMediaKit + MariaDB + Redis」四合一生产级单容器运行体系，支持 linux/amd64 与 linux/arm64（树莓派/Apple Silicon）双架构，原生集成自愈 Entrypoint 防御，开箱即用。

---

## 📚 知识库全景导航

### 🛠️ 1. 编译与本地开发指南
*适合需要二次开发、修改源码或搭建断点调试环境的开发工程师。*
- **[编译与开发全指南](Compile-and-Dev-Guide)**：
  - 采用 **“Windows 11 开发机 + Linux 离线测试机 + macOS 构建机”** 的三机高效分工拓扑；
  - 彻底规避网络代理握手截断与双向 Webhook 穿透阻隔；
  - 涵盖前端依赖安装与生产构建归位、后端 Maven 打包及离线环境一键拉起。

---

### 🐳 2. Docker All-in-One 全栈交付
*适合需要快速部署、云原生集成或实施交付的运维与架构工程师。*
- **[All-in-One 镜像合并打包架构方案](Docker-All-in-One-Solution)**：
  - 系统架构分析、端口暴露矩阵、硬约束与边界契约；
  - Alpine 3.19 极简运行底座与多阶段构建瘦身设计（最终压缩镜像 $\le$ 280MB）。
- **[All-in-One 双机协同编译与 Docker Hub 发布实施细则](Docker-All-in-One-Implementation)**：
  - Windows 主机与 macOS/Colima 协同构建多架构镜像；
  - 具备信号平滑退出与配置热覆盖自愈机制的 ntrypoint.sh 守护引擎；
  - Docker Hub 镜像中心（eaticle/wvp-pro-aio）拉取与一键启动使用手册。

---

### 📹 3. ONVIF 原生协议扩展全体系
*详细阐述从协议底座、数据建模、流媒体调度到前端交互与多品牌兼容实测的完整落地过程。*
- **[ONVIF 协议支持技术实施方案](ONVIF-Support-Solution)**：
  - 为什么自研轻量 SOAP 引擎？架构契约矩阵与代码组织规划。
- **[五阶段实施工程指南总览](ONVIF-Implementation-Guide)**：
  - 五阶段工程分解全景与跨阶段演进路线图。
- **[阶段一：通信底座与网络探测](ONVIF-Phase-1-SOAP-Engine-and-Discovery)**：
  - JDK 21 原生 HttpClient 通信栈、动态时钟偏斜补偿与 WS-Discovery 探测器。
- **[阶段二：持久化与通道同步](ONVIF-Phase-2-Persistence-and-Channel-Sync)**：
  - 增量 SQL 表结构设计、OnvifDevice 领域模型与通道归一化挂接 (data_type=4)。
- **[阶段三：流媒体调度与云台控制](ONVIF-Phase-3-Media-Proxy-and-PTZ-Control)**：
  - ZLM StreamProxy 代理拉流接管、无人观看自动停流与 PTZ 坐标归一化模型。
- **[阶段四：RESTful API 与 Web UI](ONVIF-Phase-4-RESTful-API-and-Web-UI)**：
  - 控制器端点设计、前端 Axios API 封装、Vue 2 设备台账、搜寻抽屉与控制盘。
- **[阶段五：联调验证与交付基线](ONVIF-Phase-5-Testing-Verification-and-Doc-Sync)**：
  - JUnit 5 自动化单元测试、海康/大华/宇视/雄迈主流 IPC 兼容性实测与避坑指南。

---

### 🩺 4. 调试与故障排查
*实战踩坑记录与快速定位手册。*
- **[ONVIF 接入调试与优化方案 (修订版)](ONVIF-Debug-Optimization-Plan)**：
  - 深度解析时钟偏斜鉴权失败、WS-Discovery 端口抢占与组播丢包根因，提供经过验证的高可靠解决方案。

---

## ⚡ 极速起步 (Quick Start)

### 选项 A：使用 Docker 极速体验 (推荐)
仅需一条命令即可拉起包含流媒体与数据库的全套生产环境：
`ash
docker run -d \
  --name wvp-aio \
  --restart unless-stopped \
  --net=host \
  -v /opt/wvp-aio-data/data/mysql:/var/lib/mysql \
  -v /opt/wvp-aio-data/data/record:/opt/media/bin/www/record \
  -v /opt/wvp-aio-data/logs:/opt/wvp/logs \
  reaticle/wvp-pro-aio:2.7.4
`
访问 http://<宿主机IP>:18080，使用默认账号密码 dmin / dmin 登录。

### 选项 B：源码开发启动
1. 查阅 [编译与开发指南](Compile-and-Dev-Guide) 准备基础依赖；
2. 启动测试机 MySQL/Redis/ZLM 基础设施；
3. 执行前端编译并将静态资源写入后端；
4. 在 IDE 中启动 com.genersoft.iot.vmp.VManageBootstrap 即可开启断点调试。

---

## 🤝 参与维护与反馈

- **GitHub Issues**：[提交 Bug 报告或功能建议](https://github.com/TREYWANGCQU/wvp-GB28181-pro/issues)
- **分支维护人**：y.wang@reaticle.com
- **原版开源项目**：感谢 648540858 、夏楚等前辈对于 WVP-PRO 核心架构做出的卓越贡献！