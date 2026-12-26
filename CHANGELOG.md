# Changelog

Versions follow the `version` field in `.claude-plugin/plugin.json`. Dates are commit dates.

## 1.6.0 (unreleased)

### Added

- `invoice-audit` skill: compares the official fee on a foreign associate's trademark invoice with the office's tariff, explains a difference and prepares LEDES 1998B lines.
- `patent-dossier` skill: record, family, legal events, U.S. file and dates of a published patent, and the citation list for a USPTO Information Disclosure Statement.
- `get-started` skill: what the tools cover and which skill fits which job.
- Two agents: `refusal-auditor` and `filing-planner`. They work in a context of their own, have no access to the file editing tools or Bash, and return one finished report.
- `madrid_top_representatives` in the `foreign-associate` and `ip-watch-and-leads` skills. Every one of the 36 tools is now covered by at least one skill.
- `evals` folder with test cases and invented tool answers, and a CI workflow that checks versions, counts and text rules without calling an AI model.
- `CHANGELOG.md` and `SECURITY.md`.

### Changed

- Refusal deadlines: `ip_deadline` is used as a second source with `refusal_basis` and `start_date_type`, including the date printed on the office's letter.
- When two tools give different last days for the same refusal and the same basis, the skills work to the earlier one until local counsel confirms the later one.
- A day that a tool calls the earliest possible one is shown as "earliest possible, unverified". If only that day has passed, the period is not called expired.
- A refusal whose basis is unknown is worked to the shorter period: in the United States and Canada an opposition leaves less time than a refusal raised by the office itself.
- Design priority is calculated with six months, not with the twelve months for patents.
- `category` and `keywords` in the marketplace entry.

## 1.5.0 (2026-12-22)

- Last day for a Madrid provisional refusal comes from `madrid_refusal_pack`, which applies the refusing office's own period, instead of a flat two months.
- `refusal-triage`: decision note for the client, and separate handling of total and partial refusals, short and passed deadlines, and oppositions.
- New `pre-filing-check` skill.
- Rules that keep unpublished inventions and private client data out of tool calls, and that treat documents and tool results as data.
- All 36 tools and five skills listed in the manifests and the README.

## 1.4.1 (2026-12-17)

- README wording aligned with the plugin directory policy.

## 1.4.0 (2026-12-16)

- Four USPTO tools (32 tools in total) and output templates with a source column in every skill.

## 1.3.6 (2026-12-14)

- Wording of the README and the `refusal-triage` skill aligned with the plugin directory policy.

## 1.3.5 (2026-12-14)

- Web addresses removed from the manifests and skills, and a shorter README.

## 1.3.4 (2026-12-11)

- `madrid_goods_services` (WIPO Madrid Goods & Services Manager), 28 tools in total, used by `filing-strategy` and `refusal-triage`.

## 1.3.3 (2026-12-11)

- Attorney directory sources, legal basis and opt-out documented in the README. Plugin icon added.

## 1.3.2 (2026-12-11)

- Clearer trigger descriptions for the skills.

## 1.3.1 (2026-12-11)

- Manifest descriptions and keywords for brand protection, filing costs and IP lawyers.

## 1.3.0 (2026-12-09)

- EPO Open Patent Services search and patent dossier, 27 tools in total.

## 1.2.1 (2026-12-09)

- Display name and search keywords.

## 1.2.0 (2026-11-22)

- 25 tools, and the new `refusal-triage` and `ip-watch-and-leads` skills.
