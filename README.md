<div align="center">
  <img src="assets/logo.svg" width="88" height="88" alt="淡墨烟雨 logo" />
  <h1>淡墨烟雨 · Ink Wash</h1>
  <p>为 Antigravity 打造的成对浅色 / 暗色中国水墨（Shanshui / Sumi-e）主题插件。<br/>纯 CSS 驱动 SVG 动态壁纸，兼顾东方留白意境与高对比度代码阅读体验。</p>
</div>

---

## 效果预览

| 浅色 · 淡墨烟雨（Home） | 浅色 · 淡墨烟雨（Chat） |
| :---: | :---: |
| ![淡墨烟雨 Home](previews/home-light.png) | ![淡墨烟雨 Chat](previews/chat-light.png) |

| 暗色 · 泼墨夜阑（Home） | 暗色 · 泼墨夜阑（Chat） |
| :---: | :---: |
| ![泼墨夜阑 Home](previews/home-dark.png) | ![泼墨夜阑 Chat](previews/chat-dark.png) |

> 以上为静态预览帧；实际使用中雨丝、池面涟漪、松针滴水、细泉流波、流雾、左青龙古松/修竹微摆、右白虎疏林花藤轻曳、水墨清荷微摇、锦鲤椭圆环游、仙鹤微动与远山飞燕/飞鹤均为持续柔和动画，Chat 模式下还叠加贴合阅读栏与输入框边缘的非对称 `chatColumn` 花藤草木装饰层。

---

## 风格与特色

- **浅色 · 淡墨烟雨 (Ink Wash) · 雨过天青宣**：去土气暖米黄，改用极淡天青宣纸底（`#F0F5F4`）与清润松青卡片（`#E8F0EE`），远山青黛流雾晕染、靛青雨丝与松翠古木相生，主色采用松翠玉青（`#1C6352`），右上角改配**松翠玉青印章**（彻底去火润燥、纯水木生身）。
- **暗色 · 泼墨夜阑 · 墨渊松翠夜雨**：深海玄青底（`#0F151C`）配柔化青雾明月与墨渊水色，全面褪去泥金、暖红与朱砂火色，改用碧水玉青（`#54BC9E`）、月青涟漪（`#5BAEB0` / `#A6E6DC`）、青雾丹顶仙鹤与月青锦鲤斑纹，水木相生而不刺眼。
- **动静相生的风水格局（左龙右虎 · 玉带明堂 · 乙木喜水木）**：
  - **左青龙（高大、厚实、静 · 藤萝系甲）**：左侧远山隆起，连绵青苔林坡上矗立虬曲镇山**古松**（甲木）、高拔修竹与垂坠紫藤花草（乙木），构筑乙木身弱最喜之「藤萝系甲」助身格局；动画采用缓慢克制的微摆节奏（`dragon-pine-sway` / `dragon-sway` / `dragon-vine`）。
  - **中央明堂与玉带水（癸水润木 · 荷鲤聚财）**：清空正中杂树使明堂开阔通透；左侧青龙山谷引出一缕清润**远山细泉**（`spring-stream` / `stream-flow`）汇入**玉带环抱碧潭**，双鲤沿椭圆轨道持续环游；池塘左右静湾点缀极淡**水墨清荷**（承露浮叶 + 含苞青莲，`lotus-sway` / `lotus-sway-2`），与双鲤相映成「荷鲤承露、和气生财」。
  - **远山重峦与案朝锁水（水星曲浪 · 笔架朝山 · 玉几案山）**：远方天际以柔和**水星曲浪**绵延，正中偏左矗立秀雅**三峰笔架朝山（木星峰）**以化解凹风煞、催文昌贵人；中层左高右伏、左右山脚微收**锁水口**；碧潭后方云雾之上添一道低平微拱的**玉几案山**（`an-shan`），稳稳关拦财气与生气而不遮留白。
  - **右白虎（略低、伏顺、动 · 柔金减克）**：右侧远山与岸坡明显低缓柔顺，点缀翠润矮松、花草与轻盈藤蔓（`tiger-sway-1/2` / `tiger-vine`）；沿坡铺设向池心内弯环抱（有情不反弓）的 S 形**青石板曲径**与冷青石面、微亮克制的**小石灯笼**；双鹤羽色融入淡青墨韵以柔化西方金气，并带轻俯观水、缓顾呼应、尾羽轻颤与错峰眨眼微动。
  - **输入框非对称花藤框景（`chatColumn`）**：独立阅读栏装饰层，呼应左高稳（青龙藤花）、右低柔（白虎草花）之势，贴合对话输入框左右两侧、肩角及页面顶部页边生长（采用无根 `viewBox` + 固定尺寸四角锚点 `<svg>`，任意窗口宽度零拉伸）。
  - **双层雨景与凝露滴水**：靛青 / 青霜斜雨搭配池面同心月青涟漪（Home 5 处 / Chat 4 处），并在古松与疏林枝梢新增**树梢凝露滴水**动画（Home 7 处 / Chat 6 处：水珠凝聚 → 坠落 → 微溅/轻漪）。
  - **轻量复用与远山飞鸟**：通过 SVG `<defs>` + `<use>` 复用松针、点叶、藤萝、花草与清荷模块，保持基础壁纸 `137.9–150.7 KiB`、`chatColumn` 装饰层仅 `11.6 KiB`；远山飞燕（Home 额外配有翱翔青雾丹顶白鹤）舒缓掠过。
- **低干扰与无障碍**：
  - 纯 SVG + CSS `@keyframes`（零 JS、零外部资源、零高开销模糊滤镜）。
  - 原生响应 `@media (prefers-reduced-motion: reduce)`，减弱动态模式下呈现平衡静止构图。
  - **高对比度水木相生代码高亮**：所有正文、链接、状态与语法 token 在全部 5 层背景/卡片/侧栏表面均满足 WCAG AA（浅色最低 `4.96:1`，暗色最低 `5.35:1`）。

---

## 配色速览

| 角色 | 淡墨烟雨（Light · 天青宣） | 泼墨夜阑（Dark · 墨渊翠） |
| :--- | :--- | :--- |
| 背景 `background` | `#F0F5F4`（雨过天青宣） | `#0F151C`（墨渊玄青） |
| 卡片 / 输入框 `card` | `#E8F0EE`（淡松青笺） | `#151E28`（深潭青灰） |
| 正文 `foreground` | `#152426`（青黛松墨） | `#DDECEB`（清雾玉白） |
| 主色 `primary` | `#1C6352`（松翠玉青） | `#54BC9E`（碧玉青翠） |
| 字符串 `string` | `#1E6440`（翠竹苔绿） | `#7CD4A4`（嫩竹玉绿） |
| 函数 `function` | `#1B6550`（石绿青碧） | `#62CCA8`（水玉碧青） |
| 关键字 `keyword` | `#154E76`（深潭靛蓝） | `#6CB4E2`（癸水天青） |

---

## 安装与使用

> UI 主题必须放在**全局插件目录** `~/.gemini/config/plugins/` 下才能被加载。

### 方式一：`git clone`（推荐，便于后续更新）

**macOS / Linux：**
```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/<你的GitHub用户名>/<你的仓库名>.git ~/.gemini/config/plugins/ink-wash
```

**Windows (PowerShell)：**
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
git clone https://github.com/<你的GitHub用户名>/<你的仓库名>.git "$env:USERPROFILE\.gemini\config\plugins\ink-wash"
```

后续更新主题：
```bash
git -C ~/.gemini/config/plugins/ink-wash pull
```

### 方式二：手动下载 ZIP

1. 在仓库页面下载 ZIP 并解压。
2. 将整个文件夹（可重命名为 `ink-wash`）移入全局插件目录：
   - macOS / Linux：`~/.gemini/config/plugins/ink-wash`
   - Windows：`%USERPROFILE%\.gemini\config\plugins\ink-wash`

### 启用主题

1. 刷新或重启 Antigravity（在 **Customizations / Plugins** 页面确认 **淡墨烟雨 (Ink Wash)** 已启用）。
2. 在插件卡片的 **Themes** 中点击 **Apply**，或前往 **Settings > Appearance > Preset** 选择：
   - Light 模式：`淡墨烟雨 (Ink Wash)`
   - Dark 模式：`泼墨夜阑`
3. 随时可在 **Settings > Appearance > Preset** 中切换其他主题或恢复为 `Default`。

---

## 目录结构

```text
ink-wash/
├── plugin.json                # 插件清单
├── themes/
│   ├── ink-wash-light.json    # 浅色主题配色与壁纸配置
│   └── ink-wash-dark.json     # 暗色主题配色与壁纸配置
├── assets/
│   ├── logo.svg               # 插件徽标
│   ├── home-light.svg         # 浅色 Home 动态壁纸
│   ├── chat-light.svg         # 浅色 Chat 动态壁纸
│   ├── home-dark.svg          # 暗色 Home 动态壁纸
│   ├── chat-dark.svg          # 暗色 Chat 动态壁纸
│   ├── chat-column-light.svg  # 浅色阅读栏/输入框花藤草木装饰层
│   └── chat-column-dark.svg   # 暗色阅读栏/输入框花藤草木装饰层
├── previews/                  # README 静态预览图（不参与主题加载）
├── LICENSE                    # MIT 许可证
└── README.md
```

---

## 注意事项

- 请保持 `plugin.json`、`themes/` 和 `assets/` 的相对目录结构完整，不要只复制单个 `.json`。
- `plugin.json` 中的 `name`（`ink-wash`）为全局唯一标识；同一明暗模式下若存在重名 `label`，后加载的主题会替换前者。
- 本主题的 `assets/*.svg` 体积均远低于 `512 KiB` 上限，符合 Antigravity 安全 SVG 规范。

---

## License

[MIT](LICENSE)
