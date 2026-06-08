# Cyber Buddy — M5StickC-S3 电子宠物 / Pixel Pet

赛博朋克像素电子宠物，**单文件 MicroPython**，专为 **M5Stack StickC-S3** 打造，
全部交互只用 **A 键 + B 键** 的组合完成。

A cyberpunk pixel virtual-pet for the **M5Stack StickC-S3**, shipped as **one
self-contained MicroPython file** (`main.py`), controlled entirely by
combinations of the **A and B buttons**.

> 整个项目就是一个 `main.py`。把它拷到刷了 UIFlow2 MicroPython 的 StickC-S3 上，
> 开机自动运行。代码、像素数据、养成系统、渲染、按键逻辑全部在这一个文件里。
> The whole project is a single `main.py` — drop it on the device and it boots.

---

## 硬件 / Hardware

| | |
|---|---|
| 板子 / Board | **M5Stack StickC-S3** (ESP32-S3-PICO-1-N8R8) |
| 屏幕 / Display | 1.14" ST7789v2 · 135×240 · 颜色反转 invert |
| 按键 / Buttons | **A** = 正面大圆键 (front "M5") · **B** = 侧边键 (side) |
| 固件 / Firmware | UIFlow2 / M5Stack MicroPython (`import M5`) |

电源键 (PWR) 保留给开关机，不参与游戏交互。
The power button is reserved for power on/off and is not used by the game.

---

## 控制方案：只有 A 和 B / Controls — A & B only

整机只有两个可用按键，所有操作都是下面这几种手势的组合：
Every interaction is one of these button gestures:

| 手势 / Gesture | 含义 / Meaning |
|---|---|
| **A** 短按 | 确认 / 执行 (confirm / run) |
| **A** 连按两下 | 打开状态面板 (double-press → open STATUS) |
| **A** 长按 (≥0.6s) | 息屏 (hold → screen off; 任意键唤醒) |
| **B** 短按 | 下一项 (next) |
| **B** 长按 (≥0.6s) | 上一项 (previous) |
| **A + B** 同时 | 打开/退出设置 (SETTINGS) |

### 各模式下的映射 / Per-mode mapping

- **蛋 (EGG)** — `A` 孵化 / hatch
- **正常 (NORMAL)** — `B` 移动光标，`A` 执行高亮动作，`A 连按两下` 看状态，`A 长按` 息屏（任意键唤醒），`A+B` 进设置
- **选宠 (PET-SELECT)** — 在动作环或设置里选 `STYLE` 进入：整屏大图预览，`B` 下一只 / `B 长按` 上一只，`A` 确认，`A+B` 取消 / full-screen live preview, `B` next · `B-hold` prev · `A` choose · `A+B` cancel
- **小游戏 (MINI-GAME，猜左右)** — `A` = 左, `B` = 右, `A 长按 / A+B` = 退出
- **状态面板 (STATUS)** — 任意键关闭 / any key closes
- **设置 (SETTINGS)** — `B`/`B 长按` 选项，`A` 应用，`A+B` 退出
- **离世 (DEAD)** — `A` 孵化下一代 / start next generation

### 动作环 / Action ring (按 B 轮换, 按 A 执行)

`FEED · SNACK · PLAY · GAME · CLEAN · CURE · SCOLD · PRAISE · TRAIN · FIGHT ·
CUDDLE · TRICK · LIGHT · STYLE · STATUS`

### 设置项 / Settings (A+B 打开, A 逐项切换)

`STYLE`(16 种宠物) · `NAME`(预设名) · `MOOD`(锁定情绪/AUTO) · `FPS` · `BRIGHT`(背光) ·
`SLEEP`(睡眠作息开关) · `EXIT`

> 因为只有两个键、无法输入文字，宠物名字从一组预设里循环选择（不是手打）。
> Names are picked from presets (no text entry with two buttons).

---

## 玩法 / Gameplay

完整移植自原桌面版养成系统 (faithful port of the original care sim)：

- **生命周期** Egg → Baby → Child → Teen → Adult → Senior，年龄到了会自然老死
- **数值衰减** 饥饿/快乐/便便/生病 各自独立的实时节奏
- **进化路径** 第一次长大时根据照顾失误锁定 Good / Average / Bad
- **跨世代重生** 喂食离世宠物的蛋孵化下一代，保留 lifetime 统计 + 成就 + 学会的技能 + 战绩
- **猜左右小游戏** best-of-5
- **跨时代扩展** 锻炼 (TRAIN) / 对战 (FIGHT) / 爱抚 (CUDDLE) / 教技能 (TRICK)
- **成就系统** first_cuddle / gourmand / champion / polymath / dynasty / elder / soulbond …
- **16 种像素宠** Bean · Sprout · Bloom · Cobalt · Hopper · Onyx · Lumi · Iris ·
  Robot · Cat · Dog · Octopus · Slime · Dino · Ghost · Mushroom
- **10 种情绪配色** 渲染像素宠 + 复古砖地板 + 睡眠 z z z / 生病叉 / 注意 ! / 便便 提示

---

## 显示与界面 / Display & UI

为 1.14" (135×240) 小屏专门打磨的显示层：
A display layer tuned for the 1.14" (135×240) panel:

- **无闪屏 / Flicker-free** — 整帧先画进离屏 canvas，再一次性 push 到屏幕（双缓冲）；
  若固件不支持 canvas 会自动回退到直接绘制。
  The whole frame is drawn off-screen and pushed once (double buffering); falls
  back to direct drawing on builds without a canvas.
- **可视化选宠 / Visual pet picker** — 动作环或设置里选 `STYLE` → 整屏大图实时预览
  16 只宠物，`B` 下一只 / `B 长按` 上一只 / `A` 确认 / `A+B` 取消。
  Full-screen live preview of all 16 pets.
- **电量 / Battery** — 右上角电池图标 + 百分比，按电量变色（绿 >40% · 黄 >20% · 红）。
  Top-right battery gauge, coloured by charge.
- **地板下信息行 / Info line under the floor** — 年龄 (`3h05m` / `2d04h`) · 体重 ·
  进化路线 (GOOD / AVG / BAD)。Age · weight · evolution path.
- **自适应布局 / Adaptive layout** — 顶部状态条 → 宠物+地板 → 信息行 → 底部操作栏，
  随分辨率排版。Stacked, resolution-aware layout.

---

## 上手 / Getting started

### 1. 给 StickC-S3 刷 UIFlow2 MicroPython

按官方文档刷 UIFlow2 固件：<https://docs.m5stack.com/en/uiflow/uiflow2/install>

### 2. 拷贝这一个文件 / Copy the single file

```bash
pip install mpremote
mpremote connect auto fs cp main.py :       # 拷到设备根目录
mpremote connect auto reset                 # 复位，开机自动运行 main.py
```

也可以用 Thonny / UIFlow IDE 直接把 `main.py` 上传到设备根目录。

### 3. 重置宠物 / Reset the pet

删掉设备上的存档即可（下次开机重新孵蛋）：
```bash
mpremote connect auto fs rm buddy.json
```

---

## 代码结构 / Layout (single file)

`main.py` 内部按段落组织（每段用 `# ===` 横幅分隔）：

```
clock        MicroPython/CPython 通用时钟 (ticks_ms / now_secs / local_hour)
sprites      16×16 像素画数据 + pick_frame / sprite_for / resolve_color
mood         10 情绪：primary/accent RGB + short_label
style        16 形态：顺序 + display 名 + next/sanitize
tamagotchi   养成系统：衰减/生长/护理/小游戏/重生/成就 (class Tamagotchi)
controls     A+B 手势解码器 (class ABReader)
store        JSON 读写 flash（断电安全：写 .tmp 再 rename）
config       配置子集 + 各项 cycle_*（name/style/mood/fps/brightness）
render        像素宠 + 顶部状态条(含电量) + 地板下信息行(年龄/体重/进化) + 菜单 + 选宠预览
              整帧画进离屏 canvas 再一次性 push → 无闪屏 / off-screen canvas, flicker-free
app          编排：手势→动作、模式机、心情判定 (class App)
main         入口/开机自启；唯一用到 M5 硬件的地方
```

文件顶部 `try: import M5` 做了保护：在普通电脑上 `import` 这个文件不会报错
（`M5` 为 `None`，`main()` 不会进入硬件循环），方便离线阅读 / 静态检查。
The file guards `import M5`, so it imports cleanly on a desktop (for reading /
linting); `main()` only runs the hardware loop when `M5` is present.

---

## 持久化 / Persistence

宠物配置 + 养成状态存成设备上的一个 JSON 文件 `buddy.json`
（断电安全写：先写 `.tmp` 再 `os.rename`）。读失败会回退默认、不清库。
Config + care state live in a single `buddy.json` on the device (power-safe
write); a corrupt read falls back to defaults instead of crashing the boot.

> 注意：StickC-S3 无 RTC 校时（未联网）时，掉电重启后墙钟会归零；固件用相对时间
> 做衰减并对时钟回拨做了再锚定，所以衰减会在重启后继续推进（年龄会停在上次值）。
> Without NTP/RTC the wall clock resets on power-cycle; decay uses relative time
> and re-anchors on a backward clock, so it resumes after a reboot.
