# MrGate Streamer 项目架构分析

## 📋 项目概述

**MrGate Streamer** 是基于 ALVR (Air Light VR) 的 VR 流媒体传输系统，用于将 PC 上的 VR 游戏实时流传输到 VR 头显设备。项目采用 Rust 编写，支持多种 VR 设备（Meta Quest、Pico、Vive Focus 等）。

**核心功能**：
- 实时视频编码与传输
- 音频流传输
- 头显追踪与控制器输入
- 自适应码率控制
- 网络优化与延迟管理

---

## 🏗️ 整体架构

### ASCII 架构图
```
┌─────────────────────────────────────────────────────────────────┐
│                     MrGate Streamer System                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┼─────────────┐
                │             │             │
        ┌───────▼────────┐   │   ┌─────────▼────────┐
        │   PC 端        │   │   │   VR 头显端      │
        │  (Server)      │   │   │   (Client)       │
        └────────────────┘   │   └──────────────────┘
                │             │             │
                └─────────────┼─────────────┘
                              │
                    ┌─────────▼──────────┐
                    │  网络传输层        │
                    │  (TCP/UDP Socket)  │
                    └────────────────────┘
```

### Mermaid 系统架构图
```mermaid
graph TB
    subgraph PC["🖥️ PC 端 (Server)"]
        SteamVR["SteamVR<br/>游戏引擎"]
        ServerCore["server_core<br/>核心逻辑"]
        ServerIO["server_io<br/>编码/音频"]
        ServerOpenVR["server_openvr<br/>OpenVR驱动"]
        WebServer["web_server<br/>仪表板"]
        
        SteamVR -->|游戏数据| ServerOpenVR
        ServerOpenVR -->|设备事件| ServerCore
        ServerCore -->|编码指令| ServerIO
        ServerCore -->|配置| WebServer
    end
    
    subgraph Network["🌐 网络传输"]
        TCP["TCP<br/>控制通道"]
        UDP["UDP<br/>数据流"]
    end
    
    subgraph VR["🥽 VR 头显端 (Client)"]
        ClientCore["client_core<br/>核心逻辑"]
        ClientOpenXR["client_openxr<br/>OpenXR运行时"]
        Graphics["graphics<br/>图形渲染"]
        VideoDecoder["video_decoder<br/>视频解码"]
        Audio["audio<br/>音频处理"]
        
        ClientCore -->|追踪数据| ClientOpenXR
        ClientCore -->|解码指令| VideoDecoder
        VideoDecoder -->|解码后数据| Graphics
        ClientCore -->|音频数据| Audio
    end
    
    ServerIO -->|视频包| UDP
    ServerIO -->|音频包| UDP
    ServerCore -->|控制包| TCP
    
    UDP -->|接收数据| ClientCore
    TCP -->|接收控制| ClientCore
    
    ClientOpenXR -->|头显追踪| TCP
    ClientOpenXR -->|控制器输入| TCP
    
    Graphics -->|渲染输出| VRDisplay["VR头显<br/>显示屏"]
    Audio -->|音频输出| Speaker["扬声器"]
    
    style PC fill:#e1f5ff
    style VR fill:#f3e5f5
    style Network fill:#fff3e0
```

---

## 📦 核心模块组成

### 1. **Server 端（PC 端）**

#### 1.1 `server_core` - 服务器核心模块
**职责**：管理整个服务器的运行逻辑
- **connection.rs** - 连接管理与生命周期
- **sockets.rs** - Socket 通信接口
- **web_server.rs** - Web 仪表板服务
- **tracking/** - 追踪系统
  - `mod.rs` - 追踪模块主入口
  - `vmc.rs` - VMC 协议支持
  - `body.rs` - 身体追踪
  - `face.rs` - 面部追踪
- **input_mapping.rs** - 输入映射与控制器处理
- **bitrate.rs** - 自适应码率控制
- **statistics.rs** - 性能统计
- **hand_gestures.rs** - 手势识别
- **haptics.rs** - 触觉反馈
- **logging_backend.rs** - 日志系统
- **c_api.rs** - C 语言接口（与 OpenVR 交互）

#### 1.2 `server_io` - 服务器 I/O 模块
**职责**：处理视频编码、音频处理、文件系统操作
- 视频编码管理
- 音频处理
- 文件系统操作

#### 1.3 `server_openvr` - OpenVR 集成
**职责**：与 SteamVR 和 OpenVR 驱动交互
- OpenVR 驱动接口
- 设备管理
- 事件处理

---

### 2. **Client 端（VR 头显端）**

#### 2.1 `client_core` - 客户端核心模块
**职责**：管理客户端的运行逻辑
- **connection.rs** - 连接管理
- **sockets.rs** - Socket 通信
- **graphics/** - 图形渲染系统
  - `mod.rs` - 图形模块主入口
  - `stream.rs` - 流媒体渲染
  - `opengl.rs` - OpenGL 渲染
  - `staging.rs` - 暂存区管理
  - `lobby.rs` - 大厅界面
- **video_decoder/** - 视频解码
  - `mod.rs` - 解码模块主入口
  - `android.rs` - Android 硬件解码
- **audio.rs** - 音频处理
- **storage.rs** - 本地存储
- **statistics.rs** - 性能统计
- **logging_backend.rs** - 日志系统
- **c_api.rs** - C 语言接口

#### 2.2 `client_openxr` - OpenXR 集成
**职责**：与 OpenXR 运行时交互
- OpenXR 运行时接口
- 头显追踪
- 控制器输入

#### 2.3 `client_mock` - 客户端模拟器
**职责**：用于测试和开发
- 模拟头显设备
- 模拟输入

---

### 3. **通用模块**

#### 3.1 `sockets` - 网络通信层
**职责**：提供统一的网络通信接口
```
sockets/
├── backend/
│   ├── tcp.rs      - TCP 连接
│   └── udp.rs      - UDP 连接
├── control_socket.rs  - 控制通道
├── stream_socket.rs   - 数据流通道
└── lib.rs
```

#### 3.2 `packets` - 数据包定义
**职责**：定义所有网络通信的数据包格式
- 控制包
- 视频包
- 音频包
- 追踪包

#### 3.3 `common` - 通用工具库
**职责**：提供共享的数据结构和工具函数
- 数据结构定义
- 工具函数
- 常量定义

#### 3.4 `session` - 会话管理
**职责**：管理连接会话的配置和状态
- 会话配置
- 设置管理

#### 3.5 `events` - 事件系统
**职责**：提供事件发送和接收机制
- 事件定义
- 事件分发

#### 3.6 `filesystem` - 文件系统
**职责**：跨平台文件系统操作
- 路径管理
- 文件操作

#### 3.7 `audio` - 音频处理
**职责**：音频编码、解码、处理
- 音频编码
- 音频解码
- 音频混音

#### 3.8 `system_info` - 系统信息
**职责**：获取系统信息
- 设备信息
- 性能信息

---

### 4. **工具与辅助模块**

#### 4.1 `xtask` - 构建任务
**职责**：自动化构建、打包、部署
- 编译管理
- 打包脚本
- 版本管理

#### 4.2 `dashboard` - 仪表板
**职责**：Web UI 界面
- 设置管理
- 连接管理
- 统计显示

#### 4.3 `launcher` - 启动器
**职责**：应用启动和管理
- 应用启动
- 配置加载

#### 4.4 `gui_common` - GUI 通用组件
**职责**：共享的 GUI 组件
- UI 组件库
- 样式定义

#### 4.5 `vrcompositor_wrapper` - VR 合成器包装
**职责**：包装 VR 合成器接口
- 合成器接口
- 渲染管理

#### 4.6 `vulkan_layer` - Vulkan 层
**职责**：Vulkan 图形 API 层
- Vulkan 驱动接口
- 图形优化

#### 4.7 `adb` - Android 调试桥
**职责**：与 Android 设备通信
- ADB 命令执行
- 设备管理

---

## 🔄 模块间通信关系

```
┌──────────────────────────────────────────────────────────────┐
│                      Server 端 (PC)                           │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              server_core (核心逻辑)                      │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │ │
│  │  │ connection   │  │ tracking     │  │ input_mapping│  │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │ │
│  │  │ bitrate      │  │ statistics   │  │ haptics      │  │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │ │
│  └──────────────────────────────────────────────────────────┘ │
│           │                    │                    │          │
│           ▼                    ▼                    ▼          │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │  server_io       │  │  server_openvr   │  │  web_server  │ │
│  │ (编码/音频)      │  │  (OpenVR驱动)    │  │  (仪表板)    │ │
│  └──────────────────┘  └──────────────────┘  └──────────────┘ │
│           │                    │                    │          │
│           └────────────────────┼────────────────────┘          │
│                                │                               │
│                    ┌───────────▼──────────────┐                │
│                    │   sockets (网络层)       │                │
│                    │ ┌──────────┐ ┌────────┐ │                │
│                    │ │TCP/UDP   │ │control │ │                │
│                    │ └──────────┘ └────────┘ │                │
│                    └───────────┬──────────────┘                │
│                                │                               │
└────────────────────────────────┼───────────────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   网络传输 (Wi-Fi/有线) │
                    └────────────┬────────────┘
                                 │
┌────────────────────────────────▼───────────────────────────────┐
│                      Client 端 (VR头显)                        │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    ┌───────────▼──────────────┐                │
│                    │   sockets (网络层)       │                │
│                    │ ┌──────────┐ ┌────────┐ │                │
│                    │ │TCP/UDP   │ │stream  │ │                │
│                    │ └──────────┘ └────────┘ │                │
│                    └───────────┬──────────────┘                │
│                                │                               │
│           ┌────────────────────┼────────────────────┐          │
│           │                    │                    │          │
│           ▼                    ▼                    ▼          │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │  client_core     │  │ client_openxr    │  │ client_mock  │ │
│  │ (核心逻辑)       │  │ (OpenXR运行时)   │  │ (模拟器)     │ │
│  └──────────────────┘  └──────────────────┘  └──────────────┘ │
│           │                    │                               │
│  ┌────────▼────────┐  ┌────────▼────────┐                     │
│  │  graphics/      │  │  video_decoder/ │                     │
│  │  ├─ stream      │  │  ├─ android     │                     │
│  │  ├─ opengl      │  │  └─ mod         │                     │
│  │  ├─ staging     │  └─────────────────┘                     │
│  │  └─ lobby       │                                           │
│  └─────────────────┘                                           │
│           │                                                    │
│           ▼                                                    │
│  ┌──────────────────┐                                          │
│  │  audio.rs        │                                          │
│  │ (音频处理)       │                                          │
│  └──────────────────┘                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 数据流向

### 1. **视频流传输**
```
Server 端:
  SteamVR 游戏 → server_openvr → server_io (编码) 
  → packets (打包) → sockets (TCP/UDP) → 网络

Client 端:
  网络 → sockets (接收) → packets (解包) 
  → video_decoder (解码) → graphics (渲染) → VR头显
```

### 2. **音频流传输**
```
Server 端:
  SteamVR 音频 → server_io (处理) 
  → packets (打包) → sockets → 网络

Client 端:
  网络 → sockets (接收) → packets (解包) 
  → audio (处理) → 头显扬声器
```

### 3. **追踪数据流**
```
Client 端:
  VR头显传感器 → client_openxr (获取) 
  → packets (打包) → sockets → 网络

Server 端:
  网络 → sockets (接收) → packets (解包) 
  → tracking (处理) → server_core (应用) → SteamVR
```

### 4. **控制输入流**
```
Client 端:
  控制器输入 → client_openxr (获取) 
  → packets (打包) → sockets → 网络

Server 端:
  网络 → sockets (接收) → packets (解包) 
  → input_mapping (映射) → server_core (应用) → SteamVR
```

---

## 🔌 关键接口与协议

### 1. **Socket 通信**
- **控制通道** (`control_socket.rs`)：用于连接管理、配置同步
- **数据流通道** (`stream_socket.rs`)：用于视频、音频、追踪数据传输
- **后端实现**：
  - TCP：可靠连接，用于控制和配置
  - UDP：低延迟，用于实时数据流

### 2. **数据包格式** (`packets`)
- 统一的序列化格式
- 支持多种数据类型
- 版本兼容性管理

### 3. **事件系统** (`events`)
- 事件发送与接收
- 异步事件处理
- 事件类型定义

### 4. **配置管理** (`session`)
- 会话配置
- 设置持久化
- 动态配置更新

---

## 🎯 关键功能模块详解

### 1. **自适应码率控制** (`bitrate.rs`)
- 监测网络状况
- 动态调整编码码率
- 优化传输效率

### 2. **追踪系统** (`tracking/`)
- **VMC 协议**：虚拟动作捕捉
- **身体追踪**：全身动作捕捉
- **面部追踪**：面部表情识别

### 3. **输入映射** (`input_mapping.rs`)
- 控制器按键映射
- 手势识别
- 自定义绑定

### 4. **性能统计** (`statistics.rs`)
- 帧率监测
- 延迟测量
- 带宽统计

### 5. **触觉反馈** (`haptics.rs`)
- 振动反馈
- 力反馈
- 触觉效果

---

## 🛠️ 构建与部署

### 1. **构建系统** (`xtask`)
- 自动化编译
- 跨平台支持
- 版本管理

### 2. **打包脚本**
- Windows 安装程序
- Linux 包
- Flatpak 支持

### 3. **自动化脚本** (`auto_script/`)
- `MrgateStart.bat` - 启动服务器
- `MrgateEnd.bat` - 停止服务器
- `FetchGitVersion.bat` - 获取版本信息

---

## 📈 依赖关系图

```
server_core ◄─────────────────────────────────────────┐
  ├─ server_io                                        │
  ├─ server_openvr                                    │
  ├─ sockets ◄──────────────────────────────────┐    │
  ├─ packets ◄──────────────────────────────┐   │    │
  ├─ common ◄──────────────────────────┐    │   │    │
  ├─ session                           │    │   │    │
  ├─ events                            │    │   │    │
  ├─ filesystem                        │    │   │    │
  ├─ audio                             │    │   │    │
  └─ system_info                       │    │   │    │
                                       │    │   │    │
client_core ◄──────────────────────────┼────┼───┼────┼──┐
  ├─ client_openxr                     │    │   │    │  │
  ├─ client_mock                       │    │   │    │  │
  ├─ sockets ◄────────────────────────┘    │   │    │  │
  ├─ packets ◄──────────────────────────────┘   │    │  │
  ├─ common ◄────────────────────────────────────┘    │  │
  ├─ session                                         │  │
  ├─ events                                          │  │
  ├─ filesystem                                      │  │
  ├─ audio                                           │  │
  └─ system_info                                     │  │
                                                     │  │
dashboard ◄──────────────────────────────────────────┘  │
  ├─ gui_common                                         │
  ├─ common                                             │
  └─ session                                            │
                                                        │
launcher ◄────────────────────────────────────────────┘
  ├─ common
  └─ filesystem
```

---

## 🔐 安全性考虑

1. **网络通信**：支持加密传输
2. **设备认证**：配对机制
3. **权限管理**：最小权限原则
4. **数据隐私**：本地处理，不上传数据

---

## 📝 版本信息

- **项目版本**：1.4.2
- **Rust 版本**：1.77+
- **ALVR 基础**：a448c49f4783a30da4351ae6a4533423dd40f576 (2024-11-10)
- **OpenVR 版本**：4c85abcb7f7f1f02adaf3812018c99fc593bc341 (2021-02-25)

---

## 🚀 启动参数

```bash
# 自动启动模式
"MrGate Dashboard.exe" --auto_start_mode

# 启用图像扩展（更好的画质）
--image_extension

# 禁用自适应码率
--abr_disable

# 设置默认码率（Mbps）
--default_video_mbps 40

# 完整示例
"MrGate Dashboard.exe" --auto_start_mode --image_extension --abr_disable --default_video_mbps 40
```

---

## 📚 相关资源

- **ALVR 官方仓库**：https://github.com/alvr-org/ALVR
- **OpenVR 仓库**：https://github.com/ValveSoftware/openvr
- **原始仓库**：git@codeup.aliyun.com:6593ae8a48d346420353e961/wuzhi-streamer.git

---

## 🎓 架构设计原则

1. **模块化**：各模块职责清晰，低耦合
2. **可扩展性**：易于添加新的设备支持和功能
3. **性能优先**：关键路径优化，减少延迟
4. **跨平台**：支持 Windows、Linux、Android
5. **可维护性**：清晰的代码结构和文档

---

**文档生成时间**：2026-03-16  
**项目路径**：`d:\mrgate-streamer`
