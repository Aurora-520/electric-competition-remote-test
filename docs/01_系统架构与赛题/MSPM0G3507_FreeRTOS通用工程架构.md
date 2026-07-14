<!-- AI-readable lossless semantic conversion: Word-only visual formatting removed; all textual information retained. -->

<!-- Source: MSPM0G3507 电赛控制类 FreeRTOS 通用工程架构 v0.1_美化版.docx -->



# MSPM0G3507 电赛控制类 FreeRTOS 通用工程架构



# 1. 方案定位



这套工程不是试图提前写出所有赛题，而是建立一套稳定的“控制平台”：



- 底层硬件、FreeRTOS、通信、传感器、底盘、云台、参数菜单长期复用。

- 赛题发布后，主要新增或修改 app/missions 下的任务状态机。

- 同一道题的不同子任务由 OLED 运行时切换。

- 完全不同的赛题从 Base 建立新分支或复制题目工程，不污染稳定底座。

当前确认的硬件和软件基线：



- 主控：立创·天猛星 LCKFB-TMX-MSPM0G3507，80MHz，128KB Flash，32KB SRAM。

- 工具：VSCode 编写，Keil 5.39 + ArmClang 6 编译和 DAPLink/CMSIS-DAP 下载。

- SDK：MSPM0 SDK 2.10.00.04。

- RTOS：FreeRTOS 原生 API，1000Hz Tick，优先静态创建任务和队列。

- 底盘：两轮差速，2 个 370 GMR 编码器电机，2 路 AT8236。

- 云台当前后端：两个 X42S UART V2.0，各用独立 UART。

- 云台预留后端：串口无刷电机；备用后端：X42S STEP/DIR。

- 传感器：底盘和云台各一个 ICM42688，当前先使用 I2C。

- 上位视觉：树莓派 4B 负责识别和规划，只向 MCU 发送高层目标。

- 人机界面：0.96 寸 I2C OLED、5 个独立 GPIO 按键、参数掉电保存。

# 2. 总体结构



flowchart TD

APP["App：赛题任务、模式、OLED菜单"] --> MOD["Module：控制、估计、设备、服务"]

MOD --> BSP["BSP：天猛星引脚和外设"]

BSP --> TI["TI DriverLib / SysConfig"]



SENSOR["IMU、编码器、灰度、树莓派"] --> SNAP["SystemSnapshot"]

SNAP --> MISSION["MissionTask"]

MISSION --> SP["ControlSetpoint"]

SP --> CTRL["ControlTask：唯一执行器所有者"]

CTRL --> CHASSIS["AT8236 + 370电机"]

CTRL --> GIMBAL["可替换云台执行器"]



必须保持依赖方向向下：



```c

App -> Module -> BSP -> DriverLib

```



下层可以上报数据、事件和故障，但不能反过来判断比赛模式或调用某个赛题任务。



# 3. 工程目录



```c

ElectricControl_Base/

├─ project/

│ └─ keil/ .uvmpw、.uvprojx、scatter文件

├─ platform/

│ ├─ ti_generated/ ti_msp_dl_config.c/h

│ ├─ startup/ 启动文件和中断向量

│ └─ freertos/ FreeRTOSConfig.h、hooks

├─ bsp/

│ ├─ include/

│ └─ source/

│ ├─ bsp_board.c

│ ├─ bsp_time.c

│ ├─ bsp_gpio.c

│ ├─ bsp_pwm.c

│ ├─ bsp_uart.c

│ ├─ bsp_i2c.c

│ ├─ bsp_adc.c

│ ├─ bsp_encoder.c

│ └─ bsp_flash.c

├─ module/

│ ├─ device/

│ │ ├─ at8236/

│ │ ├─ zdt_x42s/

│ │ ├─ icm42688/

│ │ ├─ gmr_encoder/

│ │ ├─ gray_sensor/

│ │ ├─ ssd1306/

│ │ └─ key/

│ ├─ control/

│ │ ├─ pid/

│ │ ├─ chassis/

│ │ ├─ motor_speed/

│ │ └─ gimbal/

│ ├─ estimation/

│ │ ├─ attitude/

│ │ └─ filters/

│ ├─ perception/

│ │ ├─ line_detector/

│ │ └─ vision_protocol/

│ └─ service/

│ ├─ state_store/

│ ├─ parameter/

│ ├─ fault/

│ ├─ logger/

│ └─ actuator/

├─ app/

│ ├─ tasks/

│ │ ├─ system_task.c

│ │ ├─ imu_task.c

│ │ ├─ control_task.c

│ │ ├─ communication_task.c

│ │ ├─ mission_task.c

│ │ ├─ ui_task.c

│ │ └─ service_task.c

│ ├─ missions/

│ │ ├─ mission_manager.c

│ │ ├─ mission_safe_test.c

│ │ ├─ mission_line_follow.c

│ │ ├─ mission_gimbal_track.c

│ │ └─ mission_template.c

│ └─ ui/

│ ├─ menu_manager.c

│ └─ menu_pages.c

├─ config/

│ ├─ board_pinmap.h

│ ├─ feature_config.h

│ ├─ task_config.h

│ └─ default_parameters.c

├─ tests/

│ ├─ bsp_test/

│ ├─ device_test/

│ └─ module_test/

└─ docs/

├─ resource_map.md

├─ protocol.md

└─ bringup_checklist.md

```



platform/ti_generated 中的 SysConfig 生成文件不手工修改。所有引脚分配只在唯一的 .syscfg 和 board_pinmap.h 中维护。



# 4. 每一层具体放什么



## 4.1 App 层



App 决定“当前要完成什么”，包括：



- 当前系统状态和比赛任务。

- OLED 菜单页面和按键行为。

- 各赛题状态机、步骤顺序、超时和完成条件。

- 根据 SystemSnapshot 产生 ControlSetpoint。

App 不允许出现：



- DL_Timer、DL_UART 等 TI 底层调用。

- PWM 占空比和 X42S 原始数据帧。

- ICM42688 寄存器地址。

- AT8236 引脚和编码器中断细节。

## 4.2 Module 层



Module 决定“如何完成一种可复用功能”。



device 子目录放物理器件协议，例如：



- zdt_x42s：组包、CRC、ACK、E2/EE 错误解析。

- icm42688：寄存器初始化、批量读取、量程换算。

- at8236：正反转、刹车、输出限幅。

- gray_sensor：通道扫描和归一化。

control、estimation、perception 放纯算法，例如：



- PID、斜坡、限幅、低通滤波。

- 两轮差速运动学和左右轮速度环。

- 姿态解算、零偏校准。

- 灰度线偏差计算、视觉坐标转换。

service 放跨模块公共机制，例如：



- 系统数据快照。

- 参数管理和 Flash 记录。

- 故障管理。

- 日志缓冲。

- 可替换执行器接口。

PID 只接收数值并返回数值，不能接收 UART；设备驱动不能读取按键或刷新 OLED。



## 4.3 BSP 层



BSP 决定“这块天猛星板具体使用哪个外设和引脚”。



对上层只暴露稳定接口，例如：



```c

void BSP_PWM_SetDuty(bsp_pwm_id_t id, float duty);

bool BSP_UART_SendAsync(bsp_uart_id_t id, const uint8_t *data, uint16_t len);

bool BSP_I2C_ReadRegs(bsp_i2c_id_t id, uint8_t addr,

uint8_t reg, uint8_t *data, uint16_t len);

int32_t BSP_Encoder_GetCount(bsp_encoder_id_t id);

uint32_t BSP_Time_GetUs(void);

```



只有 BSP 内部可以调用 DL_Timer、DL_GPIO、DL_UART、DL_I2C。BSP 不知道当前比赛模式。



# 5. 建议的板卡资源分配



| 资源 | 建议用途 | 说明 |

| --- | --- | --- |

| UART0 PA10/PA11 | 调试日志 | 板载 CH340 与外接 DAPLink VCP 二选一接入 |

| UART1 PA8/PA9 | X42S 水平轴 | 独立发送缓冲和接收解析 |

| UART2 PB15/PB16 | X42S 俯仰轴 | 独立发送缓冲和接收解析 |

| UART3 PB2/PB3 | 树莓派 | DMA/环形缓冲接收 |

| I2C0 PA0/PA1 | 云台 ICM42688 | 独立总线，优先 1MHz，使用 DRDY |

| I2C1 PA16/PA17 | 底盘 ICM42688 | 独立总线，核对上拉 |

| 软件 I2C | OLED | 避免 OLED 全屏刷新阻塞高频 IMU |

| TIMG8 QEI | 一侧 GMR 编码器 | MCU 明确支持的硬件 QEI |

| GPIO 双边沿/捕获 | 另一侧 GMR 编码器 | 必须实测最高转速丢边沿情况 |

| PWM 定时器通道 | 两路 AT8236 | 由 SysConfig 最终选择 |

| TIMG12 32 位 | 1MHz 系统时间戳 | 用于延迟、超时和周期测量 |

| ADC + DMA | 灰度和电池电压 | 定时触发扫描 |



PA19/PA20 必须保留给 SWD；PA3/PA4、PA5/PA6 已用于晶振；PB6 至 PB9 已连接板载 SPI Flash。所有复用冲突必须在 SysConfig 中统一解决。



建议初始 DMA 分配：



```c

DMA0 灰度 ADC

DMA1 树莓派 UART3 RX

DMA2 X42S UART1 TX

DMA3 X42S UART2 TX

DMA4 I2C0，可选

DMA5 I2C1，可选

DMA6 备用或调试UART TX

```



# 6. FreeRTOS 配置基线



- configTICK_RATE_HZ = 1000。

- configCPU_CLOCK_HZ 必须与 SysConfig 的 80MHz 实际时钟一致。

- 开发和比赛阶段关闭 Tickless Idle，避免额外时序变量。

- 开启栈溢出检测等级 2。

- 开启 malloc failed hook。

- 所有正式任务、队列和信号量优先使用 Static 版本创建。

- 调度器启动后不再反复创建和删除比赛任务。

- MSP 中断栈先设置为 1KB，再通过实测调整。

- Cortex-M0+ 中断逻辑优先级只有 0 至 3。

- 优先级 0 的中断不得调用任何 FreeRTOS FromISR API。

- ISR 只做清标志、保存少量数据、通知任务，不做 PID、OLED、协议解析。

- 不在高优先级任务中使用 printf、Flash 擦写或阻塞式串口发送。

正式工程从官方工作区验证：



```c


examples\rtos\LP_MSPM0G3507\kernel\blink_led\

freertos\keil\blink_led_LP_MSPM0G3507_freertos_keil_multi.uvmpw

```



必须打开 .uvmpw，同时构建 FreeRTOS 静态库工程和应用工程。不能只复制 examples 下的叶子文件夹，因为工程依赖 SDK 目录层级、SysConfig 脚本、DriverLib 和 FreeRTOS 库。



# 7. FreeRTOS 任务设计



假设 configMAX_PRIORITIES 为 10，Idle 为 0：



| 任务 | 优先级 | 触发/周期 | 唯一职责 |

| --- | --- | --- | --- |

| SystemTask | 9 启动，之后 4 | 启动一次，随后 100Hz | 自检、心跳、看门狗、系统状态 |

| ImuTask | 8 | DRDY，云台 1000Hz | 读取双 IMU、校准、姿态估计、发布结果 |

| ControlTask | 7 | 1ms | 唯一写 AT8236 PWM 和 X42S 运动命令 |

| CommTask | 6 | UART/DMA 事件 | 解析树莓派和 X42S 返回帧 |

| MissionTask | 5 | 5ms，200Hz | 运行当前任务状态机并产生目标 |

| UiTask | 2 | 按键 20ms，OLED 100ms | 菜单、参数编辑、模式请求 |

| ServiceTask | 1 | 事件驱动 | 日志发送、空闲状态下保存 Flash |



ControlTask 内部采用子频率：



```c

左右轮速度环 1000Hz

底盘姿态辅助 500-1000Hz，按题目启用

云台控制计算 初始 200Hz

X42S目标下发 初始 200Hz

X42S状态轮询 20-50Hz

安全检查 每个1ms周期

```



周期任务使用 vTaskDelayUntil，不使用循环中的普通 vTaskDelay 来累计漂移。硬实时需求提高后，可改为定时器 ISR 直接通知 ControlTask，但第一版先保持简单。



# 8. 任务之间如何传数据



不同数据使用不同机制，不建立一个“万能消息队列”。



| 数据类型 | FreeRTOS机制 | 原因 |

| --- | --- | --- |

| IMU DRDY、DMA完成 | Direct Task Notification | 快、无额外队列内存 |

| 最新控制目标 | 长度1 Queue + xQueueOverwrite | 旧目标没有执行价值 |

| 最新视觉结果 | 长度1 Queue + xQueueOverwrite | 防止树莓派旧坐标积压 |

| 按键/模式切换事件 | 普通 Queue | 每个离散事件都需要处理 |

| UART原始字节 | StreamBuffer 或环形缓冲 | 适合连续字节流 |

| 系统就绪/故障标志 | EventGroup | 多个任务等待同一状态 |

| 日志记录 | 低优先级环形缓冲 | 生产者不阻塞 |



实时控制禁止排队大量历史目标。X42S DMA忙时只保留 newest target，发送完成后立即发送最新值。



# 9. 三个核心数据契约



```c

typedef struct {

uint32_t timestamp_us;

wheel_feedback_t wheel[2];

imu_feedback_t chassis_imu;

imu_feedback_t gimbal_imu;

gray_result_t gray;

vision_result_t vision;

uint32_t valid_mask;

uint32_t fault_mask;

} system_snapshot_t;



typedef struct {

uint32_t sequence;

uint32_t timestamp_ms;

chassis_target_t chassis;

gimbal_target_t gimbal;

bool chassis_enable;

bool gimbal_enable;

} control_setpoint_t;



typedef struct {

chassis_params_t chassis;

gimbal_params_t gimbal;

imu_params_t imu;

safety_params_t safety;

uint32_t version;

uint32_t crc;

} system_parameters_t;

```



MissionTask 读取完整快照，输出完整目标。ControlTask 每周期读取一次快照、目标和参数副本，周期中途不再读取变化中的全局变量。



volatile 不能解决结构体读写一致性。state_store 内部应使用短临界区、双缓冲或版本号机制保证快照一致。



# 10. 唯一硬件所有者



执行器写入权限固定如下：



```c

ControlTask

├─ chassis_control

│ └─ at8236 -> BSP_PWM

└─ gimbal_control

└─ gimbal_actuator -> BSP_UART 或 BSP_STEPDIR

```



其他任务只能提交请求：



- MissionTask 提交 ControlSetpoint。

- UiTask 提交模式切换和参数变更请求。

- CommTask 提交视觉结果或树莓派高层目标。

- SystemTask 提交故障、停机和解除故障请求。

故障 ISR 可以直接关闭专用硬件 EN 引脚，这是唯一合理的旁路；ISR 随后还要通知 ControlTask 进入 FAULT。



# 11. 云台执行器可替换接口



```c

typedef struct {

bool (*init)(void);

bool (*enable)(bool enable);

bool (*set_velocity)(float yaw_dps, float pitch_dps);

bool (*set_position)(float yaw_deg, float pitch_deg);

void (*emergency_stop)(void);

void (*poll_status)(void);

gimbal_actuator_status_t (*get_status)(void);

} gimbal_actuator_ops_t;

```



提供三个后端：



```c

gimbal_actuator_x42s_uart.c 当前使用

gimbal_actuator_x42s_stepdir.c 串口延迟不合格时备用

gimbal_actuator_serial_bldc.c 等拿到新无刷协议后实现

```



gimbal_control.c 只能调用统一接口，不能包含 X42S 命令字。这样更换电机时不修改姿态算法、任务状态机和 OLED。



X42S UART 后端要求：



- 两轴独立 UART，使用持久化 DMA 发送缓冲。

- 初始 115200 验证协议，再测试 921600。

- 调试阶段异步解析 ACK、E2、EE。

- 运动目标 latest-wins，不积压。

- IMU 1000Hz，云台控制和指令先从 200Hz 开始。

- 状态查询只用 20 至 50Hz。

# 12. 双 IMU 与 OLED



当前两个 ICM42688 都使用 I2C，为避免高频采样互相阻塞：



```c

I2C0：云台IMU，1000Hz，独立DRDY

I2C1：底盘IMU，500-1000Hz，独立DRDY

软件I2C：OLED，10Hz刷新

```



OLED 全屏约 1KB，若与高频 IMU 共用硬件 I2C，阻塞式刷新可能占用数毫秒到数十毫秒，因此不能直接在 UiTask 中锁住 IMU 总线刷整屏。



云台 IMU 最终必须安装在相机或激光所在的最内层活动平台，不能放在底盘上代替云台角速度反馈。将来若改为 SPI，只替换 icm42688 的传输后端和 BSP，不修改姿态解算。



# 13. 系统状态机



stateDiagram-v2

[*] --> BOOT

BOOT --> SELF_TEST

SELF_TEST --> IDLE: 自检通过

SELF_TEST --> FAULT: 自检失败

IDLE --> ARMED: 长按确认

ARMED --> RUNNING: 启动任务

RUNNING --> STOPPING: 完成或停止

STOPPING --> IDLE: 输出归零

RUNNING --> FAULT: 超时/传感器/电机故障

FAULT --> IDLE: 故障解除并人工确认



比赛任务编号与系统安全状态分开保存。OLED可以在 IDLE 中选择任务，但不能绕过 ARMED 和安全检查直接写电机。



任务切换过程：



```c

请求切换

-> ControlTask输出归零

-> 当前mission.exit()

-> 重置PID和滤波器

-> 新mission.enter()

-> 发布零目标

-> 等待重新ARM

```



# 14. Mission 插件接口



```c

typedef struct {

mission_id_t id;

const char *name;

bool (*enter)(void);

void (*update)(const system_snapshot_t *snapshot,

const system_parameters_t *params,

control_setpoint_t *output);

void (*exit)(void);

void (*on_event)(const app_event_t *event);

} mission_ops_t;

```



拿到新题后复制 mission_template.c，只完成：



- 定义状态枚举。

- 在 enter 中清状态和计时。

- 在 update 中读取快照并产生目标。

- 在 exit 中输出零目标。

- 将任务注册进 mission_registry。

禁止在 mission 文件里写 UART、PWM、I2C 和 DL API。



# 15. 树莓派通信边界



树莓派负责：



- 图像识别、目标分类和较慢的路径规划。

- 发送目标坐标、置信度、路径点或任务结果。

MSPM0负责：



- 编码器、灰度、IMU采样。

- 所有实时闭环。

- 电机限幅、通信超时、急停和看门狗。

建议二进制协议统一包含：



```c

SOF | Version | Type | Sequence | Length | Payload | Timestamp | CRC

```



视觉数据必须带时间戳和 sequence。超过设定时间未收到树莓派心跳时，视觉目标自动失效，不能继续使用最后一次坐标。



# 16. OLED 参数系统



参数定义采用统一表，而不是每个菜单页面直接修改全局 PID：



```c

typedef struct {

param_id_t id;

const char *name;

float min;

float max;

float step;

float default_value;

} parameter_descriptor_t;

```



UiTask 编辑 shadow 参数，选择 Apply 后发布新版本；ControlTask 只在周期开始读取一次完整参数副本。



Flash 记录建议包含：



```c

Magic | FormatVersion | DataLength | Sequence | Parameters | CRC32

```



使用 A/B 两个槽位，启动时选择 CRC 正确且 sequence 最新的一份。只有在 IDLE 状态选择“保存”才写 Flash，运行中禁止擦写。



# 17. 故障与安全



至少监控：



- ControlTask 周期超时。

- 双 IMU 数据超时和 WHO_AM_I 错误。

- 树莓派心跳超时。

- 编码器长时间不变化但 PWM 很高。

- X42S E2、EE、通信超时和堵转。

- 4S 电池欠压。

- UART RX 溢出、CRC 错误和队列满。

- 参数 CRC 错误。

ControlTask 每 1ms 先执行安全门：



```c

if (!system_is_armed() || fault_is_active() || setpoint_is_stale()) {

chassis_force_zero();

gimbal_force_stop();

return;

}

```



硬件看门狗只在所有关键任务心跳都正常时喂。不能让每个任务各自喂狗，否则某个控制任务卡死时系统仍可能不复位。



# 18. 日志与调试



高频任务只调用非阻塞 Log_Push，将固定长度记录写入环形缓冲；ServiceTask 通过 UART0 发送。



建议至少记录：



- 时间戳、系统状态、任务编号和故障位。

- 左右轮目标速度、实测速度和 PWM。

- 云台目标角度、角速度、IMU反馈和电机命令。

- 灰度误差、视觉坐标、置信度和数据年龄。

- ControlTask 执行时间和各任务栈剩余量。

不要在 ControlTask 中 printf 浮点数。Cortex-M0+ 没有 FPU，浮点格式化既慢又耗栈。



# 19. 内存初始预算



任务栈单位使用 StackType_t 数量，不要把“字”误认为字节：



| 任务 | 初始栈 |

| --- | --- |

| SystemTask | 256 words |

| ImuTask | 384 words |

| ControlTask | 512 words |

| CommTask | 384 words |

| MissionTask | 384 words |

| UiTask | 256 words |

| ServiceTask | 256 words |



这只是初值。运行压力测试后使用 uxTaskGetStackHighWaterMark 检查，再保留合理余量。DMA 缓冲必须是静态或长期对象，不能把函数局部数组交给 DMA。



# 20. 初始化顺序



```c

main()

1. 关闭/保持所有执行器为安全状态

2. SYSCFG_DL_init，建立80MHz时钟

3. 初始化时间戳、GPIO、UART、I2C、ADC、PWM、编码器和DMA

4. PWM设0，X42S保持停止

5. 创建全部静态任务、队列、StreamBuffer和EventGroup

6. 启动调度器



SystemTask

7. 读取参数，CRC失败则装载默认值

8. 检查双IMU、OLED、树莓派链路和X42S通信

9. 校准IMU零偏

10. 发布SYSTEM_READY，进入IDLE

11. 人工选择任务、ARM并启动

```



设备初始化失败不能卡在无限 while 中；应记录故障并进入可调试的 FAULT 状态。



# 21. Keil 工程落地策略



第 0 阶段只在 SDK 原目录打开官方 .uvmpw，完成：



- 升级 Keil 5.39。

- 确认 ArmClang 6.16+。

- 安装 TI MSPM0G1X0X_G3X0X DFP 1.3.1+。

- 同时编译 FreeRTOS 库和 blink 应用。

- DAPLink 选择 CMSIS-DAP、SWD、500kHz 至 1MHz。

- 先验证能进入 main 和 vTaskStartScheduler。

- 根据天猛星 PB22 修改 LED 测试，不用 LaunchPad 的 PA0 判断成败。

官方例程完整通过后再建立 Base。正式 Base 的所有 SDK 路径应统一来源于一个 SDK_ROOT 配置，不能在各处散落 ../../../../ 路径；在此之前不要移动官方示例叶子目录。



# 22. 分阶段实现与验收



## 阶段 0：工具链



- 官方 FreeRTOS workspace 全量编译通过。

- DAPLink 可下载、断点和复位。

- 至少两个任务稳定切换运行。

## 阶段 1：BSP 和系统骨架



- UART0 非阻塞日志。

- 1MHz 时间戳、5个按键、OLED、任务心跳。

- 静态任务和队列，无 malloc 失败和栈溢出。

## 阶段 2：底盘



- 两编码器方向、计数和最高速度验证。

- AT8236 开环正反转、刹车和安全归零。

- 左右轮速度闭环，再实现直线、定距和转角。

## 阶段 3：传感器与参数



- 双 ICM42688 频率、零偏、超时检测。

- 灰度标定和归一化。

- OLED 调参、Apply、A/B Flash 保存与恢复。

## 阶段 4：X42S



- 单轴协议和 ACK。

- 双轴独立 UART DMA。

- 100、200、250、500Hz 连续测试和延迟测量。

## 阶段 5：云台闭环



- 云台 IMU 安装在内层平台。

- 姿态角外环和角速度反馈。

- 0.5 至 30Hz 扫频，先争取 8 至 12Hz 有效稳定带宽。

## 阶段 6：树莓派



- 帧协议、CRC、sequence、时间戳和心跳。

- 断开树莓派后 MCU 在规定时间内安全停机。

## 阶段 7：赛题模板



- OLED切换至少三个测试任务。

- 新建一个 mission 文件即可组合底盘、云台、灰度和视觉。

- 完成模拟赛：断电恢复、传感器掉线、通信中断和连续运行。

# 23. 赛场快速改题流程



```c

1. 从稳定 Base 标签建立 Contest_题号 分支

2. 在 feature_config.h 启用需要的模块

3. 明确题目输入、输出和完成条件

4. 复制 mission_template.c

5. 只编写状态机和参数，不碰BSP

6. 先用 safe_test 模式分别验证传感器和执行器

7. OLED切换子任务，日志观察关键量

8. 最后再开启完整自动任务

```



同一道题的任务一、任务二、任务三可以在一个固件里切换；完全不同的硬件组合建立另一个 Contest 工程。Base 只接受已经验证稳定的通用改进。



# 24. 最终边界规则



必须长期遵守：



- App 不直接调用 TI DriverLib。

- PID、滤波器和运动学不接触 UART、OLED和按键。

- BSP 不判断比赛模式。

- 只有 ControlTask 写 PWM 和云台运动命令。

- 实时目标使用 latest-wins，不积压历史控制量。

- 高优先级任务不阻塞发送、不写 Flash、不 printf。

- ISR 不运行控制算法和协议解析。

- 所有数据带时间戳，过期数据不得继续控制。

- 所有输出先经过安全门、限幅和使能判断。

- 新赛题优先增加 mission，不复制或修改驱动。

这套架构能复用的是“平台能力”，不是某一道题的完整答案。赛场随机应变的核心，是让新题只影响 App/Mission 和参数，而不会迫使你重新移植 FreeRTOS、重写 UART、重新调底盘驱动或拆改整个工程。



# 页脚



1
