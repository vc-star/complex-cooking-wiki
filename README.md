# Complex Cooking Wiki · 复杂料理手册

《星露谷物语》复杂料理 Mod 的中英文玩家手册。查原料、看流程图，或在第一次下厨前翻一遍入门指南。

**[Mod 下载 · Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/54899) · [打开中文 Wiki](https://vc-star.github.io/complex-cooking-wiki/?lang=zh#/) · [Read in English](https://vc-star.github.io/complex-cooking-wiki/?lang=en#/)**

[新手入门](https://vc-star.github.io/complex-cooking-wiki/#/start) · [全部菜谱](https://vc-star.github.io/complex-cooking-wiki/#/recipes) · [安装与兼容](https://vc-star.github.io/complex-cooking-wiki/#/install)

主包已支持键鼠和手柄。升级时替换旧主包并保留 `config.json`。[手柄操作速查](https://vc-star.github.io/complex-cooking-wiki/?lang=zh#/start#controller)

## 手册里有什么

- 菜谱的原料、数量、每批产量、制作步骤和像素流程图，支持中英文切换与打印。
- 按菜名、食材或工位搜索，按内容包与厨具筛选；图鉴和列表两种浏览方式。
- 厨房布局、手动与自动加工、料理品质、售价试算、厨艺职业及兼容说明。
- 收藏菜谱、记录做过的料理、导出料理簿。记录保存在当前浏览器，与游戏存档独立。

手册对应复杂料理 **1.5.9**，共收录 **902 项配方**。聚宝盆使用适配包 **1.0.6**，需要 Cornucopia Cooking Recipes **1.0.10** 或更新版本。

| 内容 | 数量 |
| --- | ---: |
| [原版 / Base Game](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=base) | 81 |
| [Stardew Valley Expanded（SVE）](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=sve) | 26 |
| [Ridgeside Village（RSV）](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=rsv) | 46 |
| [东斯卡普 / East Scarp](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=eastscarp) | 15 |
| [野面粉 / Wildflour](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=wildflour) | 57 |
| [聚宝盆 / Cornucopia](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=cornucopia) | 525 |
| [烹饪之爱 / Love of Cooking](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=loveofcooking) | 35 |
| [川菜包 / Sichuan Cuisine](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=sichuancuisine) | 63 |
| [中国胃 / Chinese Food](https://vc-star.github.io/complex-cooking-wiki/#/recipes?pack=chinesefood) | 54 |

[川菜包](https://www.nexusmods.com/stardewvalley/mods/45676)与[中国胃](https://www.nexusmods.com/stardewvalley/mods/24323)可分别安装，对应的 `[CC] SichuanCuisine` 和 `[CC] ChineseFood` 均为 1.0.0，需要主包 1.5.9+。中国胃使用 [Chinese Food Continued 修复版](https://www.nexusmods.com/stardewvalley/mods/32882)覆盖原包。[查看前置与安装说明](https://vc-star.github.io/complex-cooking-wiki/?lang=zh#/install#content-packs)

原版部分包含 80 道厨房料理与三倍浓缩咖啡。扩展料理需要对应的原 Mod 和独立 `[CC]` 适配包。烹饪之爱适配包 1.0.0 需要 Love of Cooking 2.0.9+。

聚宝盆菜谱页可按游戏设置查看关闭、普通灵活、特别灵活及 SVE 原料联动配方。启用聚宝盆改方后，11 道原版菜和 6 道 SVE 菜可在原菜谱页切换对应流程。

同时安装 Vanilla Plus Professions（VPP）时，可安装独立补丁，避免复杂料理厨具、盘子和备料被误放到地上。[VPP 补丁安装说明](https://vc-star.github.io/complex-cooking-wiki/#/install#vpp)

## 本地预览与发布

网站使用 HTML、CSS 和 JavaScript，无需构建。在 `index.html` 所在目录运行：

```sh
python -m http.server 5087
```

然后打开 [http://localhost:5087/](http://localhost:5087/)。

GitHub 仓库根目录中的网页文件与图片目录应保持以下结构：

```text
index.html
app.js
data.js
i18n.js
style.css
layout.css
assets/
README.md
```

在 **Settings → Pages** 中选择 **Deploy from a branch → main → / (root)** 并保存。之后提交网页或图片更新，GitHub Pages 会自动部署。

通过 GitHub 网页上传时，每批最多 100 个文件，保留 `assets` 里的目录结构。更新菜谱时一并同步材料、产量、中英文说明和流程图。

## 反馈

发现缺图、错字或制作步骤不符，可以[提交 Issue](https://github.com/vc-star/complex-cooking-wiki/issues)。附上菜谱链接、使用的 Mod／适配包版本和 Wiki 语言，方便定位；有截图也欢迎贴上。

<details>
<summary>English</summary>

A Chinese and English player handbook for the **Complex Cooking** mod for Stardew Valley.

**[Download the mod on Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/54899) · [Open the English Wiki](https://vc-star.github.io/complex-cooking-wiki/?lang=en#/)**

The main file supports keyboard, mouse, and controller input. Replace the old installation and keep `config.json`.  [Controller controls](https://vc-star.github.io/complex-cooking-wiki/?lang=en#/start#controller)

The Wiki covers **902 recipes** for Complex Cooking **1.5.9**. The catalog includes 81 base-game entries, 26 SVE recipes, 46 RSV recipes, 15 East Scarp recipes, 57 Wildflour recipes, 525 Cornucopia recipes, 35 Love of Cooking recipes, 63 Sichuan Cuisine recipes, and 54 Chinese Food recipes. [CC] Cornucopia 1.0.6 requires Cornucopia Cooking Recipes 1.0.10 or later. [CC] LoveOfCooking 1.0.0 requires Love of Cooking 2.0.9 or later.

Browse ingredients, quantities, yields, steps, and process diagrams. Search by recipe or ingredient, filter by content pack or station, and read about cooking controls, quality, skills, and compatibility. Cornucopia pages cover flexible and hyperflexible ingredients, SVE ingredient variants, and board collection. The original recipe pages for 11 base-game and six SVE dishes also include their Cornucopia override workflows.

[CC] SichuanCuisine and [CC] ChineseFood 1.0.0 each require Complex Cooking 1.5.9+. For Chinese Food, merge Chinese Food Continued over the original mod. [Dependencies and setup](https://vc-star.github.io/complex-cooking-wiki/?lang=en#/install#content-packs)

Expansion recipes require their source mods and matching `[CC]` packs. Bookmarks and cooking records are saved in your browser, separately from your game save; the cookbook can be exported as JSON.

If you use Vanilla Plus Professions (VPP), the optional patch prevents Complex Cooking cookware, plates, and prepped ingredients from being placed on the ground by mistake. [VPP patch installation](https://vc-star.github.io/complex-cooking-wiki/#/install#vpp)

For a local preview, run `python -m http.server 5087` beside `index.html` and open `http://localhost:5087/`. GitHub Pages serves the files from `main`, using the repository root.

Found an error? [Open an issue](https://github.com/vc-star/complex-cooking-wiki/issues) with the recipe link, mod and pack versions, and Wiki language.

</details>
