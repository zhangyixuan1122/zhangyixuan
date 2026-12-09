# 开通 Google Workspace 前，怎么准备企业域名验证

准备把已有域名用于 Google Workspace 时，先确认团队在哪个平台管理该域名的 DNS，以及谁有权审批和操作。域名注册、网站托管和 DNS 管理可能分属不同平台，找到真正能编辑记录的人，验证就容易安排。

## 开始前核对三件事

| 要核对什么 | 记录什么 |
| --- | --- |
| 要验证的域名 | 把完整域名与组织后台显示的域名对一遍。若涉及子域名，记录具体名称。 |
| 谁能修改 DNS | 记下当前的 DNS 管理平台、负责人和改动审批人。 |
| 已在使用的业务 | 记下网站、现用邮箱及相关负责人，方便后续安排切换。 |

Google Workspace 支持用 TXT 记录验证域名。由有权限的管理员从 Google 管理控制台取得对应记录，交由组织授权的 DNS 负责人按后台要求添加，再回同一控制台确认验证状态。 [Google Workspace TXT 域名验证说明](https://knowledge.workspace.google.com/admin/domains/verify-your-domain-with-a-txt-record)

## 把验证和邮件切换分开排期

- **域名验证**　以管理控制台显示验证完成为准。若一直未完成，先核对域名、实际添加记录的平台及记录值。
- **邮件切换**　另外确认旧邮箱、收件地址和切换窗口。涉及接收新邮件的 MX 记录时，先明确负责人和验收方式。 [Google Workspace MX 记录说明](https://knowledge.workspace.google.com/admin/domains/set-up-mx-records-for-google-workspace)

咨询企业邮箱配置时，准备域名管理平台、团队人数和现有邮箱是否需要迁移等信息即可。域名后台由企业负责人掌控。 [查看 XUAN AI 商城](https://xuan-ai.xyz/)
