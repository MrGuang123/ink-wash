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

> 以上为静态预览帧；实际使用中雨丝、轻柔涟漪、流雾、古松针枝、疏林、修竹、芦苇、孤舟灯火、锦鲤尾摆与远山飞燕/飞鹤均为持续柔和动画。

---

## 风格与特色

- **浅色 · 淡墨烟雨 (Ink Wash)**：宣纸暖白底（`#F5F2EB`）与温润笺色卡片（`#EFEAE0`），远山流雾淡墨晕染，松烟墨色雨纹、朱砂印章点缀。
- **暗色 · 泼墨夜阑**：深夜靛炭底（`#121418`）配月华背光与银青山雾，月下白鹤、银边竹影与双层流金水波纹，告别单调纯黑。
- **动静相生的水墨元素（松鹤烟林 · 曲水轻雨）**：
  - **松鹤延年与修竹**：右侧延伸苔石坡岸，鹤后斜探虬曲水墨古松（分层松针扇簇与迎客松枝，微风轻晃），与修竹、双鹤形成疏密有致的国画格局。
  - **左岸疏林与远山点林**：左侧延展林坡植高低错落的三株水墨乔木（松柏、疏枝点叶树与探水树），中景与近景山麓点缀成簇淡墨松杉与苔点，将水面自然收束为林间曲水溪湾。
  - **轻雨微澜**：稀疏斜雨与柔和同心涟漪（Home 5 处 / Chat 4 处），保留烟雨意境同时大幅降低视觉干扰。
  - **孤舟芦苇与游鱼**：树荫溪湾下乌篷孤舟（微脉动船头灯笼）与岸边芦苇，溪中双尾锦鲤舒缓游弋。
  - **远山飞鸟**：三层渐变山水与流雾、远山飞燕（Home 额外配有翱翔白鹤）。
- **低干扰与无障碍**：
  - 纯 SVG + CSS `@keyframes`（零 JS、零外部资源、零高开销模糊滤镜）。
  - 原生响应 `@media (prefers-reduced-motion: reduce)`，减弱动态模式下呈现平衡静止构图。
  - **高对比度传统国画配色代码高亮**：所有正文、链接、状态与语法 token 在全部背景/卡片表面均满足 WCAG AA（浅色最低 `4.67:1`，暗色最低 `4.82:1`）。

---

## 配色速览

| 角色 | 淡墨烟雨（Light） | 泼墨夜阑（Dark） |
| :--- | :--- | :--- |
| 背景 `background` | `#F5F2EB`（Aged Xuan Paper） | `#121418`（Deep Charcoal-Slate） |
| 卡片 / 输入框 `card` | `#EFEAE0`（Parchment） | `#181C24`（Moonlit Slate） |
| 正文 `foreground` | `#1E2022`（松烟墨） | `#EAE5D9`（骨白） |
| 主色 `primary` | `#A83226`（朱砂印红） | `#D8B56A`（泥金） |
| 字符串 `string` | `#2D5F3E`（苔绿） | `#95CAAE`（淡玉青） |
| 函数 `function` | `#1E4675`（靛青） | `#E6C77E`（浅金） |
| 关键字 `keyword` | `#A83226`（朱砂红） | `#E56B58`（温朱砂） |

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
│   └── chat-dark.svg          # 暗色 Chat 动态壁纸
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
