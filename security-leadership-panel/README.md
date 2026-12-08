# Security Leadership Panel: AI and the Future of Security Programs

**Event:** AWS re:Invent 2026
**Session:** _TODO (not in my session surveys)_
**Panelists:** Evan (CISO, Robinhood), Derek (CISO, a SaaS company), Sunil (former CISO), Michael (OpenAI)
**Moderator:** AWS
**Format:** Panel, about 35 min (my recording starts shortly after the opening)

![Me with the AWS banner at re:Invent 2026](images/00-aws-banner-me.jpg)

## TL;DR

AI is speeding up both attack and defense. "Speed cannot save us": organizations have to **learn** faster, not just build defenses as fast as attackers build attacks. The panel focused on attack chains over severity scores, where human judgment still matters, the unsolved problem of **verification**, a more technical and builder-minded CISO role, and new ways for boards to measure security.

## Slides from the same session (likely)

These two slides came between my SEC430 and SEC235 photos, in a different room style from the breakouts, with live captions. I think they're from the talk that came just before the panel, but **I haven't confirmed that.**

### Autonomy needs a foundation

**Identity** (*who is acting?*): authentication and authorization for every human and non-human identity, behind every signal, every decision and every action. Then a pipeline:

| Telemetry | → | Context | → | Reasoning | → | Action |
|---|---|---|---|---|---|---|
| *What is happening?* Ubiquitous, real-time visibility across the digital estate | | *What does it mean?* Asset inventory, security graphs, relationships, posture and business knowledge | | *What do we do?* **Agents decide what matters and what to do. That is autonomous security.** | | *What stops it?* Policy enforcement, orchestration, containment and remediation |

![Autonomy needs a foundation](images/01-autonomy-needs-a-foundation.jpg)

### Security at machine speed: AWS Continuum + security services

**Autonomous security (AWS Continuum):**

| Build | Run | Challenge |
|---|---|---|
| Continuum for **code vulnerabilities** and **software supply chain** | Continuum for **agents** and **threats** | Continuum for **pen testing** |

The arrow labeled **"Close the loop"** feeds Challenge findings back into Build.

**The foundation (AWS security services):**

| Identity | Telemetry | Context | Action |
|---|---|---|---|
| IAM Workload Identity · IAM Credential Broker · ACM and Private CA | Amazon GuardDuty · AWS CloudTrail · Amazon CloudWatch | AWS Security Hub · Amazon Inspector · AWS Agent Registry | Automated Reasoning for agent policies · AgentCore Gateway · AWS WAF · AWS Network Firewall |

Live caption: *"…actually used them to build Continuum. Right? Matt…"*

![Security at machine speed](images/02-security-at-machine-speed-continuum.jpg)

## Fix attack chains or rewrite in Rust?

- **Evan:** severity ratings matter less than **attack chains**. A low-rated internal bug next to two exposed vulnerabilities and a lateral-movement path can be a direct route to sensitive data. **Fix chains before rewriting.**
- **Derek:** do both. Find your exposure points and blast radius, know your choke points, and move to modern, memory-safe languages where you can. Secure-by-design is much easier on new projects than on old ones.
- **Michael:** each new model generation finds older bugs and whole new categories of vulnerabilities. "We've seen the worst models this year." In a year, writing new software may be much cheaper.

## Where AI decisions end and human judgment begins

- **Sunil:** think of a **2x2 of risk vs. reward**, where risk includes how *reversible* a mistake is. The interesting question is how AI moves into the high-risk, high-reward work humans own today.
- **Derek:** AI can handle the basics, like endpoint alerts. Decisions with business consequences that ripple outward need **judgment**, and where that line falls keeps moving.
- **Evan (Robinhood):**
  - Packaged security standards plus the **history of every approved exception** into a **knowledge graph** for agents.
  - Engineers write design proposals with an agent that has Robinhood's security context. It reviews the design **before** any human security reviewer sees it. That pushes security all the way into the document-writing stage.
- **Michael (OpenAI):**
  - Much internal work is people passing output from their agent to someone else's ("meat proxies").
  - CVE exploitation used to take about **two years**. Now some CVEs are exploited **before they're even published**.
  - Connecting corporate context (Slack, email, code) to agents, *safely*, is a big advantage.

## Verification is the unsolved problem

- How much AI an organization uses depends on how confident it is that it can **check the AI's work**.
- The industry has mostly cracked *building* with AI, but not *verifying* what it builds.
- Frontier models are great at finding known kinds of vulnerabilities, but weak on **business-logic and reliability** issues.
- Over the next one or two years, the conversation will move from "fix all the vulnerabilities" to "continuously verify the whole environment."
- **Michael:** verification is hard and expensive. Expect progress first at **runtime**, from analyzing logs and fixing issues in real time.
- One option: use your **systems of record** and a knowledge graph to apply risk-based verification without formal methods.

## How the CISO role is changing

- **Evan:** the CISO has to be one of the **most technical people** in the company. Expect more combined CIO/CISO/CTO roles.
- **Derek:**
  - Think like a builder, learn every part of the business, and have risk-vs-reward conversations in each listener's terms.
  - Be the **calmest person in the room** when everything is on fire.
  - "**Engineering** trust," with the weight on *engineering*.
  - Give up some control. Not everything can run through the CISO anymore.
- **Others:** CISOs have to teach other executives (without acronyms). The role may become as important as the CFO. "**Governing autonomy**" beats "controlling everything."
- **Robinhood example:** the security team builds **platforms** other developers can build on. A developer shipped an internal tool that shows which IAM roles you need. Because it ran on the security platform and went through design review, that was welcome, not a problem.

## Advice for boards

- Traditional security metrics and KPIs don't work anymore, and **not all risk is equal** across a company.
- Questions boards should ask:
  - What share of operational workflows are **fully run by agents**, and how well does each agent perform?
  - What specific threats does *this* business face (not just a risk register), and what business, technical and governance controls cover them?
  - Can we adopt new technology **at the speed we want**?
- Focus on **business risk**, not counts of vulnerabilities.

## Predictions: one year from now

| Panelist | Prediction |
|----------|-----------|
| Michael | Whole classes of vulnerabilities eliminated, and an "AGI moment" where security systems **improve themselves** |
| Derek | The industry trusts **self-healing and auto-remediation** much faster than expected |
| Evan | **Vendor risk management gets turned upside down.** Many SOC 2 reports are weak, and as suppliers get breached, CISOs question which vendors they need |

## Closing thoughts

- Security analysts need to become **builders and engineers**, and fast.
- AWS is renaming its "CISO Circle" to the **"Security Circle"** because CIOs and engineering leaders now attend.
- **Evan's recommendation for getting started:** every employee picks one part of their daily work and has an agent doing it end to end within **30 days**. Then do it in half the time.
- One word each on the state of security: *optimistic*, *energized*, *thoughtful*, *excited*.

## Photos

Photos are embedded in the sections above:

1. [Autonomy needs a foundation](images/01-autonomy-needs-a-foundation.jpg)
2. [Security at machine speed: AWS Continuum](images/02-security-at-machine-speed-continuum.jpg)
3. [The AWS sign and booths on the expo floor](images/03-expo-hall-aws.jpg)
4. [Expo floor, wide view](images/04-expo-hall-wide.jpg)

---
*From my own recording via automatic transcription. Panelists are identified by first name as heard; confirm names and titles from the session listing.*
