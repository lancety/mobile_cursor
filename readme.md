# 恒龙 1/16 ESP32 履带控制 — 最终规格

用两块 ESP32 替代已烧毁的恒龙 TK5.3 主板，驱动左右 390 履带。  
控制链路：**优先 ESP-NOW，家里 WiFi UDP 作隔墙/全屋备份，自动切换。**

图传、Quest、炮塔、声音、恒龙原厂遥控协议 **不在 v0.1**。

---

## 1. 目标（v0.1）

- 前进 / 后退 / 左转 / 右转
- 松手停、失控停
- 左右电机方向可配置反转
- 近距离走 ESP-NOW；人在屋另一头、NOW 打不穿时自动改走家里 WiFi
- 串口打印 `thr/yaw/left/right/link/ack%`

验收通过后再做炮塔、声效、图传 UART。

---

## 2. 硬约束（必须遵守）

- 电机：左右各一颗有刷 **390**。空载约 1A，行走 5–15A，**7.4V 堵转 20–50A+**。
- ESP32 **禁止走电机电流**。动力只走：电池 → 电调 → 电机。线 **12–14 AWG**。禁止杜邦线/面包板走动力。
- 电调：双路双向有刷，单路持续 **≥40A**（60A 更好），舵机 PWM 1000–2000µs，中位 1500。电调 **关闭混控**，混控写在车载固件。
- 电池：优先 **2S 7.4V**。不用十年老航模锂电。3S 以后再说。
- 不要用：IBT-2/BTS7960 开履带、航模单向无刷电调、ESP8266 当遥控、普通电线焊接延长 2.4G 天线。
- 天线：金属壳要把板载天线露出塑料窗，或车载用 WROOM-32U + IPEX 外置天线。遥控用普通 DevKit 即可。
- KY-023 是摇杆，不是电调。WROOM-32U 只是可外接天线的同款 ESP32。

---

## 3. 系统架构

```
[遥控 ESP32]  KY-023 ×2
    │  始终 ESP-NOW 单播 50Hz
    │  NOW ACK 变差且已连家里 WiFi → 叠加 UDP 50Hz
    ▼
家里路由 / mesh（仅备份路径）
    ▼
[车载 ESP32]  双收（NOW + UDP），按 seq 去重
    │  混控 + 死区 + 斜率 + failsafe
    │  LEDC 50Hz ×2
    ▼
[双路双向有刷电调] ──► 左390 / 右390
    └── BEC 5V ──► 车载 ESP32 VIN
         （USB 调试时断开 BEC 5V，信号地必须共地）
```

车上 **一块** ESP32 足够覆盖后续炮塔/灯/声音/图传串口。v0.1 只用两路 PWM + 双链路收发。

### 延迟（安静网络，供预期，不是硬指标）

| 路径 | 杆 → 电调 |
|---|---|
| ESP-NOW | 20–50ms |
| 车上热点直连 UDP | 30–70ms |
| 全屋 WiFi 同一节点 UDP | 40–70ms |
| 全屋 WiFi 隔 1 级 mesh | 50–90ms |
| 网页/HTTP | 禁止当油门 |

---

## 4. 双链路：检测与自动切换

**原则：车载双收、不去切换接收；遥控按 ESP-NOW ACK 决定要不要加发 WiFi。**  
家里有网也优先 NOW。WiFi 只在「直连被墙挡住、但各自还能连上附近 AP」时接手。

### 4.1 车载 RX（无模式变量）

- 同时监听 ESP-NOW 与 UDP。
- `magic/crc` 错误 → 丢。
- `seq` 不比上次新 → 丢（防止 WiFi 晚到的旧包覆盖新 NOW 包）。
- 合法新包：更新 `last_ok_ms`，交给混控。
- **10Hz** 回传遥测（NOW 优先；若当前只靠 UDP 则走 UDP）：`seq`、电压以后再加、`link`（`now`/`udp`）、rssi。
- failsafe：
  - 最近合法包来自 NOW：超时 **200ms** → 两路 1500
  - 连续只收到 UDP：超时 **300ms** → 两路 1500
- 爆闪灯表示 failsafe。

### 4.2 遥控 TX 状态机

ESP-NOW 必须 **单播 + send_cb**。用最近窗口的 ACK 成功率，不要用 RSSI 进状态机（RSSI 只打日志）。

```
NOW_ONLY   始终发 NOW
    │  最近 10 包 NOW ACK < 70%，且 STA 已连上
    ▼
DUAL       NOW + UDP 同时 50Hz
    │  NOW 近乎全失败（如 10 包全 fail），且收到车上 UDP 遥测
    ▼
WIFI_ONLY  只发 UDP
    │  NOW ACK 恢复 > 90% 并维持 1–2s
    ▼
NOW_ONLY   （可先经 DUAL 再回）

任一时刻 NOW 与 UDP 都无响应 → FAIL（灯爆闪；车靠 failsafe 停）
```

迟滞：

- 变差快进（约 200ms 进 DUAL，约 400ms 进 WIFI_ONLY）
- 变好慢出（NOW 稳定 1–2s 才退回 NOW_ONLY）
- 禁止每包切换

### 4.3 遥控指示灯

| 状态 | 灯 |
|---|---|
| NOW_ONLY | 常亮 |
| DUAL | 慢闪 |
| WIFI_ONLY | 快闪 |
| FAIL | 爆闪 |

### 4.4 WiFi / mesh 约束

- 协议：**仅 UDP 定长包**，禁止 TCP / HTTP / WebSocket 当油门。
- `WiFi.setSleep(false)`，禁止 Modem Sleep。
- 车上静态 IP（建议 `192.168.x.50`），写进 `config.h`。不要依赖广播跨 mesh。
- 两块板必须在 **同一主网**。AP 隔离 / 访客网会导致 UDP 不通。
- STA 模式下 ESP-NOW 信道 = 当前 AP 的 2.4G 信道。全屋 2.4G 同信道时 NOW 才能当近距离主链路；节点信道不一致时 ACK 会一直失败，长期停在 WIFI_ONLY，这是正常降级。
- ESP32 经典只有 2.4G。SSID/密码/车上 IP/UDP 端口放 `config.h`，不要硬编码进逻辑文件。
- 连不上家里 WiFi：只走 NOW，信道用 `config.h` 写死的默认信道（建议 6）。

---

## 5. 硬件（v0.1）

| 件 | 数量 | 角色 |
|---|---|---|
| ESP32-DevKitC | 1 | 遥控 |
| ESP32-DevKitC 或 32U+2.4G 天线 | 1 | 车载 |
| KY-023 双轴摇杆 | 2 | 左 Y 油门，右 X 转向 |
| 小充电宝 | 1 | 遥控 USB 供电 |
| 2S 电池 + XT60 + 30A 开关 | 1 | 只供电调 |
| 双路双向有刷电调 ≥40A | 1 | 驱动 390（另购） |
| 1000µF/25V 电容 | 1 | 并在电调电源输入 |
| 14AWG 硅胶线、杜邦线、洞洞板 | — | 动力焊死 |

已有：左右 390、车壳、减速箱。  
不用：烧坏的恒龙主板、X350 飞机电调、ESP8266 当遥控。

摇杆模块 VCC → **3V3**（不要 5V），GND 共地。

---

## 6. 引脚（可改，改了同步 `config.h`）

### 遥控 TX

| 功能 | GPIO |
|---|---|
| 油门摇杆 Y（左 KY-023 VRy） | 34（仅输入 ADC） |
| 转向摇杆 X（右 KY-023 VRx） | 35 |
| 状态灯 | 2 |

SW 按键 v0.1 不用。上电采 50 次中位标定。

### 车载 RX

| 功能 | GPIO |
|---|---|
| 左履带 PWM | 18 |
| 右履带 PWM | 19 |
| 状态灯 | 2 |
| 预留 UART1（图传模组） | 16 TX / 17 RX |

PWM：LEDC **50Hz**，1000–2000µs。上电先输出 **1500** 等电调解锁。  
某侧反转：`config.h` 里 `LEFT_REV` / `RIGHT_REV` 乘 -1，或对调该电机两根线。

---

## 7. 协议

单向控制 50Hz 连发（不要「有变化才发」）。双向共用同一套头，遥测 10Hz。

```c
// common/protocol.h
static const uint16_t PKT_MAGIC = 0xA55A;
static const uint16_t UDP_PORT  = 3333;

enum LinkType : uint8_t { LINK_NOW = 1, LINK_UDP = 2 };

struct DrivePkt {          // 遥控 → 车，定长
  uint16_t magic;          // 0xA55A
  uint8_t  seq;
  int16_t  thr;            // -1000..1000  前进为正
  int16_t  yaw;            // -1000..1000  右转为正
  uint8_t  crc;            // 从 magic 到 yaw 的 XOR
};

struct TelemetryPkt {      // 车 → 遥控
  uint16_t magic;
  uint8_t  seq;
  uint8_t  link;           // LINK_NOW / LINK_UDP
  int8_t   rssi;
  uint8_t  failsafe;       // 0/1
  uint8_t  crc;
};
```

车载只认 magic + crc。以后加炮塔/开火只在 `DrivePkt` **尾部加字段**（新版本用长度或 version 字节区分），驱动任务的 `thr/yaw` 语义不变。

双方 MAC、SSID、密码、车上 IP 放 `common/config.h`（可用 `config.example.h` 提交，真密码不进 git）。

---

## 8. 混控（只写在车载）

```
left  = constrain(thr + yaw, -1000, 1000)
right = constrain(thr - yaw, -1000, 1000)
死区 ±50 → 0
斜率：每 20ms 目标最多变化 100
映射：-1000..1000 → 1000..2000µs，0 → 1500
LEFT_REV / RIGHT_REV 在映射前乘 -1
```

死区、斜率、failsafe 超时做成 `config.h` 常量。

---

## 9. 仓库结构

```
firmware/
  tx/          遥控：摇杆、标定、NOW 发送、ACK 统计、状态机、UDP 备份、灯
  rx/          车载：双收、seq 去重、failsafe、混控、斜率、两路 PWM、遥测
common/
  protocol.h
  config.example.h
readme.md      本规格（开发以本文为准）
```

Arduino-ESP32 优先（Arduino IDE / PlatformIO 均可）。不要 ESP8266。

车载循环顺序：`radio收包` → `failsafe` → `drive混控写PWM` → `telemetry`。  
遥控循环：`读摇杆` → `发 NOW` → `按状态机决定是否发 UDP` → `收遥测` → `更新状态机与灯`。

---

## 10. 版本

| 版本 | 内容 |
|---|---|
| **v0.1** | 履带 + ESP-NOW 优先 + WiFi UDP 备份 + failsafe |
| v0.2 | 炮塔旋转、俯仰、开火 MOS、灯 |
| v0.3 | DFPlayer 声音 |
| v0.4 | UART 图传/头追模组 |

后续 IO 够用：履带 2 PWM + 炮塔 2 + 俯仰 1–2 + 后坐 1 + 开火/灯/抽烟 3 + UART 声音/图传。不够再加 PCA9685。全部动作仍由 **一块车载 ESP32** 完成。

---

## 11. 验收

1. 履带垫空。上电中位，电调解锁，电机不动。
2. 轻推 10% 油门，左右同向；打方向一正一反。
3. 关掉遥控，≤200ms（NOW）双电机停。
4. 近距离：灯常亮 NOW_ONLY，串口 `link=now`。
5. 隔多面墙或模拟 NOW 失败（可临时把车上 NOW 忽略）：进入 DUAL/WIFI_ONLY，车仍可开，超时 300ms。
6. 短时落地，电调不尖叫、动力线不烫。**禁止顶墙长时间堵转。**

---

## 12. 给 Cursor 的开发指令

按本 `readme.md` 实现 v0.1。Arduino-ESP32。只要 `firmware/tx`、`firmware/rx`、`common/protocol.h`、`common/config.example.h`。

- 不要图传、不要网页遥控、不要用 ESP 脚驱动电机。
- PWM 用 LEDC 50Hz 舵机脉宽。
- ESP-NOW 单播 + send_cb；UDP 定长包；RX 双收按 seq 去重。
- TX 状态机：NOW_ONLY / DUAL / WIFI_ONLY / FAIL，迟滞按本文。
- 摇杆 ADC 3.3V，上电标定中位。
- 引脚、死区、斜率、IP、SSID 全部宏/常量进 `config.h`。
- 代码注释中文。先能在 USB 串口上无电机跑通链路与状态机，PWM 脉宽用串口打印。
