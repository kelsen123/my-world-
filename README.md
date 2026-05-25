# 应季水果生活科普小程序

一款面向普通用户的微信小程序，帮助用户了解各季节应季水果、营养科普与挑选技巧，并集成 **Coze（扣子）AI 水果助手**，提供智能问答与选购建议。

---

## 项目介绍

「应季水果」小程序以**季节 × 营养 × 实用**为核心，收录 12 种常见水果的详细资料，涵盖当季推荐、分类浏览、搜索查询、详情科普与本地收藏等功能。首页采用卡片式布局与骨架屏加载，视觉风格统一为清新绿色主题（`#4CAF50`），适合美食/生鲜类生活科普场景。

项目代码位于 `seasonal-fruits-prod/`，可直接用微信开发者工具导入运行；配套文档位于 `seasonal-fruits-prod/DOCUMENTATION/`，覆盖域名配置、缓存策略、审核清单与 Coze 对接说明。

---

## 功能说明

### 核心页面

| 页面 | 路径 | 功能 |
|------|------|------|
| 首页 | `pages/index/index` | 轮播 Banner、当季水果横向滚动、分类筛选、水果卡片列表、分页加载、回到顶部 |
| 搜索 | `pages/search/search` | 关键词搜索、搜索历史、热门推荐、结果列表跳转详情 |
| 详情 | `pages/detail/detail` | 水果详情、营养标签、挑选/储存/安全贴士、收藏 |
| 我的 | `pages/profile/profile` | 收藏统计、季节指南、营养科普、关于我们 |
| AI 助手 | `pages/ai-chat/ai-chat` | 通过 web-view 嵌入 Coze 聊天机器人 |

### 主要特性

- **应季推荐**：根据当前月份自动识别季节，展示当季水果
- **分类浏览**：支持「全部 / 春季 / 夏季 / 秋季 / 冬季」等分类切换
- **搜索体验**：本地数据检索，支持历史记录与热门关键词
- **详情科普**：每种水果包含描述、营养、热量、参考价格及实用贴士
- **收藏功能**：详情页可收藏，数据持久化至本地 Storage
- **AI 水果助手**：首页右下角浮动入口，对接 Coze Bot 智能问答
- **性能优化**：骨架屏首屏、分页加载（每页 6 条）、组件按需加载
- **自定义 TabBar**：符号图标 TabBar，无需额外 PNG 资源

### 公共组件

| 组件 | 说明 |
|------|------|
| `skeleton` | 列表/卡片骨架屏，优化首屏感知 |
| `empty-state` | 空数据状态展示 |

---

## 项目结构

```
微信小程序---水果应季产品/
├── README.md
├── push-to-github.ps1
├── seasonal-fruits-prod/
│   ├── app.js / app.json / app.wxss
│   ├── project.config.json
│   ├── custom-tab-bar/
│   ├── components/
│   ├── pages/
│   │   ├── index/
│   │   ├── search/
│   │   ├── detail/
│   │   ├── profile/
│   │   └── ai-chat/
│   ├── utils/
│   └── DOCUMENTATION/
├── 应季水果生活科普小程序开发需求文档（完整版）.docx
├── 设计文件 pixso.docx / pixso.pdf
└── Untitled--Figma.pdf
```

---

## 安装步骤

### 环境要求

| 工具 | 版本建议 |
|------|----------|
| 微信开发者工具 | 最新稳定版 |
| 微信小程序基础库 | >= 2.30.0 |
| Node.js（可选） | >= 16.x |
| Git（可选） | >= 2.40 |

### 1. 获取代码

```bash
git clone <你的仓库地址>
cd 微信小程序---水果应季产品
```

本地目录：`c:\Users\Sivan\Desktop\微信小程序---水果应季产品`

### 2. 导入微信开发者工具

1. 打开微信开发者工具
2. 选择 **导入项目**
3. 目录选择：`seasonal-fruits-prod`
4. 填入 AppID 或使用测试号

### 3. 配置 AppID

编辑 `seasonal-fruits-prod/project.config.json` 中的 `appid` 字段。

### 4. 配置 Coze AI

编辑 `seasonal-fruits-prod/utils/coze.js`，将 `YOUR_BOT_ID` 替换为真实 Bot ID。详见 `DOCUMENTATION/COZE_INTEGRATION.md`。

### 5. 配置网络环境

编辑 `seasonal-fruits-prod/utils/env.js`，上线前确认 `currentEnv: 'production'`。

---

## 使用方法

### 本地预览

1. 开发者工具点击 **编译**
2. 模拟器或真机预览
3. 开发阶段可勾选「不校验合法域名」

### 用户流程

- 首页浏览当季水果、切换分类、进入详情
- 搜索关键词或热门词
- 详情页查看营养贴士并收藏
- 我的页面查看收藏与科普指南
- 首页 AI 入口与 Coze Bot 对话

---

## 技术栈

| 类别 | 技术 |
|------|------|
| 前端框架 | 微信小程序原生（WXML + WXSS + JavaScript） |
| 样式方案 | CSS 变量、rpx 布局、自定义 TabBar |
| 数据层 | `utils/data.js` + wx.getStorageSync |
| 网络层 | `utils/request.js` + `utils/env.js` |
| AI 能力 | Coze 扣子（web-view H5 嵌入） |
| 性能 | 骨架屏、分页加载、lazyCodeLoading |
| 版本管理 | Git |
| 设计协作 | Figma / Pixso |

---

## 部署方式

### 微信公众平台

配置 request / upload / download 合法域名及业务域名 `bot.coze.cn`。完整清单见 `DOCUMENTATION/DOMAIN_LIST.md`。

### 上线前检查

- `env.js` 设为 production
- `coze.js` 配置真实 Bot ID
- 域名 HTTPS 与备案完成
- 功能与隐私协议检查通过

详见 `DOCUMENTATION/AUDIT_CHECKLIST.md`。

### 上传提审

开发者工具上传 -> 公众平台提交审核 -> 审核通过后发布。

### Git 备份

```powershell
cd "c:\Users\Sivan\Desktop\微信小程序---水果应季产品"
powershell -ExecutionPolicy Bypass -File .\push-to-github.ps1
```

---

## 相关文档

| 文档 | 路径 |
|------|------|
| 合法域名 | seasonal-fruits-prod/DOCUMENTATION/DOMAIN_LIST.md |
| 缓存策略 | seasonal-fruits-prod/DOCUMENTATION/CACHE_STRATEGY.md |
| 审核清单 | seasonal-fruits-prod/DOCUMENTATION/AUDIT_CHECKLIST.md |
| Coze 对接 | seasonal-fruits-prod/DOCUMENTATION/COZE_INTEGRATION.md |

---

## 常见问题

**AI 助手空白？** 检查 Bot ID 与业务域名 bot.coze.cn。

**域名报错？** 开发期可关闭校验，上线前必须配置合法域名。

**TabBar 不显示？** 确认 custom-tab-bar 目录完整且 app.json 启用 custom TabBar。

---

## 版本信息

| 项目 | 说明 |
|------|------|
| 文档版本 | v1.0.0 |
| 小程序名称 | 应季水果 |
| 最后更新 | 2026-05-25 |