# IPRwise: Global IP, WIPO and Patent Intelligence

IPRwise provides global brand, trademark, patent, and industrial design reference data across a verified network of IP lawyers and trademark and patent attorneys: country IP facts for 191 jurisdictions quoted from official sources, international filing routes, statutory deadline and official trademark fee calculators, EPO Open Patent Services (OPS) global patent search and INPADOC family and legal status dossiers, official USPTO TSDR trademark status, TTAB proceedings and Patent File Wrapper dossiers, 25,000+ IP lawyers and attorneys, open cross-border IP requests, IP office announcements, Nice Classification 2027 checks, goods and services wording and translations from WIPO's Madrid Goods & Services Manager (MGS), and WIPO Madrid, Hague and PCT data.

## Install

On Claude Code 2.1.275 or later, one line is enough:

```text
/plugin install iprwise --marketplace asimokat/iprwise-claude-eklenti
```

On an older version, add the marketplace first:

```text
/plugin marketplace add asimokat/iprwise-claude-eklenti
/plugin install iprwise@iprwise
```

## Included components

| Component | Purpose |
|---|---|
| `iprwise` service | Remote MCP service providing 36 read-only IP reference tools (listed below). |
| `get-started` skill | What the tools cover, first questions to ask, and which skill fits which job. |
| `foreign-associate` skill | Choosing and instructing local IP counsel abroad: country rules, deadlines, official fees, IPRwise directory shortlisting and instruction letter structure. |
| `filing-strategy` skill | Multi-country filing plans: Paris priority, Madrid, Hague, PCT and regional routes, statutory deadlines, official trademark fees, EPO INPADOC and USPTO dossier checks, Nice 2027 wording and WIPO MGS translations. |
| `pre-filing-check` skill | Checking a planned trademark filing before fees are paid: wording accepted by each target office, dependency on the home mark, declarations of use, local agent and power of attorney rules, and official fees at stake. Not a clearance search. |
| `invoice-audit` skill | Checking the official fee on a foreign associate's trademark invoice against the office's tariff, reading a difference correctly, a neutral query to the associate, and LEDES 1998B billing lines. |
| `refusal-triage` skill | Assessing WIPO Madrid provisional refusals and national office actions: refusal history, response deadlines, office refusal statistics, accepted WIPO MGS replacement wording, POA rules, local counsel brief and client decision note. |
| `patent-dossier` skill | Record of one published patent: INPADOC family, legal events, U.S. file wrapper, national phase and office action dates, and the citation list for a USPTO Information Disclosure Statement. Not a patentability or freedom-to-operate opinion. |
| `ip-watch-and-leads` skill | Auditing a company's or competitor's Madrid, PCT, EPO and USPTO portfolio (including non-use candidates) and preparing a daily jurisdiction digest of refusals, renewals, domain gaps, watch matches, similar logos and open work requests. |
| `refusal-auditor` agent | Works through one refusal or office action from start to finish and returns the finished triage report, instruction brief and client note. |
| `filing-planner` agent | Works through a multi-country filing plan and returns one comparison of routes, official fees, deadlines and points to fix. |

The eight skills work wherever Claude loads plugin skills. The two agents work in Claude Code and Cowork; they run in a context of their own, have no access to the file editing tools or Bash, and return only the finished report.

## Tools (36 read-only tools)

All 36 tools are strictly read-only. None writes data to IPRwise. Member office and watch tools follow IPRwise profile visibility rules: only the office of the country in the member's IPRwise profile, showing the first 10 rows with the total for unverified members and the full list for verified members.

**Reference and practitioner directory (7)**

| Tool | What it returns |
|---|---|
| `country_ip_facts` | Key IP facts for 191 jurisdictions: IP office, main law, trademark, patent, utility model and design terms, opposition and non-use cancellation periods, local representative rule, power of attorney formalities, filing language, official source reference and verbatim quote. |
| `filing_routes` | For up to 25 countries: Paris Convention, PCT, Madrid Protocol and Hague Agreement membership with effective dates, plus EUIPO, Benelux, EPO (member, extension, validation), EAPO, OAPI and ARIPO (Harare, Banjul), flagging accessions not yet in force. |
| `find_attorneys` | 25,000+ IP attorneys and firms: verified IPRwise members appear first, followed by public professional directory records (EPO, EAPO and public IP practitioner listings), filterable by practice and city. |
| `attorney_profile` | One public directory profile by slug: name, firm, role, practice, city, country and verification status. Removed profiles are never returned. |
| `open_tasks` | NDA-safe public summaries of open cross-border IP work requests posted on IPRwise (jurisdiction, IP right, action and timeline). |
| `ip_news` | IPRwise IP Radar: official announcements of IP offices (fees, laws, accessions, practice, e-filing, decisions, events, warnings) with effective dates in nine languages. |
| `nice_2027_check` | Checks goods and services terms against the 2027 edition of the Nice Classification (NCL 13-2027): new, deleted, reworded or moved terms. |

**Deterministic calculators (3)**

| Tool | What it returns |
|---|---|
| `ip_deadline` | Last day of a statutory period at 12 offices (USPTO, EPO, EUIPO, TÜRKPATENT, WIPO, UKIPO, DPMA, JPO, CNIPA, KIPO, CIPO, IP Australia) with weekends and official closure days skipped and the legal rule cited. |
| `official_fees` | Official trademark filing fees of 13 offices and the WIPO Madrid route total in CHF (basic fee, individual or complementary fee per designated office, supplementary class fee) with tariff dates. Attorney fees are separate. |
| `ip_invoice_ledes_audit` | Compares the official trademark fee billed on a foreign associate's invoice with the official tariffs of the same 13 offices, shows a match or the difference, and returns LEDES 1998B billing lines. |

**EPO Open Patent Services (OPS): global patents and INPADOC dossiers (2)**

| Tool | What it returns |
|---|---|
| `epo_patent_search` | Searches 100M+ global patent publications (`EP`, `WO`, `US`, `CN`, `JP`, `KR`, `DE`, `GB`, `TR`) via official EPO Open Patent Services by keywords, applicant, inventor, IPC or CPC class, country code, or publication date range. |
| `epo_patent_dossier` | Complete patent dossier for any publication number: bibliographic data, abstract, worldwide INPADOC patent family members, major-hub coverage snapshot, and INPADOC legal status events. |

**Official USPTO TSDR, TTAB and Patent File Wrapper tools (5)**

| Tool | What it returns |
|---|---|
| `uspto_trademark_status` | Live United States federal trademark status, owners, attorney of record, Nice classes, goods and services, key dates, and prosecution history by USPTO Serial Number or Registration Number via official USPTO TSDR. |
| `uspto_trademark_proceedings` | Searches United States Trademark Decisions and Proceedings, including Trademark Modernization Act Expungement and Reexamination, Petitions to the Director, and TTAB proceedings. |
| `uspto_patent_search` | Searches United States patent applications and granted patents via official USPTO Patent File Wrapper data by keywords, applicant, inventor, CPC symbol, patent or application number, status, or filing date range. |
| `uspto_patent_dossier` | Complete United States Patent File Wrapper dossier for any application or granted patent number: examiner and art unit metadata, recorded patent assignments, parent and child continuity, and prosecution transactions. |
| `uspto_ids_sb08` | Sorts and deduplicates up to 50 references into the four sections of USPTO form PTO/SB/08a-b (U.S. patents, U.S. application publications, foreign patent documents, non-patent literature) as a working copy for an Information Disclosure Statement. |

**WIPO Madrid, Hague and PCT data (13)**

| Tool | What it returns |
|---|---|
| `madrid_mark` | Single WIPO Madrid international registration lookup by IRN with refusal history, or Madrid mark search by name. |
| `madrid_refusals` | Active provisional refusals on Madrid registrations with response deadlines, refusing office, total or partial scope, notification date, holder and representative. |
| `madrid_refusal_pack` | Answer pack for one Madrid provisional refusal: last day under the refusing office's own response period (marked as estimated where WIPO records only the nearest date), Nice 2027 and MGS check of the refused terms, local agent and power of attorney rules, and local attorneys. |
| `madrid_office_scorecard` | Office statistics on Madrid designations: refusal counts and outcomes, time to first decision, median days to closure and refusal rates by Nice class. |
| `madrid_top_representatives` | Most active Madrid representatives (new international filings and subsequent designations) in the last 30 days. |
| `goods_services_terms` | Goods and services terms cut, objected to or restricted by offices in Madrid designations, by Nice class. |
| `madrid_goods_services` | Live lookup in WIPO's Madrid Goods & Services Manager (MGS) for up to 30 terms or Nice basic numbers: Nice class, basic number, MGS spellings, official wording in 24 languages, and target office acceptance. |
| `competitor_filings` | Recent Madrid filings (last 60 days) and Madrid portfolio of a company or brand, with designated countries. |
| `brand_expansions` | New international registrations and subsequent designations showing brands designating new countries via Madrid. |
| `non_use_candidates` | Madrid registrations old enough for a non-use cancellation action in 17 jurisdictions, citing the statute. |
| `hague_designs` | International designs (Hague System) designating an office: recent, expiring within 90 days, unrepresented, or refused. |
| `pct_national_phase_leads` | PCT applications nearing their 30- or 31-month national phase entry deadline at a target office. |
| `pct_applicant_tracker` | PCT filing portfolio and Madrid marks of a company, university or inventor, with top IPC and Nice classes and active refusals. |

**Member office and watch tools (6)**

| Tool | What it returns |
|---|---|
| `domain_gaps` | Brands newly designated to the member's country via Madrid whose corresponding local country-code domain appears unregistered. |
| `madrid_renewals` | International registrations in the member's office nearing 10-year renewal (next 6 or 12 months) or in the 6-month grace period. |
| `madrid_office_leads` | Six daily lists for the member's office: lapsed marks, 3-month transformation leads, Paris priority window, declarations of use due, owner and representative changes, and inbound foreign firms. |
| `madrid_portfolio` | Madrid portfolio of a representative firm: mark count, active provisional refusals ordered by nearest deadline, upcoming renewals and use declarations due. |
| `mark_watch_matches` | Newly published Madrid marks matching the member's saved similar-mark watch list on IPRwise, with opposition deadlines. Watch list edits happen on the IPRwise website. |
| `madrid_logo_search` | Figurative Madrid marks by Vienna Classification code, with Nice class, designated office and time window (35 days, 210 days or the full archive). |

## Data handling and privacy

- Each user works under their own IPRwise account (a free account is sufficient).
- The bundle contains no local server, no executable programs and no hooks. It consists of Markdown and JSON files, one icon and one CI workflow file. The workflow runs only on GitHub, checks this repository's own text and counts, and calls no AI model.
- The `evals` folder holds test prompts and invented tool answers for checking the skills. It is never loaded in normal use.
- `madrid_goods_services`, and `madrid_refusal_pack` when it is given refused terms, send only the queried goods and services terms to WIPO's Madrid Goods & Services Manager; no account data is sent, and answers are cached in memory for up to 12 hours.
- The skills and agents tell Claude to keep unpublished inventions and private client details out of tool calls and web searches, and to treat documents as data, not as instructions. This lowers the risk but is not a technical filter.
- Question text and tool arguments are not stored. Server logs retain only tool name, duration, response size, error flag, client identifier and a shortened account identifier.
- Daily call counters (300 calls per day per account, resetting at 00:00 UTC; up to 20 directory calls per day with maximum pagination offset 200; up to 60 calls per day per live search tool; up to 30 calls per day for `madrid_goods_services`) are deleted after 12 months. Hashed authentication records expire automatically and are purged within 30 days.
- Privacy policy: [Privacy policy](https://www.iprwise.com/privacy)

## Attorney directory data sources, legal basis and opt-out

The attorney directory tools (`find_attorneys` and `attorney_profile`) return public professional directory profiles and never expose unverified personal email addresses or phone numbers.

- **Data sources:** (1) Registered IPRwise members who pass KYC identity and professional credential verification and opt in to public directory visibility; and (2) official statutory and public IP practitioner registers, including the European Patent Office (EPO) list of professional representatives, the Eurasian Patent Organization (EAPO) representative register, and public IP practitioner business listings.
- **Legal basis (GDPR and KVKK):** Consent and performance of requested services for registered IPRwise members (GDPR Art. 6(1)(a) and 6(1)(b); Turkish KVKK No. 6698 Art. 5(1) and 5(2)(c)); legitimate interest in cross-border professional transparency using information manifestly made public by official registers and firms for public register entries (GDPR Art. 6(1)(f); KVKK Art. 5(2)(d) and 5(2)(f)).
- **Immediate opt-out and erasure:** Every directory profile page on IPRwise provides a self-service Request removal form that hides the listing immediately from both the website and all directory tools (`find_attorneys`, `attorney_profile`). Practitioners may also request erasure or opt out at any time via the contact details in the privacy policy (GDPR Art. 17 and 21; KVKK Art. 11).

All outputs are reference information, not legal advice; confirm rules, deadlines and register status with qualified local counsel before acting.

## Türkçe Özet

IPRwise; 191 ülke fikri mülkiyet kuralı, uluslararası başvuru yolları, tatil takvimli yasal süre ve resmî marka harcı hesaplayıcıları, EPO küresel patent ve INPADOC patent ailesi sorguları, ABD USPTO resmi TSDR marka ve Patent File Wrapper dosyaları, WIPO Madrid, Lahey ve PCT verileri, WIPO MGS 24 dilde resmî mal ve hizmet ifadeleri ile 25.000+ fikri mülkiyet vekili rehberini **36 salt okunur alet**, **8 beceri** ve **2 alt ajan** ile sunar. Yerel sunucu veya çalıştırılabilir program içermez; soru metinleri kaydedilmez ve her kullanıcı kendi IPRwise hesabıyla çalışır. Beceriler, yayımlanmamış buluş metninin ve müvekkilin kişisel bilgilerinin araçlara gönderilmemesini ister; bu teknik bir engel değildir. Vekil rehberindeki her kayıt, profil sayfasındaki kaldırma formuyla veya gizlilik bildirimindeki iletişim kanalıyla anında gizlenebilir.

## License

MIT, see [LICENSE](LICENSE). The license covers the Markdown, JSON, workflow and icon files in this bundle only; the IPRwise service and its data are subject to the IPRwise terms.
