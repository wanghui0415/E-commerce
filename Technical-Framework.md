# 🏗️ 技术架构文档

> 电商平台全栈技术架构、代码文件结构、数据库设计

---

## 📐 技术架构图

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                     │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────────────┐│
│  │   买家端 App      │  │   卖家端 App      │  │      管理后台 Web             ││
│  │  React Native    │  │  React Native    │  │    React 18 + Ant Design 5   ││
│  │  Expo / Bare     │  │  Expo / Bare     │  │    Vite + TypeScript         ││
│  │  ─────────────   │  │  ─────────────   │  │    ─────────────             ││
│  │  Zustand Store   │  │  Zustand Store   │  │    Zustand Store             ││
│  │  React Query     │  │  React Query     │  │    React Router v6           ││
│  │  Socket.IO       │  │  Socket.IO       │  │    ECharts                   ││
│  │  Axios           │  │  Axios           │  │    Axios                     ││
│  └────────┬─────────┘  └────────┬─────────┘  └──────────────┬───────────────┘│
└───────────┼─────────────────────┼───────────────────────────┼────────────────┘
            │                     │                           │
            └──────────┬──────────┴───────────────────────────┘
                       │  HTTPS / WSS
            ┌──────────▼──────────────────────────────┐
            │           Nginx Reverse Proxy           │
            │    ┌──────────────────────────────┐     │
            │    │  SSL Termination              │     │
            │    │  Static File Serving          │     │
            │    │  WebSocket Upgrade             │     │
            │    │  Rate Limiting                 │     │
            │    │  Gzip Compression              │     │
            │    └──────────────────────────────┘     │
            └──────────┬──────────────────────────────┘
                       │
            ┌──────────▼──────────────────────────────────────────┐
            │                  API GATEWAY                         │
            │    ┌──────────────────────────────────────────┐     │
            │    │  Auth Middleware (JWT)                    │     │
            │    │  Route Dispatch                          │     │
            │    │  Request Validation (Zod)                 │     │
            │    │  CORS / Helmet                           │     │
            │    │  Logging (Winston)                       │     │
            │    └──────────────────────────────────────────┘     │
            └──┬──────────┬──────────┬──────────┬──────────┬─────┘
               │          │          │          │          │
    ┌──────────▼─┐ ┌──────▼───┐ ┌─────▼────┐ ┌───▼──────┐ ┌▼────────┐
    │  Auth      │ │ Product  │ │  Order   │ │  Chat    │ │Commission│
    │  Service   │ │ Service  │ │  Service │ │  Service │ │ Service  │
    │ ───────── │ │ ──────── │ │ ──────── │ │ ──────── │ │ ─────── │
    │ 登录/注册  │ │ CRUD     │ │ 创建/支付│ │ WebSocket│ │ 推荐分佣 │
    │ JWT/刷新   │ │ 搜索/分类│ │ 物流/退款│ │ 消息推送 │ │ 结算提现 │
    │ 权限验证   │ │ 库存管理 │ │ 评价     │ │ 快捷回复 │ │ 排行榜   │
    └─────┬──────┘ └─────┬────┘ └────┬─────┘ └────┬──────┘ └───┬──────┘
          │              │           │            │             │
    ┌─────▼──────────────▼───────────▼────────────▼─────────────▼─────┐
    │                        DATA LAYER                                 │
    │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐│
    │  │    MySQL 8   │  │  Redis 7     │  │    MinIO / Local FS     ││
    │  │  (本地主库)  │  │  (缓存/队列) │  │    (图片/文件存储)      ││
    │  │  ───────────│  │  ─────────── │  │    ────────────────     ││
    │  │  TypeORM     │  │  Session    │  │    商品图片              ││
    │  │  Migration   │  │  Cache      │  │    评价图片              ││
    │  │  读写分离     │  │  Queue      │  │    推荐图片              ││
    │  │  (可选)      │  │  Pub/Sub    │  │    头像                  ││
    │  └──────────────┘  └──────────────┘  └──────────────────────────┘│
    └──────────────────────────────────────────────────────────────────┘
```

---

## 🗂️ 完整代码文件结构

```
e-commerce/
│
├── package.json                    # 根 monorepo 配置 (pnpm workspaces)
├── pnpm-workspace.yaml             # pnpm 工作空间配置
├── turbo.json                      # Turborepo 流水线配置
├── .env.example                    # 环境变量模板
├── .env                            # 本地环境变量 (不提交)
├── .gitignore
├── .prettierrc                     # Prettier 格式化配置
├── .eslintrc.js                    # ESLint 根配置
├── docker-compose.yml              # 生产环境编排
├── docker-compose.dev.yml          # 本地开发环境编排
├── Makefile                        # 常用命令快捷方式
├── README.md                       # 项目说明
├── MENU.md                         # 菜单导航结构
├── Technical-Framework.md          # 本文档
│
├── apps/                           # ── 前端应用层 ──
│   │
│   ├── buyer-app/                  # 买家端 React Native App
│   │   ├── package.json
│   │   ├── app.json                # Expo 配置
│   │   ├── babel.config.js
│   │   ├── metro.config.js
│   │   ├── tsconfig.json
│   │   ├── index.js                # 入口文件
│   │   ├── App.tsx                 # 根组件
│   │   │
│   │   └── src/
│   │       ├── navigation/         # 导航配置
│   │       │   ├── index.tsx               # 导航入口
│   │       │   ├── BottomTabNavigator.tsx  # 底部 Tab 导航
│   │       │   ├── HomeStackNavigator.tsx  # 首页栈导航
│   │       │   ├── CategoryStackNavigator.tsx  # 分类栈导航
│   │       │   ├── RecommendStackNavigator.tsx # 推荐栈导航
│   │       │   ├── CartStackNavigator.tsx   # 购物车栈导航
│   │       │   └── ProfileStackNavigator.tsx # 我的栈导航
│   │       │
│   │       ├── screens/            # 页面
│   │       │   ├── HomeScreen.tsx              # 首页
│   │       │   ├── SearchScreen.tsx            # 搜索
│   │       │   ├── SearchResultScreen.tsx      # 搜索结果
│   │       │   ├── CategoryScreen.tsx          # 分类
│   │       │   ├── ProductDetailScreen.tsx     # 商品详情
│   │       │   ├── CartScreen.tsx              # 购物车
│   │       │   ├── CheckoutScreen.tsx          # 确认订单
│   │       │   ├── PaymentScreen.tsx           # 支付
│   │       │   ├── PaymentResultScreen.tsx     # 支付结果
│   │       │   ├── OrderListScreen.tsx         # 订单列表
│   │       │   ├── OrderDetailScreen.tsx       # 订单详情
│   │       │   ├── LogisticsScreen.tsx         # 物流追踪
│   │       │   ├── RefundScreen.tsx            # 申请售后
│   │       │   ├── ReviewScreen.tsx            # 评价商品
│   │       │   ├── RecommendFeedScreen.tsx     # 推荐广场
│   │       │   ├── PublishRecommendScreen.tsx  # 发布推荐
│   │       │   ├── MyRecommendScreen.tsx       # 我的推荐
│   │       │   ├── EarningsScreen.tsx          # 佣金收入
│   │       │   ├── WithdrawScreen.tsx          # 佣金提现
│   │       │   ├── LeaderboardScreen.tsx       # 达人排行
│   │       │   ├── ChatListScreen.tsx          # 聊天列表
│   │       │   ├── ChatScreen.tsx              # 聊天详情
│   │       │   ├── NotificationScreen.tsx      # 消息中心
│   │       │   ├── ProfileScreen.tsx           # 我的
│   │       │   ├── EditProfileScreen.tsx       # 编辑资料
│   │       │   ├── AddressListScreen.tsx        # 地址列表
│   │       │   ├── EditAddressScreen.tsx        # 编辑地址
│   │       │   ├── FavoriteScreen.tsx           # 我的收藏
│   │       │   ├── HistoryScreen.tsx            # 浏览记录
│   │       │   ├── SettingsScreen.tsx           # 设置
│   │       │   ├── AccountSecurityScreen.tsx    # 账号安全
│   │       │   ├── AuthScreen.tsx               # 登录/注册
│   │       │   └── ForgotPasswordScreen.tsx     # 忘记密码
│   │       │
│   │       ├── components/         # 通用组件
│   │       │   ├── common/
│   │       │   │   ├── Loading.tsx             # 加载中
│   │       │   │   ├── Empty.tsx               # 空状态
│   │       │   │   ├── ErrorBoundary.tsx       # 错误边界
│   │       │   │   ├── ImageViewer.tsx         # 图片预览
│   │       │   │   ├── CountDown.tsx           # 倒计时
│   │       │   │   └── Skeleton.tsx            # 骨架屏
│   │       │   ├── product/
│   │       │   │   ├── ProductCard.tsx         # 商品卡片
│   │       │   │   ├── ProductGrid.tsx         # 商品网格
│   │       │   │   ├── SkuSelector.tsx         # 规格选择器
│   │       │   │   └── PriceDisplay.tsx        # 价格展示
│   │       │   ├── recommend/
│   │       │   │   ├── RecommendCard.tsx       # 推荐卡片
│   │       │   │   ├── CommissionTag.tsx       # 佣金标签
│   │       │   │   └── RecommendShare.tsx      # 分享组件
│   │       │   ├── order/
│   │       │   │   ├── OrderCard.tsx           # 订单卡片
│   │       │   │   ├── OrderStatusBar.tsx      # 订单状态条
│   │       │   │   └── OrderActions.tsx        # 订单操作按钮
│   │       │   ├── chat/
│   │       │   │   ├── MessageBubble.tsx       # 聊天气泡
│   │       │   │   ├── ChatInput.tsx           # 聊天输入框
│   │       │   │   └── EmojiPicker.tsx         # 表情选择器
│   │       │   └── user/
│   │       │       ├── Avatar.tsx              # 头像
│   │       │       └── AddressPicker.tsx       # 地址选择器
│   │       │
│   │       ├── store/               # Zustand 状态管理
│   │       │   ├── index.ts                 # Store 入口
│   │       │   ├── authStore.ts             # 认证状态
│   │       │   ├── cartStore.ts             # 购物车状态
│   │       │   ├── userStore.ts             # 用户信息
│   │       │   └── chatStore.ts             # 聊天状态
│   │       │
│   │       ├── hooks/               # 自定义 Hooks
│   │       │   ├── useAuth.ts               # 认证 Hook
│   │       │   ├── useCart.ts               # 购物车 Hook
│   │       │   ├── useWebSocket.ts          # WebSocket Hook
│   │       │   ├── useInfiniteScroll.ts     # 无限滚动
│   │       │   ├── useRefresh.ts            # 下拉刷新
│   │       │   └── usePermission.ts         # 权限检查
│   │       │
│   │       ├── services/            # API 请求层
│   │       │   ├── http.ts                 # Axios 实例 + 拦截器
│   │       │   ├── authService.ts          # 认证 API
│   │       │   ├── productService.ts       # 商品 API
│   │       │   ├── cartService.ts          # 购物车 API
│   │       │   ├── orderService.ts         # 订单 API
│   │       │   ├── recommendService.ts     # 推荐 API
│   │       │   ├── chatService.ts          # 聊天 API
│   │       │   ├── userService.ts          # 用户 API
│   │       │   └── uploadService.ts        # 上传 API
│   │       │
│   │       ├── utils/               # 工具函数
│   │       │   ├── format.ts               # 格式化（价格/日期）
│   │       │   ├── validate.ts             # 表单校验
│   │       │   ├── storage.ts              # 本地存储
│   │       │   ├── constants.ts            # 常量定义
│   │       │   └── types.ts                # TypeScript 类型
│   │       │
│   │       └── assets/              # 静态资源
│   │           ├── images/
│   │           ├── fonts/
│   │           └── icons/
│   │
│   ├── seller-app/                 # 卖家端 React Native App
│   │   ├── package.json
│   │   ├── app.json
│   │   ├── index.js
│   │   ├── App.tsx
│   │   │
│   │   └── src/
│   │       ├── navigation/
│   │       │   ├── index.tsx
│   │       │   ├── BottomTabNavigator.tsx   # 工作台/商品/订单/消息/我的
│   │       │   ├── DashboardStackNavigator.tsx
│   │       │   ├── ProductStackNavigator.tsx
│   │       │   ├── OrderStackNavigator.tsx
│   │       │   ├── MessageStackNavigator.tsx
│   │       │   └── MineStackNavigator.tsx
│   │       │
│   │       ├── screens/
│   │       │   ├── DashboardScreen.tsx          # 工作台
│   │       │   ├── SalesChartScreen.tsx         # 销售图表
│   │       │   ├── ProductListScreen.tsx        # 商品列表
│   │       │   ├── PublishProductScreen.tsx     # 发布商品
│   │       │   ├── EditProductScreen.tsx        # 编辑商品
│   │       │   ├── CommissionSettingScreen.tsx  # 佣金设置
│   │       │   ├── CommissionTemplateScreen.tsx # 佣金模板
│   │       │   ├── OrderListScreen.tsx          # 订单列表
│   │       │   ├── OrderDetailScreen.tsx        # 订单详情
│   │       │   ├── ShipOrderScreen.tsx          # 发货
│   │       │   ├── RefundManageScreen.tsx       # 售后管理
│   │       │   ├── ChatListScreen.tsx           # 聊天列表
│   │       │   ├── ChatScreen.tsx               # 聊天详情
│   │       │   ├── QuickReplyScreen.tsx         # 快捷回复管理
│   │       │   ├── AutoReplyApplyScreen.tsx     # 自动客服申请
│   │       │   ├── AutoReplyConfigScreen.tsx    # 自动客服配置
│   │       │   ├── AutoReplyFAQScreen.tsx       # FAQ 知识库
│   │       │   ├── AutoReplyStatsScreen.tsx     # 自动回复统计
│   │       │   ├── CustomerListScreen.tsx       # 客户列表
│   │       │   ├── CustomerTagScreen.tsx        # 客户标签
│   │       │   ├── RecommendStatsScreen.tsx     # 推荐数据
│   │       │   ├── RecommendOrderScreen.tsx     # 推荐订单
│   │       │   ├── CouponListScreen.tsx         # 优惠券管理
│   │       │   ├── FlashSaleScreen.tsx          # 限时秒杀
│   │       │   ├── FinanceScreen.tsx            # 财务管理
│   │       │   ├── WithdrawScreen.tsx           # 提现
│   │       │   ├── ShopProfileScreen.tsx        # 店铺信息
│   │       │   ├── ShopDecorationScreen.tsx     # 店铺装修
│   │       │   ├── EvaluationScreen.tsx         # 评价管理
│   │       │   ├── SettingsScreen.tsx           # 设置
│   │       │   └── SubAccountScreen.tsx         # 子账号管理
│   │       │
│   │       ├── components/
│   │       │   ├── common/                      # 复用买家端 common 组件
│   │       │   ├── product/
│   │       │   │   ├── ProductManageCard.tsx    # 商品管理卡片
│   │       │   │   ├── SkuForm.tsx              # SKU 表单
│   │       │   │   └── CommissionInput.tsx      # 佣金输入
│   │       │   ├── order/
│   │       │   │   └── OrderManageCard.tsx      # 订单管理卡片
│   │       │   ├── data/
│   │       │   │   ├── StatCard.tsx             # 统计卡片
│   │       │   │   └── TrendChart.tsx           # 趋势图表
│   │       │   └── chat/
│   │       │       ├── QuickReplyPanel.tsx      # 快捷回复面板
│   │       │       └── CustomerInfoBar.tsx      # 客户信息条
│   │       │
│   │       ├── store/
│   │       │   ├── index.ts
│   │       │   ├── authStore.ts
│   │       │   ├── shopStore.ts
│   │       │   └── chatStore.ts
│   │       │
│   │       ├── hooks/
│   │       │   ├── useAuth.ts
│   │       │   ├── useWebSocket.ts
│   │       │   ├── useProductForm.ts
│   │       │   └── useStats.ts
│   │       │
│   │       ├── services/
│   │       │   ├── http.ts
│   │       │   ├── authService.ts
│   │       │   ├── productService.ts
│   │       │   ├── orderService.ts
│   │       │   ├── recommendService.ts
│   │       │   ├── chatService.ts
│   │       │   ├── autoReplyService.ts
│   │       │   ├── financeService.ts
│   │       │   └── uploadService.ts
│   │       │
│   │       ├── utils/
│   │       │   ├── format.ts
│   │       │   ├── validate.ts
│   │       │   ├── storage.ts
│   │       │   ├── constants.ts
│   │       │   └── types.ts
│   │       │
│   │       └── assets/
│   │
│   └── admin-panel/                # 管理后台 React Web App
│       ├── package.json
│       ├── vite.config.ts
│       ├── tsconfig.json
│       ├── index.html
│       │
│       └── src/
│           ├── main.tsx                     # 入口
│           ├── App.tsx                      # 根组件
│           │
│           ├── layout/
│           │   ├── AdminLayout.tsx          # 管理后台布局（侧边栏+头部+内容）
│           │   ├── Sidebar.tsx              # 侧边栏组件
│           │   ├── Header.tsx               # 头部组件
│           │   └── Breadcrumb.tsx           # 面包屑
│           │
│           ├── router/
│           │   ├── index.tsx                # 路由配置
│           │   ├── protectedRoute.tsx       # 路由守卫
│           │   └── menuConfig.ts            # 菜单配置（侧边栏渲染依据）
│           │
│           ├── pages/
│           │   ├── dashboard/
│           │   │   └── index.tsx            # 仪表盘
│           │   ├── users/
│           │   │   ├── BuyerList.tsx        # 买家列表
│           │   │   ├── BuyerDetail.tsx      # 买家详情
│           │   │   ├── SellerList.tsx       # 卖家列表
│           │   │   └── SellerDetail.tsx     # 卖家详情
│           │   ├── products/
│           │   │   ├── ProductList.tsx      # 商品列表
│           │   │   ├── ProductAudit.tsx     # 商品审核
│           │   │   ├── CategoryManage.tsx   # 分类管理
│           │   │   └── BrandManage.tsx      # 品牌管理
│           │   ├── orders/
│           │   │   ├── OrderList.tsx        # 订单列表
│           │   │   ├── OrderDetail.tsx      # 订单详情
│           │   │   ├── AbnormalOrder.tsx    # 异常订单
│           │   │   └── DisputeArbitration.tsx # 纠纷仲裁
│           │   ├── commission/
│           │   │   ├── CommissionOverview.tsx    # 分佣概览
│           │   │   ├── RecommendOrders.tsx       # 推荐订单
│           │   │   ├── CommissionSettlement.tsx  # 佣金结算
│           │   │   ├── WithdrawAudit.tsx         # 提现审核
│           │   │   ├── CommissionConfig.tsx      # 佣金规则配置
│           │   │   └── ViolationDetect.tsx       # 违规检测
│           │   ├── finance/
│           │   │   ├── TransactionList.tsx   # 交易流水
│           │   │   ├── SellerSettlement.tsx  # 卖家结算
│           │   │   ├── RefundManage.tsx      # 退款管理
│           │   │   ├── FinanceReport.tsx     # 财务报表
│           │   │   └── PaymentConfig.tsx     # 支付配置
│           │   ├── autoReply/
│           │   │   ├── ApplicationList.tsx   # 开通申请
│           │   │   ├── ApprovedShops.tsx     # 已开通商家
│           │   │   ├── UsageStats.tsx        # 使用统计
│           │   │   ├── SensitiveWords.tsx    # 敏感词库
│           │   │   └── AIConfig.tsx          # AI 功能配置
│           │   ├── operations/
│           │   │   ├── BannerManage.tsx      # Banner 管理
│           │   │   ├── PushManage.tsx        # 推送消息
│           │   │   ├── ActivityManage.tsx     # 平台活动
│           │   │   ├── CouponManage.tsx      # 优惠券发放
│           │   │   └── NoticeManage.tsx      # 公告管理
│           │   ├── settings/
│           │   │   ├── RoleManage.tsx        # 角色权限
│           │   │   ├── AdminAccount.tsx      # 管理员账号
│           │   │   ├── LogisticsConfig.tsx   # 物流配置
│           │   │   └── SystemConfig.tsx      # 基础配置
│           │   └── audit/
│           │       └── AuditLog.tsx          # 操作日志
│           │
│           ├── components/
│           │   ├── common/
│           │   │   ├── DataTable.tsx         # 通用表格
│           │   │   ├── SearchForm.tsx        # 搜索表单
│           │   │   ├── StatusTag.tsx         # 状态标签
│           │   │   ├── ImageUpload.tsx       # 图片上传
│           │   │   ├── ConfirmModal.tsx      # 确认弹窗
│           │   │   └── ExportButton.tsx      # 导出按钮
│           │   ├── charts/
│           │   │   ├── LineChart.tsx         # 折线图
│           │   │   ├── BarChart.tsx          # 柱状图
│           │   │   ├── PieChart.tsx          # 饼图
│           │   │   └── StatCard.tsx          # 统计卡片
│           │   └── business/
│           │       ├── UserInfoCard.tsx      # 用户信息卡
│           │       ├── ProductPreview.tsx    # 商品预览
│           │       └── OrderTimeline.tsx     # 订单时间线
│           │
│           ├── store/
│           │   ├── index.ts
│           │   ├── authStore.ts
│           │   └── appStore.ts
│           │
│           ├── hooks/
│           │   ├── useAuth.ts
│           │   ├── useTable.ts              # 表格分页/筛选
│           │   ├── usePermission.ts         # 权限判断
│           │   └── useExport.ts             # 导出
│           │
│           ├── services/
│           │   ├── http.ts
│           │   ├── authService.ts
│           │   ├── userService.ts
│           │   ├── productService.ts
│           │   ├── orderService.ts
│           │   ├── commissionService.ts
│           │   ├── financeService.ts
│           │   ├── autoReplyService.ts
│           │   ├── operationsService.ts
│           │   └── systemService.ts
│           │
│           ├── utils/
│           │   ├── format.ts
│           │   ├── validate.ts
│           │   ├── constants.ts
│           │   └── types.ts
│           │
│           └── styles/
│               ├── global.css
│               ├── variables.css            # CSS 变量 / 主题
│               └── antd-override.css        # Ant Design 主题覆盖
│
├── backend/                        # ── 后端服务层 ──
│   ├── package.json
│   ├── tsconfig.json
│   ├── nodemon.json
│   ├── Dockerfile
│   ├── .env                         # 本地环境变量
│   ├── .env.example
│   │
│   └── src/
│       ├── index.ts                 # 应用入口
│       ├── app.ts                   # Express/Koa 应用创建
│       │
│       ├── config/                  # 配置模块
│       │   ├── index.ts             # 配置聚合导出
│       │   ├── database.ts          # 数据库连接配置
│       │   ├── redis.ts             # Redis 连接配置
│       │   ├── jwt.ts               # JWT 配置
│       │   ├── upload.ts            # 文件上传配置
│       │   ├── websocket.ts         # WebSocket 配置
│       │   └── ai.ts                # AI 服务配置
│       │
│       ├── common/                  # 公共模块
│       │   ├── middleware/
│       │   │   ├── auth.ts              # JWT 鉴权中间件
│       │   │   ├── roleGuard.ts         # 角色权限守卫
│       │   │   ├── rateLimiter.ts       # 限流中间件
│       │   │   ├── validate.ts          # 请求参数校验
│       │   │   ├── errorHandler.ts      # 全局错误处理
│       │   │   ├── logger.ts            # 请求日志
│       │   │   └── cors.ts              # CORS 配置
│       │   ├── guards/
│       │   │   ├── buyer.guard.ts       # 买家权限守卫
│       │   │   ├── seller.guard.ts      # 卖家权限守卫
│       │   │   └── admin.guard.ts       # 管理员权限守卫
│       │   ├── decorators/
│       │   │   ├── currentUser.ts       # 当前用户装饰器
│       │   │   ├── roles.ts             # 角色装饰器
│       │   │   └── public.ts            # 公开接口装饰器
│       │   ├── filters/
│       │   │   └── httpException.filter.ts
│       │   ├── interceptors/
│       │   │   ├── response.interceptor.ts   # 统一响应格式
│       │   │   └── timeout.interceptor.ts
│       │   ├── pipes/
│       │   │   └── validation.pipe.ts
│       │   └── dto/
│       │       └── pagination.dto.ts        # 通用分页 DTO
│       │
│       ├── modules/                 # 业务模块
│       │   ├── auth/                    # 认证模块
│       │   │   ├── auth.controller.ts
│       │   │   ├── auth.service.ts
│       │   │   ├── auth.module.ts
│       │   │   ├── dto/
│       │   │   │   ├── login.dto.ts
│       │   │   │   ├── register.dto.ts
│       │   │   │   └── refresh.dto.ts
│       │   │   └── strategies/
│       │   │       └── jwt.strategy.ts
│       │   │
│       │   ├── user/                   # 用户模块
│       │   │   ├── user.controller.ts
│       │   │   ├── user.service.ts
│       │   │   ├── user.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── user.entity.ts
│       │   │   │   ├── userAddress.entity.ts
│       │   │   │   └── userFollow.entity.ts
│       │   │   └── dto/
│       │   │       ├── createUser.dto.ts
│       │   │       ├── updateUser.dto.ts
│       │   │       └── address.dto.ts
│       │   │
│       │   ├── shop/                   # 店铺模块
│       │   │   ├── shop.controller.ts
│       │   │   ├── shop.service.ts
│       │   │   ├── shop.module.ts
│       │   │   ├── entities/
│       │   │   │   └── shop.entity.ts
│       │   │   └── dto/
│       │   │       ├── createShop.dto.ts
│       │   │       └── updateShop.dto.ts
│       │   │
│       │   ├── product/                # 商品模块
│       │   │   ├── product.controller.ts      # 买家端接口
│       │   │   ├── sellerProduct.controller.ts # 卖家端接口
│       │   │   ├── product.service.ts
│       │   │   ├── product.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── category.entity.ts
│       │   │   │   ├── product.entity.ts
│       │   │   │   ├── productSku.entity.ts
│       │   │   │   ├── productImage.entity.ts
│       │   │   │   └── productCommission.entity.ts
│       │   │   └── dto/
│       │   │       ├── createProduct.dto.ts
│       │   │       ├── updateProduct.dto.ts
│       │   │       ├── queryProduct.dto.ts
│       │   │       └── commission.dto.ts
│       │   │
│       │   ├── cart/                   # 购物车模块
│       │   │   ├── cart.controller.ts
│       │   │   ├── cart.service.ts
│       │   │   ├── cart.module.ts
│       │   │   ├── entities/
│       │   │   │   └── cart.entity.ts
│       │   │   └── dto/
│       │   │       ├── addCart.dto.ts
│       │   │       └── updateCart.dto.ts
│       │   │
│       │   ├── order/                  # 订单模块
│       │   │   ├── order.controller.ts         # 买家端接口
│       │   │   ├── sellerOrder.controller.ts   # 卖家端接口
│       │   │   ├── order.service.ts
│       │   │   ├── order.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── order.entity.ts
│       │   │   │   ├── orderItem.entity.ts
│       │   │   │   ├── payment.entity.ts
│       │   │   │   └── refund.entity.ts
│       │   │   └── dto/
│       │   │       ├── createOrder.dto.ts
│       │   │       ├── queryOrder.dto.ts
│       │   │       ├── shipOrder.dto.ts
│       │   │       └── refund.dto.ts
│       │   │
│       │   ├── review/                 # 评价模块
│       │   │   ├── review.controller.ts
│       │   │   ├── review.service.ts
│       │   │   ├── review.module.ts
│       │   │   ├── entities/
│       │   │   │   └── review.entity.ts
│       │   │   └── dto/
│       │   │       └── createReview.dto.ts
│       │   │
│       │   ├── chat/                   # 聊天模块
│       │   │   ├── chat.controller.ts
│       │   │   ├── chat.service.ts
│       │   │   ├── chat.gateway.ts        # WebSocket 网关
│       │   │   ├── chat.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── chatSession.entity.ts
│       │   │   │   ├── chatMessage.entity.ts
│       │   │   │   └── quickReply.entity.ts
│       │   │   └── dto/
│       │   │       ├── createSession.dto.ts
│       │   │       ├── sendMessage.dto.ts
│       │   │       └── quickReply.dto.ts
│       │   │
│       │   ├── recommendation/         # 好物推荐模块
│       │   │   ├── recommendation.controller.ts    # 买家端接口
│       │   │   ├── sellerRecommendation.controller.ts
│       │   │   ├── recommendation.service.ts
│       │   │   ├── recommendation.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── recommendation.entity.ts
│       │   │   │   └── recommendationClick.entity.ts
│       │   │   └── dto/
│       │   │       ├── createRecommendation.dto.ts
│       │   │       └── queryRecommendation.dto.ts
│       │   │
│       │   ├── commission/             # 分佣模块
│       │   │   ├── commission.controller.ts
│       │   │   ├── commission.service.ts
│       │   │   ├── commission.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── commissionEarning.entity.ts
│       │   │   │   ├── commissionWithdrawal.entity.ts
│       │   │   │   └── commissionSettlement.entity.ts
│       │   │   └── dto/
│       │   │       ├── withdraw.dto.ts
│       │   │       └── settle.dto.ts
│       │   │
│       │   ├── autoReply/              # 自动客服模块
│       │   │   ├── autoReply.controller.ts      # 卖家端接口
│       │   │   ├── autoReply.service.ts
│       │   │   ├── autoReply.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── autoReplyApplication.entity.ts
│       │   │   │   ├── autoReplyConfig.entity.ts
│       │   │   │   ├── autoReplyFAQ.entity.ts
│       │   │   │   └── autoReplyLog.entity.ts
│       │   │   └── dto/
│       │   │       ├── apply.dto.ts
│       │   │       ├── faq.dto.ts
│       │   │       └── toggle.dto.ts
│       │   │
│       │   ├── coupon/                 # 优惠券模块
│       │   │   ├── coupon.controller.ts
│       │   │   ├── coupon.service.ts
│       │   │   ├── coupon.module.ts
│       │   │   ├── entities/
│       │   │   │   ├── coupon.entity.ts
│       │   │   │   └── userCoupon.entity.ts
│       │   │   └── dto/
│       │   │       └── createCoupon.dto.ts
│       │   │
│       │   ├── notification/           # 通知模块
│       │   │   ├── notification.controller.ts
│       │   │   ├── notification.service.ts
│       │   │   ├── notification.module.ts
│       │   │   ├── entities/
│       │   │   │   └── notification.entity.ts
│       │   │   └── dto/
│       │   │       └── createNotification.dto.ts
│       │   │
│       │   ├── admin/                  # 管理后台聚合模块
│       │   │   ├── admin.module.ts
│       │   │   ├── adminUser.controller.ts    # 用户管理
│       │   │   ├── adminProduct.controller.ts # 商品审核
│       │   │   ├── adminOrder.controller.ts   # 订单管理
│       │   │   ├── adminCommission.controller.ts # 分佣管理
│       │   │   ├── adminFinance.controller.ts   # 财务管理
│       │   │   ├── adminAutoReply.controller.ts  # 自动客服审核
│       │   │   ├── adminOperations.controller.ts # 运营管理
│       │   │   └── adminSystem.controller.ts     # 系统设置
│       │   │
│       │   └── upload/                 # 文件上传模块
│       │       ├── upload.controller.ts
│       │       ├── upload.service.ts
│       │       └── upload.module.ts
│       │
│       ├── database/               # 数据库
│       │   ├── data-source.ts          # TypeORM DataSource
│       │   ├── migrations/             # 数据库迁移文件
│       │   │   ├── 001_init_users.ts
│       │   │   ├── 002_init_shops.ts
│       │   │   ├── 003_init_categories.ts
│       │   │   ├── 004_init_products.ts
│       │   │   ├── 005_init_orders.ts
│       │   │   ├── 006_init_chat.ts
│       │   │   ├── 007_init_recommendation.ts
│       │   │   ├── 008_init_commission.ts
│       │   │   ├── 009_init_auto_reply.ts
│       │   │   ├── 010_init_coupon.ts
│       │   │   └── 011_init_notification.ts
│       │   └── seeds/                  # 种子数据
│       │       ├── admin.seed.ts
│       │       ├── category.seed.ts
│       │       └── demo.seed.ts
│       │
│       ├── ai/                     # AI 客服引擎
│       │   ├── index.ts                # AI 引擎入口
│       │   ├── intentClassifier.ts     # 意图识别
│       │   ├── faqMatcher.ts           # FAQ 语义匹配
│       │   ├── llmClient.ts            # LLM API 客户端
│       │   ├── conversationManager.ts  # 对话上下文管理
│       │   ├── responseGenerator.ts    # 回复生成器
│       │   └── sensitiveFilter.ts      # 敏感词过滤
│       │
│       ├── websocket/              # WebSocket 管理
│       │   ├── index.ts                # WS 服务入口
│       │   ├── wsAuth.ts               # WS 鉴权
│       │   ├── sessionManager.ts       # 会话管理
│       │   └── eventHandler.ts         # 事件处理
│       │
│       ├── queue/                  # 消息队列消费者
│       │   ├── index.ts
│       │   ├── commission.consumer.ts  # 佣金计算消费者
│       │   ├── notification.consumer.ts # 通知发送消费者
│       │   └── autoReply.consumer.ts   # 自动回复消费者
│       │
│       ├── scheduler/              # 定时任务
│       │   ├── index.ts
│       │   ├── commissionSettle.task.ts # 定期结算佣金
│       │   └── orderTimeout.task.ts     # 订单超时取消
│       │
│       └── utils/                  # 工具函数
│           ├── crypto.ts               # 加密/哈希
│           ├── jwt.ts                  # JWT 签发/验证
│           ├── sms.ts                  # 短信服务
│           ├── pagination.ts           # 分页工具
│           └── response.ts             # 统一响应格式
│
├── packages/                       # ── 共享代码层 ──
│   ├── shared-types/               # 共享 TypeScript 类型
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts
│   │       ├── user.types.ts
│   │       ├── product.types.ts
│   │       ├── order.types.ts
│   │       ├── chat.types.ts
│   │       ├── recommendation.types.ts
│   │       ├── commission.types.ts
│   │       └── common.types.ts
│   │
│   └── shared-utils/               # 共享工具函数
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts
│           ├── format.ts               # 格式化工具
│           ├── validate.ts             # 校验工具
│           └── constants.ts            # 公共常量
│
├── docs/                           # ── 文档 ──
│   ├── api/
│   │   ├── auth-api.md
│   │   ├── product-api.md
│   │   ├── order-api.md
│   │   ├── chat-api.md
│   │   ├── recommendation-api.md
│   │   ├── commission-api.md
│   │   ├── auto-reply-api.md
│   │   └── admin-api.md
│   └── design/
│       ├── database-schema.md
│       ├── state-management.md
│       └── websocket-protocol.md
│
└── scripts/                        # ── 脚本 ──
    ├── init-db.ts                  # 数据库初始化
    ├── seed-db.ts                  # 种子数据填充
    └── migrate.ts                  # 数据库迁移
```

---

## 🗄️ 数据库配置

### MySQL 连接信息

| 配置项 | 值 |
|--------|-----|
| **主机** | `localhost` / `127.0.0.1` |
| **端口** | `3306` |
| **用户名** | `root` |
| **密码** | `wanghui@0415` |
| **数据库名** | `ecommerce` |
| **字符集** | `utf8mb4` |
| **时区** | `+08:00` (Asia/Shanghai) |

### 环境变量 (backend/.env)

```env
# ========== 服务端口 ==========
PORT=3000
NODE_ENV=development

# ========== MySQL 数据库 ==========
DB_TYPE=mysql
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=wanghui@0415
DB_DATABASE=ecommerce
DB_CHARSET=utf8mb4
DB_TIMEZONE=+08:00

# ========== Redis ==========
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0

# ========== JWT ==========
JWT_SECRET=ecommerce-jwt-secret-key-change-in-production
JWT_EXPIRES_IN=7d
JWT_REFRESH_EXPIRES_IN=30d

# ========== 文件上传 ==========
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10485760
ALLOWED_TYPES=image/jpeg,image/png,image/gif,image/webp

# ========== AI 客服 ==========
AI_ENABLED=false
AI_PROVIDER=openai
AI_API_KEY=your-api-key-here
AI_MODEL=gpt-4o-mini
AI_MAX_TOKENS=500
AI_TEMPERATURE=0.7

# ========== 短信 ==========
SMS_PROVIDER=aliyun
SMS_ACCESS_KEY=your-access-key
SMS_SECRET_KEY=your-secret-key

# ========== 支付 ==========
WECHAT_APP_ID=your-app-id
WECHAT_MCH_ID=your-mch-id
WECHAT_API_KEY=your-api-key
ALIPAY_APP_ID=your-app-id
ALIPAY_PRIVATE_KEY=your-private-key
```

### Docker Compose 本地开发环境

```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: ecommerce-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: wanghui@0415
      MYSQL_DATABASE: ecommerce
      MYSQL_CHARSET: utf8mb4
      MYSQL_COLLATION: utf8mb4_unicode_ci
      TZ: Asia/Shanghai
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./backend/database/init.sql:/docker-entrypoint-initdb.d/init.sql
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --default-time-zone=+08:00
      - --default-authentication-plugin=mysql_native_password

  redis:
    image: redis:7-alpine
    container_name: ecommerce-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes

  minio:
    image: minio/minio:latest
    container_name: ecommerce-minio
    restart: unless-stopped
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data
    command: server /data --console-address ":9001"

volumes:
  mysql_data:
  redis_data:
  minio_data:
```

### TypeORM 配置 (backend/src/config/database.ts)

```typescript
import { DataSource } from 'typeorm';
import * as path from 'path';

export const AppDataSource = new DataSource({
  type: 'mysql',
  host: process.env.DB_HOST || 'localhost',
  port: parseInt(process.env.DB_PORT || '3306'),
  username: process.env.DB_USERNAME || 'root',
  password: process.env.DB_PASSWORD || 'wanghui@0415',
  database: process.env.DB_DATABASE || 'ecommerce',
  charset: 'utf8mb4',
  timezone: '+08:00',
  synchronize: process.env.NODE_ENV === 'development',
  logging: process.env.NODE_ENV === 'development',
  entities: [path.join(__dirname, '../modules/**/entities/*.entity.{ts,js}')],
  migrations: [path.join(__dirname, '../database/migrations/*.{ts,js}')],
  subscribers: [],
  pool: {
    max: 20,
    min: 2,
    acquireTimeout: 30000,
    idleTimeout: 10000,
  },
});
```

---

## 📊 数据库完整建表 SQL

```sql
-- ============================================
-- 数据库初始化脚本
-- 执行: mysql -u root -p < init.sql
-- ============================================

CREATE DATABASE IF NOT EXISTS ecommerce
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_unicode_ci;

USE ecommerce;

-- ==================== 用户相关 ====================

CREATE TABLE users (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  username    VARCHAR(50)  NOT NULL,
  phone       VARCHAR(20)  NULL,
  email       VARCHAR(100) NULL,
  password    VARCHAR(255) NOT NULL,
  avatar      VARCHAR(500) NULL,
  role        ENUM('buyer', 'seller', 'admin', 'super_admin') NOT NULL DEFAULT 'buyer',
  status      ENUM('active', 'banned') NOT NULL DEFAULT 'active',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_phone (phone),
  UNIQUE INDEX idx_email (email),
  INDEX idx_role (role),
  INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE user_addresses (
  id           BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id      BIGINT UNSIGNED NOT NULL,
  receiver     VARCHAR(50)  NOT NULL COMMENT '收货人',
  phone        VARCHAR(20)  NOT NULL COMMENT '联系电话',
  province     VARCHAR(50)  NOT NULL COMMENT '省',
  city         VARCHAR(50)  NOT NULL COMMENT '市',
  district     VARCHAR(50)  NOT NULL COMMENT '区',
  detail       VARCHAR(255) NOT NULL COMMENT '详细地址',
  is_default   TINYINT(1) NOT NULL DEFAULT 0 COMMENT '是否默认',
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_user_id (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 店铺相关 ====================

CREATE TABLE shops (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id     BIGINT UNSIGNED NOT NULL COMMENT '卖家用户ID',
  name        VARCHAR(100) NOT NULL COMMENT '店铺名称',
  logo        VARCHAR(500) NULL,
  intro       VARCHAR(500) NULL,
  banner      VARCHAR(500) NULL,
  status      ENUM('open', 'closed') NOT NULL DEFAULT 'open',
  rating_desc    DECIMAL(2,1) NOT NULL DEFAULT 5.0 COMMENT '描述评分',
  rating_service DECIMAL(2,1) NOT NULL DEFAULT 5.0 COMMENT '服务评分',
  rating_logistics DECIMAL(2,1) NOT NULL DEFAULT 5.0 COMMENT '物流评分',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_user_id (user_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 商品相关 ====================

CREATE TABLE categories (
  id        BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  parent_id BIGINT UNSIGNED NULL COMMENT '父分类ID',
  name      VARCHAR(50) NOT NULL,
  icon      VARCHAR(500) NULL,
  sort      INT NOT NULL DEFAULT 0,
  status    ENUM('enabled', 'disabled') NOT NULL DEFAULT 'enabled',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (parent_id) REFERENCES categories(id) ON DELETE SET NULL,
  INDEX idx_parent_id (parent_id),
  INDEX idx_sort (sort)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE products (
  id           BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  shop_id      BIGINT UNSIGNED NOT NULL,
  category_id  BIGINT UNSIGNED NOT NULL,
  title        VARCHAR(200) NOT NULL,
  description  TEXT NULL,
  cover_image  VARCHAR(500) NULL COMMENT '封面图',
  price_min    DECIMAL(10,2) NOT NULL COMMENT '最低价',
  price_max    DECIMAL(10,2) NOT NULL COMMENT '最高价',
  total_stock  INT NOT NULL DEFAULT 0 COMMENT '总库存',
  total_sales  INT NOT NULL DEFAULT 0 COMMENT '总销量',
  status       ENUM('draft','pending','on_sale','off_sale','banned') NOT NULL DEFAULT 'draft',
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (shop_id) REFERENCES shops(id) ON DELETE CASCADE,
  FOREIGN KEY (category_id) REFERENCES categories(id),
  INDEX idx_shop (shop_id),
  INDEX idx_category (category_id),
  INDEX idx_status (status),
  INDEX idx_price (price_min),
  FULLTEXT INDEX idx_search (title, description)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE product_skus (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  product_id  BIGINT UNSIGNED NOT NULL,
  spec_name   VARCHAR(200) NOT NULL COMMENT '规格名(如: 红色/XL)',
  price       DECIMAL(10,2) NOT NULL,
  stock       INT NOT NULL DEFAULT 0,
  sku_code    VARCHAR(100) NULL COMMENT '商品条码',
  image       VARCHAR(500) NULL,
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
  INDEX idx_product (product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE product_images (
  id         BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  product_id BIGINT UNSIGNED NOT NULL,
  url        VARCHAR(500) NOT NULL,
  type       ENUM('cover', 'detail') NOT NULL DEFAULT 'detail',
  sort       INT NOT NULL DEFAULT 0,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
  INDEX idx_product (product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE product_commissions (
  id            BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  product_id    BIGINT UNSIGNED NOT NULL,
  type          ENUM('percent', 'fixed') NOT NULL DEFAULT 'percent' COMMENT '百分比/固定金额',
  value         DECIMAL(10,2) NOT NULL COMMENT '佣金值(百分比或金额)',
  status        ENUM('active', 'inactive') NOT NULL DEFAULT 'active',
  created_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
  UNIQUE INDEX idx_product (product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 购物车 ====================

CREATE TABLE carts (
  id         BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id    BIGINT UNSIGNED NOT NULL,
  product_id BIGINT UNSIGNED NOT NULL,
  sku_id     BIGINT UNSIGNED NOT NULL,
  quantity   INT NOT NULL DEFAULT 1,
  checked    TINYINT(1) NOT NULL DEFAULT 1 COMMENT '是否勾选',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE,
  FOREIGN KEY (sku_id) REFERENCES product_skus(id) ON DELETE CASCADE,
  UNIQUE INDEX idx_user_sku (user_id, sku_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 订单相关 ====================

CREATE TABLE orders (
  id              BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  order_no        VARCHAR(32) NOT NULL COMMENT '订单号',
  buyer_id        BIGINT UNSIGNED NOT NULL,
  shop_id         BIGINT UNSIGNED NOT NULL,
  status          ENUM('pending','paid','shipped','received','completed','closed') NOT NULL DEFAULT 'pending',
  total_amount    DECIMAL(10,2) NOT NULL COMMENT '商品总价',
  discount_amount DECIMAL(10,2) NOT NULL DEFAULT 0 COMMENT '优惠金额',
  freight         DECIMAL(10,2) NOT NULL DEFAULT 0 COMMENT '运费',
  pay_amount      DECIMAL(10,2) NOT NULL COMMENT '实付金额',
  pay_method      ENUM('wechat','alipay','bank_card') NULL,
  receiver_name   VARCHAR(50) NOT NULL,
  receiver_phone  VARCHAR(20) NOT NULL,
  receiver_address TEXT NOT NULL,
  buyer_remark    VARCHAR(500) NULL,
  logistics_company VARCHAR(50) NULL,
  logistics_no    VARCHAR(50) NULL,
  paid_at         DATETIME NULL,
  shipped_at      DATETIME NULL,
  received_at     DATETIME NULL,
  completed_at    DATETIME NULL,
  created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_order_no (order_no),
  FOREIGN KEY (buyer_id) REFERENCES users(id),
  FOREIGN KEY (shop_id) REFERENCES shops(id),
  INDEX idx_buyer (buyer_id),
  INDEX idx_shop (shop_id),
  INDEX idx_status (status),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE order_items (
  id              BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  order_id        BIGINT UNSIGNED NOT NULL,
  product_id      BIGINT UNSIGNED NOT NULL,
  sku_id          BIGINT UNSIGNED NOT NULL,
  product_title   VARCHAR(200) NOT NULL,
  product_image   VARCHAR(500) NULL,
  spec_name       VARCHAR(200) NOT NULL,
  price           DECIMAL(10,2) NOT NULL,
  quantity        INT NOT NULL,
  recommender_id  BIGINT UNSIGNED NULL COMMENT '推荐人ID(来自推荐)',
  commission_amount DECIMAL(10,2) NULL COMMENT '佣金金额',
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
  FOREIGN KEY (product_id) REFERENCES products(id),
  FOREIGN KEY (sku_id) REFERENCES product_skus(id),
  INDEX idx_order (order_id),
  INDEX idx_recommender (recommender_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE payments (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  order_id    BIGINT UNSIGNED NOT NULL,
  pay_no      VARCHAR(64) NOT NULL COMMENT '支付流水号',
  method      ENUM('wechat','alipay','bank_card') NOT NULL,
  amount      DECIMAL(10,2) NOT NULL,
  status      ENUM('pending','success','failed','refunded') NOT NULL DEFAULT 'pending',
  paid_at     DATETIME NULL,
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  UNIQUE INDEX idx_pay_no (pay_no),
  INDEX idx_order (order_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE refunds (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  order_id    BIGINT UNSIGNED NOT NULL,
  buyer_id    BIGINT UNSIGNED NOT NULL,
  type        ENUM('refund_only','return_refund','exchange') NOT NULL,
  reason      VARCHAR(500) NOT NULL,
  amount      DECIMAL(10,2) NOT NULL,
  images      JSON NULL COMMENT '举证图片',
  status      ENUM('pending','approved','rejected','completed') NOT NULL DEFAULT 'pending',
  reject_reason VARCHAR(500) NULL,
  logistics_no VARCHAR(50) NULL COMMENT '退货物流单号',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (buyer_id) REFERENCES users(id),
  INDEX idx_order (order_id),
  INDEX idx_buyer (buyer_id),
  INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 评价 ====================

CREATE TABLE reviews (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  order_id    BIGINT UNSIGNED NOT NULL,
  product_id  BIGINT UNSIGNED NOT NULL,
  buyer_id    BIGINT UNSIGNED NOT NULL,
  rating      TINYINT UNSIGNED NOT NULL COMMENT '1-5星',
  content     TEXT NULL,
  images      JSON NULL,
  is_anonymous TINYINT(1) NOT NULL DEFAULT 0,
  seller_reply TEXT NULL COMMENT '卖家回复',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(id),
  FOREIGN KEY (product_id) REFERENCES products(id),
  FOREIGN KEY (buyer_id) REFERENCES users(id),
  INDEX idx_product (product_id),
  INDEX idx_rating (rating)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 聊天 ====================

CREATE TABLE chat_sessions (
  id         BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  buyer_id   BIGINT UNSIGNED NOT NULL,
  seller_id  BIGINT UNSIGNED NOT NULL,
  shop_id    BIGINT UNSIGNED NOT NULL,
  product_id BIGINT UNSIGNED NULL COMMENT '来源商品',
  order_id   BIGINT UNSIGNED NULL COMMENT '来源订单',
  last_msg   VARCHAR(500) NULL COMMENT '最后一条消息',
  last_time  DATETIME NULL,
  unread_buyer  INT NOT NULL DEFAULT 0,
  unread_seller INT NOT NULL DEFAULT 0,
  status     ENUM('active','archived') NOT NULL DEFAULT 'active',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (buyer_id) REFERENCES users(id),
  FOREIGN KEY (seller_id) REFERENCES users(id),
  FOREIGN KEY (shop_id) REFERENCES shops(id),
  INDEX idx_buyer (buyer_id),
  INDEX idx_seller (seller_id),
  INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE chat_messages (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  session_id  BIGINT UNSIGNED NOT NULL,
  sender_id   BIGINT UNSIGNED NOT NULL,
  sender_role ENUM('buyer','seller') NOT NULL,
  type        ENUM('text','image','emoji','product_card','order_card') NOT NULL DEFAULT 'text',
  content     TEXT NOT NULL,
  is_auto     TINYINT(1) NOT NULL DEFAULT 0 COMMENT '是否AI自动回复',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (session_id) REFERENCES chat_sessions(id) ON DELETE CASCADE,
  FOREIGN KEY (sender_id) REFERENCES users(id),
  INDEX idx_session (session_id),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE chat_quick_replies (
  id        BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  seller_id BIGINT UNSIGNED NOT NULL,
  title     VARCHAR(100) NOT NULL,
  content   VARCHAR(500) NOT NULL,
  sort      INT NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (seller_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_seller (seller_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 好物推荐 ====================

CREATE TABLE recommendations (
  id           BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  recommender_id BIGINT UNSIGNED NOT NULL COMMENT '推荐人',
  product_id   BIGINT UNSIGNED NOT NULL,
  content      TEXT NOT NULL COMMENT '推荐文案',
  images       JSON NULL COMMENT '推荐图片',
  tags         JSON NULL COMMENT '标签',
  like_count   INT NOT NULL DEFAULT 0,
  click_count  INT NOT NULL DEFAULT 0,
  order_count  INT NOT NULL DEFAULT 0 COMMENT '成交数',
  status       ENUM('published','hidden','deleted') NOT NULL DEFAULT 'published',
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (recommender_id) REFERENCES users(id),
  FOREIGN KEY (product_id) REFERENCES products(id),
  INDEX idx_recommender (recommender_id),
  INDEX idx_product (product_id),
  INDEX idx_status (status),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE recommendation_clicks (
  id                BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  recommendation_id BIGINT UNSIGNED NOT NULL,
  clicker_id        BIGINT UNSIGNED NOT NULL COMMENT '点击者',
  source            VARCHAR(100) NULL COMMENT '来源(分享链接/推荐广场)',
  created_at        DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (recommendation_id) REFERENCES recommendations(id),
  FOREIGN KEY (clicker_id) REFERENCES users(id),
  INDEX idx_recommendation (recommendation_id),
  INDEX idx_clicker (clicker_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 佣金系统 ====================

CREATE TABLE commission_earnings (
  id                BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  recommender_id    BIGINT UNSIGNED NOT NULL,
  order_item_id     BIGINT UNSIGNED NOT NULL,
  product_id        BIGINT UNSIGNED NOT NULL,
  buyer_id          BIGINT UNSIGNED NOT NULL COMMENT '购买者',
  amount            DECIMAL(10,2) NOT NULL COMMENT '佣金金额',
  rate              DECIMAL(5,2) NOT NULL COMMENT '佣金比例%',
  status            ENUM('pending','settled','withdrawn') NOT NULL DEFAULT 'pending',
  settled_at        DATETIME NULL,
  withdrawn_at      DATETIME NULL,
  created_at        DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (recommender_id) REFERENCES users(id),
  FOREIGN KEY (order_item_id) REFERENCES order_items(id),
  FOREIGN KEY (product_id) REFERENCES products(id),
  FOREIGN KEY (buyer_id) REFERENCES users(id),
  INDEX idx_recommender (recommender_id),
  INDEX idx_status (status),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE commission_withdrawals (
  id              BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  recommender_id  BIGINT UNSIGNED NOT NULL,
  amount          DECIMAL(10,2) NOT NULL,
  method          ENUM('wechat','alipay','bank_card') NOT NULL,
  account_info    JSON NOT NULL COMMENT '收款账户信息',
  status          ENUM('pending','approved','rejected','completed') NOT NULL DEFAULT 'pending',
  reject_reason   VARCHAR(500) NULL,
  processed_at    DATETIME NULL,
  created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (recommender_id) REFERENCES users(id),
  INDEX idx_recommender (recommender_id),
  INDEX idx_status (status),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE commission_settlements (
  id              BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  shop_id         BIGINT UNSIGNED NOT NULL,
  period_start    DATE NOT NULL COMMENT '结算周期开始',
  period_end      DATE NOT NULL COMMENT '结算周期结束',
  total_commission DECIMAL(10,2) NOT NULL COMMENT '佣金总额',
  order_count     INT NOT NULL,
  status          ENUM('pending','paid') NOT NULL DEFAULT 'pending',
  settled_at      DATETIME NULL,
  created_at      DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (shop_id) REFERENCES shops(id),
  INDEX idx_shop (shop_id),
  INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 自动客服 ====================

CREATE TABLE auto_reply_applications (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  seller_id   BIGINT UNSIGNED NOT NULL,
  shop_id     BIGINT UNSIGNED NOT NULL,
  status      ENUM('pending','approved','rejected','revoked') NOT NULL DEFAULT 'pending',
  reject_reason VARCHAR(500) NULL,
  reviewed_by BIGINT UNSIGNED NULL COMMENT '审核人',
  reviewed_at DATETIME NULL,
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (seller_id) REFERENCES users(id),
  FOREIGN KEY (shop_id) REFERENCES shops(id),
  FOREIGN KEY (reviewed_by) REFERENCES users(id),
  UNIQUE INDEX idx_shop (shop_id),
  INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE auto_reply_configs (
  id             BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  seller_id      BIGINT UNSIGNED NOT NULL,
  shop_id        BIGINT UNSIGNED NOT NULL,
  enabled        TINYINT(1) NOT NULL DEFAULT 0 COMMENT '是否启用',
  work_hours_only TINYINT(1) NOT NULL DEFAULT 0 COMMENT '仅工作时间',
  work_start     TIME NULL,
  work_end       TIME NULL,
  transfer_keywords JSON NULL COMMENT '触发转人工的关键词',
  created_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at     DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (seller_id) REFERENCES users(id),
  FOREIGN KEY (shop_id) REFERENCES shops(id),
  UNIQUE INDEX idx_shop (shop_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE auto_reply_faqs (
  id          BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  seller_id   BIGINT UNSIGNED NOT NULL,
  question    VARCHAR(500) NOT NULL,
  answer      TEXT NOT NULL,
  sort        INT NOT NULL DEFAULT 0,
  match_count INT NOT NULL DEFAULT 0 COMMENT '命中次数',
  created_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FOREIGN KEY (seller_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_seller (seller_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE auto_reply_logs (
  id           BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  session_id   BIGINT UNSIGNED NOT NULL,
  seller_id    BIGINT UNSIGNED NOT NULL,
  buyer_msg    TEXT NOT NULL COMMENT '买家消息',
  ai_reply     TEXT NOT NULL COMMENT 'AI回复',
  matched_faq_id BIGINT UNSIGNED NULL,
  confidence   DECIMAL(3,2) NULL COMMENT '置信度',
  transferred  TINYINT(1) NOT NULL DEFAULT 0 COMMENT '是否转人工',
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (session_id) REFERENCES chat_sessions(id),
  FOREIGN KEY (seller_id) REFERENCES users(id),
  INDEX idx_seller (seller_id),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 优惠券 ====================

CREATE TABLE coupons (
  id           BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  shop_id      BIGINT UNSIGNED NULL COMMENT 'NULL=平台券',
  type         ENUM('fixed','percent') NOT NULL COMMENT '固定金额/折扣',
  value        DECIMAL(10,2) NOT NULL,
  min_amount   DECIMAL(10,2) NOT NULL DEFAULT 0 COMMENT '最低使用金额',
  total_count  INT NOT NULL,
  used_count   INT NOT NULL DEFAULT 0,
  start_time   DATETIME NOT NULL,
  end_time     DATETIME NOT NULL,
  status       ENUM('active','inactive') NOT NULL DEFAULT 'active',
  created_at   DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (shop_id) REFERENCES shops(id),
  INDEX idx_shop (shop_id),
  INDEX idx_time (start_time, end_time),
  INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE user_coupons (
  id         BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id    BIGINT UNSIGNED NOT NULL,
  coupon_id  BIGINT UNSIGNED NOT NULL,
  status     ENUM('unused','used','expired') NOT NULL DEFAULT 'unused',
  used_at    DATETIME NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (coupon_id) REFERENCES coupons(id) ON DELETE CASCADE,
  INDEX idx_user (user_id),
  INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 通知 ====================

CREATE TABLE notifications (
  id        BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id   BIGINT UNSIGNED NOT NULL,
  type      ENUM('system','order','promotion','chat','commission') NOT NULL,
  title     VARCHAR(200) NOT NULL,
  content   TEXT NOT NULL,
  link      VARCHAR(500) NULL COMMENT '跳转链接',
  is_read   TINYINT(1) NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_user_read (user_id, is_read),
  INDEX idx_created (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 敏感词 ====================

CREATE TABLE sensitive_words (
  id        BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  word      VARCHAR(100) NOT NULL,
  category  VARCHAR(50) NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_word (word)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 品牌 ====================

CREATE TABLE brands (
  id        BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name      VARCHAR(100) NOT NULL,
  logo      VARCHAR(500) NULL,
  description TEXT NULL,
  sort      INT NOT NULL DEFAULT 0,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  UNIQUE INDEX idx_name (name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

-- ==================== 初始化管理员 ====================
INSERT INTO users (username, phone, password, role, status) VALUES
('admin', '13800000000', '$2b$10$...hashed_password...', 'super_admin', 'active');
```

---

## 📊 ER 图 (核心表关系)

```
┌──────────┐     ┌──────────┐     ┌──────────────┐
│   users  │────→│  shops   │────→│  categories  │
└────┬─────┘     └────┬─────┘     └──────┬───────┘
     │                │                  │
     │         ┌──────▼──────┐          │
     │         │  products   │←─────────┘
     │         └──┬──┬──┬───┘
     │    ┌───────┘  │  └──────────┐
     │    ▼          ▼             ▼
     │ ┌────────┐ ┌──────────┐ ┌──────────────┐
     │ │  skus  │ │  images  │ │  commissions │
     │ └────────┘ └──────────┘ └──────────────┘
     │
     ├────→ carts
     │
     ├────→ orders ────→ order_items ──→ commission_earnings
     │       │                              │
     │       ├────→ payments                ├──→ commission_withdrawals
     │       └────→ refunds                 └──→ commission_settlements
     │
     ├────→ reviews
     │
     ├────→ chat_sessions ──→ chat_messages
     │                           │
     │                           └──→ auto_reply_logs
     ├────→ chat_quick_replies
     │
     ├────→ recommendations ──→ recommendation_clicks
     │
     ├────→ auto_reply_applications
     ├────→ auto_reply_configs
     ├────→ auto_reply_faqs
     │
     ├────→ coupons ──→ user_coupons
     │
     └────→ notifications
```

---

## 🔌 技术栈版本清单

| 类别 | 技术 | 版本 |
|------|------|------|
| **运行时** | Node.js | ≥ 18 LTS |
| | TypeScript | ≥ 5.3 |
| **包管理** | pnpm | ≥ 8 |
| **Monorepo** | Turborepo | ≥ 1.x |
| **后端框架** | Express / Nest.js | ≥ 10 |
| **ORM** | TypeORM | ≥ 0.3 |
| **数据库** | MySQL | 8.0 |
| **缓存** | Redis | 7.x |
| **WebSocket** | Socket.IO | ≥ 4.x |
| **移动端** | React Native | ≥ 0.73 |
| | Expo SDK | ≥ 50 |
| **Web 管理端** | React | 18.x |
| | Vite | ≥ 5 |
| | Ant Design | ≥ 5.x |
| | React Router | ≥ 6.x |
| **状态管理** | Zustand | ≥ 4.x |
| **数据请求** | React Query (TanStack) | ≥ 5.x |
| **图表** | ECharts | ≥ 5.x |
| **AI** | OpenAI SDK | ≥ 4.x |
| **容器** | Docker | ≥ 24 |
| **CI/CD** | GitHub Actions | — |
