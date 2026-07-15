# Convbox-DiagClaw

Maintained by [RTOAI](https://www.rto.ai/).

[简体中文](README.zh-CN.md)

An open Agent Skill for diagnosing DTC ecommerce growth, paid media,
attribution, profit, creative performance, and onsite conversion with
Convbox first-party attribution data.

> **Status: Preview.** The skill is suitable for evaluation and internal
> analyst workflows. Recommendations are advisory and require human review
> before changing bids, budgets, campaigns, or storefronts.

## What It Does

Convbox-DiagClaw routes natural-language questions to focused analysis
plans. It compares ad-platform reporting with first-party attribution and
produces evidence-backed findings and next steps.

Representative workflows include:

- Growth health and daily or weekly performance reviews
- ROAS decline, CPA increase, and campaign anomaly diagnosis
- Channel and campaign budget allocation
- Attribution discrepancy and tracking-health analysis
- Creative performance, fatigue, and ad quality analysis
- Site funnel, landing-page reception, and add-to-cart diagnosis
- Profit quality and retargeting incrementality analysis

Example prompts:

```text
Why did Meta ROAS drop last week?
Which channels should receive more budget?
Where are customers dropping out of the onsite funnel?
Why do Google Ads and store revenue disagree?
```

## Design Principles

- **First-party truth first:** scaling decisions use Convbox `roas`; platform
  `ad_net_roas` is comparison data, not a substitute.
- **No conclusions from missing data:** empty or uninstrumented dimensions are
  reported as limitations.
- **Consistent caliber:** comparisons use the same attribution model, goal, and
  date-window length.
- **Human execution:** the skill recommends actions but does not modify ad or
  commerce platforms.
- **Credential isolation:** `CONVBOX_API_KEY` is read from the environment and
  must never be written to prompts, logs, or repository files.

## Repository Layout

```text
.
|-- SKILL.md                 # Agent entry point, routing, and safety rules
|-- functions.md             # Data contracts and scenario catalog
|-- access.yaml              # Convbox API request and response dictionary
|-- plans/                   # Atomic analysis blueprints
|-- utilities/
|   `-- config-health-check/ # Credential, connectivity, and schema checker
|-- CONTRIBUTING.md
|-- SECURITY.md
`-- LICENSE
```

## Requirements

- A skill-capable AI agent that can read `SKILL.md` and make HTTPS requests
- A Convbox account with a valid API key
- Python 3.10+ and PyYAML 6.x only when using `config-health-check`

The hosted Convbox API is a separate service. This repository's open-source
license does not grant API access or override the service terms associated
with a Convbox account.

## Installation

Install globally with the open Agent Skills CLI (Node.js 18+):

```bash
npx skills add RTOAI/convbox-diagclaw -g
```

The installer detects supported agents and lets you choose the target. To
install manually for Codex instead:

```bash
git clone https://github.com/RTOAI/convbox-diagclaw.git \
  ~/.codex/skills/convbox-diagclaw
```

For another agent client without `npx skills` support, clone the repository
into that client's documented skill directory or point the client at this
repository root.

Configure the API key in the process environment. Never add the real value to
an `.env` file that may be committed.

macOS or Linux:

```bash
export CONVBOX_API_KEY="your-key"
```

Windows PowerShell:

```powershell
$env:CONVBOX_API_KEY = "your-key"
```

## Verify The Installation

Install the optional health-check dependency and validate local configuration:

```bash
python -m pip install -r requirements.txt
python utilities/config-health-check/config_health_check.py --config-only
```

Probe the documented API endpoints with a recent window:

```bash
python utilities/config-health-check/config_health_check.py \
  --recent-window 7 --strict
```

The checker never prints the API key. It reports `OK`, `WARN`, `FAIL`, or
`SKIP` for each check.

## How Analysis Is Routed

1. `SKILL.md` identifies the user's intent and business prerequisites.
2. `functions.md` selects the scenario, data interfaces, tier, and readiness.
3. `access.yaml` defines the exact API request and response fields.
4. The matching file in `plans/` defines data preparation, comparison,
   diagnosis, and recommended next steps.
5. The agent reports plans used and states any data or business-input limits.

## Data And Safety Boundaries

- The skill consumes aggregated Convbox API responses; it does not perform
  customer-level ETL.
- Platform passthrough endpoints are for discrepancy analysis and must not be
  added directly to first-party attribution metrics.
- Profit analysis requires configured cost data. Bid-target analysis requires
  a confirmed gross margin or an explicit user assumption.
- Outputs can vary by model. Validate high-impact recommendations with a human
  analyst and the relevant platform before execution.
- Do not include customer exports, API responses, account IDs, or validation
  evidence in issues or pull requests.

## Project Status

Scenario readiness is authoritative in the **Development status** column of
[`functions.md`](functions.md). Existing plan files may still be marked
`In-dev`; the presence of a plan does not by itself mean production readiness.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes to metric caliber, API fields,
or recommendation thresholds must include the source and a reproducible test
case that contains no customer data.

## Security

Do not open a public issue for leaked credentials, unauthorized data exposure,
or API authorization problems. Follow [SECURITY.md](SECURITY.md).

## License

The repository is available under the [MIT-0 license](LICENSE). Access to the
hosted Convbox API is separate and requires an authorized account.

Convbox names and logos are trademarks of RTOAI. MIT-0 grants no trademark
rights.
