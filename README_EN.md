# Sofle

- [Chinese](README.md)
- [English](README_EN.md)

## Update List

- 2024/12/21
  1. Added support for zmk-studio (just refresh the left hand to use).
- 2024/10/24
  1. Modified power supply mode to reduce power consumption.
  2. Fixed the automatic shut-off feature for RGB power supply.
- 2025/8/22
  1. update the soft off.When you press the keys Q, S and Z simultaneously and hold them for 2 seconds, the keyboard will enter a deep sleep state and cannot be awakened by pressing the keys. This function can be used when carrying it outside. The activation method is to press the reset switch once.
  2. This month, I also updated the ultra-thin versions of the corne and sofle cases. The frame and base plate have been thickened, and the opening of the reset switch has been adjusted, so that the reset switch can be easily pressed. At present, we are still conceptualizing how to design the shell with an inclined bracket.If you have carefully examined a PCB, you will notice that there are reserved interfaces for expansion IO. I wonder if anyone has been able to utilize them,I will try it！
  3. The GIF animations on the right-hand keyboard screen have been removed, which will significantly reduce the power consumption of the right-hand keyboard.      
     
-2026/6/22  
The keyboard now supports key remapping via DYA STUDIO. Chinese users should contact the seller to obtain the Chinese version of the DYA STUDIO installer. This PC software offers better key remapping functionality than ZMK Studio. Website: https://studio.dya.cormoran.works/
https://studio.dya.cormoran.works/

- 2026/12/16
  1. Added runtime debounce adjustment: new `Debounce +` / `Debounce -` key behaviors change the debounce time in 1 ms steps without reflashing and sync it to both halves.
  2. The debounce value is also exposed as a DYA Studio custom setting under **Settings → Advanced Settings → debounce → ms**.
  3. The default is now 6 ms, adjustable from 1 to 20 ms and persisted across reboots.

## Debounce Adjustment

The default debounce value is **6 ms** and can be adjusted from **1 to 20 ms**. **A smaller value lowers key response latency, but places higher demands on the mechanical performance of the switches**: noisy or slow switches may chatter, double-type or miss presses at very low values, in which case the debounce time should be increased; with good switches you can try 1–3 ms. The value is persisted across reboots and synced to both halves.

- **With keys**: hold layer 1 (the `&mo 1` key on the bottom row of the left half, left of `SPACE` in the default layout), then use the default-layer `Ctrl` position for `Debounce -` (1 ms down) and the default-layer `Win` position for `Debounce +` (1 ms up). Values clamp at 1 ms and 20 ms. `Debounce -` and `Debounce +` also appear under the Misc category in DYA Studio's keymap editor.
- **With DYA Studio**: connect, open Settings → expand **Advanced Settings** → expand the `debounce` section and edit `ms` (1–20 ms), then click Save in that section. Both Central and Peripheral sources are listed, and the saved value survives reboots. If `debounce` is missing, make sure the firmware includes the registered `debounce` custom subsystem and press Reload in Advanced Settings.
- **Notes**: key presses and edits to the Central source are automatically relayed to the right half. Editing only the Peripheral source changes the right half alone and will be overwritten by the next key press or Central-source edit. After flashing firmware with the new behaviors, re-check your keymap in Studio once if you had previously saved a Studio keymap.

> If your  sofle was updated before 2026/6/22, please update to the latest firmware.
>

## Contact Me

For 3D printed model files or any issues and malfunctions with the keyboard, please contact [380465425@qq.com](mailto:380465425@qq.com)

## Sofle Keymap

![Sofle键位图](keymap-drawer/eyelash_sofle.svg)
