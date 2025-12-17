## AGS系统

### 调研目标
- 明确可用于项目的邮件服务器/邮件基础设施选型。
- 权衡自建与托管方案的成本、可运维性、安全与合规要求。
- 产出下一步验证与落地的建议。

### 选型关键维度
- **协议与功能**：是否完整支持 SMTP、IMAP/POP3、Submission、Webmail、反垃圾/防病毒。
- **可运维性**：部署复杂度、扩缩容、监控与告警生态。
- **安全与合规**：TLS、DKIM/DMARC/SPF 支持，日志留存与审计能力，数据合规（GDPR、信安条例等）。
- **成本模型**：一次性硬件/人力投入 vs. 按量/按月付费。
- **生态与社区**：活跃度、文档、可用模块及第三方集成。

### 自建开源方案
| 方案 | 形态/组件 | 优势 | 风险/注意事项 |
| --- | --- | --- | --- |
| Postfix + Dovecot | 经典 SMTP + IMAP 组合，可自定义 Amavis/SpamAssassin/ClamAV | 生态成熟、性能优异、可深度自定义 | 需资深运维；TLS、DKIM、反垃圾等需自行编排；升级与安全基线需持续投入 |
| Exim | 可替代 Postfix 的 MTA，灵活路由 | 配置脚本化、扩展灵活 | 文档偏英式、示例少；社区规模小于 Postfix |
| OpenSMTPD | OpenBSD 团队维护，聚焦安全 | 代码基洁，配置简洁 | 功能覆盖不及 Postfix/Exim，需要额外组件补齐 |
| Mailcow (Dockerized) | 基于 Docker Compose 的一体化栈，含 Postfix/Dovecot/SOGo 等 | 一键部署、带管理面板、内置 ACME、灰名单 | 占用资源较高，升级需跟随发行版；需维护 Docker 主机安全 |
| Mailu | 轻量化 Docker 邮件栈 | 组件可裁剪，Helm Chart 支持 K8s | 需要熟悉容器网络/持久化；社区规模中等 |
| iRedMail | 安装脚本形式，可选 OpenLDAP/MariaDB | 快速交付、文档完备、商用版本含支持 | 免费版配置自由度较低；升级需跟随脚本节奏 |
| Modoboa | Django 管理面板 + 部署脚本 | 带 Web UI、监控 Dashboard、API | 项目节奏较慢，对 Python 依赖较强 |

### 托管/云服务
- **Amazon SES + WorkMail**：SES 适合事务/批量邮件，可与 WorkMail 或第三方 IMAP 服务结合；支持 SPF/DKIM 自动化与 EventBridge 事件。需 AWS 账号与配额审批。
- **Google Workspace / Gmail API**：可靠性高，自带反垃圾、日志审计；适合企业办公邮件。限制批量发送（每日配额 2k～5k），事务型场景需额外服务。
- **Microsoft 365 Exchange Online**：与 AD/Entra ID 深度集成，适用已有微软栈。需要 EOP/Defender 配置才能达到高安全。
- **Oracle Cloud Email Delivery / Azure Communication Services Email**：适合已有对应云资源的团队，计费较低但生态相对新。

### SaaS/事务邮件服务
- **SendGrid / Mailgun / SparkPost / Postmark**：API + SMTP Relay，带统计、模板、Webhook；按量计费，可快速集成。
- **ZeptoMail (Zoho)**：价格友好，含基于事件的 Webhook，与 Zoho 生态互通。
- **国内厂商**：阿里云邮件推送、腾讯云 SES、网易云信等，可满足本地合规、备案、短信联动需求。

### 推荐路径（针对 AGS 场景的初步判断）
1. **短期**：如需快速具备可靠收发与事务通知，可采用 SaaS（SendGrid/Mailgun）作为事务通道 + Google Workspace/Exchange Online 承担办公邮箱，降低自建复杂度。
2. **中期**：若需掌控全部数据、与内部账号体系深度集成，可评估 Mailcow / Mailu 这类容器化方案，结合 Terraform/Ansible 固化部署流程，并同步规划监控、备份、日志链路。
3. **长期**：若邮件量大且对定制流程（如内容审计、自动归档、S/MIME）有强需求，可基于 Postfix + Dovecot 打造定制栈，逐步引入自研策略服务。

### 下一步行动建议
- 明确业务侧邮件类型（事务通知、营销、办公协作）与体量峰值。
- 选定 2 套候选方案（如 SendGrid + Workspace、Mailcow 自建），制作 PoC 验证部署可行性、交付时间线、运行成本。
- 梳理合规要求（域名归属、日志留存、出海合规）并映射到配置项（SPF/DKIM/DMARC、TLS 强制策略、DLP 需求）。
- 规划监控与告警（队列深度、退信率、Spam Score）以及升级/补丁流程，避免成为长期运维负担。
