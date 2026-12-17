# 防抖时间调整

**更新时间：2026/12/18**

防抖默认值为 **6 ms**，可在 **1–20 ms** 范围内调整。**数值越小，按键响应延迟越低，但对键盘轴体的机械性能要求越高**：如果轴体回弹或触点不稳定，过小的防抖值容易出现双击、连击或断触，需要适当调大；如果轴体品质较好，可以尝试 1–3 ms。修改后会掉电保存，并自动同步到左右两半。

- **按键调节**：按住层 1 切换键（默认键位图底行左半区、`SPACE` 左侧的 `&mo 1`），在底行左侧找到基础层的 `Ctrl` 和 `Win` 位置：原 `Ctrl` 位置为 `Debounce -`（减 1 ms），原 `Win` 位置为 `Debounce +`（加 1 ms）。到达 1 ms 或 20 ms 后不再变化。DYA Studio 键位编辑器的“其他/Misc”分类中也能看到 `Debounce -` 和 `Debounce +`。
- **DYA Studio 调节**：连接后在 Settings → 展开 **Advanced Settings** → 展开 `debounce` 分组，修改 `ms` 的数值（1–20 ms），然后点该分组右上角的 Save 保存；该设置支持 Central / Peripheral 两个来源，保存后重启仍然有效。如果 Advanced Settings 里看不到 `debounce`，请确认已刷入包含 `debounce` 自定义子系统注册的新固件，并尝试点 Advanced Settings 右上角的 Reload。
- **说明**：按键调节和修改 Central 来源的值都会通过分体 relay 自动同步到右手；如果只单独修改 Peripheral 来源，则仅作用于右手，下一次按键或修改 Central 来源时会被覆盖。添加防抖按键后若之前用 Studio 保存过键位，建议在 Studio 中重新确认一次键位。

>

## 联系我

如需3D打印的模型文件或者键盘有任何异常和故障，请联系380465425@qq.com

## Sofle键位图

![Sofle键位图](keymap-drawer/eyelash_sofle.svg)

DYA Studio 使用网址：https://studio.dya.cormoran.works/

---

# Sofle

- [中文](README.md)
- [English](README_EN.md)

## 更新列表

- 2024/12/21
  1. 增加zmk-studio支持（只需要刷新左手即可使用）。
- 2024/10/24
  1. 修改供电模式，功耗降低。
  2. 修正RGB供电自动关闭的功能。
- 2025/3/30 增加睡眠进入时间1小时  增加防抖时间 优化睡眠后功耗 
- 2025/8/22
  1. 更新了soft off。当您同时按下 Q、S 和 Z 键并按住 2 秒钟时，键盘将进入深度睡眠状态，无法通过按键唤醒。携带外出时可以使用此功能。激活方式为按一次复位开关。
  2. 这个月，我还更新了矮轴版本sofle和corne的外壳。框架和底板加厚了，复位开关的开口也进行了调整，可以轻松按下复位开关。目前，我们仍在构思如何设计带有倾斜支架的外壳。如果您仔细检查过 PCB，您会注意到有用于扩展 IO 的预留接口。不知道有没有人能够使用它们，我会尝试一下！
  3. 右侧键盘屏幕上的GIF动画被移除，这将显著降低右侧键盘的功耗。

-2026/6/22
     键盘支持DYA STUDIO改键了中文用户联系店主索取中文版DYA STUDIO安装包。这个上位机软件改键比ZMK studio更好用。

- 2026/12/16
     1. 增加运行时防抖调节：新增 `Debounce +` / `Debounce -` 两个按键行为，可在不重新刷机的情况下以 1 ms 步进调整防抖时间，并同步到左右两半。
     2. 防抖值同时注册为 DYA Studio 自定义设置，可在 **Settings → Advanced Settings → debounce → ms** 中直接查看和修改。
     3. 防抖默认值改为 6 ms，可调范围 1–20 ms，掉电保存。
