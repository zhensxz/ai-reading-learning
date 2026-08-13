# AI 伴读学习端前端项目 HANDOFF

> 项目路径：`X:\AI_Reading\Reading\ai-reading-learning`  
> 盘点日期：2026-07-31  
> 当前技术形态：uni-app x / Vue 3 / UTS / UVue  
> 当前工作分支：`feat/frontend-current`  
> 当前 HEAD：`67fc7ad 未添加真实后端结构的前端版本`

## 1. 文档目的

本文是当前前端项目的接手说明，依据当前工作区的真实代码、路由、配置、接口文档和 Git 状态整理。它用于帮助后续开发者：

- 理解当前已经实现的产品能力；
- 区分真实后端流程、前端模拟流程和历史遗留页面；
- 了解统一请求层、状态模型和本地缓存规则；
- 继续完成后端联调、真机回归和上线前整改；
- 避免误用旧页面、旧 Mock 数据或已经过时的设计文档。

本文描述的是“当前工作区”，不只描述当前 Git 提交。真实接口、全局学生上下文、主页面手势和聊天式答题等大量代码目前尚未提交。

## 2. 当前结论

项目已经从纯本地 Mock 原型演进为以真实学生端 v2 接口为主的学习端前端，当前主流程包括：

1. 手机号密码登录；
2. 启动时恢复会话和用户资料；
3. 查询、绑定、切换和解绑学生；
4. 查询任务列表和任务详情；
5. 服务端推进“下一题”；
6. 单选、多选、填空和简答的聊天式答题；
7. 持久化 `requestId` 并执行幂等重试；
8. 查询和轮询逐题评价；
9. 查询和轮询 AI 整体评价；
10. 展示整体评价报告；
11. 设置、验证二级密码并切换家长展示模式；
12. 微信小程序登录及手机号绑定接口流程。

以下能力尚未形成真实闭环：

- 注册页面仍是明确标识的前端模拟注册；
- 找回密码没有真实后端接口；
- 修改登录密码没有真实后端接口；
- 主动绑定微信身份没有真实后端接口；
- 成长统计和历史报告列表没有真实后端接口；
- 帮助与反馈提交仅生成本地模拟工单号；
- 学校、年级、班级名称未由学生端接口返回；
- 最新聊天式答题页尚未完成 HBuilderX 内的整包真机回归。

## 3. 技术栈与运行方式

### 3.1 技术栈

- 框架：uni-app x
- 页面：UVue，文件后缀 `.uvue`
- 业务语言：UTS，文件后缀 `.uts`
- Vue：Vue 3，入口使用 `createSSRApp`
- 网络：`uni.request`
- 本地状态：`uni.getStorageSync` / `uni.setStorageSync`
- 路由：`uni.navigateTo`、`uni.redirectTo`、`uni.reLaunch`、`uni.switchTab`
- 目标平台：
  - 首要目标为 iOS App；
  - 代码兼顾 Android App；
  - 微信快捷登录仅在微信小程序条件编译下显示。

项目是 HBuilderX 源码项目，不是标准 npm CLI 项目：

- 根目录没有 `package.json`；
- 没有 npm test、lint 或 build 脚本；
- `unpackage/` 是 HBuilderX 编译产物并已被 `.gitignore` 忽略；
- 本机已知 HBuilderX 路径为 `C:\Downs\HBuilder\HBuilder X`；
- 本机 HBuilderX 编译器版本为 4.87；
- 本地 `.hbuilderx/launch.json` 当前配置为 iOS 真机标准基座，但 `.hbuilderx/` 被 Git 忽略。

### 3.2 运行步骤

1. 使用 HBuilderX 打开仓库根目录；
2. 确认项目识别为 uni-app x；
3. 检查 `config/runtime.uts` 中的后端地址；
4. 确认手机可以访问联调服务器；
5. 停止旧 App 后重新运行，涉及 `pages.json`、UTS 或 UVue 路由变更时不要只依赖热刷新；
6. 选择“运行到 iOS App 基座”或 Android 真机；
7. 使用后端测试账号登录并完成学生绑定、任务、答题和评价闭环。

## 4. Git 与工作区状态

### 4.1 分支和远端

- 当前分支：`feat/frontend-current`
- 当前 HEAD：`67fc7ad`
- 远端跟踪：`origin/feat/frontend-current`
- 主分支：`main`
- 远端：`https://github.com/zhensxz/ai-reading-learning.git`

当前 HEAD 与远端功能分支一致，但工作区存在大量未提交修改和未跟踪文件。因此，远端分支不包含本文所述的全部最新实现。

### 4.2 当前未提交内容

已修改的主要文件包括：

- `App.uvue`
- `README.md`
- `config/runtime.uts`
- `pages.json`
- 登录、注册、绑定、学生、工作台、任务、成长、个人中心等页面
- `types/models.uts`
- `utils/navigation.uts`

当前未跟踪的主要新增内容包括：

- `api/answer-api.uts`
- `api/auth-api.uts`
- `api/http-client.uts`
- `api/mode-api.uts`
- `api/response-handler.uts`
- `api/student-api.uts`
- `api/task-api.uts`
- `services/`
- `types/api-models.uts`
- `types/errors.uts`
- `utils/debug-log.uts`
- `utils/tab-swipe.uts`
- `components/student-context-header/`
- `pages/tasks/answer-chat.uvue`
- `pages/tasks/answer-real.uvue`
- `pages/tasks/summary-real.uvue`
- `pages/tasks/report-real.uvue`
- 新接口说明和设计文档
- 本文 `doc/HANDOFF.md`

接手后应先完整检查 `git status` 和 `git diff`，不要使用 `git reset --hard`、`git checkout -- .` 等命令清理工作区。

## 5. 目录结构

```text
ai-reading-learning/
├─ api/                         真实接口请求、统一 HTTP 和历史 Mock
├─ components/                  通用状态、评分条、学生上下文顶部栏
├─ config/                      运行配置
├─ doc/                         接口说明、设计规划、指导文档和字体源文件
├─ pages/                       启动、认证、绑定、任务、成长和个人中心页面
├─ services/                    会话、学生状态、DTO 映射、答题幂等和模式服务
├─ static/                      App 图标和页面图片资源
├─ types/                       API DTO、页面模型和统一错误类型
├─ utils/                       调试日志、安全区、导航和主页面手势
├─ App.uvue                     App 生命周期、全局样式、Android/Harmony 退出行为
├─ main.uts                     Vue 应用入口
├─ manifest.json                应用和平台配置
├─ pages.json                   页面注册和底部导航
├─ README.md                    当前项目概览和联调提示
└─ uni.scss                     uni-app 主题变量
```

### 5.1 分层职责

```text
页面 pages/
    ↓ 只调用业务服务
业务服务 services/
    ↓ 负责 DTO 映射、缓存和业务流程
接口模块 api/*-api.uts
    ↓ 声明路径、方法和请求体
统一请求 api/http-client.uts
    ↓
统一响应 api/response-handler.uts
    ↓
后端 { code, msg, data, businessCode }
```

页面原则上不直接解析后端响应包，也不自行拼接 Authorization。

## 6. 运行配置

当前 `config/runtime.uts`：

| 配置 | 当前值 | 说明 |
| --- | --- | --- |
| `APP_NAME` | `AI伴读` | 应用名 |
| `APP_VERSION` | `1.0.0` | 前端展示版本 |
| `ENABLE_DEBUG_LOGS` | `true` | HBuilderX Console 输出调试流程 |
| `USE_MOCK_API` | `false` | 真实接口模式 |
| `API_BASE_URL` | `http://114.215.254.198:8080` | 当前公网联调地址 |
| `API_TIMEOUT_MS` | `20000` | 默认请求超时 20 秒 |
| `DEMO_PHONE` | `13800138000` | 历史 Mock 演示账号 |
| `DEMO_PASSWORD` | `123456` | 历史 Mock 演示密码 |
| `DEMO_BIND_CODES` | `READ2026`、`BOOK2026` | 历史 Mock 绑定码 |

重要说明：

- `USE_MOCK_API=false` 不表示所有页面都有真实接口；
- 登录、学生、任务、答题和评价主流程固定使用真实服务；
- Mock 开关只影响少量历史或暂未接入的页面；
- 当前 Base URL 是明文 HTTP，只适合无真实用户数据的开发联调；
- 正式环境必须改为 HTTPS，并建议拆分开发、测试、生产配置；
- 当前没有证书锁定、独立环境文件或运行时环境切换机制。

## 7. 应用路由与页面

### 7.1 底部一级页面

| 顺序 | 路径 | 名称 | 当前数据 |
| --- | --- | --- | --- |
| 0 | `pages/home/index` | 工作台 | 真实任务列表 |
| 1 | `pages/tasks/index` | 任务 | 真实任务列表 |
| 2 | `pages/growth/index` | 成长 | 真实模式显示“暂未开放” |
| 3 | `pages/profile/index` | 我的 | 本地会话资料和真实退出 |

### 7.2 当前注册页面

| 页面 | 当前用途 | 真实/模拟状态 |
| --- | --- | --- |
| `pages/launch/index` | 启动恢复会话 | 真实 |
| `pages/auth/login` | 手机号密码登录 | 真实 |
| `pages/auth/register` | 三步手机号注册 UI | 前端模拟 |
| `pages/auth/forgot-password` | 找回密码 UI | 真实模式不可用 |
| `pages/auth/wechat` | 微信小程序登录 | 真实接口，需微信环境 |
| `pages/auth/wechat/bind-phone` | 微信身份关联手机号 | 真实接口，受短信 mock 限制 |
| `pages/auth/wechat/conflict` | 账户冲突说明 | 遗留占位，含 mock ticket |
| `pages/binding/empty` | 无学生时的绑定入口 | 真实 |
| `pages/binding/add` | 扫码或手输绑定码 | 真实 |
| `pages/binding/confirm` | 绑定前预览确认 | Mock 遗留，真实流程不使用 |
| `pages/student/select` | 多学生选择 | 真实 |
| `pages/home/index` | 工作台 | 真实任务 |
| `pages/tasks/index` | 任务筛选列表 | 真实 |
| `pages/tasks/detail` | 任务详情与分流 | 真实 |
| `pages/tasks/answer-chat` | AI 聊天式答题 | 真实 |
| `pages/tasks/summary-real` | 整体评价轮询状态 | 真实 |
| `pages/tasks/report-real` | 整体评价报告 | 真实 |
| `pages/growth/index` | 成长页 | 真实模式暂无数据 |
| `pages/profile/index` | 个人中心 | 混合 |
| `pages/profile/students` | 学生绑定管理 | 真实 |
| `pages/profile/mode` | 学生/家长模式 | 真实二级密码验证 |
| `pages/profile/security` | 账号和二级密码 | 仅二级密码设置是真实 |
| `pages/legal/user-agreement` | 用户协议 | 静态前端文案 |
| `pages/legal/privacy-policy` | 隐私政策 | 静态前端文案 |
| `pages/help/ai-evaluation` | AI 评价说明 | 静态前端文案 |
| `pages/help/feedback` | FAQ 和反馈表单 | 本地模拟提交 |
| `pages/about/index` | 产品和版本信息 | 静态页面 |

### 7.3 未注册的历史页面

以下文件存在，但未注册在 `pages.json`，当前主流程不会进入：

- `pages/index/index.uvue`
- `pages/tasks/answer.uvue`：旧 Mock 卡片式答题页；
- `pages/tasks/answer-real.uvue`：上一版真实接口卡片式答题页；
- `pages/tasks/report.uvue`：旧 Mock 报告页；
- `pages/tasks/summary-pending.uvue`：旧 Mock 总结等待页。

不要从这些旧文件判断当前产品行为。当前答题入口统一指向：

```text
/pages/tasks/answer-chat?taskId={taskId}
```

## 8. 核心业务流程

### 8.1 启动恢复

```text
App 启动
→ pages/launch/index
→ 本地没有 reading_access_token
    → 清理会话并 reLaunch 登录页
→ 本地有 Token
    → GET /reading/learner/profile（8 秒超时）
    → 刷新用户资料和学生绑定缓存
    → 0 名学生：绑定空状态页
    → 1 名学生：自动选择并进入工作台
    → 多名学生：
        → 原当前学生仍有效：进入工作台
        → 原当前学生无效：进入学生选择页
```

启动恢复不会按本地初始 `expiresIn` 强制退出。后端 Token 可能滑动续期，客户端以受保护接口返回 HTTP 401 或 `READING_AUTHENTICATION_REQUIRED` 为准。

网络或超时且本地 Token 仍存在时，启动页显示错误和重试按钮，不会把普通网络故障误判为登录失效。

### 8.2 手机号登录

登录页校验：

- 手机号匹配 `^1[3-9]\d{9}$`；
- 密码非空且不超过 128 位；
- 必须勾选用户协议和隐私政策。

登录成功后：

1. 保存 Token、用户 ID、脱敏手机号、昵称、头像；
2. 保存登录响应中的学生绑定快照；
3. 按学生数量分流：
   - 0：`pages/binding/empty`
   - 1：工作台
   - 多个：学生选择页

真实联调预置账号：

| 项目 | 值 |
| --- | --- |
| 手机号 | `13856628888` |
| 密码 | `Reading123` |
| 用户 ID | `105` |
| 初始学生绑定 | 无 |

该账号没有固定“学生模拟绑定码”。真实绑定码必须由教师端为真实学生生成，默认 24 小时有效且只能成功使用一次。

### 8.3 注册

后端已经定义：

- `POST /reading/auth/sms/register`
- `POST /reading/auth/register`

对应 API 和 service 已实现，但当前页面故意没有调用真实注册：

- 开发环境短信供应商是 `mock`；
- 验证码不会发送到真实手机；
- 验证码也不会通过接口或日志返回；
- 外部设备无法完成真实短信注册闭环。

当前注册页面：

- 模拟验证码固定为 `123456`；
- 只验证前端三步流程；
- 不创建后端账号；
- 完成后把手机号带回登录页；
- 使用该模拟注册手机号登录真实后端会失败，除非后端原本已经存在该账号。

短信供应商可实际送达后，应把注册页切换到 `sendRegistrationCode` 和 `registerPhoneAccount`。

### 8.4 微信登录

微信登录按钮只在 `MP-WEIXIN` 条件编译下显示：

```text
uni.login(provider='weixin')
→ POST /reading/auth/wechat/login
→ AUTHENTICATED：保存会话并按学生数量分流
→ PHONE_BIND_REQUIRED：进入 bind-phone
```

手机号绑定支持：

- 已有手机号账户：短信验证后关联；
- 尚未注册：短信验证并设置登录密码。

当前限制：

- `manifest.json` 中微信小程序 AppID 为空；
- 必须配置为与后端 `READING_WECHAT_APP_ID` 一致的学生端小程序 AppID；
- 当前短信 mock 环境无法向真机发送验证码；
- `pages/auth/wechat/conflict` 仍使用 `mock-wechat-ticket`，不能用于真实账户恢复。

### 8.5 学生绑定、切换和解绑

真实绑定页支持：

- `uni.scanCode` 扫码；
- 手动输入一次性绑定码；
- 提交前二次确认。

当前后端没有“绑定前预览学生”接口，因此真实流程直接使用绑定码，不进入 `pages/binding/confirm`。

绑定成功后重新拉取学生列表并选择新绑定学生。解绑后：

- 重新拉取学生列表；
- 若没有学生，进入绑定空状态页；
- 若当前学生已失效，选择列表中的第一个学生；
- 解绑不会删除学校侧学习数据；
- 重新绑定需要教师生成新码。

学生 API 只返回 `schoolId`、`classId`，不返回学校和班级名称。当前 UI 客观显示：

- `学校编号 {schoolId}`
- `班级编号 {classId}`
- 年级为空

不要用 Mock 学校名称替代真实数据。

### 8.6 工作台

工作台显示：

- 当前展示模式；
- 家长模式下的任务数量概览；
- 仅在有任务时显示“待完成任务”模块；
- 最近反馈入口。

`pendingTasks` 当前包含：

- `TODO`
- `IN_PROGRESS`
- `UPCOMING`

没有待完成任务时，该模块不渲染。

### 8.7 任务列表与详情

任务列表支持：

- 全部；
- 待开始；
- 待完成；
- 进行中；
- 评价中；
- 已完成；
- 已逾期。

任务状态映射：

| 后端状态 | 前端状态 |
| --- | --- |
| `NOT_STARTED` | `TODO` |
| `EXPIRED` | `OVERDUE` |
| `COMPLETED` 且整体评价为 `NOT_READY/PENDING/GENERATING` | `GENERATING` |
| 其他 | 原样保留 |

任务详情根据状态分流：

- `TODO` / `IN_PROGRESS`：进入聊天式答题页；
- `GENERATING`：进入整体评价状态页；
- `COMPLETED + summaryStatus=COMPLETED`：进入报告页；
- `COMPLETED` 但评价未完成：进入状态页；
- `OVERDUE`：提示任务已截止；
- `UPCOMING` / `WITHDRAWN`：按钮禁用。

家长模式不允许答题，会引导切换回学生模式。

### 8.8 聊天式答题

当前真实答题页为 `pages/tasks/answer-chat.uvue`。

交互形式：

- AI 消息在左侧；
- 学生回答在右侧；
- 单选、多选的选项嵌入 AI 问题气泡；
- 填空、简答使用底部聊天输入框；
- 每题回答发送后显示 AI 评价气泡；
- 全部完成后在同一聊天流中显示最终总评价；
- 页面自动向底部滚动；
- 提交前弹窗确认，因为每道题只能成功提交一次。

支持题型：

| 后端题型 | UI 和提交格式 |
| --- | --- |
| `SINGLE_CHOICE` | 选择一个 option key，提交 `selectedOptionKeys` |
| `MULTIPLE_CHOICE` | 选择多个 option key，提交 `selectedOptionKeys` |
| `FILL_BLANK` | 底部文本输入，提交 `text` |
| `SHORT_ANSWER` | 底部文本输入，提交 `text` |

逐题评价颜色：

- 得分比例 `>= 0.8`：绿色；
- 得分比例 `>= 0.6` 且 `< 0.8`：黄色；
- 得分比例 `< 0.6`：红色；
- 尚未评价或评价失败：中性灰绿色。

逐题评价展示：

- 得分和题目总分；
- AI 评价；
- 后端返回的题型对应评分维度；
- 题目解析；
- 后续建议；
- 正确选项。

维度名称和满分直接使用后端返回的 `name/maxScore`，不再由前端写死。新任务可展示填空题 `8/2`、解答题 `6/3/1`，历史任务仍按后端冻结的 rubric 展示。

答题历史说明：

- 当前页面会把已经完成的题目保存在 `conversationTurns` 内存中；
- 当前打开页面内可以连续回看；
- App 重启或重新进入页面后，后端没有“全部答题历史”接口，前端不能重建之前的完整聊天记录；
- 如产品要求跨会话完整回看，需要后端增加任务答案与评价列表接口，或设计可靠的本地持久化历史。

### 8.9 答题幂等和异常恢复

每道题提交前会生成 UUID 格式 `requestId`，并在请求前把以下内容保存到本地：

- 当前题快照；
- `requestId`；
- 答案类型；
- 选项 key；
- 文字答案。

处理规则：

```text
请求成功且后端返回任一 answerStatus
→ 说明答案已保存
→ 清除 pending request 和草稿

网络失败或超时
→ 保留原 requestId 和完全相同的答案
→ 用户使用“原编号确认”
→ 禁止生成新 requestId

READING_DATA_CONFLICT
→ 查询当前题评价

READING_OPERATION_NOT_ALLOWED
→ 查询当前题评价
→ 如果后端仍无评价记录，则刷新下一题和任务进度
```

本地 pending 记录包含用户 ID、学生 ID、任务 ID 和题目 ID，避免跨账号或跨学生串数据。

### 8.10 逐题评价状态

支持状态：

| 状态 | 前端行为 |
| --- | --- |
| `RECEIVED` | 答案已保存，继续轮询 |
| `EVALUATING` | 正在评价，继续轮询 |
| `EVALUATED` | 展示评分、解析、评价和建议 |
| `EVALUATION_FAILED` | 答案已保存、评价失败；不能重新答题，可继续下一题 |

轮询策略：

- 首次延迟 1 秒；
- 后续约每 2 秒一次；
- 共 10 次；
- 达到上限后停止自动轮询，允许手动重新查询；
- 页面隐藏或卸载时停止计时器；
- 页面恢复时根据状态重新开始。

评价失败不等于答案提交失败。学生端没有重新评价接口。

### 8.11 全部题目完成与整体评价

学生端没有单独交卷接口：

```text
最后一题答案成功保存
→ GET next-question 返回 completed=true
→ 后端自动完成任务
→ 前端开始查询 summary
```

整体评价状态：

- `NOT_READY`
- `PENDING`
- `GENERATING`
- `COMPLETED`
- `FAILED`

聊天页和独立状态页都支持整体评价轮询：

- 每 5 秒一次；
- 最多 10 次；
- 完成后展示或跳转报告；
- 失败或达到上限后允许手动重试；
- 已提交答案不会因为总评价失败而丢失。

当前聊天页的最终总分色阶和“总分/满分”文字使用：

```text
满分 = task.questionCount × 10
```

这是基于当前接口示例“每题 10 分”的实现假设。整体评价接口没有返回任务满分；如果后续支持不同题目分值，必须由后端返回任务满分，或由前端可靠持久化所有题目的 `totalScore` 后求和。

## 9. 统一请求和响应处理

### 9.1 请求层

`api/http-client.uts` 提供：

- `requestData<T>()`：成功响应必须有非空 `data`；
- `requestEmpty()`：允许成功响应没有 `data`；
- 自动拼接 Base URL；
- 默认注入 `Content-Type: application/json`；
- 受保护请求自动注入 `Authorization: Bearer {token}`；
- 默认 20 秒超时；
- 原生请求未回调时使用“超时 + 1 秒”看门狗；
- 请求序号、路径、状态码、业务码和耗时日志；
- 401 自动清理会话并跳转登录。

`GET /reading/learner/profile` 单独使用 8 秒超时，避免启动页在弱网下停留过久。

### 9.2 统一响应格式

后端响应：

```json
{
  "code": 0,
  "msg": "操作成功",
  "data": {},
  "businessCode": ""
}
```

成功必须满足：

- HTTP 状态为 2xx；
- `code` 字段存在；
- `code === 0`；
- 对 `requestData<T>`，`data` 不能为空。

页面只会获得 DTO 数据或 `ReadingApiError`，不会直接处理响应包。

### 9.3 错误类型

`ReadingApiError.kind`：

- `AUTH`
- `HTTP`
- `BUSINESS`
- `NETWORK`
- `TIMEOUT`
- `PROTOCOL`

错误同时携带：

- `businessCode`
- `httpStatus`
- `retryable`
- `action`

### 9.4 业务码恢复动作

| 业务码 | action | 当前含义 |
| --- | --- | --- |
| `READING_PARAMETER_INVALID` | `CORRECT_INPUT` | 修正输入 |
| `READING_DATA_NOT_FOUND` | `REFRESH_DATA` | 刷新列表或上下文 |
| `READING_DATA_CONFLICT` | `QUERY_CURRENT_RESULT` | 查询已保存结果 |
| `READING_AUTHENTICATION_REQUIRED` | `LOGIN` | 清会话并登录 |
| `READING_ACCESS_DENIED` | `SELECT_STUDENT` | 重新选择学生 |
| `READING_OPERATION_NOT_ALLOWED` | `REFRESH_CONTEXT` | 刷新任务/题目，或引导设置二级密码 |
| `READING_RATE_LIMITED` | `RETRY_LATER` | 稍后重试 |
| `READING_VERIFICATION_FAILED` | `CORRECT_CREDENTIALS` | 修正手机号、密码或验证码 |
| `READING_AI_CONFIGURATION_INVALID` | `QUERY_CURRENT_RESULT` | 保留答案并查询已保存结果 |
| `READING_AI_RETRY_LATER` | `QUERY_CURRENT_RESULT` | 保留答案并稍后查询评价 |
| `READING_EXTERNAL_SERVICE_UNAVAILABLE` | `QUERY_CURRENT_RESULT` | 避免把评价服务异常误当成重新交卷入口 |

只有受保护接口的鉴权失败触发全局登录跳转。公开登录接口失败不会重启登录页。

## 10. 当前真实接口清单

### 10.1 认证

| 方法 | 路径 | 前端用途 |
| --- | --- | --- |
| POST | `/reading/auth/login` | 手机号密码登录 |
| POST | `/reading/auth/sms/register` | 发送注册验证码，页面暂未使用 |
| POST | `/reading/auth/register` | 注册账号，页面暂未使用 |
| GET | `/reading/learner/session` | 会话校验函数已实现，当前启动页未使用 |
| GET | `/reading/learner/profile` | 启动恢复用户和学生绑定 |
| POST | `/reading/learner/logout` | 撤销 Token 并退出 |
| POST | `/reading/auth/wechat/login` | 微信小程序登录 |
| POST | `/reading/auth/sms/wechat-bind` | 微信绑定手机号验证码 |
| POST | `/reading/auth/wechat/bind-phone` | 微信身份关联或创建手机号账户 |

### 10.2 学生

| 方法 | 路径 | 前端用途 |
| --- | --- | --- |
| GET | `/reading/learner/students` | 查询已绑定学生 |
| POST | `/reading/learner/student-bindings` | 使用一次性绑定码 |
| DELETE | `/reading/learner/student-bindings/{studentId}` | 解除学生绑定 |

### 10.3 任务与答题

| 方法 | 路径 | 前端用途 |
| --- | --- | --- |
| GET | `/reading/learner/students/{studentId}/tasks` | 任务列表 |
| GET | `/reading/learner/students/{studentId}/tasks/{taskId}` | 任务详情 |
| GET | `/reading/learner/students/{studentId}/tasks/{taskId}/next-question` | 获取下一题 |
| POST | `/reading/learner/students/{studentId}/tasks/{taskId}/questions/{taskQuestionId}/answer` | 提交答案 |
| GET | `/reading/learner/students/{studentId}/tasks/{taskId}/questions/{taskQuestionId}/evaluation` | 查询逐题评价 |
| GET | `/reading/learner/students/{studentId}/tasks/{taskId}/summary` | 查询整体评价 |

### 10.4 家长展示模式

| 方法 | 路径 | 前端用途 |
| --- | --- | --- |
| PUT | `/reading/learner/mode/password` | 设置或重置二级密码 |
| POST | `/reading/learner/mode/verify` | 验证二级密码 |

二级密码验证只决定客户端展示模式，不产生额外权限或新 Token。

## 11. DTO 和页面模型

### 11.1 API DTO

`types/api-models.uts` 包含：

- `ApiResponse<T>`
- `RegisterResponse`
- `ReadingUserResponse`
- `StudentResponse`
- `StudentBindingResponse`
- `LoginResponse`
- `SessionResponse`
- `WechatLoginResponse`
- `LearnerProfileResponse`
- `ModeVerificationResponse`
- `TaskResponse`
- `QuestionResponse`
- `NextQuestionResponse`
- `AnswerEvaluationResponse`
- `TaskSummaryResponse`

### 11.2 当前页面模型

`types/models.uts` 同时保留两组模型：

1. 当前真实接口使用：
   - `Student`
   - `TaskItem`
   - `ReadingQuestion`
   - `ReadingAnswerEvaluation`
   - `ReadingTaskSummary`
2. 历史 Mock 页面使用：
   - `Question`
   - `AnswerRecord`
   - `Report`
   - `FeedbackTicket`
   - `GrowthSummary`

真实接口映射集中在 `services/reading-service.uts`。

### 11.3 当前映射限制

- 学生名称、学号、学校 ID、班级 ID来自真实接口；
- 学校和班级名称不可用；
- `TaskItem.teacher` 固定为空；
- `TaskItem.totalScore` 固定为 0；
- 任务描述允许后端返回 `null`，前端归一化为空字符串；
- 评价维度最大分值由前端硬编码；
- DTO 数组字段当前按后端契约假设为非空数组。

## 12. 本地存储

### 12.1 会话和用户

| Key | 内容 | 清理时机 |
| --- | --- | --- |
| `reading_access_token` | Bearer Token | 退出或鉴权失效 |
| `reading_token_expires_at` | 初始过期时间 | 退出或鉴权失效；不用于强制退出 |
| `reading_user_id` | 用户 ID | 退出或鉴权失效 |
| `reading_phone_mask` | 脱敏手机号 | 退出或鉴权失效 |
| `reading_display_name` | 昵称 | 退出或鉴权失效 |
| `reading_avatar` | 头像地址 | 退出或鉴权失效 |
| `reading_current_student_id` | 当前学生 ID | 解绑、缓存失效、退出 |
| `reading_students_cache` | 学生列表 JSON | 刷新、退出 |
| `air_display_mode` | `student` / `parent` | 退出时恢复 |

密码、验证码和 Token 内容不会打印到日志。登录密码和验证码不会保存到普通本地存储。

### 12.2 草稿和 pending 请求

```text
reading_draft:{userId}:{studentId}:{taskId}:{questionId}
reading_answer_request:{userId}:{studentId}:{taskId}:{questionId}
reading_active_answer_request:{userId}:{studentId}:{taskId}
```

退出登录时会清理用户和会话，但不会批量删除答题草稿和 pending 请求。它们通过用户 ID 隔离，同一用户重新登录后仍可恢复。

这有两个后续需要确认的产品/安全决策：

- 是否允许退出后继续保留学生答案；
- 是否应为草稿和 pending 设置有效期或提供“清除本机学习数据”功能。

### 12.3 历史 Mock Key

`api/mock-backend.uts` 仍包含：

- `air_token`
- `air_phone`
- `air_current_student`
- `air_pending_bind`
- `secondary_password`
- `wechat_bound`
- 旧任务、答案、草稿和报告缓存

真实主流程不应依赖这些 Key，`air_display_mode` 是当前唯一仍被真实展示模式复用的旧命名。

## 13. 顶部学生上下文和视觉系统

### 13.1 StudentContextHeader

`components/student-context-header/student-context-header.uvue` 负责：

- 适配状态栏高度；
- 左侧显示当前学校；
- 右侧显示当前学生；
- 二级页面显示返回按钮；
- 工作台显示三点菜单；
- 三点菜单提供“切换学生”和“绑定其他学生”；
- 使用固定定位和 `z-index` 避免被页面内容遮挡；
- 打开菜单时阻断顶部区域触摸事件，避免触发主页面左右滑动。

当前层级：

- 顶部栏：`z-index: 900`
- 菜单遮罩：`z-index: 980`
- 菜单：`z-index: 1000`
- 聊天输入栏：`z-index: 720`

### 13.2 视觉风格

当前主视觉是低饱和自然绿色和纸张白：

- 深绿主色：`#1f5b45`
- 页面背景：`#f6faf5`
- 轻绿色模块：`#f0f6f1`
- 强调浅绿：`#9bcb70`
- 成功：绿色
- 警告：黄色
- 错误：红色

公共样式集中在 `App.uvue`，包括：

- 页面容器；
- 卡片和模块面板；
- 按钮、输入框和状态徽标；
- 固定底部操作区；
- 进度条；
- 一级页面过渡样式。

`uni.scss` 提供对应的 uni-app 主题变量。

## 14. 主页面左右滑动和返回手势

### 14.1 适用范围

只有四个底部一级页面支持左右滑动：

```text
工作台 ↔ 任务 ↔ 成长 ↔ 我的
```

二级页面不使用该 Tab 手势，保持原生页面栈和系统返回手势。

### 14.2 滑动判定

`TabSwipeController` 当前参数：

- 必须是单指；
- 起点距离屏幕左右边缘至少 24 px，保留手机系统边缘返回手势；
- 横向距离至少 `max(72px, 屏幕宽度 × 18%)`；
- 横向距离必须大于纵向距离的 1.6 倍；
- 整个手势不超过 1600 ms；
- 页面切换后 600 ms 内锁定，防止连续误触。

任务列表的纵向 `scroll-view` 把触摸事件继续交给 Tab 手势控制器，因此纵向滚动区域仍能识别低灵敏度横向切页。顶部横向筛选条主动停止事件传播，防止横向筛选和页面切换冲突。

### 14.3 动画

- 离场距离：`min(72px, 屏幕宽度 × 20%)`
- 离场等待：150 ms
- 新页面入场延迟：24 ms
- CSS 过渡：160 ms，`ease-out`
- 同时改变横向位移和透明度

### 14.4 系统返回

`switchTab` 没有原生页面栈，因此 `utils/tab-swipe.uts` 维护最近最多 20 条一级页面访问历史。

- 一级页面收到系统返回时，先返回上一个实际访问的 Tab；
- 有过渡动画；
- 没有 Tab 历史时返回 `null`，交给系统默认处理；
- Android/Harmony 最后一页使用 `App.uvue` 的“两秒内再按一次退出应用”；
- 二级页面继续使用原生 `navigateBack` 和手机系统返回手势。

聊天式答题页没有自定义 `touchstart/touchmove` 横向监听，不会吞掉系统边缘返回手势。

## 15. 调试日志

`utils/debug-log.uts` 在 `ENABLE_DEBUG_LOGS=true` 时输出：

```text
[AIReading][SCOPE] message
[AIReading][SCOPE][ERROR] message
```

当前主要 scope：

- `LAUNCH`
- `LOGIN`
- `SESSION`
- `STUDENT`
- `HTTP`
- `NAV`
- `BINDING`

日志会记录：

- 请求序号；
- HTTP 方法和路径；
- 是否需要鉴权；
- Token 是否存在，但不打印 Token；
- HTTP 状态码；
- 后端 `code` 和 `businessCode`；
- 请求耗时；
- 登录和启动恢复的流程状态；
- 手机号使用 `138****8888` 形式脱敏；
- 只记录 `passwordProvided=true/false`，不打印密码。

上线前应关闭或按构建环境控制 `ENABLE_DEBUG_LOGS`。

## 16. Mock、遗留代码和当前混合点

### 16.1 `api/mock-backend.uts`

该文件仍保留完整的旧本地演示数据，包括：

- 演示学生；
- 演示任务和题目；
- 本地判分；
- 本地报告；
- 本地成长统计；
- 二级密码；
- 微信绑定标记；
- 找回和修改密码。

它主要用于历史 UI 参考，不是与真实后端等价的契约 Mock。

### 16.2 当前仍使用 Mock 或旧模块的位置

- 注册：纯前端模拟；
- 找回密码：Mock 模式才可用；
- 成长统计：Mock 模式才显示；
- 修改登录密码：Mock 模式才可用；
- 主动绑定微信：Mock 模式才可用；
- 帮助与反馈：本地模拟工单；
- 工作台、任务详情、个人中心读取展示模式时仍从 `api/mock-backend.uts` 导入 `getDisplayMode`；
- 模式服务也操作相同的 `air_display_mode`，所以当前行为兼容，但依赖方向不理想。

建议后续把展示模式读取统一迁移到 `services/display-mode-service.uts`，再逐步隔离或删除旧 Mock。

## 17. 已知限制和风险

### 17.1 必须优先处理

1. **当前工作区尚未提交**  
   最新真实接口和聊天式答题只存在本地，必须审查后提交并推送。

2. **明文 HTTP**  
   手机号、密码、Token 和学生答案可能以明文经过网络。正式环境必须 HTTPS。

3. **最新页面未完成 IDE 整包真机回归**  
   聊天答题通过了静态和双端模板检查，但仍要在 HBuilderX 内重新完整编译并真机验证。

4. **注册不创建真实账号**  
   模拟注册完成后不能直接登录真实后端。

5. **最终评分满分假设**  
   当前按每题 10 分计算，接口应补充任务满分。

### 17.2 数据契约限制

- 学校、年级和班级名称缺失；
- 任务发布教师缺失；
- 任务列表没有任务满分；
- 没有答题历史列表接口；
- 没有成长统计接口；
- 没有历史报告列表接口；
- 没有找回密码接口；
- 没有修改登录密码接口；
- 没有主动绑定微信身份接口；
- 没有学生端重新评价接口；
- 没有单独交卷接口，这是设计本身而不是缺陷。

### 17.3 页面和文案不一致

- `pages/help/ai-evaluation` 描述了“教师最终评价”和“AI 原始评价”，但当前学生端 v2 实现没有对应字段和页面切换；
- 静态用户协议和隐私政策是产品文案，不代表已经完成法律审核；
- 关于页“检查更新”只显示“当前已是最新版本”，没有真实版本检查；
- 微信冲突页包含 mock ticket；
- `pages/profile/security` 在真实模式下被个人中心隐藏，但模式页在未设置二级密码时可能引导进入该页；
- 真实模式下账号安全页只有二级密码设置是真实能力，修改登录密码和微信绑定会提示未提供。

### 17.4 状态映射风险

后端 `NOT_STARTED` 当前统一映射为 `TODO`，任务是否可以开始再由 `canContinue` 控制。因此：

- “待开始”和“待完成”的 UI 语义可能不完全准确；
- 任务筛选虽然有 `UPCOMING`，但真实接口映射通常不会产生该状态；
- 如后端已经明确区分开始时间，应调整映射和文案。

### 17.5 本地数据风险

- Token 使用普通同步存储，不是系统 Keychain/Keystore；
- 答题草稿和 pending 请求包含学生答案；
- 退出登录后草稿仍保留；
- 暂无本地数据有效期和清除入口；
- `requestId` 使用 `Math.random()` 生成 UUID 形式值，满足格式和一般幂等用途，但不是密码学安全随机数。

### 17.6 代码维护风险

- 真实和 Mock 模型仍共存在 `types/models.uts`；
- 旧页面仍在仓库中，部分还注册在路由；
- 没有自动化测试、lint 或 CI；
- 当前 HBuilderX 4.87 与 `uniapp-cli-vite` 插件内部版本存在日期差异，必须以 IDE 实际编译结果为准；
- 页面直接使用较多固定 px，需要继续做小屏、刘海屏、动态字体和键盘弹起测试。

## 18. 当前验证情况

### 18.1 已完成检查

针对最新聊天式答题页已经执行：

- Vue SFC 结构解析：通过；
- UTS 脚本解析：通过；
- Kotlin 模板代码生成：0 错误；
- Swift 模板代码生成：0 错误；
- Android UVue 样式检查：0 错误；
- iOS UVue 样式检查：0 错误；
- `git diff --check`：通过；
- 路由搜索：任务详情和公共导航均指向 `answer-chat`；
- 手势搜索：聊天页没有新增自定义横向触摸处理。

检查过程中修正了两个 uni-app x 双端不支持的样式：

- 百分比 `max-width`；
- `font-weight: 600`。

### 18.2 不能宣称已经完成的验证

尝试使用独立 HBuilderX CLI 构建源码项目时，在业务代码编译前失败：

```text
Rollup failed to resolve import "vue" from main.uts
```

原因是该源码项目依赖 HBuilderX IDE 启动时注入的内置模块解析环境。这个结果既不能证明业务代码编译失败，也不能证明完整 App 已编译通过。

因此当前客观结论是：

- 静态语法、模板代码生成和双端样式检查通过；
- HBuilderX IDE 内的完整 App 编译需要重新执行；
- iOS 和 Android 真机行为仍需回归；
- 系统返回、键盘、长文本、滚动和弱网恢复必须真机验证。

## 19. 建议的真机回归清单

### 19.1 登录和启动

- 无 Token 启动进入登录；
- 有效 Token 恢复账号和学生；
- 无效 Token 清理并回登录；
- profile 超时显示重试，不误清理有效本地会话；
- 后端不可达时页面不会永久卡在“检查登录状态”。

### 19.2 学生

- 无绑定账号进入绑定空状态；
- 手输绑定码；
- 扫码绑定及相机拒绝；
- 单学生自动进入工作台；
- 多学生选择；
- 切换学生后四个 Tab 数据更新；
- 解绑当前和非当前学生；
- 最后一个学生解绑后回绑定页；
- 学校编号和学生姓名在顶部不溢出。

### 19.3 任务和答题

- 任务筛选和下拉刷新；
- 任务列表纵向滚动期间仍能低灵敏度横向切 Tab；
- 家长模式不能答题；
- 单选；
- 多选；
- 填空；
- 简答和 10000 字上限；
- 提交确认；
- 提交时断网；
- 原 `requestId` 重试；
- App 被系统杀死后恢复 pending；
- `RECEIVED` / `EVALUATING` 轮询；
- `EVALUATED` 的绿、黄、红气泡；
- `EVALUATION_FAILED` 后继续下一题；
- 最后一题完成后在聊天中生成总评价；
- 总评价失败和手动重试；
- 完整报告。

### 19.4 手势和布局

- 四个 Tab 左右滑动；
- 24 px 边缘区域保留系统返回；
- 任务筛选横滑不切页；
- 顶部三点菜单不被遮挡；
- 菜单打开时不触发 Tab 滑动；
- 手机系统返回回到上一个实际访问 Tab；
- 二级页面系统返回有原生过渡；
- Android 最后一级页双击退出；
- iPhone 刘海和底部 Home Indicator；
- Android 不同状态栏和导航栏高度；
- 聊天输入框弹起键盘后不遮挡；
- 长题目、长答案、长评价和多维度评价滚动正常。

## 20. 推荐后续工作顺序

### P0：保护当前成果

1. 查看 `git status`；
2. 审查所有未提交差异；
3. 在 HBuilderX 中执行完整编译；
4. 修复编译错误；
5. 真机跑通登录、绑定、任务、答题、评价；
6. 按功能拆分提交；
7. 推送 `feat/frontend-current`。

### P1：完成真实闭环

1. 教师端创建真实学生；
2. 教师端生成一次性绑定码；
3. 绑定测试账号；
4. 教师端发布包含四种题型的任务；
5. 验证逐题评价和整体评价；
6. 记录后端实际返回字段和状态；
7. 修正状态映射和满分计算。

### P2：清理混合架构

1. 工作台、详情和个人中心统一使用 `display-mode-service`；
2. 把历史 Mock 类型从真实模型文件分离；
3. 将未注册旧页面移入明确的 legacy 目录或删除；
4. 取消真实模式下无意义的遗留注册页面；
5. 为真实/模拟能力增加明确的功能开关，而不是一个不完整的全局 `USE_MOCK_API`。

### P3：补齐契约

优先向后端提出：

1. 学校、年级和班级名称；
2. 任务满分；
3. 学生答题历史和逐题评价列表；
4. 成长统计；
5. 历史报告列表；
6. 找回密码；
7. 修改登录密码；
8. 主动绑定/解绑微信；
9. 可送达的短信供应商；
10. HTTPS 域名。

### P4：上线准备

1. 关闭生产调试日志；
2. 配置 HTTPS；
3. 配置正式小程序 AppID；
4. 补齐 App 图标和启动屏；
5. 审核用户协议、隐私政策和未成年人数据处理；
6. 评估 Token 的安全存储；
7. 增加本地数据清理和草稿保留策略；
8. 建立 CI、静态检查和最低限度的自动化回归；
9. 完成 iOS 与 Android 多尺寸真机测试。

## 21. 文档优先级

当前文档参考顺序建议：

1. `doc/HANDOFF.md`：当前工作区总览；
2. `doc/接口说明/3.学生端接口说明v2.md`：当前真实后端契约，是接口事实来源；
3. `doc/5.学生端统一接口请求与响应处理设计.md`：统一请求层设计；
4. `doc/4.工作台与全局导航交互修改规划.md`：工作台、顶部学生上下文和手势设计；
5. `README.md`：运行和联调概览；
6. `doc/2.前端项目与后端接口对接设计规划.md`：历史迁移规划，其中部分旧接口路径和后端状态已经过时；
7. `doc/指导文档/`：早期产品和页面规划，仅供背景参考。

如文档与当前代码冲突，应按以下顺序判断：

```text
最新正式接口说明
> 当前真实代码
> HANDOFF 的现状描述
> 旧设计规划
> 历史 Mock 页面
```

## 22. 静态资源

`static/` 包含：

- App/页面图标；
- 工作台、任务、成长、个人中心底部图标；
- 扫码、绑定、空状态等图片；
- 阿里妈妈东方大楷体安装说明和授权声明。

`doc/assets/fonts/` 保存：

- 阿里妈妈东方大楷体 OTF/TTF/WOFF/WOFF2；
- Source Han Serif SC 字体源文件。

这些字体源文件当前没有被运行时页面显式加载，`.uniignore` 也排除了 `static/` 下的字体和说明文本，避免进入运行包。

## 23. 接手者首日操作建议

```text
1. 不清理工作区
2. 阅读 HANDOFF 和正式接口说明
3. 在 HBuilderX 中停止旧运行实例
4. 重新运行 iOS 或 Android 真机
5. 先解决编译问题
6. 使用 13856628888 / Reading123 登录
7. 向教师端获取真实一次性绑定码
8. 跑通四种题型和评价
9. 检查 git diff
10. 分批提交并推送
```

完成以上步骤后，项目才算从“当前本地实现”进入“可由团队持续协作的远端基线”。
