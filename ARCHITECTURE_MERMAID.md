# MrGate Streamer - Mermaid 可视化图表

本文档包含项目架构的 Mermaid 可视化图表，补充主文档 `ARCHITECTURE.md`。

---

## 📊 1. 系统整体架构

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

## 📊 2. 模块通信关系

```mermaid
graph TB
    subgraph ServerSide["🖥️ Server 端 (PC)"]
        subgraph ServerCoreGroup["server_core 核心模块"]
            Connection["connection.rs<br/>连接管理"]
            Tracking["tracking/<br/>追踪系统"]
            InputMapping["input_mapping.rs<br/>输入映射"]
            Bitrate["bitrate.rs<br/>码率控制"]
            Statistics["statistics.rs<br/>性能统计"]
            Haptics["haptics.rs<br/>触觉反馈"]
        end
        
        ServerIO["server_io<br/>编码/音频处理"]
        ServerOpenVR["server_openvr<br/>OpenVR驱动"]
        WebServer["web_server<br/>仪表板"]
        
        Connection -->|管理| Tracking
        Connection -->|管理| InputMapping
        Connection -->|管理| Bitrate
        Connection -->|管理| Statistics
        Connection -->|管理| Haptics
        
        ServerOpenVR -->|事件| Connection
        ServerIO -->|编码数据| Connection
        WebServer -->|配置| Connection
    end
    
    subgraph CommonModules["📦 通用模块"]
        Sockets["sockets<br/>网络通信"]
        Packets["packets<br/>数据包"]
        Common["common<br/>工具库"]
        Session["session<br/>会话管理"]
        Events["events<br/>事件系统"]
    end
    
    subgraph ClientSide["🥽 Client 端 (VR头显)"]
        subgraph ClientCoreGroup["client_core 核心模块"]
            ClientConnection["connection.rs<br/>连接管理"]
            ClientGraphics["graphics/<br/>图形渲染"]
            VideoDecoder["video_decoder/<br/>视频解码"]
            ClientAudio["audio.rs<br/>音频处理"]
        end
        
        ClientOpenXR["client_openxr<br/>OpenXR运行时"]
        
        ClientConnection -->|管理| ClientGraphics
        ClientConnection -->|管理| VideoDecoder
        ClientConnection -->|管理| ClientAudio
        ClientOpenXR -->|事件| ClientConnection
    end
    
    ServerCoreGroup -->|使用| CommonModules
    ClientCoreGroup -->|使用| CommonModules
    
    Connection -->|发送| Sockets
    Sockets -->|接收| ClientConnection
    
    ClientConnection -->|发送| Sockets
    Sockets -->|接收| Connection
    
    style ServerSide fill:#e1f5ff
    style ClientSide fill:#f3e5f5
    style CommonModules fill:#fff3e0
```

---

## 📊 3. 数据流向 - 视频流

```mermaid
graph LR
    SteamVRGame["SteamVR<br/>游戏"]
    ServerOpenVR1["server_openvr<br/>获取帧"]
    ServerIO1["server_io<br/>H.264编码"]
    Packets1["packets<br/>打包"]
    SocketsOut1["sockets<br/>UDP发送"]
    Network1["🌐 网络"]
    SocketsIn1["sockets<br/>UDP接收"]
    Packets2["packets<br/>解包"]
    VideoDecoder["video_decoder<br/>硬件解码"]
    Graphics["graphics<br/>OpenGL渲染"]
    Display["🖥️ VR头显"]
    
    SteamVRGame -->|帧数据| ServerOpenVR1
    ServerOpenVR1 -->|原始帧| ServerIO1
    ServerIO1 -->|编码后| Packets1
    Packets1 -->|序列化| SocketsOut1
    SocketsOut1 -->|传输| Network1
    Network1 -->|接收| SocketsIn1
    SocketsIn1 -->|反序列化| Packets2
    Packets2 -->|编码数据| VideoDecoder
    VideoDecoder -->|解码后| Graphics
    Graphics -->|渲染| Display
    
    style SteamVRGame fill:#e3f2fd
    style Display fill:#e3f2fd
```

---

## 📊 4. 数据流向 - 追踪数据

```mermaid
graph LR
    Sensors["VR头显<br/>传感器"]
    ClientOpenXR["client_openxr<br/>获取追踪"]
    Packets5["packets<br/>打包"]
    SocketsOut3["sockets<br/>TCP发送"]
    Network3["🌐 网络"]
    SocketsIn3["sockets<br/>TCP接收"]
    Packets6["packets<br/>解包"]
    Tracking["tracking/<br/>处理追踪"]
    ServerCore["server_core<br/>应用追踪"]
    SteamVR["SteamVR<br/>更新位置"]
    
    Sensors -->|IMU数据| ClientOpenXR
    ClientOpenXR -->|头显位置| Packets5
    Packets5 -->|序列化| SocketsOut3
    SocketsOut3 -->|传输| Network3
    Network3 -->|接收| SocketsIn3
    SocketsIn3 -->|反序列化| Packets6
    Packets6 -->|追踪数据| Tracking
    Tracking -->|处理| ServerCore
    ServerCore -->|更新| SteamVR
    
    style Sensors fill:#e8f5e9
    style SteamVR fill:#e8f5e9
```

---

## 📊 5. 数据流向 - 控制输入

```mermaid
graph LR
    Controller["控制器<br/>按键/摇杆"]
    ClientOpenXR2["client_openxr<br/>获取输入"]
    Packets7["packets<br/>打包"]
    SocketsOut4["sockets<br/>TCP发送"]
    Network4["🌐 网络"]
    SocketsIn4["sockets<br/>TCP接收"]
    Packets8["packets<br/>解包"]
    InputMapping["input_mapping<br/>映射输入"]
    ServerCore2["server_core<br/>应用输入"]
    SteamVR2["SteamVR<br/>控制器事件"]
    
    Controller -->|输入事件| ClientOpenXR2
    ClientOpenXR2 -->|按键状态| Packets7
    Packets7 -->|序列化| SocketsOut4
    SocketsOut4 -->|传输| Network4
    Network4 -->|接收| SocketsIn4
    SocketsIn4 -->|反序列化| Packets8
    Packets8 -->|输入数据| InputMapping
    InputMapping -->|映射| ServerCore2
    ServerCore2 -->|事件| SteamVR2
    
    style Controller fill:#fff3e0
    style SteamVR2 fill:#fff3e0
```

---

## 📊 6. 模块依赖关系

```mermaid
graph TB
    ServerCore["server_core"]
    ServerIO["server_io"]
    ServerOpenVR["server_openvr"]
    ClientCore["client_core"]
    ClientOpenXR["client_openxr"]
    ClientMock["client_mock"]
    
    Sockets["sockets"]
    Packets["packets"]
    Common["common"]
    Session["session"]
    Events["events"]
    FileSystem["filesystem"]
    Audio["audio"]
    SystemInfo["system_info"]
    
    Dashboard["dashboard"]
    Launcher["launcher"]
    GUICommon["gui_common"]
    
    ServerCore -->|依赖| ServerIO
    ServerCore -->|依赖| ServerOpenVR
    ServerCore -->|依赖| Sockets
    ServerCore -->|依赖| Packets
    ServerCore -->|依赖| Common
    ServerCore -->|依赖| Session
    ServerCore -->|依赖| Events
    ServerCore -->|依赖| Audio
    
    ClientCore -->|依赖| ClientOpenXR
    ClientCore -->|依赖| ClientMock
    ClientCore -->|依赖| Sockets
    ClientCore -->|依赖| Packets
    ClientCore -->|依赖| Common
    ClientCore -->|依赖| Session
    ClientCore -->|依赖| Events
    ClientCore -->|依赖| Audio
    
    Dashboard -->|依赖| GUICommon
    Dashboard -->|依赖| Common
    Dashboard -->|依赖| Session
    
    Launcher -->|依赖| Common
    Launcher -->|依赖| FileSystem
    
    style ServerCore fill:#bbdefb
    style ClientCore fill:#f8bbd0
    style Sockets fill:#fff9c4
    style Packets fill:#fff9c4
    style Common fill:#fff9c4
```

---

## 📊 7. 网络通信协议

```mermaid
graph TB
    subgraph TCP["TCP 控制通道<br/>(可靠连接)"]
        TCPControl["控制包"]
        TCPTracking["追踪数据"]
        TCPInput["输入事件"]
        TCPConfig["配置同步"]
    end
    
    subgraph UDP["UDP 数据流<br/>(低延迟)"]
        UDPVideo["视频包"]
        UDPAudio["音频包"]
        UDPStats["统计信息"]
    end
    
    subgraph Packets["数据包格式"]
        Header["包头<br/>版本/类型/序列号"]
        Payload["负载<br/>实际数据"]
        Checksum["校验和<br/>完整性验证"]
    end
    
    TCP -->|使用| Packets
    UDP -->|使用| Packets
    
    style TCP fill:#c8e6c9
    style UDP fill:#ffccbc
    style Packets fill:#ffe0b2
```

---

## 📊 8. 追踪系统架构

```mermaid
graph TB
    subgraph TrackingSystem["追踪系统 (tracking/)"]
        VMC["vmc.rs<br/>VMC协议"]
        Body["body.rs<br/>身体追踪"]
        Face["face.rs<br/>面部追踪"]
        TrackingMod["mod.rs<br/>追踪主模块"]
    end
    
    subgraph DataSources["数据源"]
        HeadSensor["头显传感器<br/>IMU/摄像头"]
        BodySensor["身体传感器<br/>外部追踪"]
        FaceSensor["面部传感器<br/>摄像头"]
    end
    
    subgraph Processing["处理流程"]
        Calibration["校准"]
        Filtering["滤波"]
        Fusion["融合"]
    end
    
    subgraph Output["输出"]
        Pose["姿态数据<br/>位置/旋转"]
        Expression["表情数据<br/>面部表情"]
        Gesture["手势数据<br/>手部动作"]
    end
    
    HeadSensor -->|原始数据| TrackingMod
    BodySensor -->|原始数据| Body
    FaceSensor -->|原始数据| Face
    
    TrackingMod -->|处理| Calibration
    Body -->|处理| Calibration
    Face -->|处理| Calibration
    
    Calibration -->|校准后| Filtering
    Filtering -->|滤波后| Fusion
    
    Fusion -->|融合| Pose
    Fusion -->|融合| Expression
    Fusion -->|融合| Gesture
    
    VMC -->|协议支持| TrackingMod
    
    style TrackingSystem fill:#e0f2f1
    style DataSources fill:#fff9c4
    style Processing fill:#f3e5f5
    style Output fill:#e8f5e9
```

---

## 📊 9. 图形渲染管道

```mermaid
graph TB
    subgraph GraphicsSystem["图形渲染系统 (graphics/)"]
        Stream["stream.rs<br/>流媒体渲染"]
        OpenGL["opengl.rs<br/>OpenGL渲染"]
        Staging["staging.rs<br/>暂存区管理"]
        Lobby["lobby.rs<br/>大厅界面"]
    end
    
    subgraph Input["输入"]
        VideoData["视频数据<br/>H.264/H.265"]
        FrameBuffer["帧缓冲<br/>解码后"]
    end
    
    subgraph Processing["处理"]
        Decode["解码"]
        ColorConvert["色彩转换"]
        Distortion["畸变校正"]
        Composition["合成"]
    end
    
    subgraph Output["输出"]
        LeftEye["左眼<br/>显示"]
        RightEye["右眼<br/>显示"]
    end
    
    VideoData -->|输入| Stream
    FrameBuffer -->|输入| OpenGL
    
    Stream -->|处理| Decode
    OpenGL -->|处理| ColorConvert
    
    Decode -->|解码| Distortion
    ColorConvert -->|转换| Distortion
    
    Distortion -->|校正| Composition
    Composition -->|合成| LeftEye
    Composition -->|合成| RightEye
    
    Staging -->|管理| Composition
    Lobby -->|UI| Composition
    
    style GraphicsSystem fill:#e3f2fd
    style Input fill:#fff9c4
    style Processing fill:#f3e5f5
    style Output fill:#e8f5e9
```

---

## 📊 10. 自适应码率控制流程

```mermaid
graph TB
    subgraph Monitoring["监测"]
        NetworkStats["网络统计<br/>延迟/丢包"]
        FrameStats["帧统计<br/>编码时间"]
        BufferStats["缓冲统计<br/>队列深度"]
    end
    
    subgraph Analysis["分析"]
        Bitrate["bitrate.rs<br/>码率分析"]
        Decision["决策引擎<br/>调整策略"]
    end
    
    subgraph Adjustment["调整"]
        IncBitrate["增加码率"]
        DecBitrate["降低码率"]
        MaintainBitrate["保持码率"]
    end
    
    subgraph Output["输出"]
        EncoderConfig["编码器配置<br/>新码率"]
        ServerIO["server_io<br/>应用配置"]
    end
    
    NetworkStats -->|数据| Bitrate
    FrameStats -->|数据| Bitrate
    BufferStats -->|数据| Bitrate
    
    Bitrate -->|分析| Decision
    
    Decision -->|网络好| IncBitrate
    Decision -->|网络差| DecBitrate
    Decision -->|网络稳定| MaintainBitrate
    
    IncBitrate -->|新码率| EncoderConfig
    DecBitrate -->|新码率| EncoderConfig
    MaintainBitrate -->|新码率| EncoderConfig
    
    EncoderConfig -->|应用| ServerIO
    
    style Monitoring fill:#fff9c4
    style Analysis fill:#f3e5f5
    style Adjustment fill:#ffccbc
    style Output fill:#e8f5e9
```

---

## 📝 图表说明

- **蓝色** (#e1f5ff, #e3f2fd, #bbdefb)：Server 端相关
- **紫色** (#f3e5f5, #f8bbd0)：Client 端相关
- **黄色** (#fff9c4, #fff3e0, #ffe0b2)：通用/网络相关
- **绿色** (#e8f5e9, #c8e6c9, #e0f2f1)：数据处理相关
- **橙色** (#ffccbc)：调整/控制相关

---

**文档生成时间**：2026-03-16  
**项目路径**：`d:\mrgate-streamer`  
**Mermaid 图表版本**：v10.6+
