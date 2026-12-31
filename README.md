# 美食入画 · Food Art

**让 Agent 用食材摆出一幅画，并实际生成一张整盘美食图。** 缩小能读出动作和空间，放大能认出食材。适合单张试作和随机题材系列。

```text
使用 $food-art 生成 1 张原创食材造景图，整盘入镜，保存原图。
```

![柳沿浮斗，菠菜面卷成青浪，熟鸡胸小舟浮在浪间，整盘入镜](.agents/skills/food-art/assets/05-boat-in-green-waves.jpg)

*《柳沿浮斗》 · 菠菜面配炖鸡胸*

## 安装与调用

1. **打开项目。** 用具备图像生成工具的 Codex 打开此仓库。项目已将 Skill 放在 [`.agents/skills/food-art/`](.agents/skills/food-art/SKILL.md)，直接在对话里输入上面的指令即可调用。
2. **装到别的项目。** 把整个 `.agents/skills/food-art/` 目录复制到目标项目的 `.agents/skills/` 下。五张整盘参考图随目录安装。再从目标项目调用 `$food-art`。其他 Agent 可按各自的 Skill 安装方式加载同一个目录。
3. **拿到出图。** Agent 会构思食材与场景、调用宿主的生图工具、打开实际图片做遮题复核，并保存原图与实际提示词。未指定位置时，输出放在本项目的 `outputs/food-art/`。

只给张数时随机选题。你也可以指定一道菜、一个题材，或一张要返修的图。

## 作品示范

| 《蚕桥送信》 · 白灵菇烩蚕豆 | 《裙摆过桥》 · 白酒奶油菌配银耳 |
| --- | --- |
| ![蚕豆连成小蚕，背着笋片越过双拱菇桥](.agents/skills/food-art/assets/01-silkworm-bridge.jpg) | ![银耳做舞裙，舞者在口蘑拱桥上转身](.agents/skills/food-art/assets/02-dancer-on-bridge.jpg) |
| **《纸窗斜光》 · 蜜汁烤鸡配春卷皮** | **《糖枫守岸》 · 枫糖栗仁配炒糯米** |
| ![烤鸡搭成窗框，薄春卷皮半卷，露出亮窗](.agents/skills/food-art/assets/03-paper-window.jpg) | ![金色枫树斜立在糯米浅岸，糖汁绕成弯湾](.agents/skills/food-art/assets/04-maple-bank.jpg) |

示范图由 AI 生成，展示整盘取景、食材造型和遮题可辨的画意。
