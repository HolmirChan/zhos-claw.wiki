### 概念
| 名称 | 作用 |
|---|---|
| Agent HAP  | 是 Agent 的“外壳”和“宿主”，负责启动和停止 Agent  |
| 其他 HAP  | Agent HAP 通过系统 IPC 喊它们帮忙  |
| NAPI 桥接层  | 一段 C++ 代码，负责让 ArkTS 和 .so 能互相喊话  |
| .so 动态库  |  把 Go 代码编译成的鸿蒙系统能加载的库文件 |
| PicoClaw Go 核心  |  Agent 的大脑：理解指令、规划步骤、调用工具 |
| POSIX 系统调用  |  Linux 内核提供的基础能力（文件、网络、进程） |
| Native API  |  鸿蒙特有的 C 接口（传感器、分布式数据）|
| ArkTS 运行时 | 鸿蒙应用框架，提供通知、Ability 跳转等高层服务  |

### 构建时
| 做什么 | 产物 |
|---|---|
| 实现 PicoClaw 核心逻辑，用 //export 标记要暴露给 C 的函数 | .go 源码 |
| 用鸿蒙 NDK 和 CGO 把 Go 代码编译成 .so | libpicoclaw.so |
| 用 C++ 写一个 NAPI 模块，内部调用 .so 的函数，并注册给 ArkTS | libnapi_bridge.so （即NAPI桥接层） |
| 用 ArkTS 写主 HAP，import NAPI 模块，并实现回调函数 | .ets 源码 + 配置文件|
| 把 libpicoclaw.so 放进 HAP 的 libs 目录，一起签名打包 | 最终可安装的（Agent HAP） |

### 运行时
| 时机 | 发生的事
|---|---|
|Agent HAP启动|系统加载 HAP，NAPI 模块被注册，ArkTS 可以调用 start 等方法了
|用户触发任务|ArkTS 调用 pico.start() → NAPI 导出函数 → .so 里的 C 函数 → Go 核心开始跑。|
|Agent 需要读文件 / 发网络请求 / 执行外部命令|PicoClawCore → 调用 os.Open、net.Dial、exec.Command → 变成系统调用 → Linux 内核处理|
|Agent 需要读传感器 / 分布式数据库 |PicoClawCore → 通过 CGO 直接调用鸿蒙 Native API（如 OH_Sensor_Start）→ 鸿蒙系统服务 → 返回数据|
|Agent 需要发送通知 / 启动另一个页面|PicoClawCore → 核心不能直接调 ArkTS，于是调用 NAPI 回调指针 → 触发 ArkTS 侧预先注册的函数 → ArkTS 调用系统服务（如 notificationManager）|
|Agent HAP需要其他 HAP 的能力（如选照片）|Agent HAP通过 startAbilityForResult 启动相机 HAP，拿到返回结果。PicoClaw 完全不参与|


```mermaid
flowchart TB
    subgraph AppLayer["🟢 应用层 (ArkTS / eTS) - 沙盒进程"]
        HAP1["Agent HAP<br/>(集成 NAPI 模块)"]
        HAP2["其他 HAP<br/>(相机/支付/文件选择等)"]
        HAP1 -->|startAbility / 公共事件 / DataAbility| HAP2
    end

    subgraph NAPILayer["🔵 NAPI 桥接层 (C++)"]
        NapiExport["导出 ArkTS 可调用函数"]
        NapiCallback["保存回调函数指针"]
    end

    subgraph SoLayer["🟠 动态库层 (.so)"]
        SoFile["libpicoclaw.so"]
        GoExports["C 导出函数<br/>(//export xxx)"]
        PicoClawCore["PicoClaw Go 核心逻辑"]
    end

    subgraph SystemLayer["⚙️ 系统层 (OpenHarmony)"]
        LinuxKernel["Linux 内核<br/>(POSIX 系统调用)"]
        HongMengNative["鸿蒙 Native API<br/>(C 接口)"]
        ArkTSRuntime["ArkTS 运行时<br/>(系统服务)"]
        Cmd["外部 CLI 命令<br/>(任意可执行程序)"]
    end

    subgraph BuildLayer["🛠️ 构建时工具"]
        CGO["CGO 编译"]
        NDK["鸿蒙 NDK 交叉编译"]
    end

    %% 正向调用：HAP → PicoClaw
    HAP1 -->|调用模块方法| NapiExport
    NapiExport -->|调用 .so 中的 C 函数| SoFile
    SoFile --> GoExports
    GoExports --> PicoClawCore

    %% 反向调用1：PicoClaw → POSIX
    PicoClawCore -->|Go 标准库系统调用| LinuxKernel

    %% 反向调用2：PicoClaw → 鸿蒙 Native API
    PicoClawCore -.->|CGO 调用 C 函数| HongMengNative

    %% 反向调用3：PicoClaw → 回调 ArkTS 调用系统服务
    PicoClawCore -->|调用保存的回调| NapiCallback
    NapiCallback -->|触发事件| HAP1
    HAP1 -->|调用系统服务| ArkTSRuntime

    %% CLI 路径：内核执行外部命令
    LinuxKernel -->|fork/exec| Cmd

    %% 构建关系
    CGO --> SoFile
    NDK --> SoFile

    style AppLayer fill:#d4f1f9
    style NAPILayer fill:#cfe9ff
    style SoLayer fill:#ffe6c7
    style SystemLayer fill:#e0e0e0
    style BuildLayer fill:#f5f5dc
```