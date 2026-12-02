# Attractor Landscapes 中文翻译说明

- 原作：An Interactive Introduction to Attractor Landscapes，Nicky Case，2018
- 原文：https://ncase.me/attractors/
- 源码：https://github.com/ncase/attractors（CC0 1.0）
- 中文页：`zh.html`
- 英文页：`index.html`
- 翻译范围：标题、正文、模拟标签、署名；未翻译代码注释、README、支持者名单
- 修改：新增中英切换与中文署名页脚；其余结构保持上游
- 授权：原作 CC0 1.0；中文翻译同样以 CC0 1.0 贡献
- 验收：本地 `python3 -m http.server` 下 `zh.html`、5 个模拟 iframe（mode=0–4）与全部本地资源返回 200；桌面与 390px 截图检查通过
- 已知限制：移动端沿用上游 `viewport width=640` 整体缩放；改成 `device-width` 会裁掉固定宽度的模拟画布，需单独做响应式重排
- 待办：部署到 GitHub Pages / Cloudflare Pages
