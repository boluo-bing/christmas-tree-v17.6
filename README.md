# christmas-tree v17.6

一棵用 Canvas 粒子渲染的圣诞树：旋转变换、彩灯串、飘雪，以及用 WebAudio 实时合成的 Jingle Bells。

## 在线预览

部署在 GitHub Pages，直接用浏览器打开即可。

## 特点

- 单文件 `index.html`，零依赖、零外部资源，离线也能跑
- 约 2600 个粒子构成的体积感树体，螺旋彩灯与呼吸式闪烁
- 手势交互：单指拖动旋转、双指捏合缩放、双击许愿（星芒爆闪 + 飘雪加速）、长按彩蛋
- 桌面端用鼠标拖动 / 滚轮缩放 / 双击，同样生效
- 音乐按钮用 WebAudio 振荡器合成，不加载任何音频文件
- 自适应手机与桌面，支持 `prefers-reduced-motion`

## 本地运行

双击 `index.html` 即可，或用任意静态服务器：

```bash
python -m http.server 8000
```

## 结构

```
index.html   # 全部内容：样式、渲染逻辑、音乐合成
```