# 搜索接口

本 reference 仅用于 SkillHub 技能发现，不包含安装流程或完整技能包审查。

## 可见范围

CLI 与公开 API 返回的是索引元数据，可能包含名称、描述、版本、命名空间、分类、标签、热度、费用和主页，
但不提供完整 `SKILL.md`、脚本、数据文件或其他包内资源。CLI 描述还可能被截断；可用 API 补充同一索引中的完整描述，
但这仍不等于查看了技能包全貌。

## 优先使用 CLI

如果 `skillhub` 可用，针对每个候选关键词执行有界的结构化搜索：

```text
skillhub search --json --search-limit 20 <keyword>
```

将关键词作为参数传入，不要把它当作 shell 片段。退出状态非零或 JSON 非法时，视为 CLI 搜索失败，
继续使用 API 备用路径。

CLI 通常返回顶层 `results` 数组。字段存在时，保留每条结果的发布者/命名空间、公开 slug、版本、来源、
标签、分类、数量统计、描述和主页。

## 公开 API 备用与补充

以下情况请求公开 API：

- CLI 不可用、执行失败、返回非法 JSON 或所有关键词搜索都为空：按原查询词获取候选；
- CLI 已找到候选，但描述被截断，或缺少分类、热度、费用、API Key 等筛选字段：只对入围候选做定向补充。

接口为：

```text
GET https://api.skillhub.cn/api/skills
```

使用 HTTP 客户端的查询参数或 URL 编码能力，不要把未经处理的用户输入拼入 shell 命令：

| 参数 | 说明 |
|---|---|
| `keyword` | 一个扩展后的关键词 |
| `sortBy` | `score`，按相关性得分排序 |
| `order` | `desc`，降序排列 |
| `page` | 除非需要分页，否则为 `1` |
| `pageSize` | 有界值，通常为 `20` |
| `category` | 可选的明确分类键 |
| `labels` | 可选的用户指定过滤条件 |

该接口公开可访问，技能发现不需要 SkillHub token。使用 HTTPS 和有限超时时间，并在读取前校验响应。

## 结果归一化

将两种传输方式的结果归一化为以下字段：

```text
canonical_id = namespace.canonicalName（存在时）
             = @owner/slug（存在 owner 信息时）
             = slug（没有发布者身份信息时才使用）
name, description, description_zh, version, source, publisher
category, subCategories, labels, downloads, installs, stars
pricing_type, requires_api_key, publicSlug, homepage
```

按 `canonical_id` 去重，绝不能只按公开 slug 去重。公开 slug 相同但发布者不同的两个结果必须同时保留。
带命名空间的结果可能对应不明确的公共主页，因此始终把完整坐标作为权威身份展示。

CLI 和 API 的 `source` 可能表达不同层级，例如一个显示社区收录、另一个显示上游来源。保留实际返回值并说明来源，
不要自行把两种含义合并。与本次筛选相关的字段缺失时应说明缺少证据，不要据此推断免费、兼容或安全。

## 接口失败判定

- 超时、限流、JSON 格式错误或 HTTP 失败都属于接口失败，应把具体原因返回给 `SKILL.md` 的失败处理流程。
- 成功响应应包含列表类型的 `data.skills`；字段缺失或类型错误属于接口失败。
- 合法的空 `data.skills` 是本次查询没有结果，不是接口失败。
