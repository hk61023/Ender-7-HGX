# Ender-7 HGX Lite Toolhead · R12

Original designs and documentation by hk61023 · [CC BY-SA 4.0](LICENSE) · [Attribution and third-party exclusions](NOTICE.md)

[简体中文](README.zh-CN.md) · [Print files](https://github.com/hk61023/Ender-7-HGX/releases/download/R12/Ender7-HGX-R12-Print.zip) · [Full CAD package](https://github.com/hk61023/Ender-7-HGX/releases/download/R12/Ender7-HGX-R12-Full.zip) · [Earlier designs](https://github.com/hk61023/Ender-7-HGX/releases/tag/design-history)

This Creality Ender-7 upgrade pairs a four-point HGX Lite carrier with a removable sleeve that holds both cooling ducts and both side fan mounts. **Already using A10? Print only B12_BED.stl.** R12 rounds the joints between the reinforced front bridge and the ducts.

![R12 toolhead and cooling ducts](R12/Poster.png)

## Choose your files

| What you need | Files in [R12/Print](R12/Print) |
|---|---|
| New carrier and sleeve | R12_BED.3mf or one each of A10_BED.stl and B12_BED.stl |
| Replacement sleeve | B12_BED.stl |
| Front fan guide and grille | E7_Guide6.stl and E7_Grill6.stl, printed separately |

The reference assembly uses an HGX Lite v16, a 24 V 60 W ceramic hotend and a 4010 front fan. All dimensions are in millimetres. **Experimental fit.** Check your side fans, hotend dimensions and cable routing before printing. Heat resistance and bridge strength still need physical testing.

## Slicing

The 3MF contains two positioned models without printer or material profiles. Keep the BED orientation with the carrier top and sleeve rear face on the build plate. Start with a 0.4 mm nozzle, 0.20 mm layers and five walls. Consider local solid infill at both ends of the bridge. Preview the first 11.6 mm span and add accessible supports where needed. Keep the air passages clear. Support both ends by hand during support removal.

![Rounded bridge ends](R12/Bridge.png)

## Hardware and assembly

Check screw engagement and insert hole sizes against your parts. These are trial dimensions. Source side fan fasteners separately.

| Location | Reference hardware |
|---|---|
| Carriage plate | 2 × M3×30 and 2 × M3×10 |
| HGX | 2 × M3 square nuts, 5.5 × 2.4 mm |
| Sleeve | 2 × M3×8 countersunk screws, 90°, and 2 × M3 inserts, Ø4.2 × 4.8 mm |
| Front fan | 4 × M3×25 and 4 × M3 inserts of the same size |
| Hotend | 2 × M3×20 |

1. Switch off the printer and let the hotend cool. Clean the guides and dry-fit the parts before installing inserts. Slide the square nuts in from behind before securing the carrier at all four points. Fasten the hotend independently.
2. With the fans removed, slide B12 upwards from the nozzle side over A10. Seat both shoulders by hand. If it binds, check for leftover support or first-layer bulging. Tighten the two side screws alternately.
3. Check that the screw heads sit below the angled fan mounting surfaces. Install the side fans, front guide, 4010 fan and grille. For removal, first detach the front assembly and any fan blocking the side screws.
4. Check nozzle height relative to both outlets, probe clearance, wiring and full travel. The CAD gap from the bridge to the front fan and grille is only 0.60 mm.

![Front fan and bridge clearance](R12/Fit.png)

## CAD and test results

Edit A10.step and B12.step in [CAD](R12/CAD). Inspect the joint in Joint_R12.step or open E7_HGX_R12.step for the reference assembly. The CSV position named B10 holds B12. Third-party reference models remain the property of their creators.

The bridge is 6.65 mm high at the centre. Its centre section increased from 56.78 to 56.94 mm² since R11. Sampled closed duct sections from Z 4.05 to 12.80 mm showed no area change. These checks describe geometry only. See the [check logs](R12/Check), [illustrated PDF](R12/Poster.pdf) and [original Chinese notes](R12/说明.txt).

Share fit photos, fan models, materials, slicer settings and measured clearances in [Issues](https://github.com/hk61023/Ender-7-HGX/issues). Pull requests are welcome.

## Design history / 设计沿革

[Historical downloads / 历史版本下载](https://github.com/hk61023/Ender-7-HGX/releases/tag/design-history) · [Current R12 / 当前版本](https://github.com/hk61023/Ender-7-HGX/releases/tag/R12)

Each ZIP includes STEP models, printable meshes, illustrations, original checks and an English guide. Keep A9 and B9 together. A10 accepts B10, B11 or B12.  
每个压缩包均含设计、打印文件、图示、检查记录及英中文说明。A9 只配 B9，A10 可搭配 B10、B11 或 B12。

| Download | Design change | 主要变化 |
|---|---|---|
| [R8ES](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R8ES.zip) | **One-piece shell.** The last one-piece design before the split. Tapered lower supports reduced solid volume by 5.7% versus R8 E. Simulated displacement under the HGX load increased by 7–8.5%. | 一体式轻量壳 |
| [R9](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R9.zip) | **First split shell.** A9 carries the extruder and B9 contains both ducts. Two screws enter from below through mounting ears. | 首次分件，底部锁紧 |
| [R10](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R10.zip) | **Side-lock sleeve.** The A10 carrier and B10 sleeve replace the bottom ears with side guides and two countersunk screws. The original thin front bridge fractured during use. Choose R12 for a new build. | 取消底耳，改用左右侧锁 |
| [R11](https://github.com/hk61023/Ender-7-HGX/releases/download/design-history/Ender7-HGX-R11.zip) | **Reinforced bridge.** B11 retains A10. The bridge centre section grew from 23.77 to 56.78 mm². This measures geometry only. R12 further rounds the transitions into the ducts. | 横梁加厚，扩大根部连接 |

