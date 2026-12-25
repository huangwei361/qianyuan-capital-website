# 乾元资本集团官网

> 1 集团 + 7 家子公司（筹备中）· 5-8 年长期主义规划

乾元资本集团筹备期个人网站，记录集团母体的 5-8 年战略规划。包含集团架构、7 家筹备子公司的子网页、乾元出海的外贸公司网站等。

## 项目结构

```
website/
├── index.html              # 集团主站
├── qifu.html               # 乾元企服
├── gold.html               # 乾元黄金
├── global.html             # 乾元出海（业务线总览）
├── global-method.html      # └ 乾元出海子页 · 方法论与工作计划（三部曲 / 选国四大标准 / AI 工具栈 / 筹备期计划）
├── global-selection.html   # └ 乾元出海子页 · 选品与素材（出海四象限 / 选品四漏斗 / 素材 1.0-4.0 / 五阶段骨架）
├── global-b2b.html         # └ 乾元出海子页 · B 端外贸（C/B 两种生意模型 / 4S 选品 / 供应链 / 询盘四步 / 红线）
├── global-shop.html        # └ 乾元出海子页 · 全球精选（外贸商城）
├── quant.html              # 乾元量化总览
├── quant-trading.html      # 交易事业部
├── quant-rd.html           # 研发事业部
├── quant-courses.html      # └ 课程中心（课程类型 → 课程集 → 单节课次）
├── quant-course-salon-01.html # └ 《实战沙龙》第 1 节详解（策略轮动与底层逻辑解析）
├── quant-course-salon-02.html # └ 《实战沙龙》第 2 节详解（涨停家数风格切换）
├── quant-course-salon-03.html # └ 《实战沙龙》第 3 节详解（收盘价分位风格切换）
├── quant-course-salon-04.html # └ 《实战沙龙》第 4 节详解（行情换挡见招拆招）
├── quant-course-adv-01.html  # └ 《高阶实战沙龙》第 1 节（跨年行情分析与智能策略轮动系统介绍）
├── quant-course-adv-02.html  # └ 《高阶实战沙龙》第 2 节（「踏火掘金」策略轮动实战与收益解析）
├── quant-course-adv-03.html  # └ 《高阶实战沙龙》第 3 节（估值分位点轮动策略与年末市场分化应对）
├── quant-course-adv-03a.html # └ 《高阶实战沙龙》第 3a 节（跨年行情迷雾下的投资策略与智能轮动实战）
├── quant-course-adv-05.html  # └ 《高阶实战沙龙》第 5 节（股市地量见地价与老牌明星轮动策略）
├── quant-course-jiepan-01.html # └ 《实战解盘课》第 1 节（行情研判与策略应对 · 金潭映月精讲）
├── quant-course-jiepan-02.html # └ 《实战解盘课》第 2 节（收盘点评与资金类因子 · 资金雷达）
├── quant-course-jiepan-03.html # └ 《实战解盘课》第 3 节（机构榜单与策略搭建 · 收盘点评）
├── quant-course-jiepan-04.html # └ 《实战解盘课》第 4 节（策略榜单与腾龙起量精讲）
├── quant-client-program.html # └ 客户端程序专题（财源滚滚 Ptrade 执行壳 v3.2 · 一份程序跑所有策略）
├── quant-strategies.html     # └ 财源滚滚策略总览（223 条策略清单 + 深度研究档案）
├── quant-strategies.css      # └ 策略总览页专用样式
├── quant-strategy-qianlong.html # └ 潜龙起势 · 程序解析（Ptrade 执行器拆解，进入码 888）
├── invest.html             # 乾元投资
├── knowledge.html          # └ 投融资知识地图（十个知识域 · 主业六环映射 · 学习次序 · 12 条红线）
├── rental.html             # 乾元租赁
├── asset.html              # 乾元资产处理
├── asset-npl.html          # 不良资产抄底业务线
├── loan-assist.html        # 助贷业务线（模式 · 监管 · 一笔业务怎么跑）
├── loan-guide.html         # └ 助贷业务线子页 · 知识课（债务复利 · 网贷vs银行 · 征信 · 置换避坑）
│
├── style.css               # 主站样式
├── _sub.css                # 子站共享样式
├── quant-trading.css       # 量化交易子站独立样式
├── quant-rd.css            # 量化研发子站独立样式
├── quant-courses.css       # 量化课程栏目独立样式
├── quant-course-adv.css    # 高阶沙龙课程页专用样式（gd-blocks / gd-list / gd-info / gd-warn）
├── main.js                 # 主站交互
│
├── _gen.py                 # 7 个标准子站批量生成脚本
├── README.md               # 本文件
│
└── assets/
    └── img/                # 9 个 Logo + icon
```

## 部署

所有 HTML 平铺在网站根目录。任意外部 web server 即可托管：

```bash
# 本地预览
python -m http.server 8000

# 部署到 hoshin.xin（个人 ICP 备案）
# 把整个 website/ 目录上传到服务器
```

## 7 家筹备子公司

| # | 公司 | 业务方向 | 5 年内状态 |
|---|---|---|---|
| 1 | 乾元企服 | 集团内部资金中心（8 大职能）| ⚪ 5 年后期才启动 |
| 2 | 乾元黄金 | 实物黄金购销 / 积存金 / 旧金回收 | 🟢 副业试水 |
| 3 | 乾元出海 | AI 出海业务线 · C 端内容电商 + B 端批发外贸 × 中国供应链 | 🟢 副业主力 |
| 4 | 乾元量化 | 1 家公司 · 2 个事业部（交易/研发）| 🟡 小试 5-10 万 |
| 5 | 乾元投资 | 战略投资 / 财务投资 / 多元资产 | 🟡 7-8 年大资金 |
| 6 | 乾元租赁 | 房产租赁 / 代运营 | ⚪ 自营 4 套 |
| 7 | 乾元资产处理 | 法拍房 / 不良债权 | ⚪ 学习阶段 |

## 设计风格

- 主色：深海蓝 `#0A2540` + 金色 `#D4AF37`
- 字体：Microsoft YaHei
- 视觉：圆形徽章 + 篆刻感
- 部署类目：博客-个人空间（个人 ICP 备案）

## License

个人博客性质，不构成投资建议或商业承诺。
