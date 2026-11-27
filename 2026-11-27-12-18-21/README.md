# 感恩节快乐 💗 · 祝福 H5 页面

一个纯静态的感恩节祝福页：**开场是一份「感恩节小问卷」，答完两题后解锁惊喜** —— 冬季街景 + 彩色聊天气泡逐条弹出、逐字显现、向上滚动，配落雪、飘落贴纸、背景音乐和点击撒爱心。

无框架、无构建、无外部 CDN 依赖，双击 `index.html` 就能看，也可以直接托管到 GitHub Pages。

![预览](assets/bg.jpg)

---

## 目录结构

```
.
├── index.html      # 全部内容（HTML + CSS + JS）
├── assets/
│   ├── bg.jpg      # 背景插画
│   └── music.mp3   # 背景音乐
└── README.md
```

---

## 本地预览

直接双击 `index.html`。

如果要用本地服务器（推荐，行为与线上一致）：

```bash
# 方式一
python -m http.server 8000

# 方式二
npx serve .
```

然后打开 <http://localhost:8000>。

---

## 发布到 GitHub Pages

### 1. 新建仓库并推送

```bash
git init
git add .
git commit -m "feat: 感恩节祝福页"
git branch -M main
git remote add origin https://github.com/<你的用户名>/thanksgiving.git
git push -u origin main
```

### 2. 开启 Pages

仓库页 → **Settings** → 左侧 **Pages** → **Source** 选 `Deploy from a branch` → 分支选 `main`、目录选 `/ (root)` → **Save**。

等 1～2 分钟，访问：

```
https://<你的用户名>.github.io/thanksgiving/
```

> 手机端体验最好；在微信里打开，分享卡片会用 `og:` 标签生成缩略图。

### 3. 之后改内容再更新

```bash
git add .
git commit -m "update"
git push
```

---

## 怎么改成你自己的版本

### 换祝福语

打开 `index.html`，找到 `<script>` 里的 `CONFIG.lines`，**一行一句**，想加几句就加几行：

```js
const CONFIG = {
  title: '感恩节快乐',   // 气泡顶部标题
  interval: 720,        // 每条之间的基础间隔（毫秒）
  charDelay: 44,        // 每个字的显现速度（毫秒）
  lines: [
    '那年并肩逛冬',
    '风裹糖香',
    // ……
  ]
};
```

- 句子越短，节奏越轻快；长句会自动多停留一点时间。
- 气泡左右交替出现，改顺序不用管对齐，会自动排。

### 换配色

同一段脚本里的 `THEMES` 数组，6 套颜色循环使用：

```js
{ g1:'#ff7fbf', g2:'#ffd3e6', edge:'#ff5fa8', glow:'rgba(255,95,168,.45)' }
```

| 字段 | 作用 |
| --- | --- |
| `g1` | 气泡头部渐变起点（左，深） |
| `g2` | 气泡头部渐变终点（右，浅） |
| `edge` | 卡片描边色 |
| `glow` | 外发光色 |

### 换背景

替换 `assets/bg.jpg` 即可，建议 **9:16 竖图**、宽度 1000px 左右。想要更暗或更亮，调 `#stage .veil` 的渐变透明度。

### 换问卷题目

开场问卷在 `<body>` 里搜 `开场：感恩节小问卷`，结构就是两组单选：

```html
<div class="q" data-q="q1">
  <p class="q-title"><i>1</i>是否支持感恩节放假？</p>
  <div class="opts">
    <label class="opt">
      <input type="radio" name="q1" value="yes" />
      <span class="box"></span><span class="txt">支持</span>
    </label>
    <label class="opt">
      <input type="radio" name="q1" value="no" />
      <span class="box"></span><span class="txt">不支持</span>
    </label>
  </div>
</div>
```

- 改题目就改 `.q-title` 里的文字；改选项就改 `.txt`。
- 想加第三题：复制整个 `<div class="q" data-q="q3">…</div>`，把 `data-q`、`name` 都改成 `q3`；再在脚本里把 `answers` 和 `['q1','q2']` 各加一项即可。
- 计数 `0 / 2` 会自动跟着变，不用手动改。

### 换背景音乐

替换 `assets/music.mp3` 即可（**必须是真正的 MP3 格式**，扩展名改成 `.mp3` 但实际是 AAC 的文件在部分浏览器里放不出来）。

音量在 `index.html` 搜 `const TARGET = 0.50`，0～1 之间调。

### 关掉背景音乐

删掉 `begin()` 里的 `Music.start();`，右上角按钮也可以一起删（搜 `id="musicBtn"`）。

---

## 特性

- **零依赖**：不用 React / GSAP / 任何 CDN，断网也能跑（背景图、音乐都是本地文件）。
- **移动端优先**：处理了安全区、`100vh`、微信内滚动。
- **性能友好**：落雪用 canvas，气泡只做 `transform/opacity` 动画，切到后台自动暂停绘制。
- **可访问性**：支持 `prefers-reduced-motion`（关闭动效与落雪）。
- **自适应**：手机全屏铺满，电脑上气泡居中成竖排长卷。

## 小提示

- 上半部分的气泡会被渐隐遮罩吃掉，这是刻意的（模拟聊天记录往上滚）。
- 点屏幕任意位置会撒一把爱心；播完后点「再看一遍」可以重播。
- 两题都选完，确定按钮才会变成实心亮粉色并轻微弹一下；没选完点确定，缺的那题会抖一下。
- 浏览器的自动播放限制：音乐必须由用户点击（按「确定」）触发才能播放，这是正常的。

---

内容仅供展示与娱乐。
