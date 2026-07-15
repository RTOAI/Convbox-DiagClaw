# Convbox-DiagClaw

由 [RTOAI](https://www.rto.ai/) 维护。

[English](README.md)

Convbox-DiagClaw 是面向 DTC 电商分析的开源 Agent Skill。它基于 Convbox
第一方归因数据，完成增长、广告投放、创意、站内转化、归因差异和利润诊断。

> **当前状态：Preview。** 适合能力验证和内部分析流程。涉及预算、出价、广告
> 和页面调整的建议必须经过人工审核后执行。

## 核心能力

- 日报、周报和增长健康诊断
- ROAS 下降、CPA 上升和 Campaign 异常分析
- 渠道与 Campaign 预算分配
- 广告平台与第一方归因差异分析
- 创意表现、素材疲劳和广告质量分析
- 站内漏斗、落地页承接和加购异常分析
- 利润质量和再营销增量分析
- API 凭证、接口连通性和响应结构自检

示例问题：

```text
为什么上周 Meta ROAS 降低了？
哪些渠道应该增加预算？
用户主要卡在站内漏斗的哪一步？
为什么 Google Ads 和店铺收入对不上？
```

## 目录结构

```text
.
|-- SKILL.md                 # Agent 入口、路由和安全边界
|-- functions.md             # 数据契约和场景目录
|-- access.yaml              # Convbox API 请求与响应字典
|-- plans/                   # 原子分析方案
|-- utilities/
|   `-- config-health-check/ # 配置、连通性和 Schema 自检
|-- CONTRIBUTING.md
|-- SECURITY.md
`-- LICENSE
```

## 使用条件

- 支持读取 `SKILL.md` 并发起 HTTPS 请求的 AI Agent
- 已开通 Convbox 并获得有效 API Key
- 仅运行健康检查工具时需要 Python 3.10+ 和 PyYAML 6.x

本仓库的开源许可证只覆盖技能文件和工具代码。托管的 Convbox API 是独立服务，
仍需有效账户和 API Key，并受对应服务条款约束。

## 安装

使用开放的 Agent Skills CLI 全局安装（需要 Node.js 18+）：

```bash
npx skills add RTOAI/convbox-diagclaw -g
```

安装程序会检测支持的 Agent，并提示选择安装目标。如需为 Codex 手动安装：

```bash
git clone https://github.com/RTOAI/convbox-diagclaw.git \
  ~/.codex/skills/convbox-diagclaw
```

对于不支持 `npx skills` 的其他 Agent，请按其文档将仓库克隆到对应技能目录，
或将技能根目录指向本仓库。

配置环境变量，不要把真实 Key 写入可能提交的文件：

```bash
export CONVBOX_API_KEY="your-key"
```

Windows PowerShell：

```powershell
$env:CONVBOX_API_KEY = "your-key"
```

## 验证安装

```bash
python -m pip install -r requirements.txt
python utilities/config-health-check/config_health_check.py --config-only
python utilities/config-health-check/config_health_check.py \
  --recent-window 7 --strict
```

健康检查不会打印 API Key，只会报告 `OK`、`WARN`、`FAIL` 或 `SKIP`。

## 工作方式

1. `SKILL.md` 识别用户意图和业务前置条件。
2. `functions.md` 确定场景、接口、权限和开发状态。
3. `access.yaml` 定义精确的接口字段和口径。
4. `plans/` 中对应方案完成数据准备、比较、诊断和行动建议。
5. 输出中列出实际调用的 Plans，并明确数据或业务输入限制。

## 数据与安全边界

- 只消费 Convbox API 返回的聚合数据，不执行用户级 ETL。
- 平台透传数据只用于差异比较，不能直接与第一方归因指标相加。
- 利润分析需要成本配置；精确出价建议必须确认毛利率，不能自行假设。
- 模型输出存在差异，高影响建议必须由人工和广告平台数据共同复核。
- Issue 和 Pull Request 中禁止提交客户数据、API 响应、账户 ID 或真实 Key。

场景是否可用以 [`functions.md`](functions.md) 的 **Development status** 为准。
存在 Plan 文件不代表该场景已经达到生产稳定状态。

## 参与贡献

请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。涉及指标口径、接口字段或判断阈值的
修改，必须附来源和不含客户数据的可复现测试用例。

## 许可证

技能文件和工具代码采用 [MIT-0](LICENSE) 许可证。该许可证不授予 Convbox
名称或 Logo 的商标使用权。
