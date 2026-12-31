# 议小豆桌面交互演示

## 2026-12-31 · 桌面镜像 v2026.12.31.1

发布目标为 `hotcatty/yixiaodou-home-preview` 的 `main` 分支，GitHub Pages 从仓库根目录发布。只更新静态演示，官网 `landing/`、产品分支和安装包均不变。

| 端 | 设计版本 | 访问入口 | 静态文件 |
| --- | --- | --- | --- |
| Mac | Front-Mac `967dd6c1` | [首页](https://hotcatty.github.io/yixiaodou-home-preview/) · [待办](https://hotcatty.github.io/yixiaodou-home-preview/?view=tasks) · [会中转写](https://hotcatty.github.io/yixiaodou-home-preview/?view=live) | `index.html`、`mac-7e7de2690e60.js`、`mac-cfe65365b1bb.css` |
| Web | Front `6566fa04` | [首页](https://hotcatty.github.io/yixiaodou-home-preview/front/) · [待办](https://hotcatty.github.io/yixiaodou-home-preview/front/?view=tasks) · [会中转写](https://hotcatty.github.io/yixiaodou-home-preview/front/?view=live) | `front/index.html`、`web-da67c85a9afd.js`、`web-4cac6ab2351b.css` |

### 页面和交互

- Mac 保留窗口控制、玻璃录音按钮、悬浮操作栏和无壁纸背景。Web 保留全窗布局和独立的选中样式。两个入口复用同一套虚拟场景和静态素材。
- 月历标记有会议的日期。点选日期联动下方会议和当日待办。最近会议保留名称、所属项目、会议时间三列，悬停可预览摘要，点击可进入纪要或项目。
- 首页展示优先待办。待办页支持看板、列表、筛选、编辑、完成和恢复。列表拖动可排序，看板跨列可改期并撤销，关联会议的待办随之更新。
- 点击开始录音后按脚本模拟多人发言，可暂停、继续、提问、结束并保存。实时句固定在转写面板底部，不带头像、时间或待确认身份。定稿后相同 ID 的发言带姓名、头像、时间进入上方历史，下一句继续留在底部。结束后可从最近会议、纪要和待办回看。
- 登录演示默认邮箱密码，支持切换手机号和操作记住我。输入框预填只读示例，登录仅返回虚拟账户。

### 运行与数据契约

1. 通过 HTTPS 或本地 HTTP 在同一站点提供两个 HTML 入口、对应的带哈希脚本和样式、根目录下的 `assets/`。Web 入口的相对基准是上级目录。保留 `.nojekyll`。脚本内含桌面 UI、编辑器和演示数据适配器。使用现代浏览器，桌面窗口至少 960 × 540，建议 1280 × 800 以上。手机浏览器按桌面宽度缩放。
2. 两端在原入口后追加相同查询参数。可用 `?view=tasks&layout=list&case=many`、`?view=minutes`、`?view=library`、`?view=chat`、`?view=login`。首页 `?case=empty` 仅清空待办，`?case=one` 保留一项，`?case=clean` 无历史会议，`?case=done` 全部已完成。直接打开 `?view=live` 从三条定稿和一条实时句开始。
3. 演示适配器通过 `YxdUIBridge.configure` 绑定操作，`setState` 提供 account、meetings、knowledge、meeting、workspace。项目通过 scope 关联文档，meeting.id 关联纪要和 actions。待办写入以 sourceMeetingId、actionId 和 revision 校验，日期使用 dueDate 或 dueAt，拖动同步 positions。会中以 meeting.partial 和 transcript 区分增量与定稿，结束时写入示例纪要与行动项。模拟提问返回预制文本。
4. 示例库按当地日期生成近 90 天记录、5 个项目，默认 15 项未完成、1 项已完成。数据保存在 sessionStorage，按端和场景隔离。刷新可保留已保存改动，进行中的模拟录音不跨刷新恢复。原链接追加 `reset=1` 可重置当前场景，次日重新打开会重建。无服务器写入，勿填写真实资料。
5. 当前版本不连接生产接口、真实身份系统、云端 AI 或麦克风，不提供真实跨设备同步、外部分享、文件上传、邮件或短信。CSP 限制网络连接与表单外发。产品接入须使用对应宿主提供的认证、录音、转写、资料与持久化能力。静态演示包不能作为生产客户端部署。

### 验收和回退

- 本地同一构建通过 Chrome、Playwright WebKit 双端交互检查，覆盖日历联动、会议摘要、项目与纪要跳转、首页勾选及恢复、空和多条待办、登录方式切换、实时句底边与转写面板底边对齐、定稿保留、暂停恢复、提问、结束保存和新增待办。测试过程中仅加载本站静态资源。Chrome 另测两端列表重排、跨列改期与撤销、新增待办和刷新保留。
- 发布核对项为远端 main 提交、Pages 构建提交、两个 HTML 的 design-version 及对应 JS、CSS 文件摘要。真机、原生宿主、真实账户自动登录和服务端联调不在演示验收范围内。
- 回退时在 main 上对本条对应的演示提交执行 `git revert` 后重新发布。前一版本为 `599ce684446a973dc2c31232f6cdb0c1921f830c`，旧版根入口依赖继续保留。不要覆盖后续官网提交。
