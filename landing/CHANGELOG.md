# 官网落地页更新日志

## 2026-12-30 手机会议卡片自动演示

仓库 `hotcatty/yixiaodou-home-preview`，远端分支 `main`（`refs/heads/main`）。版本为本条日志与 [landing/index.html](./index.html) 共同所在的提交，基线为 [2d36831](https://github.com/hotcatty/yixiaodou-home-preview/commit/2d36831c6c7ca9757af8e5665d250c6824c4d9bc)。交付范围为 GitHub Pages 的 [公开手机预览](https://hotcatty.github.io/yixiaodou-home-preview/landing/?lang=zh-CN#overview)。根首页、正式官网和客户端均未改动。

### 手机端变化

- 五张卡的标题移到卡片上方，各配一行简短说明。声波单独放在文字上方并收窄，随横滑进度变化。阶段标签、标题和说明同步切换，翻页按钮保留在卡片下方。
- 第一张保留环绕开场、滚动聚合和八项资料的点击预览。第二至第五张移除录音、建议选择和纪要页签等卡内操作，改为四段无声循环演示。用户通过左右滑动、点露边、阶段标签、翻页按钮或键盘决定何时换卡。
- [会前简报](https://hotcatty.github.io/yixiaodou-home-preview/landing/?lang=zh-CN#brief) 标出待讨论的负责人问题。[实时转录](https://hotcatty.github.io/yixiaodou-home-preview/landing/?lang=zh-CN#transcript) 分两位发言人展示波形和文字。[会中提醒](https://hotcatty.github.io/yixiaodou-home-preview/landing/?lang=zh-CN#assist) 提示追问发送时间。[会议纪要](https://hotcatty.github.io/yixiaodou-home-preview/landing/?lang=zh-CN#notes) 将任务对应到发言人。

### 代码入口和接入约定

- `makeJourney` 在手机分支通过 `phoneReels` 和 `phoneStory` 创建轮播。桌面分支继续使用原交互卡片与 `initCards`。两端共用 `bindMaterials` 绑定资料预览。手机断点沿用宽度不超过 759 像素，或宽度不超过 960、高度不超过 500 像素且主指针为粗指针的设备。
- `phoneCarousel` 继续管理滚动、选中状态和 `inert`。`initPhoneStory` 用 `IntersectionObserver` 观察四段演示。选中的演示可见比例达到 25% 时播放，每轮 6.4 秒，离开或换卡后停止。启用 `prefers-reduced-motion: reduce` 时直接呈现完整内容。重新进入桌面布局时断开观察器。
- `phoneGather.layout` 测量标题区和轮播高度，供锚点滚动边距使用，避免 WebKit 将较短卡片居中时退回开场。切换系统动态效果偏好时保持已落位内容的纵向位置。
- 文案使用现有 `phrases` 和 `localize`，支持 `en`、`zh-CN`、`ja`、`ko`。标题与说明通过 `aria-labelledby`、`aria-describedby` 关联到卡片。保留 `#overview`、`#brief`、`#transcript`、`#assist`、`#notes` 和 `?lang=` 约定。
- 使用现有图片、图标和 CSS 动画，无新增媒体文件、第三方依赖、接口、存储字段或跨端联调要求。会议内容为页面示例。沿用 `main` 根目录的 Pages 静态发布方式，保持 `landing/media/` 路径不变。

### 验证、待办与回退

- 提交前已在 Chrome、WebKit 各检查四种语言与七种视口组合，共 56 组。标题与描述分别完整显示一行。检查了窄屏和横屏布局、纪要插图间距、减少动态效果、离屏停止与返回、按阶段和键盘切换、跨断点重建。Chrome 模拟触摸验证了八项资料预览、聚合、五张卡双向横滑及反向滚动。
- 桌面 Chrome 在减少动态效果模式下对比 768、1280、1440 像素宽度，每档五处截图与基线像素一致。未使用实体手机，后续可在 iOS Safari 和 Android Chrome 上复核滑动手感。
- 发布核对时确认 GitHub Pages 构建提交与本版一致，再检查公开页面的五张卡、语言切换和文案位置。回退时在同一仓库的 `main` 上用 `git revert` 撤销本条日志所在提交，保留后续独立改动，复核页面及日志差异后重新发布预览。

## 2026-12-30 · 同频背景预览修订

仓库 `hotcatty/yixiaodou-home-preview`，远端分支 `main`（`refs/heads/main`）。本版包含 [d86fb69 的五站同频动效](https://github.com/hotcatty/yixiaodou-home-preview/commit/d86fb6971c01f662465ae78a9f65a2f88e347a72) 及本条日志同一提交中的手机加载修复。交互、接入方法和验证范围见下方完整记录。

- 从会议阶段锚点打开手机预览，慢加载时已开始的切换会被页面加载完成回调重置。现在优先保留用户的滑动、翻页和键盘选择，后续主动更改锚点仍可跳转。
- 入口为 [landing/index.html](./index.html) 的 `phoneCarousel` 和 `phoneGather.alignSlide`。轮播提供只读 `interacted` 状态，仅阻止迟到的 `load` 对齐。无新增外部接口和跨端依赖。
- 在 Chrome 和 WebKit 中延迟录音机图片加载，在第一张切第二张的过程中放行。已验证最后停在第二张。实机网络与触屏手感待验证。
- 只回退修复时，撤销本条日志对应的提交。若需回到同频背景接入之前，再回退 `d86fb69`，按下方流程重新发布预览。

## 2026-12-30 · 会议场景同频背景

- 交付目标为 GitHub Pages 预览。仓库 `hotcatty/yixiaodou-home-preview`，远端分支 `main`（`refs/heads/main`），本版对应本条日志和页面共同所在的提交。上一版为 [de35fda](https://github.com/hotcatty/yixiaodou-home-preview/commit/de35fda363e4fcf14fdfa600795519bcbabdfd08)。
- [从第一张开始](https://hotcatty.github.io/yixiaodou-home-preview/landing/?lang=zh-CN#overview) · [从第四张检查出画](https://hotcatty.github.io/yixiaodou-home-preview/landing/?lang=zh-CN#assist)
- 只更新 [landing/index.html](./index.html) 内的会议阶段演示。首屏挥手、导航 Logo、设备轮播样式和站点根页面沿用原版。此次不涉及客户端发版或生产域名切换。

### 视觉和交互

1. 会议资料、会前简报、实时转录、实时辅助、会议纪要共五站。五笔从右侧展开，依次向左传递，第四站完整收拢。
2. 第四站到第五站只改变整组的水平偏移。五笔形状、倾角、大小、纵坐标和 10% 不透明度不变。最后一笔移出左侧，细线保留，反向切换沿原路径完整返回。细线的不透明度系数为 0.196，按位置和强度调制。
3. 桌面滚动跨过切换点或点击章节时，卡片和背景一起过渡。相邻站用时 880 毫秒，停稳后背景停止绘制。标题和说明在就近卡片变化时原地切换。录音计时、暂停和卡片自身的演示保持独立。
4. 手机原生横滑按实际滚动距离同步，按钮和键盘采用相同的切换曲线。窄屏声波位于页签和卡片之间，手机版固定文案位于卡片下方。保留拖动、触控、左右按钮、章节跳转和录音控件。减少动态效果时直接到达目标状态。

### 代码入口和接入约定

- `storyTurns(paint)` 接收位置 0 至 4，按 `u²(3−2u)` 插值。连续操作从当前进度改向，跨站时间按距离调整。回调 `paint(pos, done)` 同步驱动前景和背景。
- `createStoryField(canvas)` 负责透明 Canvas 2D。布局变化先调用 `resize`，再调用 `draw(pos)`。内部 `field(ctx, pos / 4, view, true)` 使用归一化进度和叠卡模式。`score` 在进度 0.75 后固定几何，`exitDistance` 只做横向位移。每个进度可独立重绘，停留时不运行循环。
- 桌面入口 `initJourney`。保留原来的滚动阈值、回弹缓冲和数据卡片。手机入口 `initPhoneStory`、`phoneCarousel`。按相邻吸附点插值，用户触摸时可以接管按钮动画。设备轮播不传声波回调。
- 无新增接口、素材请求、依赖包或鉴权步骤。网页自带绘制逻辑，开发预览保留 `landing/media/` 相对路径即可。没有引入独立演示的静帧、播放器或自动播放事件。Web、Mac、移动客户端和硬件无需配套改动。

### 验证和后续

- Chrome 和 WebKit 的 1370 × 830 桌面、390 × 844 模拟手机均测试五站往返、文案位置、减少动态效果和停稳后的绘制次数。逐帧核对最后一段的五条曲线控制点和透明度。第五站最右侧控制点在桌面和手机上分别越过左边界约 17.8 和 7.7 CSS 像素，画布上仍有细线。
- Chrome 模拟触控往返后第四站背景像素一致。另测滚轮、切换中途反向、章节直达、键盘开始录音和暂停恢复。核对中英文录屏、平板及窄屏布局。
- 待验证项为 iOS 和 Android 实机触感与低性能设备帧率。录音和纪要使用原页面演示数据，无新增后端联调。

### 回退

在 `hotcatty/yixiaodou-home-preview` 的 `main` 上用 `git revert` 回退本条日志所在的提交，检查 `landing/index.html` 和日志差异后按预览发布流程推送。若已有后续更新，保留后续改动并解决冲突。重新核对预览的五站切换与两个方向的手机滑动。
