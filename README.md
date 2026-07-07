# 🛒 E-Commerce 电商平台

一个全栈电商平台，包含**买家端 App**、**卖家端 App** 和 **后台管理系统**。

---

## 📋 项目概述

| 模块 | 说明 | 技术栈 |
|------|------|--------|
| **买家端 (Buyer App)** | 商品浏览、搜索、购物车、下单、支付、订单追踪、好物推荐分佣 | React Native / Flutter |
| **卖家端 (Seller App)** | 商品管理、订单处理、店铺运营、数据看板 | React Native / Flutter |
| **管理后台 (Admin Panel)** | 用户管理、商品审核、订单管理、系统配置、数据分析 | React + Ant Design |
| **后端服务 (Backend API)** | RESTful API、WebSocket 即时通讯、AI 自动客服、推荐分佣、数据库交互 | Node.js / Go + PostgreSQL + Redis + WebSocket |
| **AI 服务 (AI Service)** | 自动客服机器人、意图识别、智能回复 | Python / Node.js + LLM (大语言模型) |

---

## 🏗️ 系统架构

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   买家端 App     │  │   卖家端 App     │  │   管理后台 Web   │
│  (Buyer)        │  │  (Seller)       │  │  (Admin)        │
│  React Native   │  │  React Native   │  │  React + AntD   │
└───────┬─────────┘  └───────┬─────────┘  └───────┬─────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   API Gateway   │
                    │   (Nginx/Kong)  │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  Backend API    │
                    │  (Node.js/Go)   │
                    │  ┌────────────┐ │
                    │  │  用户服务   │ │
                    │  │  商品服务   │ │
                    │  │  订单服务   │ │
                    │  │  支付服务   │ │
                    │  │  消息服务   │ │
                    │  │  客服服务   │ │
                    │  │  审核服务   │ │
                    │  │  分佣服务   │ │
                    │  └────────────┘ │
                    └───┬───────┬─────┘
                        │       │
              ┌─────────▼┐  ┌──▼──────────┐  ┌──────────────┐
              │ PostgreSQL│  │   Redis     │  │  AI 客服服务  │
              │  (主库)    │  │  (缓存/队列) │  │  (LLM/WebSocket)│
              └───────────┘  └─────────────┘  └──────────────┘
```

---

## 🚀 功能模块

### 🧑‍💼 买家端 (Buyer App)

#### 用户模块
- [ ] 手机号/邮箱注册与登录
- [ ] 第三方登录（微信/Apple ID/Google）
- [ ] 个人资料管理
- [ ] 收货地址管理（多地址）
- [ ] 账户安全（修改密码、绑定手机）

#### 商品模块
- [ ] 首页推荐（轮播Banner、推荐商品）
- [ ] 商品分类浏览（多级分类）
- [ ] 商品搜索（关键词搜索、筛选排序）
- [ ] 商品详情（图片轮播、规格选择、评价查看）
- [ ] 商品收藏

#### 购物车
- [ ] 添加/删除/修改商品数量
- [ ] 商品勾选与全选
- [ ] 价格汇总计算
- [ ] 库存不足提示

#### 订单模块
- [ ] 订单创建（提交订单、选择地址、备注）
- [ ] 多种支付方式（微信支付/支付宝/银行卡）
- [ ] 订单列表（按状态筛选）
- [ ] 订单详情与物流追踪
- [ ] 确认收货
- [ ] 售后申请（退款/退货/换货）

#### 评价模块
- [ ] 商品评价（星级+文字+图片）
- [ ] 追评
- [ ] 评价查看

#### 💰 好物推荐（分佣）
- [ ] **推荐广场**：展示全平台买家推荐的商品信息流
- [ ] **发布推荐**：从已购买订单中选择商品，编写推荐文案+图片
- [ ] **推荐链接/海报**：生成专属推荐链接和分享海报
- [ ] **佣金展示**：商品详情页显示预估佣金比例
- [ ] **点击购买**：其他买家通过推荐链接下单购买
- [ ] **佣金到账**：被推荐商品成交后，推荐者自动获得佣金
- [ ] **我的推荐**：推荐历史、佣金收入明细
- [ ] **佣金提现**：满额后可提现至微信/支付宝/银行卡
- [ ] **排行榜**：推荐达人榜（周榜/月榜/总榜）

#### 买家卖家沟通
- [ ] 实时聊天（文字消息，WebSocket 推送）
- [ ] 图片/表情发送
- [ ] 聊天列表（按店铺/订单分组）
- [ ] 消息已读/未读状态
- [ ] 聊天记录搜索
- [ ] 发起咨询（从商品详情/订单详情进入）
- [ ] 快捷提问模板（商品咨询、物流、售后等）

#### 消息中心
- [ ] 系统通知
- [ ] 订单状态推送
- [ ] 促销活动推送

---

### 🏪 卖家端 (Seller App)

#### 店铺管理
- [ ] 店铺信息编辑（名称、Logo、简介）
- [ ] 店铺装修（Banner、分类展示）
- [ ] 营业状态设置

#### 商品管理
- [ ] 商品发布（基本信息、规格SKU、详情图文）
- [ ] 商品上下架
- [ ] 商品编辑与批量管理
- [ ] 库存管理
- [ ] 商品分类模板
- [ ] **推荐佣金设置**：为每个商品设置推荐佣金比例（百分比或固定金额）
- [ ] **佣金模板**：预设多档佣金模板，批量应用到商品

#### 订单管理
- [ ] 订单列表（待发货、已发货、已完成等）
- [ ] 发货处理（录入物流单号）
- [ ] 售后处理（退款审核、退货确认）
- [ ] 订单备注

#### 数据看板
- [ ] 今日订单数/销售额
- [ ] 近7天/30天销售趋势图
- [ ] 热销商品排行
- [ ] 访客统计

#### 推荐数据
- [ ] 推荐订单列表（通过推荐产生的订单）
- [ ] 佣金支出统计（已结算/待结算佣金）
- [ ] 推荐转化率分析
- [ ] 热门推荐商品排行
- [ ] Top 推荐达人

#### 客服沟通
- [ ] 买家咨询列表（实时接收买家消息）
- [ ] 聊天会话管理（标记已读、归档、转接）
- [ ] 快捷回复模板（预设常用回复语）
- [ ] 买家标签（新客/老客/高意向等）
- [ ] 会话评价（买家对客服评分）

#### 🤖 自动客服（需申请开通）
- [ ] **开通申请**：卖家提交自动客服开通申请
- [ ] **AI 自动回复**：常见问题自动应答（商品信息、物流、售后政策等）
- [ ] **知识库配置**：卖家自定义 FAQ 问答对
- [ ] **智能转人工**：AI 无法处理时自动转接人工客服
- [ ] **工作时间模式**：离线时自动启用 AI 客服
- [ ] **回复记录**：AI 回复历史与准确率统计
- [ ] **敏感词过滤**：自动拦截违规内容
- [ ] **服务状态开关**：随时切换自动/手动客服模式

#### 客户管理
- [ ] 客户列表
- [ ] 客户标签
- [ ] 消息推送

#### 营销工具
- [ ] 优惠券创建与管理
- [ ] 限时秒杀
- [ ] 满减/满赠活动

#### 财务模块
- [ ] 收入统计
- [ ] 提现申请
- [ ] 账单明细

---

### 🖥️ 管理后台 (Admin Panel)

#### 仪表盘
- [ ] 平台核心数据概览（用户数、订单数、GMV）
- [ ] 实时数据监控
- [ ] 图表可视化

#### 用户管理
- [ ] 买家用户列表与管理
- [ ] 卖家用户列表与管理
- [ ] 用户封禁/解封
- [ ] 用户详细信息查看

#### 商品管理
- [ ] 商品审核（上架审批）
- [ ] 违规商品下架
- [ ] 商品分类管理
- [ ] 商品品牌管理

#### 订单管理
- [ ] 全平台订单查询
- [ ] 异常订单处理
- [ ] 订单纠纷仲裁

#### 财务管理
- [ ] 交易流水查询
- [ ] 卖家结算管理
- [ ] 退款审核
- [ ] 平台收入统计

#### 推荐分佣管理
- [ ] 佣金比例审核（平台可设定佣金上限）
- [ ] 推荐订单查询（追踪推荐来源和分佣明细）
- [ ] 佣金结算管理（批量结算、手动调整）
- [ ] 佣金提现审核（买家提现申请处理）
- [ ] 推荐违规处理（虚假推荐、刷单检测）

#### 运营管理
- [ ] Banner/广告位管理
- [ ] 推送消息管理
- [ ] 平台活动管理
- [ ] 优惠券发放

#### 自动客服审核
- [ ] 商家自动客服开通申请列表
- [ ] 申请审核（审核商家资质、通过/驳回）
- [ ] 已开通商家列表与管理
- [ ] AI 客服使用量统计（按商家/按周期）
- [ ] 自动客服质量监控（转人工率、用户满意度）
- [ ] 全局敏感词库管理
- [ ] AI 客服功能配置（开通条件、费用策略）

#### 系统设置
- [ ] 角色权限管理（RBAC）
- [ ] 管理员账号管理
- [ ] 系统配置（支付配置、物流配置等）
- [ ] 操作日志审计

---

## 🛠️ 技术选型

### 前端

| 层级 | 技术 | 说明 |
|------|------|------|
| 移动端框架 | React Native / Expo | 跨平台 iOS + Android |
| 状态管理 | Zustand / Redux Toolkit | 轻量级状态管理 |
| 路由 | React Navigation | 移动端导航 |
| UI 组件 | 自定义组件库 | 电商风格设计 |
| 网络请求 | Axios + React Query | 请求管理与缓存 |
| 即时通讯 | WebSocket (Socket.IO) | 买家卖家实时聊天 |
| 推送通知 | Firebase Cloud Messaging / APNs | 消息推送 |

| 层级 | 技术 | 说明 |
|------|------|------|
| Web 框架 | React 18 + TypeScript | 管理后台 SPA |
| UI 库 | Ant Design 5 | 企业级组件库 |
| 构建工具 | Vite | 快速开发构建 |
| 状态管理 | Zustand | 简洁高效 |
| 图表 | ECharts / Recharts | 数据可视化 |
| 路由 | React Router v6 | 前端路由 |

### 后端

| 层级 | 技术 | 说明 |
|------|------|------|
| 语言 | Node.js + TypeScript / Go | 高性能后端 |
| 框架 | Express / Nest.js / Gin | RESTful API |
| 数据库 | PostgreSQL | 关系型主库 |
| 缓存 | Redis | 会话/热点数据缓存 |
| 消息队列 | Redis Streams / RabbitMQ | 异步任务处理 |
| 对象存储 | MinIO / 阿里云OSS | 图片/文件存储 |
| 搜索 | Elasticsearch | 商品全文搜索 |
| 日志 | Winston / Zap | 结构化日志 |
| 即时通讯 | Socket.IO / WebSocket | 实时聊天服务 |
| AI 大模型 | OpenAI API / 本地 LLM | 自动客服意图识别与回复 |
| 向量数据库 | Milvus / pgvector | 知识库语义检索 |

### 基础设施

| 层级 | 技术 | 说明 |
|------|------|------|
| 容器化 | Docker + Compose | 本地开发环境 |
| 反向代理 | Nginx | API网关 + 静态资源 |
| CI/CD | GitHub Actions | 自动化构建部署 |
| 监控 | Prometheus + Grafana | 服务监控告警 |

---

## 📁 项目目录结构

```
e-commerce/
├── apps/
│   ├── buyer-app/          # 买家端 React Native App
│   │   ├── src/
│   │   │   ├── screens/    # 页面
│   │   │   ├── components/ # 组件
│   │   │   ├── store/      # 状态管理
│   │   │   ├── hooks/      # 自定义Hooks
│   │   │   ├── services/   # API调用
│   │   │   ├── utils/      # 工具函数
│   │   │   └── assets/     # 静态资源
│   │   └── app.json
│   │
│   ├── seller-app/         # 卖家端 React Native App
│   │   └── src/
│   │
│   └── admin-panel/        # 管理后台 Web App
│       └── src/
│           ├── pages/      # 页面
│           ├── components/ # 组件
│           ├── store/      # 状态管理
│           ├── services/   # API调用
│           └── utils/      # 工具函数
│
├── backend/                # 后端服务
│   ├── src/
│   │   ├── modules/        # 业务模块（用户/商品/订单/聊天/AI客服等）
│   │   ├── common/         # 公共模块（中间件/守卫/拦截器）
│   │   ├── config/         # 配置
│   │   ├── database/       # 数据库迁移/种子
│   │   └── ai/             # AI 客服引擎（意图识别/FAQ匹配/LLM调用）
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── docs/                   # 文档
│   ├── api/                # API 文档
│   └── design/             # 设计文档
│
└── README.md
```

---

## 🔐 API 接口设计概览

```
Base URL: /api/v1

认证:
  POST   /auth/register          # 注册
  POST   /auth/login             # 登录
  POST   /auth/refresh           # 刷新Token

买家 - 商品:
  GET    /products               # 商品列表
  GET    /products/:id           # 商品详情
  GET    /categories             # 分类列表
  GET    /search                 # 商品搜索

买家 - 购物车:
  GET    /cart                   # 购物车列表
  POST   /cart                   # 添加购物车
  PUT    /cart/:id               # 更新数量
  DELETE /cart/:id               # 删除

买家 - 订单:
  POST   /orders                 # 创建订单
  GET    /orders                 # 订单列表
  GET    /orders/:id             # 订单详情
  PUT    /orders/:id/confirm     # 确认收货
  POST   /orders/:id/refund      # 申请售后

买家 - 好物推荐:
  GET    /recommendations/feed       # 推荐广场信息流
  GET    /recommendations/products   # 可推荐商品（已购买列表）
  POST   /recommendations            # 发布推荐
  GET    /recommendations/mine       # 我的推荐列表
  GET    /recommendations/:id        # 推荐详情
  DELETE /recommendations/:id        # 删除推荐
  GET    /recommendations/earnings   # 佣金收入明细
  POST   /recommendations/withdraw   # 佣金提现申请
  GET    /recommendations/leaderboard  # 推荐达人排行榜

卖家 - 商品:
  POST   /seller/products            # 发布商品
  PUT    /seller/products/:id        # 编辑商品
  PUT    /seller/products/:id/status  # 上下架
  PUT    /seller/products/:id/commission  # 设置推荐佣金

卖家 - 推荐:
  GET    /seller/recommendations/stats   # 推荐数据概览
  GET    /seller/recommendations/orders  # 推荐订单明细
  GET    /seller/recommendations/commission  # 佣金支出明细

卖家 - 订单:
  GET    /seller/orders          # 订单列表
  PUT    /seller/orders/:id/ship  # 发货

买家卖家 - 沟通:
  GET    /chat/sessions          # 会话列表
  POST   /chat/sessions          # 创建会话
  GET    /chat/sessions/:id/messages  # 消息历史
  POST   /chat/messages          # 发送消息
  PUT    /chat/sessions/:id/read # 标记已读

卖家 - 自动客服:
  POST   /seller/auto-reply/apply     # 申请开通自动客服
  GET    /seller/auto-reply/status    # 查看开通状态
  PUT    /seller/auto-reply/faq       # 配置 FAQ 知识库
  PUT    /seller/auto-reply/toggle    # 开关自动客服
  GET    /seller/auto-reply/stats     # 自动回复统计

管理后台:
  GET    /admin/users            # 用户列表
  PUT    /admin/users/:id/status  # 用户封禁/解封
  GET    /admin/products/audit   # 商品审核列表
  PUT    /admin/products/:id/audit  # 审核商品
  GET    /admin/orders           # 全平台订单
  GET    /admin/finance/summary  # 财务概览

管理后台 - 推荐分佣:
  GET    /admin/recommendations/orders      # 推荐订单查询
  PUT    /admin/recommendations/settle      # 批量结算佣金
  GET    /admin/recommendations/withdrawals   # 提现申请列表
  PUT    /admin/recommendations/withdrawals/:id/approve  # 审核提现
  PUT    /admin/recommendations/withdrawals/:id/reject   # 驳回提现
  PUT    /admin/recommendations/config      # 设置佣金规则（上限/结算周期）

管理后台 - 自动客服:
  GET    /admin/auto-reply/applications      # 开通申请列表
  PUT    /admin/auto-reply/applications/:id/approve  # 审核通过
  PUT    /admin/auto-reply/applications/:id/reject   # 审核驳回
  GET    /admin/auto-reply/shops              # 已开通商家列表
  PUT    /admin/auto-reply/shops/:id/revoke   # 撤销开通
  GET    /admin/auto-reply/stats              # 平台 AI 客服统计
```

---

## 🤖 自动客服开通流程

```
卖家发起申请            管理员审核              开通配置              正式使用
───────────          ───────────           ───────────          ───────────
┌─────────┐          ┌─────────┐           ┌─────────┐          ┌─────────┐
│ 提交申请 │ ──────→  │ 审核通过 │ ───────→  │ 配置FAQ │ ───────→ │ AI自动  │
│ 表单    │          │ / 驳回  │           │ 知识库  │          │ 回复    │
└─────────┘          └─────────┘           └─────────┘          └─────────┘
     │                    │                     │                    │
     ▼                    ▼                     ▼                    ▼
  填写资质            平台审核             自定义问答对          买家发消息 →
  信息               商家信誉             设置工作时间          AI匹配FAQ →
  同意协议            历史表现             选择自动回复          无法匹配转人工
                                         覆盖范围
```

| 状态 | 说明 | 卖家操作 | 管理员操作 |
|------|------|----------|------------|
| `pending` | 待审核 | 查看申请进度 | 审核通过/驳回 |
| `approved` | 已开通 | 配置知识库、开关服务 | 监控统计、可撤销 |
| `rejected` | 已驳回 | 查看驳回原因、重新申请 | — |
| `revoked` | 已撤销 | 不可用 | 违规撤销或商家主动关闭 |

---

## 🚀 快速开始

### 环境要求

- **Node.js** >= 18
- **pnpm** >= 8
- **PostgreSQL** >= 14
- **Redis** >= 7
- **Docker** (可选，用于本地开发)

### 本地开发

```bash
# 1. 克隆项目
git clone <repo-url>
cd e-commerce

# 2. 安装依赖
pnpm install

# 3. 启动数据库（Docker）
docker-compose -f docker-compose.dev.yml up -d

# 4. 初始化数据库
cd backend
pnpm db:migrate
pnpm db:seed

# 5. 启动后端服务
pnpm dev

# 6. 启动管理后台
cd apps/admin-panel
pnpm dev

# 7. 启动移动端 App
cd apps/buyer-app
pnpm start
```

---

## 📊 数据库表设计（核心表）

| 表名 | 说明 |
|------|------|
| `users` | 用户表（买家/卖家/管理员） |
| `user_addresses` | 收货地址 |
| `shops` | 店铺信息 |
| `categories` | 商品分类 |
| `products` | 商品信息 |
| `product_skus` | 商品SKU（规格+库存+价格） |
| `product_images` | 商品图片 |
| `carts` | 购物车 |
| `orders` | 订单 |
| `order_items` | 订单商品明细 |
| `payments` | 支付记录 |
| `refunds` | 售后/退款 |
| `reviews` | 商品评价 |
| `coupons` | 优惠券 |
| `user_coupons` | 用户优惠券 |
| `notifications` | 推送消息 |
| `chat_sessions` | 聊天会话（买家-卖家） |
| `chat_messages` | 聊天消息记录 |
| `chat_quick_replies` | 卖家快捷回复模板 |
| `auto_reply_applications` | 自动客服开通申请 |
| `auto_reply_configs` | 卖家自动客服配置 |
| `auto_reply_faqs` | 卖家 FAQ 知识库 |
| `auto_reply_logs` | AI 自动回复日志 |
| `sensitive_words` | 敏感词库 |
| `product_commissions` | 商品推荐佣金配置 |
| `recommendations` | 买家推荐记录（商品+文案+链接） |
| `recommendation_clicks` | 推荐链接点击追踪 |
| `commission_earnings` | 佣金收入记录（推荐者维度） |
| `commission_withdrawals` | 佣金提现申请记录 |
| `commission_settlements` | 平台佣金结算记录 |

---

## 🧪 测试

```bash
# 后端单元测试
cd backend && pnpm test

# 后端E2E测试
cd backend && pnpm test:e2e

# 前端测试
cd apps/admin-panel && pnpm test
```

---

## 📈 路线图

### Phase 1: MVP（核心流程）
- 用户注册/登录
- 商品浏览与搜索
- 购物车与下单
- 基础订单管理
- 管理后台基础功能

### Phase 2: 增强体验
- 第三方登录
- 商品评价系统
- 售后流程
- 卖家数据看板
- 优惠券系统
- **买家卖家实时聊天（WebSocket）**
- **卖家快捷回复与客户管理**
- **好物推荐基础功能（发布推荐、佣金设置、推荐购买）**

### Phase 3: 运营优化
- 消息推送
- 个性化推荐
- 秒杀/营销活动
- 财务结算系统
- 全量数据报表
- **AI 自动客服（申请开通 → 审核 → 配置 FAQ → 自动回复）**
- **敏感词过滤与内容审核**
- **佣金结算系统（自动结算、提现审核、达人排行榜）**

### Phase 4: 规模化
- 多语言支持
- 多币种支付
- 分布式部署
- 性能优化与压测
- **AI 客服多轮对话与意图识别升级**
- **智能客服数据分析与优化建议**

---

## 👥 角色与权限

| 角色 | 权限范围 |
|------|----------|
| **买家 (Buyer)** | 浏览商品、下单购买、管理个人信息、推荐商品赚佣金、佣金提现 |
| **卖家 (Seller)** | 管理店铺商品（含推荐佣金设置）、处理订单、查看推荐数据、买家沟通、申请/管理 AI 自动客服 |
| **管理员 (Admin)** | 平台管理、用户管理、数据查看、系统配置 |
| **超级管理员 (Super Admin)** | 全部权限、角色分配、系统设置 |

---

## 📝 开发规范

- **代码风格**: ESLint + Prettier
- **提交规范**: Conventional Commits
- **分支策略**: Git Flow (`main` / `develop` / `feature/*` / `hotfix/*`)
- **API 设计**: RESTful，统一响应格式
- **文档语言**: 中文注释 + 英文变量名

---

## 📄 License

MIT License

---

> 💡 **注意**: 本文档描述了该电商平台的整体规划，具体实现将分阶段进行。每个阶段的详细任务请查看对应的 Issue / Project Board。
