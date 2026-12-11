# SkillHub 分类索引

使用这个集中索引，把用户意图映射为可选的 `category` 过滤条件。
分类过滤用于提高召回率，并非必需条件。如果用户意图跨越多个分类，或过滤结果没有用，
应移除过滤条件，重新搜索扩展后的关键词。

| key | 中文 | 子分类关键词 |
|---|---|---|
| `office-efficiency` | 办公效率 | `office-doc` 文档处理; `office-spreadsheet` 表格处理; `office-ppt` PPT 生成; `office-meeting-notes` 会议纪要; `office-report` 日报周报; `office-email` 邮件处理; `office-pdf` PDF 处理; `office-automation` 流程自动化 |
| `content-creation` | 内容创作 | `content-article` 文章写作; `content-marketing-copy` 营销文案; `content-social-media` 自媒体运营; `content-short-video-script` 短视频脚本; `content-seo` SEO 优化; `content-topic-planning` 选题策划; `content-title` 标题生成; `content-rewrite` 内容改写 |
| `dev-programming` | 开发编程 | `dev-code-gen` 代码生成; `dev-code-review` 代码审查; `dev-bug-fix` Bug 修复; `dev-test-gen` 测试生成; `dev-frontend` 前端开发; `dev-backend` 后端开发; `dev-script` 脚本工具; `dev-git` Git 辅助 |
| `data-analysis` | 数据分析 | `data-cleaning` 数据清洗; `data-visualization` 数据可视化; `data-report` 报表生成; `data-insight` 数据洞察; `data-web-scraping` 网页抓取; `data-competitor` 竞品分析; `data-user-analysis` 用户分析; `data-metrics-monitoring` 指标监控 |
| `design-media` | 设计多媒体 | `design-image-gen` 图片生成; `design-image-edit` 图片编辑; `design-poster` 海报设计; `design-video` 视频处理; `design-audio` 音频处理; `design-brand` 品牌设计; `design-visual-asset` 视觉素材; `design-ui` UI 设计 |
| `ai-agent` | AI Agent | `agent-framework` Agent 框架; `agent-task-automation` 任务自动化; `agent-multi-agent` 多 Agent 协作; `agent-workflow` 工作流编排; `agent-prompt` 提示词优化; `agent-context` 上下文管理; `agent-memory` 记忆增强; `agent-tool-use` 工具调用 |
| `knowledge-management` | 知识管理 | `knowledge-base-qa` 知识库问答; `knowledge-organize` 资料整理; `knowledge-retrieval` 信息检索; `knowledge-summary` 摘要总结; `knowledge-notes` 笔记整理; `knowledge-archive` 知识归档; `knowledge-doc-qa` 文档问答; `knowledge-long-reading` 长文阅读 |
| `business-ops` | 商业运营 | `biz-sales` 销售助手; `biz-customer-service` 客服助手; `biz-crm` CRM 管理; `biz-growth` 增长分析; `biz-ecommerce` 电商运营; `biz-project-management` 项目管理; `biz-sop` SOP 生成; `biz-user-ops` 用户运营 |
| `education` | 教育学习 | `edu-tutoring` 学习辅导; `edu-language` 语言学习; `edu-course-design` 课程设计; `edu-question-gen` 题目生成; `edu-exam-prep` 考试备考; `edu-grading` 作业批改; `edu-teaching-aid` 教学辅助; `edu-explanation` 知识讲解 |
| `professional` | 行业专业 | `pro-finance` 金融分析; `pro-legal` 法律合规; `pro-medical` 医疗健康; `pro-research` 科研学术; `pro-tax-accounting` 财税处理; `pro-government` 政务服务; `pro-industry-research` 行业研究; `pro-risk-control` 风险风控 |
| `it-ops-security` | IT 运维与安全 | `itops-log-analysis` 日志分析; `itops-monitoring` 监控告警; `itops-server` 服务器运维; `itops-security-scan` 安全扫描; `itops-permission` 权限检查; `itops-troubleshooting` 故障排查; `itops-config` 配置生成; `itops-devops` DevOps |
| `life-service` | 生活服务 | `life-travel` 旅行规划; `life-health` 健康管理; `life-personal-plan` 个人计划; `life-consumption` 消费决策; `life-local` 本地生活; `life-entertainment` 娱乐推荐; `life-family` 家庭助手; `life-habit` 效率习惯 |
