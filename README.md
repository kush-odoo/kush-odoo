<p align="center">
  <img src="assets/banner.svg" alt="Kush Shah, Software Engineer at Odoo" width="100%">
</p>

<p align="center">
  <a href="https://linkedin.com/in/16kush"><img src="https://img.shields.io/badge/LinkedIn-16kush-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://16kush.github.io"><img src="https://img.shields.io/badge/Portfolio-16kush.github.io-714B67?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="https://github.com/16kush"><img src="https://img.shields.io/badge/Personal_account-@16kush-24292f?style=for-the-badge&logo=github&logoColor=white" alt="Personal GitHub"></a>
  <a href="https://github.com/odoo/odoo/pulls?q=is%3Apr+author%3Akush-odoo"><img src="https://img.shields.io/badge/My_PRs-odoo%2Fodoo-017E84?style=for-the-badge&logo=odoo&logoColor=white" alt="My pull requests on odoo/odoo"></a>
</p>

## Hi, I'm Kush 👋

I've been a Software Engineer at **Odoo** since January 2024, based in Ahmedabad, India. This is my work account: I build and fix the Odoo framework and its business apps, and on the side I build AI tooling that makes Odoo development faster and safer. My personal projects live on [@16kush](https://github.com/16kush).

```python
class Kush(models.Model):
    _name = "odoo.engineer"

    since = fields.Date(default="2024-01")
    focus = fields.Char(default="Services apps: Planning, Field Service, Helpdesk, Timesheets, Project")
    stack = fields.Char(default="Python · PostgreSQL · OWL · JavaScript")
    side_quest = fields.Char(default="Agent skills that know Odoo as well as a senior dev")
```

## 🧩 What I work on at Odoo

**The core product.** Fixes and improvements in the framework and the business apps, reviewed and merged through Odoo's own pipeline:

| Area | Examples of the work |
| --- | --- |
| **Web client** | List view group totals aligned with their column widgets, a mobile layout fix in the kanban examples dialog |
| **Project & Timesheets** | Burndown chart limited to the project's own stages, calendar filters that work for users without HR rights, removing an obsolete service |
| **Stock & Sales** | Context reload through the bus when user groups change, cleaner margin views across sales and timesheets |

→ [All my pull requests on odoo/odoo](https://github.com/odoo/odoo/pulls?q=is%3Apr+author%3Akush-odoo)

**The services apps.** Day to day I work in Planning, Field Service, Helpdesk, Timesheets and Project: shift scheduling, flexible and duration-based working hours, SLAs, timesheet validation and billing, and multi-company behaviour across all of them.

**Before that: client projects.** I started in Odoo's offshore development services, working with 15+ partners in 5+ countries:
- 🚚 **Zero-data-loss migration** of a production database from Odoo 14 to 17, with automated schema and data reconciliation checks and a rehearsed rollback.
- ⚡ **PostgreSQL tuning** of queries and indexes on multi-company data, cutting peak server load by up to **85%**.
- 📦 **Linear-programming model** in Inventory that cut storage costs by **70%**, rewritten as a dependency-free solver for less than 5% extra server load.
- 💳 **Bank payment integration** (IMPS, NEFT, RTGS) with strict payload validation and idempotent transactions.
- 🧱 **20+ OWL customizations**, stock ageing and valuation reports, and CRM tuned for 300+ users.

## 🧠 Odoo knowledge I bring

| | |
| --- | --- |
| **ORM & performance** | N+1 queries, prefetching, `_read_group`, computed-field cost, indexes, `assertQueryCount` before and after |
| **Security & multi-company** | Access rules and record rules, `sudo()` only where needed, the record's company and not the user's, portal routes |
| **Web client** | OWL components, views and widgets, Owl 2 to Owl 3 migration, HOOT tests |
| **Quality** | Regression test first, proven to fail without the fix; `TransactionCase`, `Form`, tours; forward-port aware fixes |
| **Upgrades** | Version-to-version migrations, data reconciliation, the API changes between 17.0 and master |

## 🤖 Making AI useful for Odoo developers

Open source, used daily on the Odoo codebase:

<table>
<tr>
<td width="33%" valign="top">

### [odoo-skills](https://github.com/kush-odoo/odoo-skills)
Six agent skills for Odoo work: bug analysis against git history, dead-code cleanup, senior design review, "prove it" habits, Owl 3 migration specs, and a domain expert for the services apps that relearns itself from the current code.

[Guided tour →](https://kush-odoo.github.io/odoo-skills/)

</td>
<td width="33%" valign="top">

### [odoo-test-guideline](https://github.com/kush-odoo/odoo-test-guideline)
When to add, extend or skip a test, at which level (Python, HOOT or tour), and which existing tests can go. Built from a read of the whole suite: **~38,200 Python tests, 23,400 HOOT tests, 1,800 tours**. Evaluated on real cases: **4/4 with the skills on the case that separates them, 0/4 without**. Ships with `odoo-test-check`, scripts that lint the tests you changed, find where a new test belongs and rank where a run spends its time.

[Summary page →](https://kush-odoo.github.io/odoo-test-guideline/artifact.html)

</td>
<td width="33%" valign="top">

### [agentic-workbench](https://github.com/16kush/agentic-workbench)
The setup behind them, shared by Claude Code, Gemini CLI and Antigravity: **7 tiered subagents**, a hunt → verify in a browser → archive bug pipeline, cross-model second opinions, and browser QA driven by plain-language flow files that use Odoo the way a person does, and guardrails written as code: one permission policy for three CLIs, a command guard that sees through subshells and wrappers, sandboxing, secret and PII redaction, and a lessons log that turns every repeated mistake into a rule.

[Session manager →](https://github.com/16kush/agent-session-manager)

</td>
</tr>
</table>

## 🧭 How I work

- **Prove it before saying done.** A regression test that fails without the fix, a fresh run after the change, numbers before and after an optimization.
- **Smallest diff that solves it.** No drive-by reformatting; the why goes in the commit body, so the next person and the forward-port bot have it.
- **Fix the cause, not the symptom.** Narrow where the bug happens, check every way the value can change, then pick the layer that owns the fix.
- **Make the rule a tool.** When I catch the same mistake twice, it becomes a skill, a lint rule or a hook, and it gets an eval so I can tell whether it helps.

## 🛠️ Tech I use

<p>
  <img src="https://img.shields.io/badge/Odoo-714B67?style=flat-square&logo=odoo&logoColor=white" alt="Odoo">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/OWL-017E84?style=flat-square" alt="OWL">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Gemini_CLI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini CLI">
</p>

## 📌 Also on this account

- [**market-lab**](https://github.com/kush-odoo/market-lab): an NSE market dashboard you run on your own computer, with sector maps, swing backtests and research notes. Educational, not investment advice.

---

<p align="center"><sub>B.E. in Information and Communication Technology, Adani Institute of Infrastructure Engineering (CGPA 8.95) · Always happy to talk about Odoo, PostgreSQL or agent tooling.</sub></p>
