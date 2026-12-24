# 给 WYF 的圣诞树 🎄

[![在微信里打开这份圣诞礼物](https://img.shields.io/badge/微信里打开-给%20WYF%20的圣诞树-f0c87a?style=for-the-badge)](https://yangnwnf.github.io/wyf-christmas-tree/)

**线上地址（可直接发微信）：<https://yangnwnf.github.io/wyf-christmas-tree/>**

一棵只为你亮起的圣诞树。点开礼盒后，会看到一棵金色光环里的立体的粒子灯树，树身是 **WYF** 三个大字母；轻触树身会收集到一句悄悄话，拖动可以转树，最后还能拆开一封象牙色信纸写的信。

<img src="previews/mobile-tree-390.png" width="300" alt="390x844 手机上的 WYF 圣诞树"> <img src="previews/mobile-letter-390.png" width="300" alt="写给 WYF 的信">

## 在微信里打开

1. 把线上地址发给她（或者发给自己）：<https://yangnwnf.github.io/wyf-christmas-tree/>
2. 在微信里点开链接，点 **「拆开这份礼物」**。
3. 首次点击会同时开启页面里用 Web Audio 合成的八音盒音乐；右上角的喇叭可以随时静音。
4. 轻触树身：收集星光与一句祝福；左右拖动：让树转起来；点 **「拆开这封信」**：读信。
5. 信纸右上角的 ×、信纸外侧、`Esc` 都能合上信。

> 微信如果提示「非微信官方网页，继续访问」，点继续即可（这是托管在 GitHub Pages 上的静态网页）。
> 页面没有第三方请求、没有统计、没有追踪脚本；所有雪花、灯带、星星、音乐都是 `index.html` 自己生成的。

## 三种打开方式

| 方式 | 做法 |
| --- | --- |
| 最方便 | 发送上面的 HTTPS 链接，微信内点开 |
| 电脑本地 | 双击 `index.html`，用 Chrome / Edge / Safari 打开 |
| 手机离线 | 把 `index.html` 发到手机（文件传输助手即可），点文件后选择「用其他应用打开」→ 浏览器 |

页面断网也可以完整运行。上线后也只需要一个静态文件，不需要服务器。

## 想改成只属于你们的样子

所有内容都在 `index.html` 里，用记事本或任意文本编辑器就能改，改完保存、刷新。

| 想改什么 | 位置（`index.html` 行号） |
| --- | --- |
| 首字母缩写、6 句轻触树身后的悄悄话 | 约 462–465 行的 `CONFIG`：`initials: 'WYF'`、`wishes: [...]` |
| 信的称呼、正文与署名 | 441–449 行，`<div class="letter-body">` 里的 4 段文字 |
| 封面「有一棵小树 / 只为你亮起」等文案 | 约 406–430 行 |
| 浏览器标签标题 / 分享描述 | 8–11 行 |

如果把首字母换成别的，除了 `initials: 'WYF'`，记得用编辑器把标题、meta 和 `data-initials` 文案里的 `WYF` 一并替换；信封、落款等其余位置会自动跟着 `initials` 更新。

## 已经做过的检查

- 手机竖屏 390×844：礼盒封面、灯树、信纸全部完整，无横向溢出；信纸 699px 高正好一屏读完。
- 320×568 小屏：不溢出，按钮都在屏幕内（小屏会隐藏副标题和正文短句，保留主要文字）。
- 844×390 / 667×375 横屏：自动改成「左边树、右边祝福卡」的双栏，不会再压住树。
- 1200×900 桌面：大树居中、祝福卡在底部，无滚动条。
- 交互：拆礼物、音效开关、轻触星光与浮字、拖动旋转（不会误触）、开信、Esc 关信、点信纸外侧关信。
- 声音：在第一次点击按钮后由 Web Audio 合成，不依赖音频文件；微信/Safari 的自动播放限制也被正确避开。
- 支持 `prefers-reduced-motion`，对不能使用 Web Audio 的旧浏览器会隐藏喇叭按钮。

预览图：`previews/mobile-cover-390.png`、`previews/mobile-tree-390.png`、`previews/mobile-letter-390.png`、`previews/desktop-tree-1200.png`。

## 文件结构

```text
wyf-christmas-tree/
├── index.html          # 交付主体：单文件，约 74 KB，零依赖
├── previews/            # 手机与桌面预览截图
└── README.md
```

## 说明

- 线上页面托管在 GitHub Pages：<https://yangnwnf.github.io/wyf-christmas-tree/>；仓库是公开的静态仓库，如不想保留，可以在 GitHub 删除 `wyf-christmas-tree` 仓库。
- 文案是通用的温柔祝福。最动人的版本，还是换成你们自己的故事、称呼和想对她说的话。
