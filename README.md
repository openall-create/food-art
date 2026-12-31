# 美食入画 · Food Art

[快速安装](#快速安装) · [怎么用](#怎么用) · [作品示范](#作品示范) · [许可](#许可)

**用真实食材摆出一个小场景，再生成一张原创整盘美食图。** 缩小能读出里面发生的事，放大能看见食材的切面和质地。

## 快速安装

把这句话发给支持安装 Skill 且具备生图工具的 Agent。

```text
帮我从 https://github.com/openall-create/food-art 安装美食入画 Skill。
请把 .agents/skills/food-art 整个目录装到当前项目的技能目录，带上 assets 和许可文件。
```

也可以在 Codex 中打开仓库目录直接用。[Skill 已放在项目的 `.agents/skills/` 下](.agents/skills/food-art/SKILL.md)。用 Codex CLI 的话，从终端打开这个目录。

```sh
git clone https://github.com/openall-create/food-art.git
cd food-art
codex
```

手动装进别的 Codex 项目时，将整个 `.agents/skills/food-art/` 复制到目标项目的 `.agents/skills/`，同时保留 [LICENSE](LICENSE)。

## 怎么用

直接发一条生图需求。

```text
用 $food-art 生成 1 张原创食材造景图，题材随机。用可辨认的食材摆出一个有动作的小场景。
直接生图。整只盘子入镜，四边只露窄桌边。遮题复核后，把 PNG 原图和实际生图提示词保存到本项目。
```

- **有想画的菜。** 「用 `$food-art` 把椒盐杏鲍菇做成一幅风车巷小景，画一张，整盘入镜。」
- **想出一组。** 「用 `$food-art` 出 3 张，题材随机，每张换一种菜和场景，遮题给我选。」
- **只想收掉宽桌边。** 「用 `$food-art` 修这张图，只裁盘外多余的桌面，保留完整盘沿、原盘形和盘内像素。」

可以只报张数。Agent 会选题、设计食材和造型、调用生图工具，再看实际图片复核。未指定位置时，原图及提示词放在 `outputs/food-art/`。

![柳沿浮斗，菠菜面卷成青浪，熟鸡胸小舟浮在浪间，整盘入镜](.agents/skills/food-art/assets/05-boat-in-green-waves.jpg)

*《柳沿浮斗》 · 菠菜面配炖鸡胸*

## 作品示范

| 《蚕桥送信》 · 白灵菇烩蚕豆 | 《裙摆过桥》 · 白酒奶油菌配银耳 |
| --- | --- |
| ![蚕豆连成小蚕，背着笋片越过双拱菇桥](.agents/skills/food-art/assets/01-silkworm-bridge.jpg) | ![银耳做舞裙，舞者在口蘑拱桥上转身](.agents/skills/food-art/assets/02-dancer-on-bridge.jpg) |
| **《纸窗斜光》 · 蜜汁烤鸡配春卷皮** | **《糖枫守岸》 · 枫糖栗仁配炒糯米** |
| ![烤鸡搭成窗框，薄春卷皮半卷，露出亮窗](.agents/skills/food-art/assets/03-paper-window.jpg) | ![金色枫树斜立在糯米浅岸，糖汁绕成弯湾](.agents/skills/food-art/assets/04-maple-bank.jpg) |

示范图由 AI 生成，展示整盘取景、食材造型和遮题可辨的画意。

## 许可

本仓库的 Skill、调用配置、文档和五张示范图均以 [MIT 许可](LICENSE) 免费开放。欢迎直接使用、修改、分享和商用，无需另行申请授权。分发副本或实质性部分时，请保留版权声明和许可证文本。

安装说明的组织方式参考了 [human-writing](https://github.com/KKKKhazix/human-writing)。
