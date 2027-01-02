# Ender-7 HGX Lite 打印头升级 · R16-C

hk61023 原创设计与文档采用 [CC BY-SA 4.0](LICENSE) · [署名示例与第三方参考件说明](NOTICE.md)

[English](README.md) · [打印文件](R16C/Print) · [STEP 模型](R16C/CAD) · [检查记录](R16C/Check) · [R16-B](R16B) · [B16C 3MF](R16C/Print/B16C_BED.3mf)

## R16-C · 挤出机底座二选一

**已有 A10 或 A13，只需打印 [B16C_BED.stl](R16C/Print/B16C_BED.stl)。** 两种高度共用新版双风道。新装机选下表一套即可，3MF 已包含摆好方向的底座和风道，未附机器及材料参数。

| HGX 底座 | 参考总装电机朝向 | 整套打印 | 单独底座 | 参考总装 |
|---|---|---|---|---|
| A10 老款原高度 | 朝前 | [A10 + B16C](R16C/Print/R16C_A10_BED.3mf) | [A10 STL](R16C/Print/A10_BED.stl) | [STEP](R16C/CAD/E7_HGX_R16C_A10.step) |
| A13 垫高 14 mm | 朝后 | [A13 + B16C](R16C/Print/R16C_A13_BED.3mf) | [A13 STL](R16C/Print/A13_BED.stl) | [STEP](R16C/CAD/E7_HGX_R16C_A13.step) |

A13 安装面从 Z64 升至 Z78，参考总装中的挤出机螺杆与 PTFE 导管相应加长 14 mm。按实物核对螺纹咬合和导管插入深度。前风扇沿用原[导风件](R12/Print/E7_Guide6.stl)和[网罩](R12/Print/E7_Grill6.stl)。

![A13 垫高总装、B16C 侧面及喷嘴中心剖面](R16C/R16C.png)

### 风道与试装

- 两侧 40 × 40 × 10 mm 鼓风机采用 35 × 35 mm 孔距。R16-C 将入口从 33.5 × 8.6 mm 收窄至 29 × 8.6 mm。风嘴外壳实测长 30 mm，净开口未测。试装时检查两端是否挡风。
- 双出口各 16 × 4.2 mm，中心距喷嘴轴线各 15 mm。模型中风道最低边比喷嘴尖端高 **2.50 mm**，请核对实物左右两侧。
- 先装底座及热端，从下向上套入风道，拧好两侧沉头螺丝再装风扇。切片时检查约 11.4 mm 的首次桥接跨度，避免支撑堵住风道。
- [A10](R16C/Check/Fit_A10.txt) 和 [A13](R16C/Check/Fit_A13.txt) 两套总装各含 68 个实体。针对风道和两个风扇占位件的静态检查均未发现穿透。需实机检查风嘴、螺丝头、线束、探针及全行程。冷却性能尚未实测。

## R12 存档 · A10 搭配 B12

A10 四点底座承载 HGX Lite，B12 把双风道和两侧风机支架做成一件。左右各一颗沉头螺丝锁紧。R12 加大了前横梁两端的圆角，方便已有 A10 的用户单独更换风道。

**社区试装版** · 单位 mm · 参考配置为 HGX Lite v16、24 V 60 W 陶瓷热端和前置 4010 风扇。尚未完成整机实测，侧风机、热端尺寸、线束空间、耐热和横梁强度均需复核。

[下载发布包](https://github.com/hk61023/Ender-7-HGX/releases/tag/R12) · [设计图 PDF](R12/Poster.pdf) · [设计说明](R12/说明.txt) · [STEP 与零件表](R12/CAD) · [几何检查](R12/Check)

![R12 设计总览](R12/Poster.png)

### 需要打印哪些件？

| 使用情况 | [打印文件](R12/Print) | 数量 |
|---|---|---|
| 已有 A10 和前风扇组件 | B12_BED.stl | 1 |
| 新做底座和风道 | R12_BED.3mf 或 A10_BED.stl + B12_BED.stl | A、B 各 1 |
| 缺少前风扇导风件和网罩 | E7_Guide6.stl + E7_Grill6.stl | 各 1，另行摆放 |

3MF 只含底座和风道的摆放方向。请自行选机器、材料和工艺。保留 BED 方向，A 顶面贴床，B 后端面贴床。可从 0.4 mm 喷嘴、0.20 mm 层高、5 道墙试起，横梁两端局部实心。预览约 11.6 mm 的首次桥接，按需局部支撑，避免堵住风道。拆支撑时托住横梁两端。

![横梁过渡细节](R12/Bridge.png)

### 五金与试装

下表为模型试配规格。下单前按实物复核螺纹、长度和嵌件底孔，侧风机紧固件另配。

| 位置 | 参考规格 |
|---|---|
| 挂板四点 | M3×30、M3×10 各 2 |
| HGX | M3 方螺母 5.5×2.4 共 2 |
| 两侧锁紧 | M3×8 90° 沉头螺丝 2，M3 铜嵌件 Ø4.2×4.8 共 2 |
| 前风扇 | M3×25 共 4，同规格铜嵌件 4 |
| 热端 | M3×20 共 2 |

1. 断电并等热端冷却。清理孔和导向面，试套 A、B，确认滑动顺畅后装嵌件。先从底座背面放入两颗方螺母，再固定挂板四点，热端独立紧固。
2. 暂不装风扇。按机器正常方向从喷嘴下方向上推入 B，确认两肩贴平，左右交替轻紧。卡住时检查象脚和支撑残留，勿用螺丝硬拉。
3. 确认沉头螺丝低于安装斜面，再装侧风机、前 4010、导风件和网罩。拆卸时先卸前风扇组件和挡住侧锁的风机。
4. 冷态检查喷嘴与风口高度、探针、线束及全行程。模型横梁到前风扇和网罩仅约 0.60 mm，需确认实物无干涉。

![装配间隙](R12/Fit.png)

### 修改设计与反馈

用 A10.step 和 B12.step 修改单件，用 Joint_R12.step 检查侧锁。E7_HGX_R12.step 为参考总装，含挂板、HGX Lite 等参考件。CSV 的 B10 是历史位置代号，对应 B12。第三方参考件的权利归原作者。

欢迎在 [Issues](https://github.com/hk61023/Ender-7-HGX/issues) 提交试装照片、风机型号、材料、切片参数和实测间隙，或通过 Pull Request 分享改版。

[English](README.md)

## Design history / 设计沿革

[Historical downloads / 历史版本下载](https://github.com/hk61023/Ender-7-HGX/releases/tag/design-history) · [R12 download / R12 下载](https://github.com/hk61023/Ender-7-HGX/releases/tag/R12)

Each ZIP includes STEP models, printable meshes, illustrations, original checks and an English guide. Keep A9 and B9 together. A10 accepts B10, B11 or B12.  
每个压缩包均含设计、打印文件、图示、检查记录及英中文说明。A9 只配 B9，A10 可搭配 B10、B11 或 B12。

| Download | Design change | 主要变化 |
|---|---|---|
| [R8ES](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R8ES.zip) | **One-piece shell.** The last one-piece design before the split. Tapered lower supports reduced solid volume by 5.7% versus R8 E. Simulated displacement under the HGX load increased by 7–8.5%. | 一体式轻量壳 |
| [R9](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R9.zip) | **First split shell.** A9 carries the extruder and B9 contains both ducts. Two screws enter from below through mounting ears. | 首次分件，底部锁紧 |
| [R10](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R10.zip) | **Side-lock sleeve.** The A10 carrier and B10 sleeve replace the bottom ears with side guides and two countersunk screws. The original thin front bridge fractured during use. R12 and R16-B retain the reinforced bridge. | 取消底耳，改用左右侧锁 |
| [R11](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R11.zip) | **Reinforced bridge.** B11 retains A10. The bridge centre section grew from 23.77 to 56.78 mm². This measures geometry only. R12 further rounds the transitions into the ducts. | 横梁加厚，扩大根部连接 |

