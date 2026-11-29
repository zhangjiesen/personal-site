# 張傑森 · 个人主页

一个纯 HTML / CSS / JS 的单页个人网站，无任何依赖。苹果风格的排版与质感，支持深浅色、手机端自适应、滚动入场动画。

**线上地址**：<https://zhangjiesen.github.io/personal-site/>

仓库：<https://github.com/zhangjiesen/personal-site>

## 怎么打开

直接双击 `index.html` 就能在浏览器里看。

如果想用本地服务器预览（推荐，体验和线上一致）：

```bash
cd /Users/jason/Documents/personal-site
python3 -m http.server 8123
```

然后打开 http://localhost:8123 。按 `Ctrl + C` 停止。

## 文件结构

```
personal-site/
├── index.html          页面本体（结构 + 样式 + 交互都在这一个文件里）
├── assets/
│   ├── avatar.jpg      头像原图（已压缩）
│   ├── favicon-64.png  浏览器标签页图标
│   └── apple-touch-icon.png
└── README.md
```

## 要改哪些地方

打开 `index.html`，搜索下面这些文字就能定位（都写好了中文注释）：

| 位置 | 现在的内容 | 怎么改 |
| --- | --- | --- |
| `<title>` | 張傑森 · Jason Chang | 浏览器标签页标题 |
| 首屏 `<h1>` | 你好，我是張傑森。 | 你的名字 |
| 首屏 `.lede` | 这是我的个人主页…… | 一句话自我介绍 |
| 首屏 `.hero-note` | 正在学习与做点小东西 | 当前状态，或删掉整行 |
| `#about` 三段 `<p>` | 含「（学校 / 公司 / 方向）」等占位 | 换成你的真实介绍 |
| `#about` 的 `<li>` | Python、SQL…… | 技能标签，4–8 个最好看 |
| `#now` 的 `<dd>` | 正在做 / 正在学 / 正在读 | 你的近况，可加可删 |
| `#work` 三张卡片 | 项目一 / 二 / 三 | 标题、描述、标签、`href` 链接 |
| `#contact` | hello@example.com | 邮箱（`href` 和 `data-email` 两处都要改） |
| `#contact` 的 `.socials` | GitHub / 微信 / 小红书 | 换链接，不需要的删掉整个 `<li>` |
| 页脚 | © 2026 張傑森 | 年份和署名 |

### 换头像

把新图片放进 `assets/`，然后改 `<img src="assets/你的图片.jpg">` 这一处即可。建议竖构图（约 4:5），这样卡片裁切最好看。

### 换主色

CSS 顶部的变量里改这两行：

```css
--accent: #ffd60a;                     /* 主色，现在是系统黄 */
--accent-soft: rgba(255, 214, 10, 0.38); /* 名字下方的高亮条 */
```

比如换成苹果蓝 `#0a84ff`，或绿色 `#30d158`。深色模式下的同名变量也要一起改（在 `html[data-theme="dark"]` 里）。

### 主题

默认跟随系统深浅色，右上角按钮可以手动切换，选择会记在浏览器里。想固定成浅色，把 `<head>` 里那段设置 `data-theme` 的脚本删掉即可。

## 已经做好的细节

- 响应式：手机、平板、桌面三档布局
- 滚动渐入动画，并且尊重系统「减少动态效果」设置
- 头像会轻微跟随鼠标倾斜（触摸设备自动关闭）
- 点击「复制邮箱」有提示
- 导航随滚动高亮当前小节
- 支持键盘操作和跳到正文的快捷链接

## 部署（GitHub Pages）

仓库已经初始化好，第一次发布：

1. 打开 GitHub Desktop → **File → Add Local Repository**，选择 `/Users/jason/Documents/personal-site`
2. 点右上角 **Publish repository**
   - Name：`personal-site`
   - 取消勾选 **Keep this code private**（免费账号的 Pages 需要公开仓库）
3. 发布后打开 <https://github.com/zhangjiesen/personal-site/settings/pages>
4. **Source** 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存
5. 等 1 分钟左右，访问 <https://zhangjiesen.github.io/personal-site/>

以后改了内容，在 GitHub Desktop 里填一句 Summary、点 **Commit to main**，再点 **Push origin**，网站会自动更新。

### 其他方式

- **Netlify / Vercel**：把文件夹拖进去即可，不用 Git
- **自己的服务器**：把文件传到任意静态目录

如果之后想加博客，再考虑换成 Astro 之类的框架，现在这版不用动。
