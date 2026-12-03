# Offer board, fall 2027

Full-time US roles for a May 2027 PhD, at employers that sponsor work visas, that pay about as much as the Amazon return offer or more. Quant trading roles are left out.

A GitHub Action rebuilds this board twice a day. Each run:

1. **Re-checks every role on the board.** It uses the employer's applicant-tracking record where it can (Greenhouse, Lever, Ashby, Workday), and otherwise reads the posting page. A role leaves the board after two runs in a row that say it is closed.
2. **Collects new postings from all sources.**
   - Free sources: the public job APIs of the companies in `config.yaml`, Google's careers search, NVIDIA's Workday search, and the speedyapply and Simplify new-grad trackers.
   - Claude web searches on a rotating set of queries.
3. **Drops anything already seen**, then applies cheap keyword rules (US only, no internships or managers, research or ML roles, PhD or new-grad or science signal).
4. **Screens the rest with Claude.** For each posting it estimates year-1 pay, judges fit with your CV, and checks location, level, visa terms and quant. It keeps only roles above or near your offer line.
5. **Updates the board and notifies you.** It writes `data/*.json`, the table below, and `docs/index.html`, and opens a GitHub issue listing new and closed roles. GitHub emails you about the issue.

## One-time setup

1. **Create a private repository** and push these files to it.
2. **Get an API key paid by your monthly credits.**
   - On claude.ai, open **Settings → Billing**, find **API credits**, and link a Claude Console organization. Max 20x includes $200 a month, which resets every billing cycle and doesn't roll over.
   - In the [Claude Console](https://platform.claude.com/), create a workspace just for this project and give it a spend limit, for example $120. Then create an API key in that workspace.
3. **Add the key as a repository secret** named `ANTHROPIC_API_KEY`: **Settings → Secrets and variables → Actions → New repository secret**.
4. **Run it once:** **Actions → Update offer board → Run workflow**. After that it runs on its own at about 8 AM and 8 PM Eastern.
5. **Make sure you get notified.** Check that you're watching the repository (**Watch → All activity** or **Custom → Issues**) so new-role issues reach your email.

If the commit step fails with a 403 error, open **Settings → Actions → General → Workflow permissions** and choose **Read and write permissions**.

## Signing in without an API key (workload identity federation)

The workflow can sign in to the Claude API with GitHub's own identity token, so no key is stored anywhere.

1. In the Claude Console, open **Settings → Workload identity → Connect workload → GitHub Actions**. Enter:
   - repository: `YOUR-USERNAME/offer-board`
   - branch: `main`

   Then open the rule the wizard created and set its **subject** to the string the **Check Claude
   sign-in** workflow (Actions tab) prints, of the form
   `repo:YOUR-USERNAME@OWNER-ID/offer-board@REPO-ID:ref:refs/heads/main`. GitHub gives repositories
   created after 2026-07-15 this "immutable" subject with the owner and repository IDs, the wizard
   still suggests `repo:YOUR-USERNAME/offer-board:ref:refs/heads/main`, and the match is exact, so
   with the old form every run reports `Authentication failed`.

   Two more things to fix on the same rule page:
   - Delete the two **Additional claim conditions** the wizard adds (`repository`,
     `repository_owner`). It writes them in lowercase, GitHub's token carries your username in its
     exact case, and the match is exact (History reason `match_claim_value_mismatch`). The subject
     already pins the repository and the branch.
   - Switch **Enable in all workspaces** off and pick the workspace this repository bills. With the
     toggle on, every request has to name a workspace (History reason `workspace_id_required`); the
     alternative is the repository variable `ANTHROPIC_WORKSPACE_ID` set to that workspace's
     `wrkspc_...` ID.
   - audience: `https://api.anthropic.com`
   - workspace: your `offer-board` workspace
2. Copy the rule ID (`fdrl_...`) and service account ID (`svac_...`) the wizard shows, and your organization ID from **Settings → Organization**.
3. In the repo, open **Settings → Secrets and variables → Actions → Variables** and add `ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID` and `ANTHROPIC_SERVICE_ACCOUNT_ID`.
4. Run **Check Claude sign-in** (Actions tab, free): it should print `EXCHANGE OK`. Screening in the board
   workflow then signs in the same way (its log shows no `WARN: screening failed ... WorkloadIdentityError` lines).
5. Delete the `ANTHROPIC_API_KEY` secret, then delete the key in the Console.

When the three variables are set, the workflow uses federation and ignores any API key. If a run reports `Authentication failed`, the Console's **Workload identity → History** tab shows which check failed: `match_subject_prefix` means the rule's subject is not the string the check prints, `match_claim_value_mismatch` means the lowercase claim conditions are still on the rule, `workspace_id_required` means the rule is enabled in all workspaces; no attempt listed at all means `ANTHROPIC_ORGANIZATION_ID` is not this organization's ID.

## Running it with Claude Code instead of an API key

The repo also works with Claude Code cloud sessions and routines.
- **Rules:** `CLAUDE.md` holds the rules and the inbox format.
- **Inbox:** whatever Claude finds goes into `data/inbox/`. `python -m scripts.ingest` merges it, and every workflow run does the same.
- **Network:** first set your cloud environment's **Network access** to **Full**. The default Trusted allowlist blocks job sites.

You can use it two ways:
- **Deep sweep, started by you.** Open a cloud session on this repo at claude.ai/code and say "Follow prompts/deep-sweep.md". It adds more companies to `config.yaml`, searches every employer, checks each posting on the employer's site, and commits.
- **Daily routine, no API key.** At claude.ai/code/routines, create a routine with:
  - prompt: "Follow prompts/daily-routine.md"
  - this repository
  - a daily schedule
  - the Full-network environment
  - **Allow unrestricted branch pushes** turned on for this repo, so it can commit to `main`

  Routines run on your plan's usage. If you use a routine, disable the GitHub workflow (**Actions → Update offer board → ⋯ → Disable workflow**) so only one of them updates the board.

## Cost

The free sources and link checks cost nothing.

Claude spending is estimated from every response and stops for the month at `ai.monthly_budget_usd` in `config.yaml` (default $100). A typical run is well under $1:
- about 30 web searches at $10 per 1,000,
- Haiku 5.5 for discovery,
- Sonnet 5.5 to screen roughly 10–60 new postings.

The README header shows month-to-date spend. To spend less, lower `queries_per_run` or `max_screen_per_run`, or set `screen_model` to `claude-haiku-5-5`.

## Viewing the board

- **On GitHub:** the tables below update on every run. Roles the board added in the last 7 days are listed first, then everything older by pay tier.
- **Full interactive page:** download `docs/index.html` and open it in a browser. It opens with a **New this week** section (roles added in the last 7 days, grouped by day, plus the roles that left the board), then **Everything else**, newest first. It has filters, the offer-line chart, and statuses and notes that save in that browser.
- **Interview prep:** `docs/train.html` (open it with `python -m scripts.train open`) is the training side of the repo: today's assignment, a code editor that runs the tests in the browser, flashcards, a timer for mock interviews, and progress tracking. In Claude Code, `/train` runs the daily session with Claude as the interviewer and `/mock` runs a timed problem. Content lives in `training/`; see `training/README.md`.

GitHub Pages isn't recommended here. On most plans, a Pages site from a private repository is still public on the internet, and this board includes notes about your background and visa needs.

## Tuning

Everything lives in `config.yaml`:

- **Offer line and tiers:** `offer_line_k`, `tiers`
- **Filters:** `filters`, which cover US only, visa sponsorship, quant firms, science companies and known sponsors
- **Companies whose job APIs are polled:** `sources`
- **Discovery queries:** `discovery_queries`
- **Budget and models:** `ai`

To re-screen everything after changing the rules, delete `data/seen.json` (it costs one larger run). To run locally:

```bash
pip install -r requirements.txt
python -m scripts.update --no-ai     # free sources and link checks only
ANTHROPIC_API_KEY=... python -m scripts.update
```

<!-- BOARD:START -->

**79 open roles** · 0 new this week · 20 above your $300K line · 59 near it · last run 2026-12-03 15:12 UTC · AI spend this month $0.41 of $100

Roles the board added in the last 7 days come first; the rest follow by pay tier.

### New this week

Nothing added since Nov 26.

### Above your offer line

| Company | Role | Location | Est. year-1 pay (vs offer) | Fit | H-1B | Posted |
|---|---|---|---|---|---|---|
| ByteDance Seed | [Research Scientist, Quantum Chemistry (Global Frontier Tech Program, 2027 start, PhD)](https://joinbytedance.com/search/7632426574734035253) | San Jose, CA | $300K–$450K (+25%) | ●●●●● | sponsors | Open now (2027-start req) |
| Periodic Labs | [Research Scientist / Research Engineer, Materials Data](https://jobs.a16z.com/jobs/periodic-labs/research-scientist-research-engineer-materials-data--ats-mn7ddw8dg6yjkd5er8t6hxq99x8e6krx) | Menlo Park, CA | $280K–$420K (+17%) | ●●●●● | says it sponsors | Sep 1, 2026 |
| D. E. Shaw Research | [Machine Learning Researcher and Engineer](https://apply.deshawresearch.com/careers/Register?pipelineId=597&source=DESRES+Website) | New York, NY | $400K–$600K (+67%) | ●●●● | says it sponsors |  |
| Thinking Machines Lab | [Research, Post-Training Evals](https://jobs.ashbyhq.com/thinkingmachines/602f2a99-34eb-4fde-9eec-b4945ee4aab6) | San Francisco, CA | $370K–$520K (+48%) | ●●●● | says it sponsors | 2026-08-27 |
| D. E. Shaw Research | [Force Field Developer](https://apply.deshawresearch.com/careers/Register?pipelineId=661&source=DESRES+Website) | New York, NY | $300K–$450K (+25%) | ●●●● | says it sponsors |  |
| Character.AI | [Research Engineer, Post-Training (All Industry Levels)](https://jobs.ashbyhq.com/character/449bf7c1-41d7-47a4-89a7-0ee0b31f5918) | Redwood City, CA or New York, NY | $280K–$450K (+22%) | ●●●● | **ask first** | 2024-01-24 |
| Periodic Labs | [Research Scientist, Data](https://jobs.ashbyhq.com/periodic-labs/d039ec58-a97d-47e1-b1e5-db003d772f77) | Menlo Park, CA | $280K–$420K (+17%) | ●●●● | says it sponsors | 2026-07-25 |
| ByteDance | [Research Scientist in Large Language Model (LLM) - Seed - Graduates - 2027 Start (PhD)](https://www.indeed.com/q-llm-researcher-jobs.html) not confirmed open lately | San Jose, CA | $250K–$450K (+17%) | ●●●● | sponsors |  |
| Thinking Machines Lab | [Research, Finetuning Science](https://jobs.ashbyhq.com/thinkingmachines/0a71cb88-068b-4ac6-9912-e498c49b1343) | San Francisco, CA | $370K–$520K (+48%) | ●●● | says it sponsors | 2026-09-16 |
| Thinking Machines Lab | [Research, Pre-Training Data](https://jobs.ashbyhq.com/thinkingmachines/27ec4240-9f70-4ebe-abc0-a7336358a9a4) | San Francisco, CA | $370K–$520K (+48%) | ●●● | says it sponsors | 2026-08-04 |
| Anthropic | [Research Scientist, Life Sciences (Computational Chemistry)](https://job-boards.greenhouse.io/anthropic/jobs/5461863008) | San Francisco, CA | $340K–$460K (+33%) | ●●● | says it sponsors | 2026-10-25 |
| Character.AI | [Research Engineer, AI Safety & Alignment](https://jobs.ashbyhq.com/character/a7ddb640-466f-4a1f-9a94-7465006aad05) | Redwood City, CA | $280K–$450K (+22%) | ●●● | **ask first** | 2025-10-03 |
| Chai Discovery | [Research Scientist, Pre-training Research](https://jobs.ashbyhq.com/chaidiscovery/953bc86e-e5fe-4912-bd7e-59f52f8f7df9) | San Francisco office | $280K–$450K (+22%) | ●●● | **ask first** | 2026-11-04 |
| ByteDance Seed | [Research Engineer Graduate, Seed Model AI Foundation Model Infrastructure (2027 start, PhD)](https://portfoliojobs.tcv.com/companies/bytedance/jobs/72958826-research-scientist-graduate-seed-ai-foundation-model-infrastructure-2027-start-phd) | Seattle, WA | $300K–$420K (+20%) | ●●● | sponsors | Spring 2026, still taking applications |
| TikTok | [Research Scientist/Software Engineer, Neural Graphics and World Models - Global Frontier Tech Recruitment Program - 2027 Start (PhD)](https://lifeattiktok.com/search/7668854153882011957) | San Jose, CA | $285K–$420K (+18%) | ●●● | sponsors | 2026-08-20 |
| TikTok | [(General Hire) Research Scientist Graduate(TikTok Recommendation) - 2027 Start (PhD)](https://lifeattiktok.com/search/7663388039600883973) | San Jose, CA | $285K–$420K (+18%) | ●●● | sponsors | 2026-08-03 |
| Periodic Labs | [Research Scientist / Research Engineer, Midtraining](https://jobs.a16z.com/jobs/periodic-labs/research-scientist-research-engineer-midtraining--ats-mn783xrp2jmjq4cp3mdjvsjbp98fc7j7) | Menlo Park, CA | $280K–$420K (+17%) | ●●● | says it sponsors | About Sep 30, 2026 |
| Netflix | [Research Scientist (L4) - New Grad PhD](https://startup.jobs/research-scientist-l4-new-grad-phd-netflix-3781083) not confirmed open lately | Los Gatos, CA, United States | $280K–$420K (+17%) | ●●● | **ask first** |  |
| TikTok | [AI Infra Engineer Graduate (Recommendation & LLM) 2027 Start (PhD)](https://lifeattiktok.com/search/7672656091025066293) | San Jose, CA | $280K–$400K (+13%) | ●●● | sponsors | 2026-08-12 |
| TikTok | [Machine Learning Engineer Graduate (E-Commerce Content Recommendation - Generative & Large Recommendation Model) - 2027 Start (PhD)](https://lifeattiktok.com/search/7685552742819842357) | San Jose, CA; Seattle, WA | $240K–$420K (+10%) | ●●● | sponsors | 2026-09-16 |

### Near your offer line

| Company | Role | Location | Est. year-1 pay (vs offer) | Fit | H-1B | Posted |
|---|---|---|---|---|---|---|
| ByteDance | [Research Scientist Graduate (Seed Quantum Chemistry and Machine Learning) - 2027 Start (PhD)](https://jobs.bytedance.com/en/position/7668595575944186117/detail) | San Jose, CA | $210K–$410K (+3%) | ●●●●● | sponsors | 2026-08-19 |
| Meta FAIR | [Research Engineer, AI for Chemistry](https://metacareers.com/v2/jobs/3846804338907958) not confirmed open lately | Seattle, WA | $250K–$340K (-2%) | ●●●●● | sponsors | Live on Meta’s site |
| ByteDance | [AI Molecular Dynamics Algorithm Researcher Graduate (Seed AI for Science - Atomistic AI) - 2027 Start (PhD)](https://jobs.bytedance.com/en/position/7670550401380878645/detail) | Seattle, WA | $200K–$390K (-2%) | ●●●●● | sponsors | 2026-08-07 |
| ByteDance | [Machine Learning Research Scientist - Atomistic AI - 2026 Start (PhD)](https://www.indeed.com/q-phd-machine-learning-jobs.html) not confirmed open lately | Seattle, WA | $230K–$350K (-3%) | ●●●●● | sponsors |  |
| Achira | [ML Research Scientist (MLRS) - Representation Learning for Molecular AI](https://jobs.ashbyhq.com/achira/fd1bf203-29bc-454a-9140-378a21bbc173) | San Francisco, CA | $220K–$330K (-8%) | ●●●●● | **ask first** | 2026-06-30 |
| Meta | [AI Research Scientist, FAIR Chemistry](https://www.glassdoor.com/Job/new-york-computational-chemistry-jobs-SRCH_IL.0,8_IC1132348_KO9,32.htm) not confirmed open lately | New York, NY | $220K–$330K (-8%) | ●●●●● | sponsors |  |
| Meta | [AI Research Scientist — Generative AI for Materials Discovery](https://www.metacareers.com/profile/job_details/968722059080516/) not confirmed open lately | Not stated (Meta research teams for this area are typically in Menlo Park, CA or New York, NY) | $220K–$330K (-8%) | ●●●●● | sponsors |  |
| Google DeepMind | [Computational Materials Scientist, DeepMind](https://zapply.jobs/jobs/be1cf4ba-a6ce-44d5-8e6a-2d8bfe221d23/) | United States | $220K–$330K (-8%) | ●●●●● | sponsors | 2026-11-18 |
| Meta | [AI Research Scientist - AI for Materials Discovery](https://lensa.com/job-v1/meta/redmond-wa/research-scientist/2e2fe7289b2621f2dab5a35c1c5866c6) | Redmond, WA | $220K–$330K (-8%) | ●●●●● | sponsors |  |
| Chai Discovery | [Research Scientist](https://jobs.ashbyhq.com/chaidiscovery/19fcda8f-b68a-465a-a960-edc49c7ecdb9) | San Francisco, CA | $250K–$400K (+8%) | ●●●● | **ask first** | 2026-03-06 |
| TikTok | [Research Scientist Graduate (Conversational AI) - 2027 Start (PhD)](https://lifeattiktok.com/search/7670685496821713205) | San Jose, CA; Seattle, WA | $250K–$400K (+8%) | ●●●● | sponsors | 2026-08-07 |
| TikTok | [Machine Learning Engineer Graduate (E-Commerce Supply Chain & Logistics - LLM/Agent) - 2027 Start (PhD)](https://lifeattiktok.com/search/7675841339440941317) | San Jose, CA; Seattle, WA | $250K–$400K (+8%) | ●●●● | sponsors | 2026-08-21 |
| ByteDance | [Research Scientist Graduate (Seed Model - LLM) - 2027 Start (PhD)](https://zapply.jobs/jobs/8c4759dd-7347-4a8c-89ae-43b6f8af8c98/) | California (team also covers San Jose and Seattle) | $250K–$400K (+8%) | ●●●● | sponsors | 2026-10-25 |
| TikTok (ByteDance) | [Research Scientist – TikTok Recommendation (NextGen LLM), 2027 Start (PhD)](https://www.indeed.com/q-artificial-intelligence-scientist-jobs.html) not confirmed open lately | San Jose, CA | $250K–$400K (+8%) | ●●●● | sponsors |  |
| Chai Discovery | [Research Scientist, Applied Research](https://jobs.ashbyhq.com/chaidiscovery/4b3b298d-f284-4a2a-80a1-868ddec8d9a9) | San Francisco office | $250K–$400K (+8%) | ●●●● | **ask first** | 2026-11-04 |
| ByteDance | [Research Scientist Graduate - Seed AI Foundation Model Infrastructure - PhD](https://jobs.bytedance.com/en/position/7673264681083898165/detail) | San Jose, CA | $250K–$400K (+8%) | ●●●● | sponsors | 2026-08-13 |
| ByteDance | [Agent Evaluation & Evolution Researcher Graduate - Applied Machine Learning Ark](https://jobs.bytedance.com/en/position/7672391176102676741/detail) | Seattle, WA | $280K–$360K (+7%) | ●●●● | sponsors | 2026-08-11 |
| ByteDance | [Agent Evaluation & Evolution Researcher Graduate (AML-Ark-US) - 2027 Start (PhD)](https://jobs.bytedance.com/en/position/7671095905295075637/detail) | San Jose, CA | $210K–$410K (+3%) | ●●●● | sponsors | 2026-08-10 |
| Meta | [Research Scientist - Central Applied Science](https://www.metacareers.com/jobs/1768080781159715) | Menlo Park, CA | $260K–$360K (+3%) | ●●●● | sponsors | 2026-11-05 |
| Apple | [AIML - Machine Learning Researcher, Post-Training for Foundation Models](https://jobs.apple.com/en-us/details/200645804-0836) | Cupertino, CA | $250K–$340K (-2%) | ●●●● | sponsors | 2026-02-06 |
| Apple | [AIML Researcher/Engineer - Foundation Model Post-Training](https://jobs.apple.com/en-us/details/200662944-0836) | Cupertino, CA; New York, NY; Seattle, WA | $250K–$340K (-2%) | ●●●● | sponsors | 2026-05-27 |
| Lila Sciences | [Machine Learning Engineer, Physical Sciences AI](https://job-boards.greenhouse.io/lilasciences/jobs/4116513009) | Cambridge, MA / San Francisco, CA | $240K–$350K (-2%) | ●●●● | sponsors | 2026-02-03 |
| TikTok | [Machine Learning Scientist Graduate, Trust and Safety (2027 start, PhD)](https://lifeattiktok.com/search/7665985896410368261) | Seattle, WA | $255K–$330K (-3%) | ●●●● | sponsors | About Aug 2026 |
| Snowflake | [AI Research Scientist - New Grad - Agents & Reinforcement Learning](https://jobs.ashbyhq.com/snowflake/1bad12df-f443-426f-9d09-e96fc780d698) | Bellevue, WA | $230K–$330K (-7%) | ●●●● | **ask first** | 2026-09-05 |
| Lila Sciences | [Research Scientist, Computational Condensed Matter Physics](https://jobs.generalcatalyst.com/companies/lila-sciences-2/jobs/87897567-research-scientist-computational-condensed-matter-physics) | Cambridge, MA | $220K–$330K (-8%) | ●●●● | sponsors | Jul 29, 2026 |
| Achira | [ML Research Scientist (MLRS) - Generative AI](https://jobs.ashbyhq.com/achira/083f473d-0204-4822-a62b-ea2dcfab50d4) | San Francisco, CA | $220K–$330K (-8%) | ●●●● | **ask first** | 2026-06-30 |
| Achira | [Machine Learning Research Engineer (MLRE) - Research](https://jobs.ashbyhq.com/achira/08b9b6bd-9f8f-4a7d-9fdd-48bb19affe20) | San Francisco, CA | $220K–$330K (-8%) | ●●●● | **ask first** | 2026-04-29 |
| Periodic Labs | [Research Scientist, Scaling RL](https://jobs.ashbyhq.com/periodic-labs/20b122c9-b8ec-4fb0-aaf4-9b45902affe0) | Menlo Park, CA | $260K–$390K (+8%) | ●●● | says it sponsors | 2026-10-01 |
| TikTok | [Machine Learning Engineer Graduate (E-Commerce Recommendation Foundation)- 2027 Start (PhD)](https://lifeattiktok.com/search/7672879948538284341) | San Jose, CA; Seattle, WA | $250K–$400K (+8%) | ●●● | sponsors | 2026-08-13 |
| Chai Discovery | [Forward-Deployed Scientist](https://jobs.ashbyhq.com/chaidiscovery/e60e0d79-622d-4251-b056-d380484d9dab) | San Francisco, CA (office) | $250K–$400K (+8%) | ●●● | **ask first** | 2026-03-05 |
| ByteDance (Seed) | [Research Scientist Graduate (Seed Model-Alignment&Preparedness) - 2027 Start (PhD)](https://seed.bytedance.com/en/career) | San Jose, CA | $250K–$400K (+8%) | ●●● | sponsors |  |
| TikTok | [Research Engineer Graduate (Monetization Technology - Business Integrity) - 2027 Start (PhD)](https://lifeattiktok.com/search/7667767820142643461) | San Jose, CA | $260K–$360K (+3%) | ●●● | sponsors | 2026-08-03 |
| ByteDance | [Machine Learning Engineer Graduate (E-Commerce Risk Control) - 2027 Start (PhD)](https://jobs.bytedance.com/en/position/7675473897004861749/detail) | San Jose, CA | $210K–$400K (+2%) | ●●● | sponsors | 2026-08-25 |
| NVIDIA | [Research Scientist, ML Systems - PhD New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--ML-Systems---New-College-Grad-2026_JR2010161) | Santa Clara, CA (also Westford, MA; Austin, TX; Seattle, WA) | $260K–$350K (+2%) | ●●● | sponsors | 2026-01-09 |
| NVIDIA | [Research Scientist, Physical AI - Foundation Models - PhD New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--Generative-AI-for-Physical-AI---PhD-New-College-Grad-2026_JR2016032) | Santa Clara, CA | $260K–$350K (+2%) | ●●● | sponsors | 2026-09-23 |
| Lila Sciences | [Research Scientist, Soft Matter Simulations](https://job-boards.greenhouse.io/lilasciences/jobs/4465081009) | Cambridge, MA USA; San Francisco, CA USA | $230K–$380K (+2%) | ●●● | sponsors | 2026-11-10 |
| Genesis Molecular AI | [ML Research Scientist, Foundation Models (Senior / Staff / Principal)](https://jobs.ashbyhq.com/genesis-molecular-ai/c1c47745-4e5c-4e0e-9d71-16d7ea28895a) stretch | San Mateo, CA | $240K–$360K (0%) | ●●●● | **ask first** | 2025-07-30 |
| TikTok | [Research Scientist Graduate (Monetization Technology - Business Integrity) - 2027 Start (PhD)](https://lifeattiktok.com/search/7667766028122048773) | San Jose, CA | $250K–$350K (0%) | ●●● | sponsors | 2026-07-30 |
| Apple | [AIML - ML Researcher, AFM](https://jobs.apple.com/en-us/details/200607600-0836) | Cupertino, CA; New York, NY; Seattle, WA | $250K–$340K (-2%) | ●●● | sponsors | 2026-06-24 |
| Apple | [ML Researcher, Apple Foundation Models](https://jobs.apple.com/en-us/details/200664386-2621) | New York City Metro Area, NY | $250K–$340K (-2%) | ●●● | sponsors | 2026-06-08 |
| Apple | [Research Scientist/Engineer - LLM Efficiency](https://jobs.apple.com/en-us/details/200631342-3760) | Santa Clara, CA | $250K–$340K (-2%) | ●●● | sponsors | 2026-10-12 |
| NVIDIA | [Research Scientist, Fundamental Generative AI - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--Fundamental-Generative-AI---New-College-Grad-2026_JR2012698) | Santa Clara, CA, US | $240K–$350K (-2%) | ●●● | sponsors |  |
| Together AI | [Research Engineer, Large-Scale Training](https://job-boards.greenhouse.io/togetherai/jobs/5199554007) | San Francisco, CA | $240K–$340K (-3%) | ●●● | **ask first** | 2026-09-23 |
| Mistral AI | [Applied Scientist](https://jobs.ashbyhq.com/mistral.ai/5d15e1fe-789d-451d-8521-568906620c21) | Palo Alto, CA (also New York, NY) | $230K–$350K (-3%) | ●●● | **ask first** | 2026-08-03 |
| TikTok | [Research Scientist Graduate (E-Commerce Recommendation Region) - 2027 Start (PhD)](https://lifeattiktok.com/search/7695927144126253317) | Seattle, WA | $240K–$340K (-3%) | ●●● | sponsors | 2026-10-14 |
| TikTok | [Machine Learning Engineer Graduate (E-Commerce Recommendation Mall) - 2027 Start (PhD)](https://lifeattiktok.com/search/7672883737036654853) | Seattle, WA | $240K–$340K (-3%) | ●●● | sponsors | 2026-08-13 |
| TikTok | [Machine Learning Engineer Graduate (E-Commerce Governance) - 2027 Start (PhD)](https://lifeattiktok.com/search/7672928557537954053) | Seattle, WA | $240K–$340K (-3%) | ●●● | sponsors | 2026-08-13 |
| TikTok | [Neural Graphics and World Models Research Scientist/Software Engineer Graduate (TikTok, Engine&Tools) - 2027 Start (PhD)](https://lifeattiktok.com/search/7668831188103481605) | San Jose, CA | $230K–$350K (-3%) | ●●● | sponsors | 2026-08-03 |
| TikTok | [Research Engineer Graduate (Agentic Arch) - 2027 Start (PhD)](https://lifeattiktok.com/search/7669824354636613941) | San Jose, CA | $230K–$350K (-3%) | ●●● | sponsors | 2026-08-04 |
| Meta | [Research Scientist, Machine Learning (PhD), university grad](https://www.metacareers.com/students-and-grads) not confirmed open lately | Sunnyvale, CA and 7 more | $250K–$320K (-5%) | ●●● | sponsors | Listed on Meta’s Students & Grads page |
| TikTok | [AI Machine Learning Engineer - Graduate (TikTok Content Ecology) - 2027 Start (PhD) - Graduate (TikTok Content Ecology) - 2027 Start (PhD)](https://lifeattiktok.com/search/7668838052657678597) | San Jose, CA | $230K–$330K (-7%) | ●●● | sponsors | 2026-08-02 |
| NVIDIA | [Deep Learning Framework Communications Engineer New Grad](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Deep-Learning-Framework-Communications-Engineer---New-College-Grad-2026_JR2026129-1) | Santa Clara, CA (United States) | $230K–$330K (-7%) | ●●● | sponsors | 2026-11-14 |
| Google | [Software Engineer, AI/Machine Learning, PhD, Early Career (2027 start)](https://www.google.com/about/careers/applications/jobs/results/123087196289671878-software-engineer) | Sunnyvale, Seattle, Kirkland, New York and 6 more | $240K–$310K (-8%) | ●●● | sponsors | Aug 2026 |
| NVIDIA | [Research Scientist PhD New Grad - Autonomous Systems and Physical AI Research](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--Autonomous-Systems-and-Physical-AI-Research---PhD-New-College-Grad-2026_JR2027551) | Santa Clara, CA | $220K–$330K (-8%) | ●●● | sponsors | 2026-10-07 |
| Meta | [Research Scientist, Machine Learning for Monetization (PhD)](https://www.metacareers.com/profile/job_details/1747806499828365/) not confirmed open lately | Bellevue, WA | $220K–$330K (-8%) | ●●● | sponsors |  |
| Liquid AI | [Liquid Labs - Research Engineer](https://jobs.ashbyhq.com/liquid-ai/679d26b2-2603-424d-acb8-99f45e8b5ddd) | Boston, MA (SF or other US locations accepted) | $220K–$320K (-10%) | ●●● | **ask first** | 2025-12-03 |
| Cerebras Systems | [Applied Machine Learning Research Scientist](https://jobs.ashbyhq.com/cerebras/d654a704-2c58-4ba6-9109-2c92aecb2503) | United States and Canada (Sunnyvale, CA HQ) | $220K–$320K (-10%) | ●●● | **ask first** | 2026-03-05 |
| Meta | [Research Scientist, Machine Learning for Behavioral AI](https://www.careerbuilder.com/job-details/ai-research-scientist-machine-learning-for-behavioral-ai-pasadena-ca--faca4a74-67b5-4cb1-b087-d7b10ff0899e) not confirmed open lately | Pasadena, CA | $230K–$330K (-7%) | ●● | sponsors |  |
| NVIDIA | [Research Scientist New Grad - AI for Graphics and Gaming](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--AI-for-Graphics-and-Gaming---New-College-Grad-2026_JR2011267) | Santa Clara, CA; United States (listing also shows Canada) | $220K–$330K (-8%) | ●● | sponsors | 2026-10-31 |

### Not screened yet
These passed the keyword filters but weren't screened (AI off or the monthly budget is used up).

| Company | Role | Location | Found via |
|---|---|---|---|
| Schrödinger | [Computational Chemist](https://job-boards.greenhouse.io/schrdinger/jobs/8045317003) | New York; Cambridge, MA; San Diego; Portland | Greenhouse (schrdinger) |
| Schrödinger | [Computational Chemist, Target Druggability and Structure-Based Design](https://job-boards.greenhouse.io/schrdinger/jobs/8045314003) | New York; Cambridge, MA; San Diego; Portland | Greenhouse (schrdinger) |
| Schrödinger | [Computational Materials Scientist, Atomic Layer Processing and Chemical Reactivity](https://job-boards.greenhouse.io/schrdinger/jobs/8086074003) | New York; Portland | Greenhouse (schrdinger) |
| Samsung Semiconductor | [Vice President, Architecture Research Lab ](https://job-boards.greenhouse.io/samsungsemiconductor/jobs/8208431003) | San Jose, California, United States | Greenhouse (samsungsemiconductor) |
| Lila Sciences | [Machine Learning Research Scientist, Open-Endedness](https://job-boards.greenhouse.io/lilasciences/jobs/4215959009) | San Francisco, CA USA | Greenhouse (lilasciences) |
| Lila Sciences | [Machine Learning Scientist, Protein Design](https://job-boards.greenhouse.io/lilasciences/jobs/4505107009) | San Francisco, CA USA | Greenhouse (lilasciences) |
| Lila Sciences | [Member of Technical Staff, AI Security](https://job-boards.greenhouse.io/lilasciences/jobs/4403714009) | Cambridge, MA USA | Greenhouse (lilasciences) |
| Lila Sciences | [ML Research Engineer, Performance Optimization](https://job-boards.greenhouse.io/lilasciences/jobs/4455701009) | Cambridge, MA USA; San Francisco, CA USA | Greenhouse (lilasciences) |
| Lila Sciences | [ML Research Scientist, Environments & Harnesses](https://job-boards.greenhouse.io/lilasciences/jobs/4462270009) | Cambridge, MA USA; London, UK; San Francisco, CA USA | Greenhouse (lilasciences) |
| Lila Sciences | [ML Research Scientist, Scientific Evaluations](https://job-boards.greenhouse.io/lilasciences/jobs/4472554009) | Cambridge, MA USA; London, UK; San Francisco, CA USA | Greenhouse (lilasciences) |
| Lila Sciences | [ML Scientist, Retrieval & RAG for Scientific Literature](https://job-boards.greenhouse.io/lilasciences/jobs/4477299009) | Cambridge, MA USA; San Francisco, CA USA | Greenhouse (lilasciences) |
| Lila Sciences | [Scientist II/ Senior ML Scientist,  Multimodal Scientific Data Extraction & Understanding](https://job-boards.greenhouse.io/lilasciences/jobs/4477297009) | Cambridge, MA USA; San Francisco, CA USA | Greenhouse (lilasciences) |
| Anthropic | [Research Scientist, Discovery (Engineering & Applied Sciences)](https://job-boards.greenhouse.io/anthropic/jobs/5468937008) | San Francisco, CA | Greenhouse (anthropic) |
| Anthropic | [Research Scientist, Life Sciences (Large Molecules, Process Development) ](https://job-boards.greenhouse.io/anthropic/jobs/5467099008) | San Francisco, CA | Greenhouse (anthropic) |
| OpenAI | [Applied Scientist, Life Sciences](https://jobs.ashbyhq.com/openai/a984559b-a1b7-49d3-9610-8f9b84fac656) | San Francisco | Ashby (openai) |
| OpenAI | [Research Engineer / Research Scientist, Life Sciences](https://jobs.ashbyhq.com/openai/445b8437-ce19-4344-8cd8-fafab39dda80) | San Francisco | Ashby (openai) |
| Achira | [Machine Learning Research Engineer (MLRE) - GPUs](https://jobs.ashbyhq.com/achira/f7893ad8-8da1-4ae3-b56b-151feb17d324) | San Francisco Office | Ashby (achira) |
| Achira | [Machine Learning Research Engineer (MLRE) - Workflows/Systems](https://jobs.ashbyhq.com/achira/bb70d7b1-6da0-4271-85b6-caec85254dea) | San Francisco Office | Ashby (achira) |
| Chai Discovery | [Scientist, Protein Design](https://jobs.ashbyhq.com/chaidiscovery/9cc94a28-cac9-48a4-a44c-685a870b6288) | San Francisco office | Ashby (chaidiscovery) |
| SandboxAQ | [Machine Learning Scientist – Generative Molecular Design](https://jobs.ashbyhq.com/sandboxaq/f6d8bdb1-75e5-4abe-94ea-285a7c2aa359) | United States | Ashby (sandboxaq) |
| SandboxAQ | [Machine Learning Scientist, Generative Molecular Design (Material Discovery)](https://jobs.ashbyhq.com/sandboxaq/8579117b-a05a-4b64-9595-58fb5e83c685) | United States | Ashby (sandboxaq) |
| SandboxAQ | [Computational Chemist - Machine Learned Force Fields, Material Discovery](https://jobs.ashbyhq.com/sandboxaq/b33383d4-18c9-4eea-acab-6fdd713f5174) | United States | Ashby (sandboxaq) |
| SandboxAQ | [Machine Learning Scientist - Molecular Force Fields](https://jobs.ashbyhq.com/sandboxaq/2ecf82f8-6bab-48d5-b34a-e1c745b7fc60) | United States | Ashby (sandboxaq) |
| Google | [Research Scientist, Climate and Energy](https://www.google.com/about/careers/applications/jobs/results/98942829060858566-research-scientist-climate-and-energy) | United States | Google careers search |
| Google | [Research Scientist, Quantum Error Correction Experiments, Quantum AI](https://www.google.com/about/careers/applications/jobs/results/141343429106770630-research-scientist-quantum-error-correction-experiments-quantum-ai) | United States | Google careers search |
| Google | [Research Scientist, Materials and TLS, Quantum AI](https://www.google.com/about/careers/applications/jobs/results/141493043218784966-research-scientist-materials-and-tls-quantum-ai) | United States | Google careers search |
| Adobe | [2027 University Graduate - Applied Scientist](https://zapply.jobs/jobs/c5a29c6a-30bc-48a9-a49f-45d681a8b58c/) | Seattle, WA | Claude web search: Snap OR Adobe OR Netflix research scientist PhD 2027 |
| Amphiform | [Computational Materials Scientist for Machine-Learned Interatomic Potentials (MD/DFT)](https://freehire.me/jobs/computational-materials-scientist-for-machine-learned-interatomic-potentials-md-dft-in-united-energy-jobline-zr-ds2crl4q) | Unclear in listing (aggregator shows 'United, US') | Claude web search: materials informatics machine learning scientist job United  |
| Freudenberg Home and Cleaning Solutions (Chem-Trend) | [Materials Informatics Scientist](https://workopia.io/jobs/a80ce95c8be4b3262ee7301c1212e824) | Plymouth, MI | Claude web search: materials informatics machine learning scientist job United  |
| TikTok | [Data Scientist Graduate - TikTok Product - 2027 Start - PhD](https://lifeattiktok.com/search/7714180602812221701) | San Jose, CA | speedyapply 2027 AI new-grad list |
| Rivian | [Early Career - AI Platform - Autonomy](https://us-careers-rivian.icims.com/jobs/37688/job) | Palo Alto, CA | speedyapply 2027 AI new-grad list |
| Google | [Research Scientist - Neutral Atoms - Quantum AI](https://www.google.com/about/careers/applications/jobs/results/79694460677432006) | Boulder, CO | speedyapply 2027 AI new-grad list |
| NVIDIA | [Research Scientist - AI and Systems Security - PhD New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-MA-Westford/Research-Scientist--AI-and-Systems-Security---PhD-New-College-Grad-2026_JR2025894) | Westford, MA +1 | speedyapply 2027 AI new-grad list |
| Google | [Research Scientist - Quantum Error Correction - Quantum AI](https://www.google.com/about/careers/applications/jobs/results/80321648309215942) | Goleta, CA +3 | speedyapply 2027 AI new-grad list |
| Vertex | [High Throughput Biology Research Scientist](https://vrtx.wd501.myworkdayjobs.com/en-US/vertex_careers/job/San-Diego-CA/High-Throughput-Biology-Research-Scientist_REQ-30701) | San Diego, CA | speedyapply 2027 AI new-grad list |
| Lockheed Martin | [AI Research Engineer Entry Level](https://lockheedmartin.eightfold.ai/careers/job/996477907742) | Manassas, VA | speedyapply 2027 AI new-grad list |
| SharkNinja | [Applied AI & Analytics Spring Opportunities - Jan-Jun 2027](https://job-boards.greenhouse.io/sharkninjaoperatingllc/jobs/4713793006) | Miami, FL +2 | speedyapply 2027 AI new-grad list |
| Lockheed Martin | [Research Scientist for Directed Energy Beam Control](https://lockheedmartin.eightfold.ai/careers/job/996476892246) | Sunnyvale, CA | speedyapply 2027 AI new-grad list |
| TikTok | [Machine Learning Engineer Graduate - E-Commerce Recommendation/Search Alliance](https://lifeattiktok.com/search/7669910326745434421) | Seattle, WA | Simplify new-grad list |
| TikTok | [Machine Learning Engineer Graduate - E-Commerce Recommendation Live](https://lifeattiktok.com/search/7670285495593273605) | San Jose, CA | Simplify new-grad list |
| TikTok | [Multimodal Generative AI Research Scientist - Intelligent Creation](https://lifeattiktok.com/search/7668206857737455877) | Seattle, WA | Simplify new-grad list |
| ByteDance | [AI/LLM Network Software Development Engineer Graduate - High Speed Network - PhD](https://jobs.bytedance.com/en/position/7668855566150732037/detail) | Seattle, WA | Simplify new-grad list |
| TikTok | [World Model Research Scientist - Intelligent Creation - Multiple Teams](https://lifeattiktok.com/search/7668207217544677685) | San Jose, CA | Simplify new-grad list |
| TikTok | [Machine Learning Engineer Graduate - E-Commerce User Growth](https://lifeattiktok.com/search/7694353236283935029) | Seattle, WA | Simplify new-grad list |
| ByteDance | [Research Scientist](https://jobs.bytedance.com/en/position/7698902624389482757/detail) | San Jose, CA | Simplify new-grad list |
| Network Bio | [AI Scientist](https://job-boards.greenhouse.io/networkbio/jobs/5445891008) | Palo Alto, CA; Seattle, WA | Simplify new-grad list |
| ByteDance | [Video/Image AI/ML Software Engineer Graduate - Video and Edge - Multimedia Lab](https://jobs.bytedance.com/en/position/7704089625815468293/detail) | San Jose, CA | Simplify new-grad list |
| BetterHelp | [Data Science Extern](https://job-boards.greenhouse.io/betterhelpcom/jobs/5439919008) | Remote in USA | Simplify new-grad list |
| Qualcomm | [Machine Learning Compiler Engineer - Machine Learning Engineering](https://qualcomm.eightfold.ai/careers/job/446722177119) | Austin, TX; Raleigh, NC; NYC; San Diego, CA | Simplify new-grad list |
| Atoms | [AI Researcher New Grad](https://job-boards.greenhouse.io/atoms/jobs/8948841002) | SF; Mountain View, CA | Simplify new-grad list |
| X Development | [AI/ML Engineer & Applied Researcher - Early Stage Projects](https://x.company/careers/8959513002?gh_jid=8959513002) | Mountain View, CA | Simplify new-grad list |
| NVIDIA | [Deep Learning Software Engineer New Grad - Inference and Model Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Deep-Learning-Software-Engineer--Inference-and-Model-Optimization---New-College-Grad-2027_JR2030928) | Remote in USA; United States | Simplify new-grad list |
| SpaceX | [AI Tutor](https://job-boards.greenhouse.io/spacexglobal/jobs/8966645002) | Remote in USA; Remote in UK; Remote in Australia; Remote in Canada | Simplify new-grad list |
| SpaceX | [AI Tutor – Math](https://job-boards.greenhouse.io/spacexglobal/jobs/8966555002) | Remote in India; Remote in USA; Remote in UK; Remote in Australia; Remote in Canada | Simplify new-grad list |
| Scout AI | [Research Engineer - Simulation](https://jobs.ashbyhq.com/scout-ai/3000d62c-3ae4-4136-9da4-21034a56beac/application?embed=true) | Sunnyvale, CA | Simplify new-grad list |
| SpaceX | [AI Tutor – Applied Math](https://job-boards.greenhouse.io/spacexglobal/jobs/8968065002) | Remote in India; Remote in USA; Remote in UK; Remote in Australia; Remote in Canada | Simplify new-grad list |

### Closed recently

- xAI (SpaceXSI), Mid-training (2026-12-01)
- xAI (SpaceXSI), Post-Training and RL (2026-12-01)
- Google Research, Research Scientist, Science AI (2026-11-23)
- Meta, Research Scientist, Systems for ML (PhD) (2026-11-21)
- Google, Research Scientist, Science AI, Google Research (2026-11-21)

<details><summary>Screened out (261)</summary>

- [Adobe, Research Scientist/Engineer New Grad](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Francisco/XMLNAME-2027-University-Graduate---Research-Scientist-Engineer_R173600): Estimated $200K–$280K, below your line.
- [Adobe, Applied Scientist](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/Seattle/XMLNAME-2027-University-Graduate---Applied-Scientist_R173577): Estimated $200K–$270K, below your line.
- [Viridien, Machine Learning Researcher - Seismic Foundation Models](https://cgg.wd103.myworkdayjobs.com/viridiencareers/job/Houston-United-States-of-America/Machine-Learning-Researcher---Seismic-Foundation-Models_JR101586): Estimated $140K–$190K, below your line.
- [Scout AI, AI Engineer New Grad - AI/ML and Agent Harnessing](https://jobs.ashbyhq.com/scout-ai/ad3dd69f-f568-4a7c-abbf-280424bc63ed/application?embed=true): Estimated $200K–$260K, below your line.
- [Micron Technology, AI Innovation Research Engineer New Grad](https://micron.wd1.myworkdayjobs.com/External/job/San-Jose-CA/New-College-Grad---AI-Innovation-Research-Engineer_JR108594): Estimated $150K–$200K, below your line.
- [Philips, AI & Analytics Associate - Graduate Development Program](https://philips.wd3.myworkdayjobs.com/jobs-and-careers/job/Nashville-Tennessee-United-States/Full-Time--Graduate-Development-Program-AI---Analytics-Associate-Nashville--TN-or-Cambridge--MA-2026_587083): Estimated $115K–$145K, below your line.
- [Northeastern University, ML Performance Engineer - Agentic Systems and Physical AI](https://northeastern.wd1.myworkdayjobs.com/en-US/careers/job/Boston-MA-Main-Campus/ML-Performance-Engineer--Agentic-Systems-and-Physical-AI_R143498): Estimated $140K–$185K, below your line.
- [Persimmons, Silicon Design Engineer - New Grad - AI-Driven](https://apply.workable.com/persimmons-ai/j/36B8626D97/): Estimated $180K–$250K, below your line.
- [DataVisor, Data Scientist - Entry Level - LLMs for Fraud Detection](https://apply.workable.com/datavisor-jobs/j/26662D53C4/): Estimated $130K–$180K, below your line.
- [xAI (SpaceXSI), Mid-training](https://job-boards.greenhouse.io/xai/jobs/4965893007): Closed: the posting stopped showing as open (checked 2026-12-01).
- [xAI (SpaceXSI), Post-Training and RL](https://job-boards.greenhouse.io/xai/jobs/5114737007): Closed: the posting stopped showing as open (checked 2026-12-01).
- [Philips, Full Time- Graduate Development Program-AI & Analytics Associate-Nashville - TN or Cambridge - MA-2027](https://philips.wd3.myworkdayjobs.com/en-US/jobs-and-careers/job/Nashville-Tennessee-United-States/Full-Time--Graduate-Development-Program-AI---Analytics-Associate-Nashville--TN-or-Cambridge--MA-2026_587083): Estimated $115K–$150K, below your line.
- [GlobalFoundries, Corporate Application Engineer - Physical AI - 2027 New College Graduate](https://globalfoundries.wd1.myworkdayjobs.com/en-US/external/job/Richardson/Corporate-Application-Engineer--Physical-AI--2027-New-College-Graduate-_JR-2605627): Estimated $110K–$150K, below your line.
- [Adobe, 2027 University Graduate - Research Scientist](https://adobe.wd5.myworkdayjobs.com/en-US/external_experienced/job/San-Jose/XMLNAME-2027-University-Graduate---Research-Scientist_R173584): Estimated $215K–$270K, below your line.
- [Flagship Pioneering, Machine Learning Scientist I/II, Chemistry](https://www.indeed.com/q-machine-learning-chemistry-jobs.html): Estimated $190K–$250K, below your line.
- [Google Research, Research Scientist, Science AI](https://www.tealhq.com/job/research-scientist_7ea1a7cb9530f0b73886da786a5607e6b32c2): Closed: the posting stopped showing as open (checked 2026-11-23).
- [Normal Computing, AI Research Resident - Algorithms Codesign](https://jobs.ashbyhq.com/normalcomputing/edfcbcf6-047f-4c12-801b-c78b199e0080/application?embed=true): Estimated $180K–$260K, below your line.
- [Meta, Research Scientist, Systems for ML (PhD)](https://www.linkedin.com/jobs/view/research-scientist-systems-for-ml-phd-at-meta-3811199849): Closed: the posting stopped showing as open (checked 2026-11-21).
- [Google, Research Scientist, Science AI, Google Research](https://www.google.com/about/careers/applications/jobs/results/91797366327124678-research-scientist-science-ai-google-research): Closed: the posting stopped showing as open (checked 2026-11-21).
- [Micron Technology, New College Grad - AI Innovation Research Engineer](https://micron.wd1.myworkdayjobs.com/en-US/external/job/San-Jose-CA/New-College-Grad---AI-Innovation-Research-Engineer_JR108594): Estimated $150K–$210K, below your line.
- [GlobalFoundries, AI/ML Device Modeling Engineer - 2027 New College Graduate](https://globalfoundries.wd1.myworkdayjobs.com/en-US/external/job/USA---Texas---Austin/AI-Enabled-Device-Modeling_JR-2606083): Estimated $140K–$180K, below your line.
- [NVIDIA, Deep Learning Framework Communications Engineer - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/nvidiaexternalcareersite/job/US-CA-Santa-Clara/Deep-Learning-Framework-Communications-Engineer---New-College-Grad-2026_JR2026129-1): Estimated $200K–$250K, below your line.
- [Applied Materials, Machine Learning Engineer (Generative AI) - New College Grad](https://jobs.appliedmaterials.com/job/santa-clara/machine-learning-engineer-generative-ai/95/91326559808): Estimated $150K–$200K, below your line.
- [Schrödinger, Computational Materials Science, Formulations](https://job-boards.greenhouse.io/schrdinger/jobs/8086902003): Estimated $150K–$210K, below your line.
- [Boston Scientific, Health AI Engineer 1 - Data Science & Business Intelligence](https://bostonscientific.eightfold.ai/careers/job/563602813942507): Estimated $120K–$160K, below your line.
- [Johns Hopkins Applied Physics Laboratory, 2027 PhD Graduate - Artificial Intelligence and Complex Systems](https://www.indeed.com/q-material-science-artificial-intelligence-jobs.html): Estimated $120K–$155K, below your line.
- [Diffractive Labs, Research Scientist, Materials (Experimental)](https://diffractive.ai/careers): Estimated $180K–$260K, below your line.
- [Hewlett Packard Enterprise, AI Automation Engineer Graduate](https://hpe.wd5.myworkdayjobs.com/en-US/acjobsite/job/Spring-Texas-United-States-of-America/AI-Automation-Engineer-Graduate_1213068): Estimated $115K–$150K, below your line.
- [Iambic Therapeutics, Research Scientist II/Senior, Computational Chemistry](https://jobs.ashbyhq.com/iambic-therapeutics/6236b729-9139-4971-8a31-3f5a9add1ed4): Estimated $130K–$185K, below your line.
- [Context Labs, Data Scientist - Energy (Oil & Gas)](https://contextlabs.bamboohr.com/careers/187/): Estimated $150K–$200K, below your line.
- [Unique, Data Scientist - Wealth Graph](https://unique.careers.hibob.com/jobs/e59dfdc2-da9d-4715-af0c-ed9512885d8d): Estimated $150K–$200K, below your line.
- [Atlassian, Data Scientist Graduate](https://campus-americas.icims.com/jobs/26000/data-scientist%2c-2027-graduate-u.s./job): Estimated $170K–$240K, below your line.
- [Adobe, 2027 University Graduate - Data Scientist](https://adobe.wd5.myworkdayjobs.com/en-US/external_experienced/job/San-Jose/XMLNAME-2027-University-Graduate---Data-Scientist_R173462): Estimated $190K–$230K, below your line.
- [Lila Sciences, Machine Learning Scientist I/II, Scientific Reasoning](https://www.indeed.com/q-Materials-Science-PhD-jobs.html): Estimated $200K–$280K, below your line.
- [Lawrence Livermore National Laboratory, Computational Automation and Data Science Scientist](https://jobs.smartrecruiters.com/LLNL/3743990016808996-computational-automation-and-data-science-scientist?oga=true): Estimated $120K–$165K, below your line.
- [Johns Hopkins Applied Physics Laboratory, Entry-Level Researcher - Computational Materials Science: Continuum Scales and Materials Discovery](https://www.indeed.com/q-computational-discovery-of-materials-jobs.html): Estimated $110K–$145K, below your line.
- [Waymo, Machine Learning Engineer Perception LLM/VLM (PhD, New Grad)](https://careers.withwaymo.com/jobs?gh_jid=7488508): Closed: the posting stopped showing as open (checked 2026-11-14).
- [Emerson Electric, Software Engineer - Applied AI](https://hdjq.fa.us2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1/job/26013909): Estimated $130K–$170K, below your line.
- [Universal Display Corporation, Research Scientist (AI/ML for molecular discovery and materials research)](https://www.indeed.com/q-applied-research-scientist-phd-jobs.html): Estimated $130K–$185K, below your line.
- [Roche / Genentech, Machine Learning Scientist - Quantum Chemistry](https://roche.wd3.myworkdayjobs.com/en-US/roche-ext/job/Machine-Learning-Scientist---Quantum-Chemistry_202606-115524-1): Estimated $190K–$250K, below your line.
- [Logical Intelligence, AI Research Scientist/Research Engineer: Materials Discovery](https://www.dreamworkhq.com/job/c21cddac-2b19-4d6c-8db9-1f8e5e2f1f77): Estimated $180K–$300K, below your line.
- [Lila Sciences, Senior / Engineer II, AI Lab Research Engineer](https://job-boards.greenhouse.io/lilasciences/jobs/4029507009): Closed: the posting stopped showing as open (checked 2026-11-13).
- [Senseye, AI Engineer](https://apply.workable.com/senseye/j/56F6BB2046/apply): Estimated $130K–$175K, below your line.
- [Genentech, Machine Learning Scientist - Multiple Teams](https://roche.wd3.myworkdayjobs.com/ROG-A2O-GENE/job/South-San-Francisco/Machine-Learning-Scientist--Frontier-Research--AI-for-Drug-Discovery--AIDD-_202611-128905): Estimated $190K–$250K, below your line.
- [Truist Bank, Data Scientist I](https://truist.wd1.myworkdayjobs.com/en-US/Careers/job/Atlanta-GA/Data-Scientist-I_R0119840): Estimated $110K–$150K, below your line.
- [Adobe, Data Scientist New Grad](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-University-Graduate---Data-Scientist_R173462): Estimated $190K–$260K, below your line.
- [Bosch Group (Bosch Corporate Research), Research Engineer - Computational Materials Science & Self-Driving Materials Discovery](https://jobs.physicstoday.org/job/42047100/research-engineer-computational-materials-science-and-self-driving-materials-discovery/): Estimated $135K–$185K, below your line.
- [ChampionX (SLB), Material Informatics Data Scientist for AI-Driven Materials](https://www.jobleads.com/us/job/material-informatics-data-scientist-for-ai-driven-materials--united-states--e8f7346c32f23a0f17ee2e59aa83da326): Needs more experience than a new PhD.
- [Wise, Graduate Data Scientist](https://jobs.smartrecruiters.com/Wise/744000160933600-graduate-data-scientist?oga=true): Estimated $160K–$220K, below your line.
- [bp, Graduate - Digital - Data & AI and Digital Engineering - Houston](https://bpinternational.wd3.myworkdayjobs.com/en-US/bpearlycareers/job/United-States-of-America---Texas---Houston/Graduate---Digital---Data---AI-and-Digital-Engineering---Houston_RQ117961-1): Estimated $110K–$140K, below your line.
- [Achira, ML Research Scientist - Atomistic Simulation Models](https://www.ziprecruiter.com/c/Achira/Job/ML-Research-Scientist-Atomistic-Simulation-Models/-in-New-York,NY?jid=6aa90b52248f6611): Estimated $200K–$280K, below your line.
- [Meta, Research Scientist, Materials](https://jobs.institutedata.com/job/4945001/research-scientist-materials/): Closed: the posting stopped showing as open (checked 2026-11-09).
- [Thales, AI Engineer - Graduate](https://thales.wd3.myworkdayjobs.com/en-US/careers/job/Orlando/AI-Engineer---Graduate_R0341851-1): Estimated $100K–$130K, below your line.
- [The Aerospace Corporation, 2027 Data Scientist/Machine Learning Engineer](https://aero.wd5.myworkdayjobs.com/en-US/external/job/El-Segundo-CA/XMLNAME-2027-Data-Scientist-Machine-Learning-Engineer_R016761): Requires US citizenship, a green card or a clearance.
- [Atlassian, Machine Learning Engineer - 2027 Graduate](https://campus-americas.icims.com/jobs/25999/machine-learning-engineer%2c-2027-graduate-u.s./job): Estimated $190K–$260K, below your line.
- [Fireworks AI, Member of Technical Staff New Grad - Research](https://jobs.ashbyhq.com/fireworks/82b41f4a-a945-4aee-a1fd-1ef9ab513e58/application?embed=true): Closed: the posting stopped showing as open (checked 2026-11-06).
- [Normal Computing, AI Research Resident](https://jobs.ashbyhq.com/normalcomputing/975c754f-e5dd-4137-9e3e-63c81405d84f/application?embed=true): Estimated $200K–$280K, below your line.
- [Toyota Research Institute, Research Scientist, Accelerated Materials Design and Discovery](https://startup.jobs/research-scientist-accelerated-materials-design-and-discovery-toyotaresearch-1894330): Estimated $210K–$270K, below your line.
- [Meta Reality Labs, Materials Research Scientist](https://bebee.com/us/jobs/materials-research-scientist-redmond-wa-meta-reality-labs-nanohelp-washington-dc--jooble--1666076043646231338): Estimated $200K–$300K, below your line.
- [General Motors, Machine Learning Systems Engineer - Data Labeling Engineering](https://generalmotors.wd5.myworkdayjobs.com/en-CA/Careers_GM/job/Sunnyvale-California-United-States-of-America/ML-Systems-Engineer--Data-Labeling-Engineering---Early-Career_JR-202619939): Estimated $160K–$210K, below your line.
- [SambaNova Systems, Machine Learning Engineer New Grad](https://sambanova.ai/sambanova-available-positions/?gh_jid=6240725004): Estimated $160K–$240K, below your line.
- [Chai Discovery, Software Engineer, AI Platform](https://jobs.ashbyhq.com/chaidiscovery/ad8dd3de-8139-4385-8c5a-566a359e9be0): Needs more experience than a new PhD.
- [KLA, Computational Physics Algorithm Engineer](https://kla.wd1.myworkdayjobs.com/en-US/search/job/Milpitas-CA/Computational-Physics-Algorithm-Engineer_2641964-2): Estimated $200K–$260K, below your line.
- [Iambic Therapeutics, Machine Learning Scientist – Clinical Prediction](https://jobs.ashbyhq.com/iambic-therapeutics/e418c9bf-4fe6-4484-92ad-e9a320557815): Estimated $160K–$210K, below your line.
- [Lila Sciences, ML Scientist, Foundation Models for Life Sciences](https://job-boards.greenhouse.io/lilasciences/jobs/4222051009): Closed: the posting stopped showing as open (checked 2026-11-03).
- [Diffractive Labs, Research Scientist, Materials (Computational)](https://diffractive.ai/): Estimated $190K–$280K, below your line.
- [Gramian Consulting Group, General Physician - AI Evaluation](https://apply.workable.com/gramian/j/4DEE643E60/): Needs more experience than a new PhD.
- [Applied Materials, New College Grad - Computational Physics & Agentic AI Engineer - Doctorate Degree - Spring 2027](https://amat.wd1.myworkdayjobs.com/en-US/external/job/Santa-ClaraCA/Physicist-Scientist--Doctorate-Degree--New-College-Grad--Spring-2027-_R2630376): Estimated $165K–$210K, below your line.
- [Universal Display Corporation, Research Scientist - Applied Artificial Intelligence in Chemistry](https://careers.oled.com/jobs/631986-research-scientist-applied-artificial-intelligence-in-chemistry): Estimated $140K–$185K, below your line.
- [ServiceTitan, AI Engineer](https://servicetitan.wd1.myworkdayjobs.com/ServiceTitan/job/US-Remote/AI-Engineer_JR116391): Estimated $200K–$260K, below your line.
- [Micron Technology, New College Grad - Data Scientist - AI for Business Functions](https://micron.wd1.myworkdayjobs.com/en-US/external/job/Boise-ID---Main-Site/New-College-Grad---Data-Scientist--AI-for-Business-Functions_JR115682): Estimated $160K–$210K, below your line.
- [Zoom, AI Engineer](https://zoom.wd5.myworkdayjobs.com/zoom/job/Seattle-WA/AI-Engineer_R19823-1): Needs more experience than a new PhD.
- [SambaNova Systems, ML Infrastructure Engineer New Grad](https://sambanova.ai/sambanova-available-positions/?gh_jid=6224938004): Estimated $210K–$270K, below your line.
- [Applied Materials, AI Materials Research Engineer (New College Grad)](https://www.dreamworkhq.com/job/f1e58aad-eac2-462f-bcde-4cf278b8758b): Estimated $175K–$220K, below your line.
- [Lila Sciences, AI Scientist I/II, Generative Modeling for Materials Science](https://www.indeed.com/q-ai-material-science-jobs.html): Estimated $180K–$280K, below your line.
- [Smith+Nephew, R&D Engineer - Data Science](https://smithnephew.wd5.myworkdayjobs.com/en-US/external/job/Pittsburgh-PA/R-D-Engineer---Data-Science_R90815): Estimated $120K–$160K, below your line.
- [TikTok USDS Joint Venture, Machine Learning Engineer Graduate (Risk & Integrity) - 2027 Start (PhD)](https://jobpilot.suxrobgm.net/jobs/machine-learning-engineer-graduate-risk-integrity-2027-start-at-tiktok-usds-joint-venture-ae1bb2): Estimated $137K–$259K, below your line.
- [Schrödinger, Crystal Structure Prediction Scientist](https://job-boards.greenhouse.io/schrdinger/jobs/6078438003): Estimated $160K–$200K, below your line.
- [Chai Discovery, Software Engineer, Developer & Research Platform](https://jobs.ashbyhq.com/chaidiscovery/9be875bd-46f0-4653-9851-88e2ce49eb64): Needs more experience than a new PhD.
- [Shield AI, Perception Engineer - Multimodal & Embodied AI](https://jobs.ashbyhq.com/f7d8749a-72d6-407c-bf98-292ea630c73a/99726ac8-75b2-4719-b0ea-e470cda3148b/application?embed=true): Estimated $190K–$260K, below your line.
- [xAI (SpaceXSI), Member of Technical Staff - Model Training](https://job-boards.greenhouse.io/xai/jobs/5086324007): Closed: the posting stopped showing as open (checked 2026-10-29).
- [NVIDIA, Research Scientist, Fundamental Generative AI (new college grad)](https://jobs.anitab.org/companies/nvidia/jobs/95232560-research-scientist-fundamental-generative-ai-new-college-grad-2026): Closed: the posting stopped showing as open (checked 2026-10-29).
- [Nio, AI Robotics Researcher](https://jobs.lever.co/nio-usa/aeb18492-fd65-481d-88a3-00dcceb55840/apply): Estimated $170K–$230K, below your line.
- [Adobe, Machine Learning Engineer New Grad](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/San-Jose/XMLNAME-2027-University-Graduate---Machine-Learning-Engineer_R172085): Estimated $200K–$270K, below your line.
- [Goaly, AI Research Scientist – Early Career](https://jobs.ashbyhq.com/goaly/ffc80152-df35-45d6-8c2c-36ea8b67eb37/application?embed=true): Estimated $170K–$260K, below your line.
- [Google DeepMind, Material Science Research Engineer](https://www.indeed.com/q-chemistry-material-scientist-phd-jobs.html): Estimated $200K–$290K, below your line.
- [Fermilab, Artificial Intelligence Associate](https://fermilab.wd5.myworkdayjobs.com/FermilabCareers/job/Batavia/AI-Associates_R_009869): Estimated $95K–$130K, below your line.
- [Brain Co., Machine Learning Engineer New Grad](https://jobs.ashbyhq.com/brainco/4c9f8f00-0caf-4927-80da-02a3e53cb0cd/application?embed=true): Estimated $210K–$290K, below your line.
- [DraftKings, Data Science Engineer](https://draftkings.wd1.myworkdayjobs.com/Campus_Career_Portal/job/Boston-MA/Data-Science-Engineer--December-2026-and-May-2027-Grads-_JR14959): Estimated $170K–$220K, below your line.
- [Genesis Molecular AI, Machine Learning Infrastructure Engineer](https://jobs.ashbyhq.com/genesis-molecular-ai/388e7964-e9a3-4620-89ae-ff21fe6444cc): Needs more experience than a new PhD.
- [Safe Superintelligence (SSI), Member of Technical Staff](https://jobs.ashbyhq.com/ssi/b91659e4-9352-46fa-b3c5-4fb28827eb2e): Closed: the posting stopped showing as open (checked 2026-10-27).
- [Thinking Machines Lab, Research, Post-Training](https://jobs.ashbyhq.com/thinkingmachines/3efb6896-4840-4f90-8798-2ce49fa146e5): Closed: the posting stopped showing as open (checked 2026-10-27).
- [NVIDIA, High-Performance LLM Training Engineer New Grad](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/High-Performance-LLM-Training-Engineer---New-College-Grad-2027_JR2028237): Estimated $200K–$300K, below your line.
- [GlobalFoundries, AI/ML Systems Engineer New Grad](https://globalfoundries.wd1.myworkdayjobs.com/External/job/USA---Texas---Richardson/AI-ML-Systems-Engineer--2027-New-College-Graduate-_JR-2604163): Estimated $120K–$165K, below your line.
- [Quora, Machine Learning Engineer New Grad](https://jobs.ashbyhq.com/quora/40659fe7-545e-4b08-b6d7-2567b18b9ed3/application?embed=true): Estimated $180K–$260K, below your line.
- [General Motors, AI/Machine Learning Researcher](https://generalmotors.wd5.myworkdayjobs.com/Careers_GM/job/Mountain-View-California-United-States-of-America/Entry-Level---AI-Machine-Learning-Researcher_JR-202621753): Estimated $200K–$260K, below your line.
- [NVIDIA, Research Scientist New Grad - Robotics Research](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Seattle/Research-Scientist--Robotics-Research----PhD-New-College-Grad-2026_JR2011473): Estimated $200K–$300K, below your line.
- [Procter & Gamble, Data and AI Engineering New Grad](https://pg.wd5.myworkdayjobs.com/1000/job/CINCINNATI-GENERAL-OFFICES/Data---AI-Engineering--2027-Grads-_R000157913): Estimated $130K–$175K, below your line.
- [MITRE Corporation, Materials and Chemistry AI Scientist](https://www.clearancejobs.com/jobs/9010373/materials-and-chemistry-ai-scientist): Requires US citizenship, a green card or a clearance.
- [Applied Materials, AI Materials Research Engineer](https://zapply.jobs/jobs/eab54fed-026e-4901-8ff6-752a4e7532c3/): Estimated $190K–$250K, below your line.
- [Meta, AI Research Scientist, Agentic AI for Materials Discovery (Redmond, WA)](https://jobs.accel.com/companies/facebook-2-07d2eb1b-d3ad-4084-93df-74a124ac9233/jobs/77325788-ai-research-scientist-agentic-ai-for-materials-discovery): Closed as of 2026-10-26; same req as the Pasadena copy.
- [Meta, AI Research Scientist, Agentic AI for Materials Discovery (Pasadena, CA)](https://jobs.accel.com/companies/facebook-2-07d2eb1b-d3ad-4084-93df-74a124ac9233/jobs/77325766-ai-research-scientist-agentic-ai-for-materials-discovery): Closed as of 2026-10-26. Posted May 5, 2026, base $184K–$257K plus equity, wanted 2+ years with LLM agents plus computational chemistry; a strong fit if it reopens.
- [Meta, AI Research Scientist, Generative AI for Materials Discovery (Redmond, WA)](https://jobs.accel.com/companies/facebook-2-07d2eb1b-d3ad-4084-93df-74a124ac9233/jobs/80247080-ai-research-scientist-generative-ai-for-materials-discovery): Closed as of 2026-10-26; same req as the Pasadena copy (base $154K–$217K plus equity, 3+ years of generative-modeling research required).
- [Meta, AI Research Scientist, Generative AI for Materials Discovery (Pasadena, CA)](https://jobs.accel.com/companies/facebook-2-07d2eb1b-d3ad-4084-93df-74a124ac9233/jobs/80247076-ai-research-scientist-generative-ai-for-materials-discovery): Closed as of 2026-10-26 (no longer accepting applications). Posted May 24, 2026, base $154K–$217K plus equity, and the preferred qualifications name crystal structure prediction pipelines with MLIP relaxation, so watch Reality Labs Research (Material and Systems Innovation) for a repost.
- [Radical AI, AI Research Scientist, GNN / Foundation Models](https://jobs.lever.co/RadicalAI/025709b9-d365-4909-aecb-aba5669703da): Closed: Radical AI deleted its Lever board: api.lever.co/v0/postings/RadicalAI?mode=json returns {ok:false, error:'Document not found'} (HTTP 200 body, 404 on the HTML board), and Ashby/Greenhouse tokens radical-ai/radicalai do not exist. radical-ai.com/careers is 404; the homepage's Careers link now points to a Nodi careers page (app.nodi.global/company/radical%20ai) that shows '0 Open Positions'.
- [Google DeepMind, Research Engineer, Materials Science](https://job-boards.greenhouse.io/deepmind/jobs/7339890): Closed: The whole Greenhouse board token 'deepmind' is gone (boards-api and job-boards both 404; alternative tokens googledeepmind/google-deepmind also 404). deepmind.google/careers now sends 'View open roles' to Google Careers filtered to company=DeepMind, which has no public ATS API (the board's existing google_careers poller can cover it by adding 'DeepMind' queries or that company filter).
- [NVIDIA, Research Scientist, Autonomous Systems and Physical AI Research - PhD New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--Autonomous-Systems-and-Physical-AI-Research---PhD-New-College-Grad-2026_JR2027551): Open (base $168K-$264.5K + equity) but it explicitly requires a PhD completed in 2026 plus research experience in autonomous vehicles, robotics or embodied AI with RSS/ICRA/CoRL publications; the candidate graduates May 2027 with no robotics work.
- [Duolingo, AI Research Engineer - New PhD Graduate](https://careers.duolingo.com/jobs/8881612002?gh_jid=8881612002): Posted base $137,700–$186,300 plus equity for a new PhD (Pittsburgh or NYC); est. $185K–$280K year-1 total, midpoint about $230K, below the line.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Recommendation Video) - 2027 Start](https://lifeattiktok.com/search/7678145401619237173): Bachelor's-level req; posted base $121.6K-$243.2K (Seattle), est ~$200K-$275K total with midpoint ~$237K, below the line.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Recommendation Live) - 2027 Start](https://lifeattiktok.com/search/7670285949553707317): Bachelor's-level req; posted base $121.6K-$243.2K (Seattle), est ~$200K-$275K total with midpoint ~$237K, below the line.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce User Growth) - 2027 Start](https://lifeattiktok.com/search/7694352871949682997): Bachelor's/Master's-level San Jose sibling of the Seattle PhD User Growth req (added); posted base $128K-$316.8K but PhD leveling isn't assured; apply to the PhD req instead.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Supply Chain & Logistics) - 2027 Start](https://lifeattiktok.com/search/7675843332462872885): Bachelor's/Master's-level sibling of the Supply Chain LLM/Agent PhD req (added); posted base $121.6K-$243.2K (Seattle), est ~$200K-$275K with midpoint ~$237K, below the line.
- [TikTok, Machine Learning Engineer Graduate (Conversational AI) - 2027 Start](https://lifeattiktok.com/search/7670685495206857013): Bachelor's-level sibling of the Conversational AI PhD research scientist req (added); posted base $121.6K-$243.2K (Seattle), est ~$200K-$275K with midpoint ~$237K, below the line.
- [TikTok, Research Engineer Graduate (Monetization Technology - Business Integrity) - 2027 Start](https://lifeattiktok.com/search/7667769079948347701): Master's-level sibling of the PhD Business Integrity req (added); posted base $128K-$256K, est ~$210K-$290K total with midpoint ~$250K, below the line; apply to the PhD req instead.
- [TikTok, Research Scientist Graduate (Ads Creative) - 2027 Start](https://lifeattiktok.com/search/7668669015051405573): Master's-level req (ad-video generation post-training and reward models); posted base $128K-$256K, est ~$210K-$290K total with midpoint ~$250K, just below the line.
- [TikTok, Research Scientist Graduate (E-Commerce Recommendation Region) - 2027 Start](https://lifeattiktok.com/search/7695929967028750645): Despite the Research Scientist title it is a Bachelor's-level req (Master's preferred); posted base $121.6K-$243.2K (Seattle), est ~$200K-$275K total with midpoint ~$237K, below the line.
- [TikTok, (General Hire)Machine Learning Engineer Graduate (TikTok Recommendation) - 2027 Start](https://lifeattiktok.com/search/7663389745178757429): Bachelor's/Master's-level sibling of the PhD general-hire Scientist reqs (added); posted base $128K-$316.8K (est ~$230K-$350K on the band) but PhD leveling isn't assured; apply to the PhD req instead.
- [TikTok, (General Hire) Research Scientist Graduate (TikTok Recommendation) - 2027 Start](https://lifeattiktok.com/search/7663389956951918853): Bachelor's/Master's-level sibling of the PhD general-hire Research Scientist req (added); posted base $128K-$316.8K (est ~$230K-$350K on the band) but PhD leveling isn't assured; apply to the PhD req instead.
- [TikTok, LLM Post-training Engineer Graduate (Research & Product) - 2027 Start](https://lifeattiktok.com/search/7670285949976201477): A different req from the master's-level one screened earlier (this is id 7670285949976201477, Multimedia AI team), but it is Bachelor's-level, not PhD; posted base $128K-$316.8K (est ~$230K-$350K on the band) yet PhD leveling isn't assured, the same issue as its sibling. The topic (SFT/DPO/PPO, reward modeling, evaluation pipelines) fits well, so worth asking a recruiter whether a PhD req exists.
- [TikTok, AI Infrastructure Engineer Graduate (Algorithm Infrastructure) - 2027 Start (PhD)](https://lifeattiktok.com/search/7664534268139571509): PhD req and the band clears (posted base $162K-$387.6K, est ~$285K-$420K), but the work is LLM inference-serving systems (TP/EP/DP for 200B+ models, CUDA/Triton kernels, scheduling and load balancing), not ML research; weak fit for a materials-ML profile with no kernel background.
- [TikTok, Machine Learning Engineer Graduate (TikTok-Data-Search-Search Quality) - 2027 Summer Start (PhD)](https://lifeattiktok.com/search/7665793152026740997): PhD req (2027 summer start), posted base $162K-$316.8K (est ~$260K-$360K total), but the posting states that the Company does not provide sponsorship or any immigration-related benefits.
- [TikTok, Machine Learning Engineer Graduate (TikTok-Data-Search-Basic Ranking) - 2027 Start (PhD)](https://lifeattiktok.com/search/7667344111675246901): PhD req, posted base $162K-$316.8K (est ~$260K-$360K total), but the posting states that the Company does not provide sponsorship or any immigration-related benefits.
- [TikTok, Machine Learning Engineer Graduate (TikTok-Data-Search-Visual Search) - 2027 Start (PhD)](https://lifeattiktok.com/search/7667346535273007413): PhD req, posted base $162K-$316.8K (est ~$260K-$360K total), but the posting states that the Company does not provide sponsorship or any immigration-related benefits.
- [TikTok, (General Hire) Machine Learning Scientist Graduate (TikTok Recommendation) - 2027 Start (PhD)](https://lifeattiktok.com/search/7663389363824773381): Pays about $285K–$420K but the fit is weak (PhD-only general-hire scientist req for the core recommendation-algorithm org, asking for applied-ML research plus PyTorch; the candidate's ). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce User Growth) - 2027 Start (PhD)](https://lifeattiktok.com/search/7694346612567214389): Pays about $250K–$345K but the fit is weak (PhD req on user-value modeling, uplift/LTV estimation and sequence modeling for TikTok Shop growth; the candidate's calibrated XGBoost and t). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Knowledge Graph) - 2027 Start (PhD)](https://lifeattiktok.com/search/7676650760662157621): Pays about $250K–$345K but the fit is weak (PhD req for product knowledge-graph construction via text classification, matching and multimodal understanding; the candidate's transformer). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Recommendation/Search Alliance) - 2027 Start (PhD)](https://lifeattiktok.com/search/7669908897587824949): Pays about $285K–$420K but the fit is weak (PhD-level applied ML on merchant-creator recommendation and search plus LLM-driven merchant agents; quals ask for a PhD in CS, Engineering o). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (Commercial AI-CRM and Transaction) - 2027 Start](https://lifeattiktok.com/search/7669702699627661573): LLM-agent and post-training content, but a Master's-level req; posted base $128K-$256K, estimated $210K-$290K total with a ~$250K midpoint, just below the line.
- [TikTok, Machine Learning Engineer Graduate (Conversational AI) - 2027 Start](https://lifeattiktok.com/search/7670686314588801333): Same self-evolving LLM-agent team as the Research Scientist req, but a Bachelor's/Master's-level req with posted base $128K-$316.8K; a PhD should spend one of the two allowed applications on the Research Scientist Graduate (Conversational AI) PhD req (A143674) instead.
- [TikTok, Data Science Graduate (Advertisement Team) - 2027 Start (PhD)](https://lifeattiktok.com/search/7673232905797880069): PhD-level but a data-analysis and A/B-testing role rather than ML research; posted base $95K-$216K, estimated $170K-$235K total, well below the line.
- [TikTok, Research Scientist Graduate (Ads Creative) - 2027 Start (PhD)](https://lifeattiktok.com/search/7668681119759616309): PhD research role on post-training of ad video generation models and reward models, but it carries the master's-level band: posted base $128K-$256K; estimated $210K-$290K total with a ~$250K midpoint, below the line.
- [TikTok, Machine Learning Engineer Graduate (Data-Global E-Commerce-Search) - 2027 Start (PhD)](https://lifeattiktok.com/search/7668389759463393589): PhD search/NLP/LLM role in Seattle with posted base $153.9K-$300.96K (est. $240K-$340K total), but the posting states the company does not provide sponsorship or any immigration-related benefits for this position.
- [TikTok, (General Hire) Machine Learning Engineer Graduate (Performance Monetization) - 2027 Start (PhD)](https://lifeattiktok.com/search/7669691057987520773): Pays about $250K–$350K but the fit is weak (General-hire pool across TikTok's performance-ads ML teams (targeting, ranking, measurement, creative); broad applied-ML fit for the candida). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (Brand Ads) - 2027 Start (PhD)](https://lifeattiktok.com/search/7668698260232702261): Pays about $250K–$350K but the fit is weak (Inventory forecasting, auction optimization and delivery-quality ML for brand ads; the candidate's forecasting and estimator work (XGBoost, ). Listed so you can override.
- [TikTok, Machine Learning/Research Engineer Graduate (Monetization Technology-Ads Core Global) - 2027 Start (PhD)](https://lifeattiktok.com/search/7668809845088504117): Pays about $250K–$350K but the fit is weak (Ads Core ML research engineering on delivery, CTR/CVR ranking, bidding and traffic strategy with ML/RL/LLM; the candidate's modeling and dis). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (Monetization Technology - Ads Core Global) - 2027 Start (PhD) - Graduate (Global Monetization Product and Technology) - 2027 Start (PhD)](https://lifeattiktok.com/search/7668675484492597557): Pays about $250K–$350K but the fit is weak (Ads Core platform research on ranking, bidding and budget with ML/DL, RL, LLM and scaling laws in ads recommendation; the candidate's transf). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce User Growth) - 2027 Start (PhD)](https://lifeattiktok.com/search/7694351754099804469): Pays about $280K–$400K but the fit is weak (Growth and marketing algorithms (user value modeling, uplift models, operations research, new-user recommendation); the candidate's XGBoost ). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Knowledge Graph) - 2027 Start (PhD)](https://lifeattiktok.com/search/7676647728043280645): Pays about $280K–$400K but the fit is weak (Product knowledge-graph construction with NLP and multimodal classification (category, brand, SPU, buyer-product links); the candidate's tra). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Recommendation/Search Alliance) - 2027 Start (PhD)](https://lifeattiktok.com/search/7669909088788138245): Pays about $240K–$340K but the fit is weak (Merchant-creator matching with recommendation and search models plus LLM-powered merchant agents and ML-agents that automate algorithm devel). Listed so you can override.
- [TikTok, Machine Learning Engineer Graduate (E-Commerce Recommendation Live) - 2027 Start (PhD)](https://lifeattiktok.com/search/7670283981954746677): Pays about $240K–$340K but the fit is weak (Live-commerce recommendation stack from recall to mixed ranking with generative recommendation, large recommendation models and RL; the cand). Listed so you can override.
- [Iambic Therapeutics, Machine Learning Scientist - Large Multimodal Models - Post-Training](https://jobs.ashbyhq.com/iambic-therapeutics/50be2fab-54c1-4310-8cec-3fe6123b8a8f/application?embed=true): Open on Iambic's Ashby board (remote, Boston option) and welcomes recent PhDs, but prints no pay; Iambic's sibling ML bands (Machine Learning Scientist - Clinical Prediction $148K-$186K; Discovery ML Research Scientist II/Senior $146K-$204K) imply roughly $180K-$260K total with options, below the line.
- [Anthropic, Research Engineer, Life Sciences](https://job-boards.greenhouse.io/anthropic/jobs/5265365008): Posted salary $350K-$500K is Anthropic's mid/senior research-engineer band and the req prefers 8+ years of ML experience with demonstrated LLM training; leveled above a new PhD (Anthropic is not on the stretch list).
- [Lila Sciences, Software Engineer, AI Platform](https://job-boards.greenhouse.io/lilasciences/jobs/4031328009): Platform software-engineering req requiring a minimum of 8 years of commercial Go/Python experience plus MLOps/Kubernetes depth; base $144K-$240K.
- [Lila Sciences, Scientist II/Senior Scientist, Computational Biophysics](https://job-boards.greenhouse.io/lilasciences/jobs/4340155009): Requires deep hands-on molecular dynamics, MM/GBSA and RBFE/ABFE free-energy experience with protein-ligand modeling; base $140.8K-$217.8K, estimated $190K-$300K total, midpoint below the line.
- [Lila Sciences, Research Engineer, Scientific Data & Workflow Infrastructure](https://job-boards.greenhouse.io/lilasciences/jobs/4286513009): Data-provenance and metadata infrastructure engineering (schemas, APIs, lineage tooling) for drug-discovery workflows rather than ML research; base $148K-$240K, so year-1 pay is borderline for a new PhD at the lower rung.
- [Periodic Labs, Forward Deployed Engineer, Physics & Simulation](https://jobs.ashbyhq.com/periodic-labs/1bab7e17-20fd-4b82-a152-98b96375a626): Periodic's own page now lists $250K-$350K + equity (the earlier screen cited $180K-$250K), but the role wants numerical continuum/PDE simulation experience (CFD, mesh generation, solver tuning) and extended on-site time in Taiwan; customer-facing engineering rather than ML research.
- [Periodic Labs, ML Systems Engineer](https://jobs.ashbyhq.com/periodic-labs/d9180228-c113-4d5f-a4d6-793994e50b7c): $250K-$350K base + equity, but it is an ML-infrastructure req wanting deep expertise in Megatron-LM training, Ray, SGLang serving, sandboxing, CUDA/Triton kernels or NCCL, not a research role.
- [Periodic Labs, Computational Scientist, Structural & Thermal](https://jobs.ashbyhq.com/periodic-labs/0d96f03c-8f08-44ae-a7cb-8c4bbc80976c): $250K-$350K + equity and early-career PhDs are encouraged, but the core requirement is code-level computational mechanics (custom FEM, constitutive models) with a strong solid-mechanics and heat-transfer foundation, which an ML/crystal-structure-prediction PhD does not have.
- [Periodic Labs, Computational Scientist, Differentiable Physics](https://jobs.ashbyhq.com/periodic-labs/ccdb34b1-b67c-4dbf-8acb-fe786f2ab38b): $250K-$350K + equity and sponsors visas, but requires code-level experience building PDE/continuum solvers with at least some fluid dynamics and deep expertise in a continuum domain; the candidate's simulation background is atomistic.
- [Periodic Labs, Research Scientist, Condensed Matter Theory](https://jobs.ashbyhq.com/periodic-labs/01d2c4b2-d848-4426-ad5f-7f1052db3a63): Confirmed open on Periodic's own Ashby board (Menlo Park or Montreal; $225K-$325K + equity; sponsors visas), but it requires a PhD in condensed matter theory focused on quantum materials with a strong independent publication record, not an ML-for-materials profile.
- [Pinterest, PhD University Grad Machine Learning Engineer (USA)](https://www.pinterestcareers.com/jobs/?gh_jid=8140363): Pays about $220K–$330K but the fit is weak (General PhD university-grad MLE pool across recommendation, search, ads, NLP and graph learning; the candidate's XGBoost and transformer cla). Listed so you can override.
- [Google, Software Engineer, Systems Research, PhD, Early Career](https://www.google.com/about/careers/applications/jobs/results/76908711519363782-software-engineer-systems-research-phd-early-career): Early-career PhD req at Google's L4 band (base $147K-$211K + 15% bonus + equity, est. $250K-$330K) in Sunnyvale or Seattle, but the minimum qualifications require research experience in computer-systems design and implementation (storage, memory, distributed systems, architecture) with systems-venue papers; a materials-science ML PhD does not clear that bar.
- [NVIDIA, High-Performance LLM Training Engineer - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/High-Performance-LLM-Training-Engineer---New-College-Grad-2027_JR2028237): Performance-engineering req (M.S. or PhD) wanting a deep computer-architecture and GPU-architecture background, processor/system performance modeling and CUDA rather than ML research; a PhD would land at Level 3 (posted base $152K-$241.5K, Level 2 is $124K-$195.5K), est. $220K-$300K total, borderline against the line even before the fit problem.
- [NVIDIA, Research Scientist, AI for Graphics and Gaming - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--AI-for-Graphics-and-Gaming---New-College-Grad-2026_JR2011267): Open (base $168K-$264.5K + equity) but requires deep-learning experience in image/video generation or graphics and hands-on training of large models on hundreds to thousands of GPUs; the profile has neither, and the req has carried the 2026 label since January.
- [NVIDIA, Research Scientist, Robotics Research - PhD New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/US-WA-Seattle/Research-Scientist--Robotics-Research----PhD-New-College-Grad-2026_JR2011473): Open and pays like the other NVIDIA Research reqs (base $168K-$264.5K + equity, est. $260K-$350K), but it is a Seattle Robotics Lab manipulation req that wants a robotics PhD with RSS/CoRL/ICRA-level publications, ROS and Isaac Sim/MuJoCo experience and hands-on robot hardware; nothing in the profile clears that bar.
- [Qualcomm, AI Software Core Software Engineer - AI Software Platform - Machine Learning Engineering](https://qualcomm.eightfold.ai/careers/job/446718120116): Entry-level/senior AI-SDK toolchain software req (a PhD qualifies) with San Diego base $140.8K–$211.2K plus bonus and RSUs; est. $170K–$260K total, midpoint about $215K, below the line; embedded AI-software tooling, not research.
- [SambaNova Systems, AI Performance Engineer New Grad](https://sambanova.ai/sambanova-available-positions/?gh_jid=6224936004): BS-level ML performance-engineering req (MS/PhD preferred) with posted base $131.2K–$196.8K plus equity; est. $160K–$240K total, below the line; inference bring-up and kernel optimization rather than research.
- [Conviva, AI/ML Engineer](https://www.conviva.ai/careers/job/8036615003?gh_jid=8036615003): Posted base $180K–$250K plus private-company equity, PhD preferred; est. $195K–$280K total, midpoint about $240K, below the line; streaming/agent-analytics ML at a 20-year-old private company.
- [GoodPower, Machine Learning Scientist](https://goodpower.applytojob.com/apply/HK1iqPLsBu/Machine-Learning-Scientist): Nonprofit remote ML-scientist role wanting a PhD with 3–5 years of applied ML (recent PhDs considered); posted salary $160K–$190K with no equity, far below the line.
- [Interdigital, Research Engineer - 6G AI-Enabled Systems and Testbeds](https://interdigital.wd5.myworkdayjobs.com/InterDigital_Career/job/Conshohocken-PA/Research-Engineer---6G-AI-Enabled-Systems-and-Testbeds_REQ26-1144): 6G wireless-systems research engineer (MS minimum, PhD preferred) in Conshohocken, PA with no range printed; InterDigital research-engineer pay is roughly $130K–$190K total, below the line, and the work is RAN/core-network testbeds.
- [Synhawk, Member of Technical Staff: Junior AI Researcher](https://jobs.ashbyhq.com/synhawk/4f6cca01-cf7d-4cb6-8f18-b9c5acf7d540/application?embed=true): Junior-researcher title at a small early-stage deepfake-detection startup with no pay printed; est. $150K–$230K total counting paper equity, below the line; audio/video media forensics.
- [Trace Labs, Researcher](https://jobs.ashbyhq.com/tracelabs/7c8ad43b-bb8c-4cc2-8004-25a66d575822/application?embed=true): Posted NYC base $140K–$260K plus early-stage equity for an MS/PhD in robot learning; est. $170K–$300K total, midpoint about $235K, below the line, and the research is robotics training-data quality.
- [KLA, AI Engineer - Computer Vision/Signal Processing](https://kla.wd1.myworkdayjobs.com/Search/job/Milpitas-CA/AI-Engineer--Computer-Vision-Signal-Processing_2638582): PhD new-college-graduate req with posted Milpitas base $136.3K–$231.7K plus incentive and ESPP; est. $190K–$290K year-1 total, midpoint about $240K, below the line; deep learning for reticle-inspection imaging, publications required on the resume.
- [Applied Intuition, Research Engineer New Grad](https://jobs.ashbyhq.com/applied/45fc41cd-8280-4010-ba1f-def6114b3e39/application?embed=true): Posted base $140K–$200K plus private-company equity for MS/PhD Dec 2026–Summer 2027 grads; est. $180K–$280K total, midpoint about $230K, below the line; research focus is VLA/world-model autonomy and robotics.
- [Bot Auto, Algorithm Engineer New Grad - Deep Learning & Vision](https://job-boards.greenhouse.io/botauto/jobs/5371947008): Autonomous-trucking perception/3D-vision new-grad role (BS/MS/PhD) in Houston with no pay printed; an early-stage trucking startup likely lands $150K–$230K total, below the line.
- [Preference Model, Member of Technical Staff New Grad - Machine Learning Capabilities](https://jobs.ashbyhq.com/Preference-Model/44642065-e592-44ba-810d-a019703463b6/application): Posted SF base $165K–$200K plus seed-stage equity and a discretionary bonus advertised as $0–$300K+; est. $200K–$280K total without that bonus upside, midpoint below the line. Says visa sponsorship is available but wants recent grads who can start soon, not a May 2027 start.
- [SRI International, Materials Research Scientist/Engineer](https://careers-sri.icims.com/jobs/6428/materials-research-scientist-engineer/job): Nanophotonics/metasurface materials research (PhD, 0–2 years) at a nonprofit institute that requires U.S. citizenship with DoD security-clearance eligibility; posted salary $115,710–$172,115, far below the line.
- [Hewlett Packard Enterprise, AI and Machine Learning Engineering Graduate](https://hpe.wd5.myworkdayjobs.com/en-US/jobsathpe/job/Durham-North-Carolina-United-States-of-America/AI-and-Machine-Learning-Engineering-Graduate_1213475): Bachelor's-level graduate program (master's only 'desirable', 0–2 years) in Durham, NC with no range printed; HPE graduate packages run roughly $100K–$160K total, far below the line.
- [Vertex, Computational Chemistry Research Scientist - Computational Drug Design](https://vrtx.wd501.myworkdayjobs.com/en-US/vertex_careers/job/Boston-MA/Computational-Chemistry-Research-Scientist---Computational-Drug-Design--_REQ-30307): Computational-chemistry drug-design scientist (PhD, 0–3 years) with posted base $108K–$162K plus bonus and equity; est. $130K–$200K total, far below the line, and it wants structure-based drug-design expertise.
- [General Motors, Entry-Level - AI and Machine Learning for Automation Researcher](https://generalmotors.wd5.myworkdayjobs.com/en-US/careers_gm/job/Warren-Michigan-United-States-of-America/Entry-Level---AI-and-Machine-Learning-for-Automation-Researcher_JR-202621769): No immigration sponsorship and a U.S.-Person export-control requirement; also a robotics-manipulation RL role in Warren, MI with no pay printed (the body text even calls it a summer intern researcher).
- [General Motors, Entry-Level - AI/Machine Learning Researcher](https://generalmotors.wd5.myworkdayjobs.com/en-US/careers_gm/job/Mountain-View-California-United-States-of-America/Entry-Level---AI-Machine-Learning-Researcher_JR-202621753): Genuine fresh-PhD research req with base $128K–$279K, but GM states it provides no immigration sponsorship (H-1B, OPT, STEM OPT) and requires a U.S. Person under export control.
- [Quora, Machine Learning Engineer - New Grad - Quora - Remote](https://jobs.ashbyhq.com/quora/40659fe7-545e-4b08-b6d7-2567b18b9ed3): Posted US base $107,360–$152,900 plus equity for a BS/MS/PhD new grad; est. $150K–$220K total, far below the line.
- [Microsoft, Quantum Engineer - Artificial Intelligence and Devices](https://apply.careers.microsoft.com/careers/job/1970393556998613): IC4 engineering req (base $119.8K–$234.7K in Redmond) that requires a doctorate plus 1+ years of industry or postdoc experience, so not a new-grad level; also subject to ITAR/EAR export-control citizenship verification.
- [Adobe, 2027 University Graduate - Machine Learning Engineer](https://adobe.wd5.myworkdayjobs.com/en-US/external_experienced/job/San-Jose/XMLNAME-2027-University-Graduate---Machine-Learning-Engineer_R172085): Posted base $139.7K–$202.25K in CA/NY ($102.4K–$202.25K US-wide) for an MS/PhD Dec 2026–Jun 2027 grad; est. $210K–$270K year-1 total with AIP bonus and new-hire equity, midpoint below the line; marketing-analytics ML (attribution, media-mix), not research.
- [Aurora Innovation, Applied Researcher](https://jobs.ashbyhq.com/aurora-operations-inc/eb7ed3f2-a8f5-416d-b880-4ed7c930f9c3/application?embed=true): Pays about $290K–$420K but the fit is weak (PhD-level applied-research req on vision-language-action foundation models for the Aurora Driver, with no years-of-experience bar; your tran). Listed so you can override.
- [Apple, Applied Machine Learning Research Engineer (Video Computer Vision)](https://jobs.apple.com/en-us/details/200685190-3956): Requires 3 years of industry experience and pays $150,400-$225,300 base; computer-vision focus.
- [Apple, Multimodal AI Applied Scientist, SIML - ISE](https://jobs.apple.com/en-us/details/200689528-0836): Open and in the $184,700-$324,800 band, but requires expert-level multimodal LLM/encoder research with first-author papers; fit 2.
- [Apple, AIML - Applied AI Scientist, Image Autograder Systems, Evaluation](https://jobs.apple.com/en-us/details/200671795-0836): Evaluation/autograder work is relevant, but it is VLM image-quality specific and the base is $150,400-$277,600; est. $210K-$300K, right at the line.
- [Apple, AI Research Scientist: Multimodal Foundation Models - Architecture, Pre-Training & Distillation](https://jobs.apple.com/en-us/details/200672934-3337): Base $142,300-$263,300 and requires hands-on large-scale LLM pre-training experience; est. $200K-$290K, borderline-below.
- [Apple, AIML - Machine Learning Research (Seattle)](https://jobs.apple.com/en-us/details/200632967-3337): Base $142,300-$263,300 (ICT3 band) and requires 1+ years of ML experience in search/NLP plus proven LLM post-training; est. $200K-$290K, borderline-below.
- [Apple, Machine Learning Scientist - Apple Services Engineering, GenAI & ML Frameworks](https://jobs.apple.com/en-us/details/200687461-2459): Requires 3+ years of relevant work experience.
- [Apple, Applied Research Scientist, Proactive Intelligence - Agentic Systems and Generative Modeling](https://jobs.apple.com/en-us/details/200651116-0836): Requires a minimum of 3 years of applied ML/product experience.
- [Apple, Research Scientist/Engineer - Agentic Workflows](https://jobs.apple.com/en-us/details/200631338-3760): Same $175,000-$308,500 band and open to BS/MS/PhD, but asks for 'significant experience' building SOTA prototypes in agentic workflows; fit 2-3, lower priority than the added Apple post-training reqs.
- [Adobe, 2026 University Graduate - Research Scientist/Engineer](https://adobe.wd5.myworkdayjobs.com/external_university): Targeted PhDs graduating Dec 2026-Jun 2027 but Built In shows it removed on 2026-01-30 and it is not on Adobe's experienced board (university board API returns 403); posted base $120,700-$238,600, below the line anyway. Watch for a '2027 University Graduate' repost.
- [Adobe, Research Engineer (Adobe Research, Seattle)](https://adobe.wd5.myworkdayjobs.com/external_experienced/job/Seattle/Research-Engineer_R166886): Posted base $120,700-$238,600 ($146,300-$211,850 in Washington); est. $180K-$270K total, below the line; model-compression focus.
- [Salesforce, Research Scientist - Salesforce AI Research](https://salesforce.wd12.myworkdayjobs.com/External_Career_Site/job/California---Palo-Alto/Research-Scientist---Salesforce-AI-Research_JR214107-1): Open (Palo Alto/SF) and PhD-friendly, but the posted $117,200-$313,700 base is a multi-level band; a new-grad MTS offer typically lands ~$180K-$220K base, est. $230K-$290K total, below the line.
- [Netflix, AI Research Scientist 4/5 - Generative Models, Recommender Systems](https://explore.jobs.netflix.net/careers/job/790318859750): Pays $300K-$537K all-cash but asks for a 'seasoned' L4/L5 scientist with post-training expertise; Netflix lists no new-grad research roles.
- [Snap, Research Scientist, Research](https://careers.snap.com/job?id=R0044935): Open (posted 2026-10-14, Bellevue/LA), PhD with no years bar, but Zone A base is $173K-$259K plus RSUs, est. $230K-$290K total, right at the line, and it is generative search/ranking/personalization work (fit 2).
- [Cohere, Senior Research Engineer - Safety Tooling and Data](https://jobs.ashbyhq.com/cohere/2d4d224f-94d4-40ce-88d5-5d340bc0da4e): Senior title; Cohere is not on the science-company exception list. All of Cohere's US research reqs are senior/staff or 5+ years.
- [Cohere, Member of Technical Staff - Post-training (Data Infrastructure)](https://jobs.ashbyhq.com/cohere/eef82766-7e31-430f-a102-bc33a5022597): Data-pipeline engineering role (distributed processing, inference at scale) rather than research; the CA$295K-CA$535K band is a multi-level, multi-currency range, and no US figure is given.
- [Cerebras Systems, ML Research Scientist - Inference ML](https://jobs.ashbyhq.com/cerebras/cb57dac6-84cc-4860-9732-39c60514a2ab): Requires a PhD plus 3+ years of relevant research or industry experience; no pay posted.
- [Mistral AI, AI Scientist](https://jobs.ashbyhq.com/mistral.ai/9fc579c8-784c-4b91-bcd0-392f35d13100): Palo Alto req whose required list includes audio/speech processing experience and training large transformers in a distributed setting; speech-focused, fit 2; no pay posted.
- [Reka, Member of Technical Staff (ML)](https://jobs.ashbyhq.com/reka/731e2ebc-2e66-458a-9962-0bc880016941): No pay posted, remote-first (US/UK/Remote) and wants a proven track record of shipping ML at scale; a new-PhD package at a ~$1B startup likely lands $200K-$290K, below the line.
- [Liquid AI, Member of Technical Staff - ML Research Engineer, Data](https://jobs.ashbyhq.com/liquid-ai/c7251e1b-d7bf-4d03-8b9e-1382743bef2c): Requires 1+ year post-PhD (or 3+ with MS); a May 2027 graduate has 0 years; no pay posted.
- [Together AI, Research Engineer, Post-Training Inference](https://job-boards.greenhouse.io/togetherai/jobs/5179372007): Requires 2+ years building production ML services plus vLLM/SGLang inference-engine experience; base $200K-$290K.
- [xAI (SpaceXSI), Member of Technical Staff - Multimodal Understanding](https://job-boards.greenhouse.io/xai/jobs/5111374007): Qualifies on paper ($180K-$440K base, no years stated) but is image/video/audio pre-training and tokenizer work, fit 2; the post-training and model-training reqs are the better use of an application.
- [Thinking Machines Lab, Research, Coding Agents](https://jobs.ashbyhq.com/thinkingmachines/71c91050-688e-45e9-b98e-891b82d693e8): Same terms; coding-agent specialization, fit 2.
- [Thinking Machines Lab, Research, Safety](https://jobs.ashbyhq.com/thinkingmachines/01aba71c-b55f-4df5-b803-dc545e6a9434): Required qualification is a hands-on AI-safety research background (RLHF/RLAIF, red-teaming); the candidate's safety-adjacent work is policy classification, not safety research.
- [Thinking Machines Lab, Research, General Agents](https://jobs.ashbyhq.com/thinkingmachines/885f32cc-5b1c-465c-af5a-e88634065bc6): Same terms; agentic RL infrastructure and synthetic environments, fit 2-3; apply only after the post-training reqs.
- [Thinking Machines Lab, Research, RL Scaling](https://jobs.ashbyhq.com/thinkingmachines/0871bc29-7ca0-4906-a674-7b32527617ab): Same terms as the added reqs but wants deep async-RL and inference-systems expertise (quantization, KV cache, MoE serving); fit 2 for this profile.

</details>

<!-- BOARD:END -->
