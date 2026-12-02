# FinalCar STM32 智能小车 · 工程说明与调试手册

> STM32F103C8T6 · HAL 库 · Keil MDK-ARM · 模块化重构版 | 2026-12-01
>
> 工程路径：`C:\Users\34109\Desktop\Main\STM32 Project\CubeMX\FinalCar`
> 用户代码目录：`MDK-ARM\Interface`

---

## 一、结论速览

工程已完成模块化重构，**可直接用 Keil 打开 `MDK-ARM\FinalCar.uvprojx` 编译烧录**。原有循迹与超声波避障能力均已恢复为真正可工作的实现，并新增舵机云台扫描、五种运行模式、蓝牙命令控制与非阻塞任务调度。

- 累计修复 **13 项缺陷**（3 轮审查 + 1 轮实车反馈）：TIM4 时基错误、测距中断回调缺失、循迹 7 秒阻塞、空 switch 不驱动车、蓝牙发送丢帧、电机无限幅、Circular DMA 重挂失败、避障越权调度等。
- 新增 **4 个模块**（Servo / Avoid / Car / App），`Interface` 共 8 个模块，按「驱动层 → 整车层 → 应用层」分层，模块间通过句柄/回调注入依赖。
- `main.c` 仅在 CubeMX 的 **USER CODE 区块**内调用 `App_Init()` 与 `App_Task()`，之后重新生成 CubeMX 代码不会覆盖业务代码。
- 8 个新增 `.c/.h` 已登记进 Keil 工程 `Interface` 分组，`IncludePath` 已含 `.\Interface`，无需手动加文件。
- 验证：`gcc -fsyntax-only` 全量语法检查零警告；14 个目标文件编译成功、未解析符号核对无意外符号；工程 XML 合法。

---

## 二、模块分层架构

| 层 | 模块 | 职责 | 文件 |
| --- | --- | --- | --- |
| 应用层 | **App** | 协作式调度、模式状态机、蓝牙命令解析、遥测 | `App.c / App.h` |
| 整车层 | **Car** | 5 种模式、参数集中管理、`Car_ApplyMotion` 统一运动出口 | `Car.c / Car.h` |
| 决策层 | **Avoid** | 避障状态机：前方急停 → 左右扫描 → 择优转向 / 后退掉头 | `Avoid.c / Avoid.h` |
| 决策层 | **Track** | 四路红外**实测状态查表** + PD 平滑循迹、丢线记忆 | `Track.c / Track.h` |
| 驱动层 | **Motor** | TIM2 PWM + 方向脚、速度限幅、百分比速度、刹车 | `Motor.c / Motor.h` |
| 驱动层 | **HCSR04** | 输入捕获测距、1MHz 时基接管、超时/滤波、IC 回调桥接 | `HCSR04.c / HCSR04.h` |
| 驱动层 | **Servo** | TIM3 50Hz 舵机云台 0~180° | `Servo.c / Servo.h` |
| 通信层 | **HC04BLE** | DMA + 空闲中断接收、环形发送 FIFO、命令规范化与回调派发 | `HC04BLE.c / HC04BLE.h` |

**依赖方向**：`Track` / `Avoid` 只计算左右轮速度，统一经 `Car_ApplyMotion` 输出到 `Motor`。因此 HYBRID 模式下避障可临时覆盖循迹输出，结束后再交还控制权，两者不会抢电机。

```
main.c (USER CODE)
   └── App ──> Car ──> Motor ──> TIM2 / GPIO
        ├──> Track  ──┐
        ├──> Avoid  ──┼──> Car_ApplyMotion (唯一出口)
        ├──> HCSR04 ──> TIM4 输入捕获 + HAL 回调
        ├──> Servo  ──> TIM3 PWM
        └──> HC04BLE ──> USART1 + DMA (命令回调回 App)
```

---

## 三、硬件引脚与外设

| 外设 / 引脚 | CubeMX 配置 | 用途 |
| --- | --- | --- |
| TIM2_CH2 · PA1 | PSC=0, ARR=3599 → 20 kHz | 左轮 PWM（速度范围 ±3599） |
| TIM2_CH3 · PA2 | 同上 | 右轮 PWM |
| TIM3_CH1 · PA6 | PSC=1439, ARR=999 → 50 Hz，Pulse 初值 `75` | 舵机 PWM：`25`=0°, `75`=90°, `125`=180°；上电即在中位，不甩舵机 |
| TIM4_CH4 · PB9 | 输入捕获，PSC=`72-1` → 1 MHz（运行时亦强制接管） | HC-SR04 Echo |
| PB8 · Trig | 推挽输出 | 触发脉冲：低 2us → 高 10us → 低 |
| PB1 / PB0 | AIN1 / AIN2 | 左轮方向：10 正转 / 01 反转 / 00 滑行 |
| PB10 / PB11 | BIN1 / BIN2 | 右轮方向 |
| PB4 / PB5 / PB6 / PB7 | 上拉输入 X1~X4 | 四路红外（**1=白底，0=黑线**）；探头物理排列从左到右为 **X2、X1、X3、X4**（乱序），状态字节位序为 **X4X3X2X1**（bit3=X4 … bit0=X1） |
| USART1 · PA9 / PA10 | 115200-8-N-1 | 蓝牙 TX/RX；DMA1_Ch5=RX，Ch4=TX |
| PC13 | 推挽输出 | 板载 LED（低电平亮），500 ms 心跳 |

系统时钟：HSE 8 MHz × PLL9 = **72 MHz**（APB1 定时器时钟 72 MHz）。

---

## 四、本次修复的关键缺陷

| # | 原问题 | 后果 | 修复方式 |
| --- | --- | --- | --- |
| 1 | TIM4 PSC=0（72 MHz，1 计数 = 1/72 us） | 脉宽计数值被放大 72 倍、距离换算完全失真；16 位计数器约 0.91 ms 即回绕，远距离回波被截断成乱跳值；10us 触发脉宽实际仅 0.14us | `.ioc` 已把 TIM4 Prescaler 设为 `72-1`；`HCSR04_Init` 仍在运行时强制接管为 1 MHz（PSC=71、ARR=0xFFFF + UG），双重保险 |
| 2 | 缺少 `HAL_TIM_IC_CaptureCallback` | `measurement_ready` 永远为 0，**测距完全不工作** | 在 `HCSR04.c` 内补齐弱回调桥接，按定时器实例路由到模块句柄 |
| 3 | `IR_Get_State` 内含 `HAL_Delay(500)` / `HAL_Delay(5000)` | 单次采集阻塞约 **7 秒**，20 ms 控制周期彻底失效 | 删除全部调试延时与打印，改为纯 GPIO 读取 |
| 4 | `Track.c` 的 switch 全为空（电机动作被注释） | 循迹不驱动车；硬编码 16 种 case 且方向注释互相矛盾 | 先改为加权 PD；第三轮按实车结果再改为**实测状态查表 + PD 平滑**（见 #13），真正输出左右轮速 |
| 5 | 蓝牙发送忙时直接丢弃；命令 `buf[valid_len]` 可能越界 | 连续 `BT_Printf` 丢消息；长帧有越界风险 | 640B 环形发送 FIFO + IT 发送；独立命令缓冲 + 长度保护 + 回调派发 |
| 6 | Motor 无限幅、无高级 API；蓝牙层直接操作电机/LED | 占空比可溢出；业务与通信耦合，无法扩展模式 | 补限幅/百分比/刹车；业务逻辑上移到 App，通信层只做收发 |

### 复查补充修复（第二轮全量代码审查）

| # | 问题 | 修复 |
| --- | --- | --- |
| 7 | **Circular DMA + IDLE**：F1 HAL 不复位 `RxState`，回调里重挂 DMA 返回 `HAL_BUSY`，DMA 目标停在上一帧末尾 → 命令逐帧累积（`g` 再 `s` 变成 `gs`） | 初版仅复位 `RxState`/`ReceptionType` 后重挂 —— **实车证明不够，真正根因见第三轮 #12** |
| 8 | `Avoid_Task()` 被无条件 20 ms 调度，TRACK/MANUAL/IDLE 下也会转舵机、通过 `Car_ApplyMotion` 抢电机，且前方急停读到侧向距离 | 仅在 `AVOID` / `HYBRID` 模式调用；`g/b/l/r` 命令补 `Avoid_Reset()` 使云台回中 |
| 9 | 舵机转向后一阶低通残留旧方向距离，350 ms 扫描窗口内收敛不足，容易误判「左右都堵」而触发掉头 | 新增 `HCSR04_ResetFilter()`，进入 `SCAN_L` / `SCAN_R` / `CRUISE` 时清空滤波 |
| 10 | 非循迹模式下 `status` / 遥测里的 IR 四位是 `s_last_state` 陈旧值 | `App_PrintStatus` 直接调 `IR_Get_State()` 实时读 GPIO |
| 11 | `Motor_Init()` 在 `App_Init` 与 `Car_Init` 中重复调用 | 统一由 `Car_Init` 初始化，避免重复 `HAL_TIM_PWM_Start` |

> 第 7、8 项属于**静态语法检查查不出、但上车必现**的运行时缺陷，是本轮审查的重点。

### 第三轮：实车烧录反馈修复

> 实车现象：发 `g` 回 `FWD 1200`，接着发 `s` 却回 `Unknown: gs`；发过一次 `mode <x>` 后无法再切换到其它模式。二者同源。

| # | 问题（实车确认） | 修复 |
| --- | --- | --- |
| 12 | **#7 的修复不彻底**。真正的根因在更深一层：`UART_Start_Receive_DMA()` 调用 `HAL_DMA_Start_IT()` **却不检查返回值**；而 `HAL_DMA_Start_IT()` 仅在 `hdma->State == HAL_DMA_STATE_READY` 时才执行 `DMA_SetConfig()` 重置 CMAR/CNDTR。Circular 启动后 `hdma->State` 恒为 `BUSY`（只有 `HAL_DMA_Abort()` 会复位它），重挂被静默拒绝，DMA 继续写在上一帧末尾 → 逐帧拼接 | 回调改为先 `HAL_UART_DMAStop()`（内部 `HAL_DMA_Abort()` 复位 DMA State 并释放 Lock），再复位 UART 状态并重挂 `HAL_UARTEx_ReceiveToIdle_DMA()`；另加 `HAL_DMA_Abort()` 双保险。每帧都从 `rx_buffer[0]` 开始 |
| 13 | 循迹**线性加权 `s_weight = {3,1,-1,-3}` 在物理上不成立**：探头物理排列是 `X2、X1、X3、X4`（乱序），不是 X1~X4 单调排列，按 bit 加权会把左右方向算错 | 弃用线性权重，改用 `Tracking` 工程里实车验证过的 **9 种状态查表**（`Track_LookupErr10`）得到离散偏差 `err10`，再经 PD 平滑输出轮速；保留 `kp`/`kd` 在线调参、丢线记忆与全黑十字处理。新增 `TRACK_INVERT_DIRECTION` 宏，实车若左右整体装反置 1 即可 |

**实测状态查表**（状态写作 `X4X3X2X1`，1=白 0=黑；`err10 > 0` 右转、`< 0` 左转）：

| 状态 | 动作 | err10 | 状态 | 动作 | err10 |
| --- | --- | --- | --- | --- | --- |
| `1010` | 直行 | 0 | `1011` | 左小 | −10 |
| `1110` | 右小 | +10 | `0011` | 左小 | −12 |
| `1100` | 右小 | +12 | `0111` | 左大 | −25 |
| `1101` | 右大 | +25 | `0001` | 左急 | −30 |
| `1000` | 右急 | +30 | `0000` | 全黑（十字/停止线） | 直行 |
| `1111` | 全白（丢线） | 保持上次，超时停车 | 其余 | 未定义 | 保持上次 |

> `IR_Get_State()` 的位映射（X4→bit3 … X1→bit0）与 `Tracking` 工程完全一致，未改动；改动只在决策层。两工程 X1~X4 的 GPIO 引脚不同（FinalCar 为 PB4~PB7，Tracking 为 PA1~PA4），但都通过 `main.h` 宏映射，不影响逻辑。

---

## 五、运行模式

| 模式 | 命令字 | 行为 |
| --- | --- | --- |
| IDLE | `mode idle` / `0` | 停止，LED 心跳继续 |
| MANUAL | `mode manual` / `1` | 蓝牙 g/b/l/r 直接控制电机，调度器不覆盖输出 |
| **TRACK** | `mode track` / `2` | 实测查表循迹 + PD 平滑 + 前方 12 cm 急停保护（**上电默认**） |
| AVOID | `mode avoid` / `3` | 自由巡航，遇障碍执行完整扫描避障机动 |
| HYBRID | `mode hybrid` / `4` | 循迹为主；遇障碍由 Avoid 状态机接管，结束后交还循迹 |

默认参数：基础速度 `1200`（33% 占空比）、安全距离 `25 cm`、急停距离 `12 cm`、遥测关闭。

**避障状态机**：`CRUISE → BLOCKED(停车/回中) → SCAN_L(左扫测距) → SCAN_R(右扫测距) → DECIDE → TURN(择优转向)`；左右都堵则 `BACK(后退) → TURN(掉头) → CRUISE`。

---

## 六、蓝牙命令表（115200，大小写不敏感）

| 命令 | 说明 |
| --- | --- |
| `s` / `stop` | 停车并切到 IDLE |
| `g` / `f` / `forward` | 前进（切 MANUAL） |
| `b` / `back` | 后退 |
| `l` / `r` | 原地左转 / 原地右转 |
| `on` / `off` | PC13 LED 常亮 / 常灭（不发则自动心跳） |
| `mode <name>` | `idle` \| `manual` \| `track` \| `avoid` \| `hybrid`（或 0~4）；不带参数则查询 |
| `speed <0-100>` | 设置基础速度百分比，如 `speed 45` |
| `dist <5-300>` | 设置避障安全距离(cm)，急停阈值自动取一半，如 `dist 30` |
| `kp <0-2000>` / `kd <0-2000>` | 在线调整查表偏差的 PD 增益（KP 缩放转向幅度、KD 抑制震荡），未指定的一项保持当前值 |
| `servo <0-180>` | 手动设置舵机角度 |
| `tel on` / `tel off` | 开关 1 秒周期遥测 |
| `status` / `?` | 查询模式、速度、距离、IR 四位、左右轮速、舵机角度、避障状态 |
| `help` / `h` | 打印完整命令列表（上电自动打印一次） |
| `reset` | 软件复位（写 `SCB->AIRCR = 0x05FA0004`） |

---

## 七、非阻塞调度时基

| 周期 | 任务 | 说明 |
| --- | --- | --- |
| 1 ms | `Bluetooth_Task` | 取走命令帧、规范化、派发到 `App_OnCommand`；兜底拉起发送 |
| 20 ms | `HCSR04_Task` | 触发/超时守护；内部每 60 ms 发一次 Trig，结果做一阶低通 |
| 20 ms | `Avoid_Task` | 避障状态机推进（停车 120 ms / 单侧扫描 350 ms / 转向 450 ms） |
| 20 ms | `App_ControlTask` | 按模式决定谁拥有电机输出权（含 TRACK 急停） |
| 500 ms | LED 心跳 | PC13 翻转；被 on/off 命令覆盖时改为常亮/常灭 |
| 1000 ms | 遥测 | `tel on` 时上报一行状态 |

整条主循环除复位命令外**不使用 `HAL_Delay`**；超声波 Trig 脉冲用 TIM4 计数器差值做 2~10 us 忙等，不阻塞其它任务。

---

## 八、关键参数与在线调参

| 现象 | 调整项 | 位置 / 命令 |
| --- | --- | --- |
| 循迹左右抖动、蛇形 | 减小 KP 或增大 KD | `kp` / `kd` 命令，或 `Track.h` 的 `TRACK_KP_DEFAULT`(320) / `TRACK_KD_DEFAULT`(60) |
| 弯道转不过来 | 增大 KP、提高基础速度，或加大对应状态的查表偏差 | `kp` / `speed` 命令；`Track.c` 的 `Track_LookupErr10()` |
| **实车左右转方向整体相反** | 一行翻转，不必重排查表 | `Track.h` 的 `TRACK_INVERT_DIRECTION` 由 0 改 1 |
| 某一两个状态走错方向 | 单独改该状态的偏差符号/幅值 | `Track.c` 的 `Track_LookupErr10()` 对应 case |
| 轻微脱线就停车 | 增大丢线保持时间 | `Track.h` 的 `TRACK_LOST_TIMEOUT_MS`（默认 500 ms） |
| 遇全黑停车而非过十字 | 开启停止线模式 | `Track.h` 的 `TRACK_STOP_ON_ALL_BLACK` 置 1 |
| 避障过于敏感 / 迟钝 | 改安全距离 | `dist` 命令（5~300 cm），或 `Car.c` 默认 25 cm |
| 舵机扫描方向反了 | 交换左右角度 | `Servo.h` 的 `SERVO_ANGLE_LEFT`(150) / `SERVO_ANGLE_RIGHT`(30) |
| 超声波读数跳变 | 滤波系数 | `HCSR04.c` 一阶低通 alpha：常规 0.5，>30 cm 野值 0.2 |
| 电机低速不转 | 设置启动死区 | `Motor.h` 的 `MOTOR_DEAD_ZONE`（默认 0） |

---

## 九、编译、烧录与验证

1. 用 Keil MDK-ARM 打开 `MDK-ARM\FinalCar.uvprojx`，直接 **Rebuild**（新增 8 个文件已在 `Interface` 分组，无需手动添加）。
2. 烧录 `FinalCar.hex` 后上电，板载 LED 以 500 ms 心跳闪烁，蓝牙串口自动打印启动信息与 `help`。
3. 发送 `status` 查看实时状态；发送 `tel on` 打开 1 秒周期遥测，便于观察距离、IR 四位与左右轮速。
4. **必做的分帧回归测试**：连续发送两条不同命令，例如 `g` → `s`、`mode track` → `mode avoid`。正确结果应是分别回 `FWD 1200` 与 `STOP`（或两次 `MODE -> ...`）；若出现 `Unknown: gs` 或第二条 mode 不生效，说明 DMA 仍未按帧复位，检查 `HC04BLE.c` 的 `BT_RestartRx()` 是否被 `HAL_UARTEx_RxEventCallback` 调用。
5. 发送 `mode track` 开始循迹；`mode hybrid` 启用「循迹 + 避障接管」；`mode avoid` 做自由避障巡航。若小车左右转向与预期整体相反，把 `Track.h` 的 `TRACK_INVERT_DIRECTION` 改成 1。
6. 若重新用 CubeMX 生成：`main.c` 业务代码全部位于 `USER CODE BEGIN/END` 区块内会被保留；TIM4 时基每次上电由 `HCSR04_Init` 自动重新接管。当前 `.ioc` 已同步设置 **TIM4 Prescaler=`72-1`**、**TIM3 Pulse=`75`**，重新生成不会破坏这些值。

### 已执行的验证

- `gcc -fsyntax-only -Wall -Wextra`（带工程全部头文件路径、`-DSTM32F103xB -DUSE_HAL_DRIVER`）：8 个 Interface 模块 + `Core/Src` 全部文件通过，退出码 0、**零 warning**。
- `gcc -c` 生成 14 个目标文件全部成功；`nm` 未解析符号 41 个，全部为 `HAL_*` / `MX_*` / libc 预期项，无意外符号；`Track_LookupErr10`、`BT_RestartRx` 均正确定义。
- 新增调用的 `HAL_UART_DMAStop()` / `HAL_DMA_Abort()` 已在工程自带 HAL 头文件与源码中确认声明与实现（Abort 会复位 `hdma->State` 并释放 Lock）。
- 三个 HAL 回调（`HAL_TIM_IC_CaptureCallback` / `HAL_UART_TxCpltCallback` / `HAL_UARTEx_RxEventCallback`）在工程中各有唯一强定义，HAL 库内为 `__weak`，覆盖关系正确。
- `FinalCar.uvprojx` XML 解析通过，共 39 个文件登记，8 个新增文件全部在列，`IncludePath` 含 `.\Interface`。

---

## 十、注意事项

- HC-SR04 测量周期固定 60 ms，Echo 超时 60 ms；避障单侧扫描等待 350 ms 已保证至少 5 次有效测距。若改短扫描时间需同步检查数据新鲜度。
- 超声波无有效数据（`NO_ECHO` / `STALE`）时按「无障碍」处理，急停不生效，避免传感器掉线把车锁死；请用 `status` 确认传感器读数正常。
- 舵机扫描依赖探头实际安装在云台上；若未装云台，可在 `Servo.h` 把左右扫描角度都改为 90（等效不扫描），避障退化为固定方向转向。
- `Motor_Brake()` 使用 `IN1=IN2=1` 刹车，需 L298N / TB6612 等支持该逻辑的驱动板；不支持时请勿调用。
- PC13 为低电平点亮，`on` 命令输出 `GPIO_PIN_RESET`，与原工程一致。
