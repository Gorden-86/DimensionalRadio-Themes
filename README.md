# 次元电台样式包与主题包仓库

这是次元电台（DimensionalRadio）的独立样式包与主题包仓库。样式包是纯静态资源包，**不需要写代码、不含 DLL**，打成开放的 `.zip` 即可在主程序「设置 → 外观 → 样式包」中在线浏览安装，或通过「导入本地样式包」直接加载。

切换任意样式包或主题包时，主程序会自动：
- 应用整套界面配色与明暗标题栏；
- 铺开背景图并替换左侧导航自定义图标（如果包里提供了）；
- 向所有已加载的桌面挂件广播主题色盘（`GetThemePalette()`），开启「跟随程序主题」的频谱、媒体卡片、动态天气、性能监视器会同步换色。

---

## 一、样式包 vs 主题包（统一开放 `.zip`，自动识别）

所有包均使用开放的 `.zip` 格式（根目录内含 `theme.json`），方便社区自由制作与二次调整。主程序「设置 → 外观」会按包内实际内容自动归类并标注：

| 类型 | 包内内容 | 在「设置 → 外观」里的展示 |
|---|---|---|
| **样式包（纯配色）** | 只有 `theme.json`（仅配 `colors`） | 已安装后归入上方「配色方案」区，未安装时在「样式包」区标为 `在线样式包` |
| **主题包（完整主题）** | `theme.json` + 背景图（`background`）和/或导航图标（`icons`），可选 `preview` 缩略图 | 归入「样式包」大卡区，展示缩略图与 `主题包` / `在线主题包` 标签 |

---

## 二、ZIP 目录结构

把 `theme.json` 直接放在压缩包根目录（不要再多套一层同名文件夹）：

```text
my-theme.zip
├── theme.json          # 必填，清单与配色
├── bg.jpg              # 可选，主窗口背景图
├── preview.jpg         # 可选，外观页卡片缩略图（不填则自动用 bg.jpg）
└── icons/              # 可选，左侧导航自定义图标（建议 32×32 或 64×64 透明 PNG）
    ├── home.png
    ├── show.png
    ├── library.png
    ├── wallpaper.png
    ├── plugins.png
    └── settings.png
```

安全边界：所有相对路径必须落在样式包目录内，越界路径（如 `../`）会被直接拒绝。包内文件与图片需满足以下上限（导入解压与运行时加载都会校验）：

| 项目 | 上限 |
|---|---|
| 压缩包体积（`.zip`） | ≤ `50 MB` |
| 解压后总体积 | ≤ `80 MB` |
| 文件总数 | ≤ `64` 个 |
| `theme.json` | ≤ `256 KB` |
| 允许的图片格式 | 仅 `.png` / `.jpg` / `.jpeg` / `.webp`（校验真实文件头） |
| 背景图 / 预览图 | 单张 ≤ `20 MB`，宽和高均 ≤ `8192 px` |
| 导航图标 | 单张 ≤ `2 MB`，宽和高均 ≤ `1024 px` |

---

## 三、`theme.json` 字段说明

```json
{
  "name": "暮光樱粉",
  "version": "1.0.0",
  "author": "你的名字",
  "background": "bg.jpg",
  "preview": "preview.jpg",
  "icons": {
    "home": "icons/home.png",
    "show": "icons/show.png",
    "library": "icons/library.png",
    "wallpaper": "icons/wallpaper.png",
    "plugins": "icons/plugins.png",
    "settings": "icons/settings.png"
  },
  "colors": {
    "BgBrush": "#141118",
    "PanelBrush": "#1E1924",
    "PanelAltBrush": "#282230",
    "TextBrush": "#F5EFF7",
    "MutedBrush": "#A499AD",
    "AccentBrush": "#F48FB1",
    "AccentSoftBrush": "#2AF48FB1",
    "BorderBrush": "#352C40",
    "DangerBrush": "#E57373",
    "OkBrush": "#81C784",
    "HoverBrush": "#14FFFFFF",
    "TrackBrush": "#1FFFFFFF",
    "ScrollThumbBrush": "#41374D",
    "ScrollThumbHoverBrush": "#564966",
    "OnAccentBrush": "#180E14"
  }
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | 显示在「设置 → 外观」里的名称 |
| `version` | 推荐 | 语义化版本号（如 `1.0.0`），与 `themes.json` 保持一致以支持更新检测 |
| `author` | 否 | 作者名，留空显示「匿名」 |
| `colors` | 推荐 | 界面配色字典（见下表）。未声明的键自动沿用默认暗色值 |
| `background` | 否 | 主窗口背景图相对路径（JPG / PNG / WebP），铺满窗口并由主程序叠一层 `BgBrush` 柔暗层保证文字可读 |
| `preview` | 否 | 外观页缩略图相对路径；不填时自动回退使用 `background` |
| `icons` | 否 | 左侧导航栏自定义图标映射，只需填想替换的页面，未填的保持默认图标 |

---

## 四、15 个标准配色键（`colors`）

支持 `#RRGGBB` 或带透明度的 `#AARRGGBB`（WPF 标准十六进制格式）：

| 键名 | 用途 | 浅色主题注意事项 |
|---|---|---|
| `BgBrush` | 窗口主背景底色 | **决定明暗判定**：`R + G + B > 380` 时自动识别为浅色主题（同步浅色标题栏与桌面挂件浅色底板） |
| `PanelBrush` | 侧边栏、底栏与卡片底色 | 建议与 `BgBrush` 拉开轻微层次 |
| `PanelAltBrush` | 次级卡片、输入框与悬停抬升底色 | 比 `PanelBrush` 略深或略浅一阶 |
| `TextBrush` | 主正文与标题文字色 | 保证与 `BgBrush` / `PanelBrush` 对比度清晰 |
| `MutedBrush` | 辅助说明、副标题与次要图标色 | — |
| `AccentBrush` | 全局主强调色（选中胶囊、主按钮、进度条、桌面挂件主色） | — |
| `AccentSoftBrush` | 强调色淡底（导航选中底、标签徽章底），通常取 `AccentBrush` 加 `#26`~`#30` 透明度 | — |
| `OnAccentBrush` | 铺在 `AccentBrush` 上的文字/图标颜色（如主按钮、选中导航胶囊） | 亮色强调色配深字，深色强调色配白字 |
| `BorderBrush` | 卡片描边与分割线 | 浅色主题建议用低饱和淡灰 |
| `DangerBrush` | 删除、报错、冲突提示色 | — |
| `OkBrush` | 已安装圆点、成功状态色 | — |
| `HoverBrush` | 列表项与透明按钮悬停底色 | 暗色常用 `#14FFFFFF`，浅色常用 `#12000000` |
| `TrackBrush` | 进度条与滑块轨道底色 | 暗色常用 `#1FFFFFFF`，浅色常用 `#1A000000` |
| `ScrollThumbBrush` | 滚动条滑块默认色 | — |
| `ScrollThumbHoverBrush` | 滚动条滑块悬停色 | — |

---

## 五、左侧导航自定义图标键名（`icons`）

| 键名 | 对应页面 |
|---|---|
| `home` | 首页 |
| `show` | 演出 |
| `library` | 场景库 |
| `wallpaper` | 壁纸中心 |
| `plugins` | 扩展中心 |
| `settings` | 设置 |

建议规格：透明背景 PNG，尺寸 `32×32` 或 `64×64`（显示为 `16×16` DIP，高 DPI 下更清晰）。

---

## 六、本地预览与提交收录

### 本地测试
无需打包或重启，直接把解开后的文件夹放到本机样式包目录：

```text
%LocalAppData%\DimensionalRadio\themes\<你的样式包id>\theme.json
```

或把打包好的 `.zip` 在「设置 → 外观 → 样式包」中点击「导入本地样式包」。

### 提交到本仓库（`DimensionalRadio/DimensionalRadio-Themes`）
1. 把上述文件打成 `.zip`（确保 `theme.json` 在 zip 根目录）。
2. 计算 zip 的 SHA-256 与 MD5：
   ```powershell
   Get-FileHash my-theme.zip -Algorithm SHA256
   Get-FileHash my-theme.zip -Algorithm MD5
   ```
3. 在本仓库 `themes.json` 的 `themes` 数组中新增一条记录（提交 PR 后由维护者更新 `themes.json.sig` 签名）：
   ```json
   {
     "id": "my-theme",
     "name": "暮光樱粉",
     "description": "柔和樱粉暗色配色，附带定制背景图与导航图标。",
     "author": "你的名字",
     "version": "1.0.0",
     "isRichTheme": true,
     "colors": {
       "BgBrush": "#141118",
       "PanelBrush": "#1E1924",
       "AccentBrush": "#F48FB1",
       "TextBrush": "#F5EFF7"
     },
     "previewUrl": "https://raw.githubusercontent.com/DimensionalRadio/DimensionalRadio-Themes/main/themes/my-theme/preview.jpg",
     "homepage": "https://github.com/你的仓库",
     "downloadUrl": "https://raw.githubusercontent.com/DimensionalRadio/DimensionalRadio-Themes/main/packages/theme-my-theme.zip",
     "md5": "填32位小写MD5",
     "sha256": "填64位小写SHA-256",
     "size": 123456
   }
   ```
4. 现有纯配色范例可直接参考本仓库的 [`themes/teal/theme.json`](themes/teal/theme.json) 与 [`themes/violet/theme.json`](themes/violet/theme.json)。
