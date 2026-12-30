# 半导体激光器驱动控制系统设计

![效果图](preview.png)

## 1. 一句话与环境

基于 STM32F103C8T6 的半导体激光器恒流与温度控制系统，在 Proteus 中完成纯仿真验证，由 Keil MDK-ARM 编译生成 hex 后导入仿真。

- 主控：STM32F103C8（STM32F103C8T6），72MHz 系统时钟，STM32F10x 标准外设库，编译宏 `USE_STDPERIPH_DRIVER`
- Keil：MDK-ARM / μVision V5.37.0.0，Armcc V5.06 update 7 (build 960)（由 `Project.uvprojx` 的 `pCCUsed` 与原工程构建记录核对）
- Proteus：Proteus 8.17（`1 Proteus/恒流源.pdsprj` 内 `PROJECT.XML` 的 `RELEASE="817"`）；低于该版本的软件可能无法打开工程

## 2. 快速复现

1. 解压 `2 Code/stm32.zip`，用 Keil 打开其中的 `Project.uvprojx`（Target 为 Target 1，器件 STM32F103C8）。
2. 点击 Build 编译，在工程目录 `Objects/` 下生成 `Project.hex`；包内 `stm32.zip` 已附最终版 `Objects/Project.hex`，不修改源码时可直接用于下一步。
3. 用 Proteus 打开 `1 Proteus/恒流源.pdsprj`，双击图中的 STM32F103C8，把 `Objects/Project.hex` 设为 Program File，点击运行开始仿真。
4. 上电后 OLED 显示 `System Init`，按任意键进入运行界面。

## 3. 功能一览

- **参数掉电保存**：启动时从 AT24C02 读取目标温度与电流档位；`0x00` 存目标温度偏移（值 +10），`0x01` 存电流档位，读取值非法时写回默认 26 摄氏度、0 档。
- **6 档恒流设定**：通过 TLC5615 输出 `dacTable1[] = {0, 20, 40, 60, 80, 100}`，代码中按数值 / 2 换算为 0、10、20、30、40、50 mA，按键切换后立即更新 DAC、OLED 与存储。
- **温度采集与方向控制**：DS18B20 每秒采集一次（单总线读取期间关中断），每 500ms 将当前温度整数值与目标温度比较：偏高时 L298N 正转散热，偏低时反转加热，相等时停止。
- **OLED 显示**：4 行布局，第 1 行实时时钟（HH:MM:SS），第 2 行当前与目标温度，第 3 行电流档位与实际值，第 4 行留空；每 200ms 按需刷新。
- **按键交互**：20ms 周期扫描，按键 1/2 循环增减电流档位，按键 3/4 增减目标温度（-10~50 摄氏度，步长 1）；参数变化即写入 AT24C02。
- **串口状态输出**：USART1 以 9600bps、8 数据位、1 停止位、无校验运行，每 2 秒输出时间、当前/目标温度、电流档位与输出值、电机状态。

## 4. 硬件与引脚 / 关键参数

引脚以 `stm32.zip` 内源码定义为准，仿真原理图 `1 Proteus/恒流源.pdsprj` 中的模型包含 `CM3_STM32F103C8.MDF`、`DS1822.MDF`、`OLED12864I2C`、`TLC5615`、`L298.MDF`、`DS1302`、`24C02`、`SOUNDER` 等。

| 模块 | 器件 / 模型 | STM32F103C8T6 引脚 | 关键参数 |
| --- | --- | --- | --- |
| 温度采集 | DS18B20（仿真为 DS1822.MDF） | PB11 | 1s 读取一次，单总线操作期间关中断 |
| OLED 显示 | OLED12864I2C（软件 I2C） | PB8=SCL，PB9=SDA | 4 行，200ms 按需刷新 |
| 参数存储 | AT24C02（软件 I2C） | PA2=SCL，PA3=SDA | `0x00` 目标温度偏移，`0x01` 电流档位 |
| 实时时钟 | DS1302 | PB0=RST，PB1=SCLK，PB2=IO | 显示时:分:秒 |
| 按键输入 | 4 路按键（低电平有效） | PB12、PB13、PB14、PB15 | 20ms 扫描，循环调档/调温 |
| 恒流给定 | TLC5615（10 位 DAC，开漏输出配外部上拉） | PA6=SCLK，PA7=DIN，PA8=CS | 6 档对应 0~50mA |
| 温控执行 | L298N H 桥 + 直流电机 | PB4=IN1，PB5=IN2，PB6=ENA | 500ms 判定正转/反转/停止 |
| 串口调试 | USART1 | PA9=TX，PA10=RX | 9600bps，8N1，2s 周期发送 |
| 系统定时 | TIM2 | — | PSC=71，ARR=999，1ms 中断 |

## 5. 核心逻辑

`User/main.c` 采用「初始化 + 主循环标志位调度」结构，TIM2 每 1ms 中断累加 `Key_ms`、`DS18B20_ms`、`OLED_ms`、`Motor_ms`、`UART_Send_ms` 五个计时变量，主循环按阈值分别执行：

- 20ms：读取按键并更新电流档或目标温度，写 TLC5615 与 AT24C02。
- 1000ms：关中断后读取 DS18B20，取整数部分作为当前温度；负值在显示与判定时钳位为 0。
- 200ms：读取 DS1302，按需刷新 OLED 的时间、温度与电流行。
- 500ms：比较当前温度整数值与目标温度，调用 `Motor_Forward()` / `Motor_Reverse()` / `Motor_Stop()`。
- 2000ms：通过 `UART1_SendString()` 输出一帧完整状态。

## 6. 目录结构与局限

```text
# 上传包/
├── 1 Proteus/
│   └── 恒流源.pdsprj
├── 2 Code/
│   └── stm32.zip
├── README.md
├── LICENSE.md
└── .gitignore
```

局限与说明：

- 本包为 Proteus 纯仿真工程，未包含独立原理图、PCB 与 BOM 清单。
- 温度判定为简单开关式正反转控制，代码中未实现 PID；电机用于示意制冷/制热方向，非真实 TEC 驱动。
- 电流由 TLC5615 查表开环给定，源码中无 ADC 电流采样与电流闭环反馈；`Hardware/PWM.c`、`Hardware/UART.c` 虽在工程中但未在 `main.c` 调用（串口驱动内嵌在 `main.c`），`Hardware/LED.c` 内函数全部注释；`Hardware/PWM.c` 使用 PA7，与 TLC5615 的 DIN 引脚冲突，勿启用。
- 当前温度负值在显示时被钳位到 0；`SetTemp` 允许设置为 -10~50 摄氏度。
- `Objects/Project.hex` 为最终版编译产物；修改源码后需重新编译并重新加载 hex。
- 图片 `preview.png` 由使用者自行放入 `# 上传包/` 根目录。

仓库：[GitHub](https://github.com/Dapanji-MCU/260306-STM32F103C8-Laser-Driver-Proteus) ｜ [Gitee](https://gitee.com/dapanji-mcu/260306-stm32-f103-c8-laser-driver-proteus)
