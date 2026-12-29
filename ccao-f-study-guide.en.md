# Claude Certified Associate - Foundations (CCAO-F) Exam Study Guide

> Translated from the Japanese source: `ccao-f-study-guide.md`

> This guide is built on **the official Anthropic Exam Guide Version 1.1 (effective December 7, 2026 — the full English original text has been obtained and verified)** as its primary source. The "Certification Overview," "Target Audience," "Learning Objectives for the 6 Exam Domains," and "3 Official Sample Questions" sections are translations of the official guide's original text. The old Version 1.0 (effective July 2026, 7-domain structure) content has been kept at the end of the document for reference, while the main body has been fully rewritten to match V1.1.
>
> **Document Control (from the official guide)**: Version 1.0 (July 2026, initial release) → Version 1.1 (December 7, 2026, "Revised objectives, descriptions, and sample items")
>
> **Free official prep course**: The "Claude Certified Associate - Foundations Prep Course" is available for free on the Anthropic Partner Academy (Skilljar) ([registration link](https://anthropic-partners.skilljar.com/checkout/3dgubihvhipn4)). Recommended prerequisite courses: Claude 101, AI Fluency: Framework & Foundations, AI Capabilities and Limitations. It consists of 8 lessons in total (see Section "6. How to Prepare" for details).
>
> Note: CCAO-F (Claude Certified **Associate** - Foundations) is a **separate certification** from `ccar-f-study-guide.md` (Claude Certified **Architect** - Foundations, exam code CCAR-F), which already exists in this repository. The Associate edition (this guide) is aimed at **business roles** and assumes no programming or API experience, while the Architect edition is aimed at **technical practitioners** working with agent design, MCP, and Claude Code.
>
> **Background**: In March 2026, Anthropic launched the "Claude Partner Network (CPN)" with a $100 million investment to help partner companies adopt Claude. Initially, only a technical certification for architects was offered, but in July 2026 this was expanded to a four-certification structure that includes this credential (CCAO-F). On December 7, 2026, three certifications — CCAO-F, CCDV-F, and CCAR-P — received content updates (CCAR-F was not included).

---

## 1. About This Certification (from the official guide)

The Claude Certified Associate – Foundations certification **validates that an individual can effectively use Claude as a core productivity tool in a business role**. Certified individuals can translate business objectives into well-designed interactions with Claude, critically evaluate and adapt Claude-generated output before use, select the Claude capabilities, models, and context strategies appropriate to a task, design and maintain repeatable Claude-powered workflows for themselves or their team, and apply data-sensitivity, governance, and responsible-use judgment in everyday work.

This guide is the official reference for candidates preparing to take the exam. It describes the certification's purpose, target audience, exam format and content blueprint, scoring methodology, policies, and the code of conduct that all candidates agree to. Read it in full before scheduling your exam.

## 2. Purpose and Value of the Certification (from the official guide)

The primary purpose of the Claude Certified Associate – Foundations certification is to provide an independent assessment of the applied knowledge, skills, and abilities needed to use Claude effectively in real business workflows. Earning this certification demonstrates to employers, clients, and teams that the holder is not merely a "casual user" but an **intentional, informed operator** — someone who can specify work precisely, judge output quality before acting on it, select the right capability and model for the task, configure Claude for repeatable use, and apply organizational policy around data sensitivity and responsible use.

Certified candidates can demonstrate effective practice in:
- Translating business objectives into well-designed Claude interactions, decomposing complex work, and diagnosing underperforming prompts
- Critically evaluating, verifying, and adapting Claude-generated output before use, and applying human accountability standards
- Selecting the Claude capabilities (Projects, Artifacts, Skills, research, analysis via code execution, connectors, and memory), models, and context strategies appropriate to the task, balancing quality, efficiency, and cost
- Designing, configuring, and maintaining repeatable Claude-powered workflows for themselves or their team

## 3. Target Audience (from the official guide)

This certification is intended for **practitioners who use Claude as a core productivity tool and build Claude Projects as part of their day-to-day role**. This audience primarily includes business analysts, project managers, and operations leads; professionals in marketing, communications, HR, and education who use AI to raise the quality of their deliverables; consultants and team leads who support AI tool adoption within a department or organization; and knowledge workers who rely on Claude for content creation, analysis, planning, and process support. It covers both staff who maintain and optimize ongoing AI-powered workflows internally, and external practitioners who support initial adoption, use-case identification, and process reimagining.

Associate candidates go beyond basic question-and-answer usage: they translate business objectives into structured interactions, critically evaluate AI-generated content for accuracy, relevance, and appropriateness, adapt output for different audiences and business contexts, retain full accountability for AI-assisted work, and recognize when human expertise, verification, or escalation is required. **They apply the four AI Fluency competencies — Delegation, Description, Discernment, and Diligence** — and exercise independent judgment within defined organizational policies and AI governance frameworks.

The expected candidate uses claude.ai regularly on web, desktop, and mobile — including chat, Projects, Artifacts, and the model selector, as well as research, analysis via code execution, file/image upload, pre-built approved custom Skills, connectors such as Google Drive, Gmail, and calendars, and memory management including incognito chats. They have hands-on work experience and can independently complete common productivity and workflow tasks on the platform.

---

## 4. Exam Overview (from the official guide)

| Item | Details |
|---|---|
| Certification | Claude Certified Associate – Foundations |
| Exam code | CCAO-F |
| Number of items | **70 items (60 scored + 10 unscored pilot items)**. Candidates are not told which items are pilot items, and they do not affect the score |
| Item format | Scenario-based multiple-choice questions. Each item states how many answers should be selected |
| Time limit | 120 minutes |
| Prerequisites | None. Hands-on workplace experience is recommended but not required. Certification is awarded based on exam performance alone |
| Passing score | Scaled score of **720** on a 100–1,000 scale |
| Exam fee | $99 USD |
| Validity period | **12 months** from the date the certification is awarded |
| Results reporting | Pass/fail and scaled score (100–1,000), plus domain-level performance percentages |

### Scoring Methodology

This exam uses a **criterion-referenced assessment**. Each candidate is measured against a fixed standard of achievement, not against other candidates. The passing score was established through a formal standard-setting study in which trained subject-matter experts determined the level of performance expected of a minimally qualified candidate (MQC). **Unscored items (pilot items) are evaluated only for use in future exam forms and do not affect your score**. Domain-level performance percentages are provided for self-understanding only and **are not used in the pass/fail determination** (pass/fail is based solely on the overall scaled score).

---

## 5. Exam Domains and Weighting (all 6 domains, from the official guide)

| Domain | Content Area | Weight |
|---|---|---|
| 1 | Task Definition and Prompting | 15% |
| 2 | Output Evaluation and Quality Control | **20% (highest weight)** |
| 3 | Capability, Model, and Context Selection | 15% |
| 4 | Workflow Design and Integration | 18% |
| 5 | Configuration and Knowledge Management | 15% |
| 6 | Responsible Use, Data Protection, and Governance | 17% |
| | **Total** | **100%** |

> Note from the official guide: "The learning objectives for each domain indicate the skills on which exam items are built. Items assess judgment in workplace scenarios and do not require memorization of published figures such as pricing, context window sizes, or rate limits."

**The highest-weighted domain is not "Prompt Construction" but "Output Evaluation and Quality Control" (20%)**. This suggests that the exam places the greatest emphasis not on "the ability to get AI to write something" but on "the ability to judge whether AI output is fit for business use" — a pattern that has held consistently since the old Version 1.0.

---

# Domain 1: Task Definition and Prompting (Weight: 15%)

## Official Learning Objectives (from the exam guide)

### Prompt Construction
Apply prompt structure to business objectives, audience, constraints, and source material — including role, context, task, and output format, and context that Claude does not have by default — to produce a fit-for-purpose first response.

### Task Decomposition and Sequencing
Apply task decomposition to deliverables that are too large or multifaceted for a single request — including staged prompting, follow-ups, Project workflows, how prompting strategy varies by task type, and verification checkpoints between steps.

### Prompt Diagnosis and Iteration
Analyze an underperforming prompt and its output, attribute the flaw to a specification gap — including missing context, ambiguous instructions, missing constraints, or the wrong strategy for the task type — and determine whether to iterate, start over, or change approach.

## Commentary (original to this guide)

### 1-1. Basic Elements of a Good Prompt
- **A specific objective**: Make clear what you want to accomplish
- **Context**: Provide background information, constraints, audience, and the like
- **Output format specification**: Specify bullet points, tables, length, tone, and so on
- **Examples (few-shot)**: Giving one or two examples close to the desired output improves accuracy

### 1-2. Task Decomposition
Complex requests tend to be handled more accurately when broken down into stages rather than thrown at the model all at once. A real exam example: when requesting the creation of a "customer journey map," the correct decomposition order is ① define the persona and mapping scope → ② identify the key stages → ③ identify the touchpoints at each stage → ④ extract pain points and opportunities → ⑤ integrate everything into the final deliverable — moving **from broad scope to detail, and from analysis to synthesis**.

### 1-3. Diagnosing Prompt Weaknesses (an important exam theme)
When a prompt packs multiple questions into a single sentence and the response "only answers the first question," the cause is usually **not a limitation of the model's capability but the absence of numbering or an explicit instruction to answer every question**. The correct fix is to restructure the prompt so the items are clearly enumerated and the model is instructed to respond under a numbered heading for each one.

### 1-4. Iterative Refinement
When output gradually drifts away from the requested template, the systematic approach is **not to keep making large changes hoping to stumble onto a match (a poor practice), but to revert to the version that produced the closest result so far and adjust from that baseline**.

### 1-5. Adjusting Strategy by Task Type, and When to Introduce Constraints
- Strategy differs across analysis, research, drafting, and brainstorming
- **Brainstorming**: First request broad, divergent ideas, and only afterward narrow down with constraints such as budget or timeframe (introducing constraints too early biases output toward "safe" ideas)
- **Compliance constraints** (approved language, prohibited phrasing, etc.): these should be stated up front — distinguish mandatory requirements from mere preference-based filters

### 1-6. Prompt Design for Consistency
When producing many similar deliverables (e.g., summarizing 60 job descriptions) results in inconsistent wording, headings, and terminology, the most effective fix is to **specify the exact output format, approved terminology, and character limits, and attach one approved input/output example (few-shot)**. Going back and fixing/remapping everything after the fact is only a workaround.

---

# Domain 2: Output Evaluation and Quality Control (Weight: 20% — highest priority)

## Official Learning Objectives (from the exam guide)

### Output Evaluation and Fitness for Purpose
Evaluate Claude's output against requirements, source material, and professional standards — including accuracy, completeness, relevance, and fitness for purpose, and classify output as "usable," "needs revision," or "requires human correction."

### Hallucination Detection and Verification
Analyze output for unsupported content — including fabricated citations, confidently invented details, inconsistencies, and bias — and apply verification techniques such as checking sources, reviewing citations, and seeking independent confirmation before the output is used.

### Review Depth and Escalation
Assess the risk and accountability profile of an AI-assisted deliverable and its intended use — including the consequences of error, the difference between internal-draft and external-distribution standards, and what should be independently verified, corrected, or escalated to human review.

### Output Adaptation and Format Selection
Apply editing, adaptation, and output-format selection to raw Claude output based on its audience and delivery channel — including inline responses, artifacts, structured data, code-execution results that must be numerically accurate, and Skill-generated documents.

## Commentary (original to this guide)

### 2-1. Detecting Hallucinations and Fact-Checking
Claude can plausibly fabricate "details that look specific" — such as citation numbers or precise figures (hallucination). Verifiable claims (numbers, section/clause numbers, proper nouns, dates) should be checked against primary sources, and the more important the claim, the more essential the check. **Having Claude self-report its own "confidence" is not a reliable indicator of accuracy**.

From an official sample question: a marketing manager has Claude produce a competitive comparison brief, and the resulting draft includes specific market-share figures with analyst-firm citations, quoted statements attributed to a competitor's CEO — but the manager has not yet opened the original source PDFs. In this situation, the correct action is to **verify the cited figures and quotations against the source material or an authoritative source, and remove or flag anything that cannot be confirmed**. Sending it as-is (because it has citations), having Claude itself confirm its accuracy, or deleting all figures and quotations outright are all incorrect.

### 2-2. Recognizing When Human Review Is Needed (Escalation)
The higher the risk of a situation (contracts, regulatory matters, medical, legal, external publication), the more essential human review becomes. A case involving "an unrevised draft for a paying customer that includes SLA (service-level) commitments" is treated as a high-impact situation that most clearly requires escalation and review.

### 2-3. Editing and Adapting Output for Different Audiences; Comparison
Even the same content should be adjusted in wording and level of detail for different audiences (e.g., executive vs. frontline staff). Accurate content still fails to land if the format doesn't fit the reader.

### 2-4. Choosing an Output Format
- **Artifacts**: when you want to save and continue editing something as a standalone deliverable
- **Inline**: for short answers that are complete within the flow of conversation
- **Structured data**: when downstream processing (such as ingestion into another system) is required
- When quickly cross-comparing many items within limited time (e.g., 12 regions × multiple metrics), a **structured table with aligned rows and columns** is most appropriate, more so than narrative prose or bullet lists

### 2-5. Addressing Selective Evidence Presentation (Bias)
Selecting only favorable evidence while omitting inconvenient information (counterarguments, limitations) is a distinct kind of bias, separate from hallucination, and warrants attention. The fix is to request a revised version that incorporates the omitted counter-evidence directly into the body of the report and its trade-off analysis. Simply adding it as a separate appendix does not fix the core problem.

---

# Domain 3: Capability, Model, and Context Selection (Weight: 15%)

## Official Learning Objectives (from the exam guide)

### Capability Selection
Analyze a work task against the available Claude capabilities — including chat, Projects, Artifacts, research, analysis via code execution, Skills, connectors, and memory — and select the combination that best accomplishes the task.

### Model and Effort Selection
Evaluate Claude's model tiers and effort levels against a task's quality, speed, and cost requirements — including matching model tier to task complexity and stakes, recognizing when a faster, lower-cost option is the right choice, and being able to defend that choice against alternatives.

### Context and Memory Management
Apply context and memory management to work that spans a long or multi-session effort — including when to resume, summarize, persist to a Project, or rely on memory, and maintaining memory quality through review, editing, deletion, and incognito chats.

## Commentary (original to this guide)

### 3-1. Choosing Among the Model Lineup
- **Haiku family**: fast and low-cost; suited to simple tasks and high-volume processing
- **Sonnet family**: balanced
- **Opus family**: highest capability and cost; suited to tasks requiring complex reasoning

From an official sample question (old V1.0): for "generating a large volume of short draft customer replies, where speed and cost matter more than deep reasoning," the correct choice is a fast, low-cost model; "always use the top-tier model" is incorrect, as it wastes cost and latency budget.

### 3-2. Selecting Capabilities (Product Features)
| Product feature | Best suited for |
|---|---|
| Chat (one-off) | Ad hoc questions, thinking out loud |
| Projects | Ongoing projects, keeping reference materials together |
| Research | Research tasks spanning multiple sources |
| Artifacts | Saving and iteratively editing a standalone deliverable |
| Analysis via code execution | Tasks requiring precise calculation or data processing |
| Skills | Packaging a repeated, standardized procedure |

### 3-3. Managing Context Constraints and Memory (an important exam theme)
As a conversation grows too long, it tends to reference outdated assumptions and costs can grow. Important instructions should be persisted as Project instructions, and the conversation itself should be appropriately segmented — either by "starting a fresh conversation" or by "summarizing and then carrying forward." Memory should be maintained through periodic review, editing, and deletion, using incognito chats as needed.

---

# Domain 4: Workflow Design and Integration (Weight: 18%)

## Official Learning Objectives (from the exam guide)

### End-to-End Deliverable Workflows
Apply Claude across the full lifecycle of a research, analysis, or planning deliverable — including requirements analysis, cited research, data analysis via code execution, and integration into an actionable plan.

### Delegation and Workflow Redesign
Evaluate an existing business workflow against delegation criteria — task reversibility, stakes, the need for human judgment or empathy, and accountability — assign each step to "AI does," "human retains," or "human reviews," and recognize over-delegation.

### Repeatable Workflow Design
Apply repeatable workflow design to a routine task currently handled through manual work or unstructured prompting — including Projects, Skills, connectors, code-execution steps, consistency across runs and across users, and a workflow that can be handed off to a successor colleague.

### Capability Communication
Apply capability communication to stakeholders who are not AI-savvy — including what Claude can and cannot reliably do for a proposed use case, the human oversight that is retained, and realistic expected outcomes, without overstating or understating capabilities.

## Commentary (original to this guide)

### 4-1. Patterns for Embedding Claude into Business Processes
One-off use (ad hoc chat), Projects (ongoing materials and context retained), connectors (integration with external tools), and automating/templating routine work.

### 4-2. Delegation Criteria and Workflow Redesign
Rather than simply bolting Claude onto an existing process, the exam tests the ability to evaluate each step against criteria — **task reversibility, stakes, the need for human judgment or empathy, and accountability** — and assign steps to "AI does," "human retains," or "human reviews" while redesigning the process itself. Recognizing over-delegation (handing AI tasks that should actually remain with a human) is also important.

### 4-3. Steps for Designing a Repeatable Workflow
Correct requirements analysis means using real data (completion records, logs, etc.) to identify bottlenecks; simply applying generic best practices fails to reflect an organization's actual conditions. The redesign pattern is "gather (with provenance records) → flag inconsistencies → human approval → produce deliverable → distribute." Improving an inefficient workflow means resolving the root cause (inconsistent data sources), not treating the symptom (e.g., adding more documents).

### 4-4. Communicating Capabilities to Stakeholders
When introducing Claude, accurately conveying "what it can and cannot do" to stakeholders is also part of the design work. Avoid both overstating (being mistaken for an all-purpose tool) and understating (being mistaken for a simple chatbot). A real exam example: when a pilot produced time savings but fact-checking review was still required, the correct approach is to **present both facts honestly** (not emphasizing only the time savings while deferring discussion of the limitations).

---

# Domain 5: Configuration and Knowledge Management (Weight: 15%)

## Official Learning Objectives (from the exam guide)

### Project Configuration
Apply Project configuration to a defined, recurring use case — including instructions, knowledge sources, Skills, and scoped memory — choosing which of instructions, knowledge sources, or a Skill to use for each requirement while keeping unrelated workstreams separated.

### Connector and Knowledge Management
Apply connector and knowledge management to the sources a workflow requires — including connecting to sources such as Google Drive and Gmail, the trade-offs between uploads and connectors, curating uploads, and keeping connected knowledge current, relevant, and free of noise.

### Persistent-Instruction Design
Apply persistent-instruction design to recurring interactions that require consistent behavior — including Project instructions and other persistent instructions, the division of labor between persistent instructions and per-request prompts, and anticipating the use cases and constraints that keep output uniform.

### Configuration Lifecycle and Degradation
Evaluate a Claude configuration whose output quality has changed — including instructions, knowledge freshness, Skill versioning, and accumulated memory — identify the layer responsible for the degradation, and restore performance.

## Commentary (original to this guide)

### 5-1. Configuring a Project
Set up Project-specific instructions (custom instructions) to communicate tone, format, and background assumptions up front for responses. Upload relevant material as knowledge sources so the same explanation doesn't need to be repeated every time. For each requirement, choose which of "instructions," "knowledge sources," or "a Skill" to use, and keep unrelated workstreams separated from one another.

### 5-2. Managing Connectors
Connect to external tools such as Google Drive and Gmail to work against real data. Judge the trade-off between uploading and connecting, and keep connected knowledge current, relevant, and free of noise.

### 5-3. Ongoing Configuration Maintenance and Diagnosing Degradation (an important exam theme)
The habit of never updating a Project configuration on the assumption "once it works, it works forever" is inappropriate. Even when output quality hasn't visibly degraded, configuration should be reviewed periodically whenever policies, terminology, or reference documents change. Neither mechanically updating on a fixed schedule nor reacting only after degradation occurs is optimal.

A real exam example: a compliance team's Project keeps referencing an outdated policy manual and gives answers that don't match a revised process. The correct action is to **replace the outdated manual, update the instructions to match the new process, and retest with typical questions before use**. Simply leaving the old version in place and telling Claude to "prioritize the newer one" (delegating the prioritization judgment to Claude), or handling each case individually with manual explanation every time, is insufficient.

From an official sample question: a Project that had been stable for six months began citing a retired price sheet and mixing in terminology from a different client. This is caused by **degradation in two distinct configuration layers** (stale knowledge plus cross-client memory accumulation). The correct action is to **replace the retired document within the knowledge base and delete memory that references other clients**. The instructions and Skill were unchanged, so they are not the cause, and changing the model or effort level does not address the root cause of stale configuration.

### 5-4. Persistent-Instruction Design
Beyond abstract instructions like "use polite, formal language," adding concrete style samples (few-shot), the intended audience, and prohibited wording improves consistency. Be mindful of the division of labor between persistent instructions (Project instructions) and per-request prompts.

---

# Domain 6: Responsible Use, Data Protection, and Governance (Weight: 17%)

## Official Learning Objectives (from the exam guide)

### Use-Case Appropriateness
Evaluate the appropriateness of a proposed Claude use case — including task fit, delegation limits, trust in third-party Skills or connectors, and the Anthropic Usage Policy — and classify it as "appropriate," "appropriate with safeguards," or "inappropriate (with documented rationale)."

### Data Protection in Practice
Apply data protection practice to work involving sensitive, confidential, or regulated information — including classification, redaction and anonymization, upload decisions for code-execution analysis, and memory and incognito controls — aligned with organizational policy.

### Policy, Ethics, and Diligence
Analyze an observed usage pattern against organizational AI policy — including compliance gaps, ethical risks such as bias or lack of transparency, and lapses in Diligence — including the distinction between a "policy gap" and a "training gap," and determine the corrective action that closes the gap.

## Commentary (original to this guide)

### 6-1. Handling PII and Sensitive Data
When you want Claude to analyze a spreadsheet containing regulated personal data such as customer names and account numbers, **the correct action, in line with policy, is to remove or anonymize personally identifying information before uploading**. Neither "it's for internal use, so upload it as-is" nor "just instruct Claude not to retain it" is sufficient.

✅ Appropriate: an anonymized HR policy summary, a redacted job posting
❌ Inappropriate (raw personal information): employee IDs and start dates, names paired with salary amounts, unredacted accommodation-request notes

Data where multiple sensitive elements overlap — such as a government-issued ID combined with a full payment card number tied to a name — most clearly requires additional handling (deletion, anonymization, or individual authorization).

From an official sample question: an HR business partner wants to run code-execution analysis on a spreadsheet containing employee names, home addresses, salaries, performance ratings, and free-text exit-interview comments. If organizational policy states "AI analysis is permitted only on de-identified data," the correct action is to **remove names and addresses, replace identifiers in code, review the free-text comments as well, and set memory controls appropriate to the sensitivity of the work**. "It's fine to upload the raw data because it's an incognito chat" (incognito only controls retention and memory, not disclosure itself), "restrict it to a Project limited to the HR team" (this only restricts who can view it, not whether identifiable data is uploaded in the first place), and "upload it, then have Claude anonymize it" (this shares sensitive data before any protection is applied) are all incorrect.

### 6-2. Judging Use-Case Appropriateness
There are three classifications: "appropriate," "appropriate with safeguards," and "inappropriate." A warehouse supervisor turning an approved procedure memo into a draft safety checklist, which a human then reviews and tests on-site before anyone uses it, is a textbook example of an appropriate use case. Neither banning AI-assisted drafting outright (overly conservative) nor skipping pre-use review (overly optimistic) is correct.

### 6-3. Policy, Ethics, and Diligence
Analyze usage patterns against organizational AI policy to identify compliance gaps, ethical risks such as bias, and lapses in Diligence. Distinguish between a "policy gap" (the rule itself is inadequate) and a "training gap" (the rule exists but is not well understood or followed), and determine the appropriate corrective action (revising policy vs. additional training).

### 6-4. The AI Fluency Framework (the 4 Ds)
The four elements of "the ability to work skillfully with AI" that Anthropic promotes. **The official guide explicitly states that this framework "underlies the learning objectives across all domains,"** making it an important concept running through every domain.

| Element | Description |
|---|---|
| **Delegation** | Judging which tasks to hand to AI and which to keep with a human (directly tied to Domain 4) |
| **Description** | Giving AI clear, specific instructions and context (directly tied to Domain 1) |
| **Discernment** | Critically evaluating and verifying AI output (directly tied to Domain 2) |
| **Diligence** | Taking personal responsibility for AI use, with attention to ethics and compliance (directly tied to Domain 6) |

A real exam example: a heritage-program manager wants to apply Diligence before distributing a draft partner-facing document that will be sent outside the organization. The correct action is to **identify claims that require independent confirmation, check them against records from authoritative sources, and take professional responsibility for the version that is sent**. Proofreading (style checks only), handing the review off to a different Claude chat, or merely disclosing transparency are all insufficient.

---

# Exam Preparation Technique: the "Verb-Pattern" Tip

A practically useful observation for reading English exam content:

- **Verbs that tend to appear in correct answers**: verify, escalate, flag, anonymize/redact — verbs that mean "check, then proceed in steps"
- **Verbs that tend to appear in incorrect answers**: send as-is, assume, skip — verbs that mean "proceed without checking"

This pattern matches nearly every correct-answer pattern in the official sample questions (both V1.0 and V1.1), and is consistent with the correct-answer patterns across the unofficial practice question bank compiled in this guide. It's a useful cue when you're unsure.

---

# 6. How to Prepare (from the official guide)

There is no required course. Anthropic does not promise that any specific resource guarantees a passing result. Candidates are encouraged to combine hands-on experience with the following:

- Study the exam blueprint in Section 5 and self-assess against each objective
- Review Anthropic's AI Fluency Framework and the four competencies it defines — Delegation, Description, Discernment, and Diligence (which underlie the objectives across all domains)
- Review official Anthropic documentation and Help Center guidance for claude.ai — including prompting guidance, Projects, Artifacts, Skills, research, analysis via code execution, connectors, memory and incognito chats, and the Anthropic Usage Policy
- Use Claude regularly in your own work: configure at least one Project with instructions, knowledge sources, and a Skill for a recurring task, connect a workplace data source, and review, edit, and delete memory
- Practice the Associate competencies: diagnosing why a prompt produced generic or off-target output, verifying claims and citations in research output before use, choosing among Projects/Skills/research/analysis via code execution for a given task, judging which workflow steps Claude may perform and which should remain with a human, and preparing sensitive data for analysis in line with organizational policy
- Work through the sample questions in Section 7 to get used to the item style

## Free Official Prep Course (Skilljar)

The "Claude Certified Associate - Foundations Prep Course" is available for free on the Anthropic Partner Academy ([register here](https://anthropic-partners.skilljar.com/checkout/3dgubihvhipn4)). Recommended prerequisite courses: Claude 101, AI Fluency: Framework & Foundations, AI Capabilities and Limitations.

It consists of 8 lessons in total (durations from the official page):

| # | Lesson | Duration | Corresponding exam domain |
|---|---|---|---|
| 1 | Claude Platform & Model Foundations | 59 min | Domain 3 (Capability, Model, and Context Selection) |
| 2 | Prompting & Task Execution | 53 min | Domain 1 |
| 3 | Evaluating & Validating Claude's Output | 74 min | Domain 2 (the longest lesson — matches the highest-weighted domain) |
| 4 | Workflow Integration & Solution Design | 63 min | Domain 4 |
| 5 | Configuration & Knowledge Management | 47 min | Domain 5 |
| 6 | Governance, Risk & Responsible Use | 55 min | Domain 6 |
| 7 | Troubleshooting & Optimization | 30 min | *The former Domain 7; retired as an independently scored exam domain, but still taught as a skill (diagnosis/iteration appears to have been folded into Domain 1, and configuration-degradation diagnosis into Domain 5)* |
| 8 | Course Summary & Next Steps | 8 min | A summary connecting the seven skills into one discipline |

Total: approximately 6.5 hours. That Lesson 3 (Evaluating & Validating Claude's Output) is the longest (74 minutes) is consistent with it corresponding to the highest-weighted, most important domain (20%).

---

# 7. Official Sample Questions (3 total, Version 1.1, from Section 7 of the exam guide)

> The following are example items from the official Anthropic Exam Guide (V1.1) illustrating item style and difficulty (explicitly noted as not being drawn from the actual item pool).

### Sample 1 · Domain 2: Output Evaluation and Quality Control

**Question**: A marketing manager asks Claude to create a one-page competitive brief for tomorrow's client meeting, uploading two internal research PDFs as source material. The draft is well-written and includes three market-share figures with analyst-firm citations, a quote attributed to a competitor's CEO, and a summary of the client's own product line. The manager has not yet opened the PDFs. What should the manager do before the brief goes to the client?

- A. Send the draft as-is. The named analyst citations and the uploaded source material make the figures reliable enough for an initial meeting, and the client can request corrections.
- B. Check each cited percentage and the CEO quote against the uploaded PDFs or an authoritative source, and remove or flag anything that cannot be confirmed. **(Correct answer)**
- C. Have Claude confirm that every figure and quote in the brief is accurate and add a note that the content has been verified.
- D. Remove all figures and quotes from the brief and present only a qualitative summary.

**Explanation**: Precise figures accompanied by named citations and attributed quotes are exactly the pattern where fabricated or confidently invented details appear, and this brief is an externally facing deliverable for which the manager is accountable. Independent verification against the uploaded sources or an authoritative external source distinguishes verified claims from unverified ones. Sending the draft without checking (A) relies on the presence of citations rather than their accuracy. Having Claude confirm itself (C) is not independent confirmation. Stripping out all specific content (D) discards value without distinguishing what is supported from what is not.

### Sample 2 · Domain 5: Configuration and Knowledge Management

**Question**: A team's "Client Proposals" Project has produced consistently well-formatted drafts for six months. Over the past three weeks, however, drafts have begun citing a price sheet the company retired last quarter, and occasionally use terminology from a different client's contract. The Project instructions have not been edited, and the Skill attached to the Project for the proposal format has not changed either. What should the team do first?

- A. Rewrite the Project instructions with stricter formatting and terminology rules, since instruction drift is the usual cause of inconsistent drafts.
- B. Remove the formatting Skill and rely on per-request prompts until a new version of the Skill is published.
- C. Replace the retired price sheet in the Project's knowledge and delete the memory referencing the other client. **(Correct answer)**
- D. Switch to a more capable model and raise the effort level, then regenerate the recent drafts to see if quality recovers.

**Explanation**: The two symptoms point to two distinct configuration layers. Citing a retired price sheet is a sign of stale knowledge, while using another client's contract terminology is a sign of memory that has accumulated across workstreams. Replacing the document and deleting the cross-client memory addresses both. Neither the instructions (A) nor the Skill (B) changed, so they cannot explain the shift in output. Changing the model or effort level (D) affects reasoning quality but has nothing to do with whether the Project is grounded in current, correctly scoped knowledge.

### Sample 3 · Domain 6: Responsible Use, Data Protection, and Governance

**Question**: An HR business partner wants to use Claude's analysis via code execution on a spreadsheet export containing employee names, home addresses, salaries, performance ratings, and free-text exit-interview comments, in order to identify attrition patterns. Organizational policy classifies employee personal data as confidential and permits AI analysis only on de-identified data. Which approach aligns with policy?

- A. Upload the file as-is in an incognito chat, since incognito chats are excluded from conversation history and memory and leave no record after the session.
- B. De-identify the export before uploading — removing names and addresses, replacing identifiers in code, and reviewing the exit-interview comments — and set memory controls appropriate to the sensitivity of the work. **(Correct answer)**
- C. Upload the complete file to a Project restricted to the HR team, so that only authorized colleagues can see the results.
- D. Upload the data, then have Claude itself anonymize it, and delete the original file from the conversation afterward.

**Explanation**: Because policy requires de-identification before AI analysis, the data must be transformed before it is shared, and the free-text comments need review because they're an easily overlooked source of identifiable detail. Incognito chats (A) control retention and memory but don't change what gets disclosed. Restricting the Project to the HR team (C) controls who sees the results but doesn't change whether identifiable data is uploaded in the first place. Having Claude anonymize the data after upload (D) shares sensitive data before any protection has been applied.

---

# Exam Policies (from the official exam guide, V1.1)

## Registration and Scheduling Process
1. Access your certification page on the Anthropic Partner Academy and review the exam details
2. Download the exam guide and review the "Certification Terms of Use" and "Certification Exam Policies"
3. Click "Register," review the exam and candidate profile, then select "Continue to Pearson"
4. Choose online proctoring or a test center with Pearson, select a date and time, and complete checkout (pricing reflects the partner discount)
5. If already registered, use "Go to my Pearson account" to schedule, take the exam, and view results/receipts

## Rescheduling and Cancellation (clarified in V1.1)
- **OnVUE (online proctoring)**: can be cancelled or rescheduled up to **1 hour** before the scheduled time
- **Test center**: can be cancelled or rescheduled up to **48 hours** before the scheduled time
- Changes after that window forfeit the exam fee. Rescheduling preserves the price (including any discount). Cancellation initiates an automatic refund of the amount paid through the Pearson checkout (7–10 business days). If payment was made through the Anthropic Partner Academy before 8:00 AM PT on November 12, 2026, the refund after cancellation comes from Anthropic (may take a few additional days)

## Identity Verification
On exam day, a valid, unexpired government-issued photo ID is required. The name must exactly match the name used at registration. **Name corrections can be made once, by the candidate, through the Partner Academy profile before scheduling** (OnVUE reflects changes near-real-time; test centers sync once daily, so updates must be made at least 24 hours in advance). Once the profile is finalized it is locked, and any further changes must go through `certifications-support@anthropic.com`.

## Retake Policy
If you do not pass, you may retake the exam after a waiting period of **14 days after the first attempt, 30 days after the second attempt, and 90 days after the third attempt**. You may take the exam **up to 4 times within any rolling 12-month period** (the limit applies per exam). The exam fee is required for each attempt.

## Exam-Day Rules
- For online exams, you must remain visible to the proctor and webcam at all times during the session
- No notes, books, phones, secondary monitors, or similar items are allowed in your workspace
- No communication or conversation with others is permitted during the exam, and recording, copying, photographing, or reproducing exam content in any way is prohibited
- **Prohibited items**: cell phones, smartwatches, **smart glasses** (added in V1.1), headphones, study materials, and any recording device
- Misconduct (cheating, attempting to access prohibited resources, disclosing exam content) can result in invalidated results, revocation of certification, and a ban on future testing

## Confidentiality (Non-Disclosure Agreement)
Agreement to a confidentiality and non-disclosure agreement is required before the exam begins. If you do not agree, the exam session will be terminated without a refund.

## Maintaining and Renewing Certification
- The certification is valid for **12 months** from the date it was awarded
- Renewal within that period can be completed through a **free, unproctored assessment** on the Anthropic Partner Academy (no cost)
- If certification lapses, you must **retake the full exam** at the standard exam fee
- If exam content has changed substantially, Anthropic may require a full exam retake rather than a renewal assessment (this V1.0→V1.1 update may well be such a case)

---

# Comparison with Other Claude Certifications (reference: from third-party articles)

| Certification | Exam Code | Fee | Item Count (as of December 7, 2026) | Primary Audience |
|---|---|---|---|---|
| Claude Certified Associate – Foundations | CCAO-F | $99 | 70 (60 scored) | Business professionals who use Claude at work (this guide) |
| Claude Certified Developer – Foundations | CCDV-F | $125 | 70 (60 scored) | Engineers who build with the Claude API and Agent SDK |
| Claude Certified Architect – Foundations | CCAR-F | $125 | 60 (not updated) | Architects designing production solutions (covered by this repository's `ccar-f-study-guide.md`) |
| Claude Certified Architect – Professional | CCAR-P | $175 | 70 (60 scored) | Mid-to-senior architects and tech leads |

The December 7, 2026 update covers three certifications — CCAO-F, CCDV-F, and CCAR-P (CCAR-F was not included). As a general rule of thumb, choose based on your role: CCAO-F if coding isn't part of the job, CCDV-F if you work on API/MCP development, and so on. CCAO-F does not count toward Anthropic's Partner Network tier requirements (it is positioned as a certification for proving individual skill).

---

# Appendix: Key Terminology

| Term | Meaning |
|---|---|
| Hallucination | The phenomenon of AI plausibly generating information that is factually incorrect |
| MQC (Minimally Qualified Candidate) | A hypothetical candidate profile used as the benchmark for setting the passing standard |
| Criterion-referenced assessment | A scoring method that determines pass/fail against a fixed standard of achievement, rather than relative comparison with other candidates |
| PII (Personally Identifiable Information) | Information such as names, addresses, and account numbers |
| Projects | A Claude feature that keeps related material and instructions together for ongoing reference |
| Connectors | A feature that connects Claude to external tools such as Google Drive and Gmail |
| Artifacts | A Claude output format that can be saved and iteratively edited as a standalone deliverable |
| AI Fluency (the 4 Ds) | A framework for understanding AI capability in terms of four elements — Delegation, Description, Discernment, and Diligence (promoted by Anthropic; the official guide states it underlies every domain) |
| Delegation | Assigning steps to "AI does," "human retains," or "human reviews" based on criteria such as task reversibility, stakes, the need for human judgment/empathy, and accountability |
| Over-delegation | Handing AI tasks that should actually remain with a human |
| Unscored items (pilot items) | Items evaluated only for future exam forms, which do not affect the score; 10 of the 70 items |

## Common Wrong-Answer Patterns (distractors to watch for)

- **"AI output (or its self-reported confidence) is always accurate, so no verification is needed"** → Incorrect. Important claims and citations must always be checked against primary sources
- **"Just always use the highest-capability model — it's always optimal"** → Incorrect. Balance cost, speed, and quality appropriately for the task
- **"It's internal use, so personal information can be uploaded as-is"** → Incorrect. Deletion or anonymization is required
- **"Once configured, it never needs updating"** → Incorrect. Review and update periodically as policies, terminology, and reference documents change
- **"Fix unmentioned issues too while you're at it, to be thorough"** → Incorrect. Avoid changes beyond the scope of the review feedback, and document what was changed
- **"Using an incognito chat or a private Project means sensitive data can stay as-is"** → Incorrect. These don't control disclosure itself, so de-identification is still required separately

---

# Practice Question Bank (original to this guide, unofficial, 36 questions total)

> ⚠️ The 36 questions below are, separately from the official sample questions, **original practice questions** created for this guide, along with questions collected from a Udemy practice exam ("Practice Exams Claude Certified Associate Foundations CCAO-F") that the user actually took. All of them are unofficial and are not themselves Anthropic's official exam questions, but the questions sourced from Udemy (questions 12–36) have been confirmed correct/incorrect through actual grading.
>
> ⚠️ **About domain tags**: The "domain tags" on the questions below are based on **the old 7-domain structure (Version 1.0), which was in effect through December 6, 2026**. The mapping to the new 6 domains (Version 1.1, the main body of this guide) is as follows:
>
> | Old Domain (V1.0) | New Domain (V1.1) |
> |---|---|
> | Old 1: Prompt Construction and Task Execution | New 1: Task Definition and Prompting |
> | Old 2: Output Evaluation and Verification | New 2: Output Evaluation and Quality Control |
> | Old 3: Product and Model Selection | New 3: Capability, Model, and Context Selection |
> | Old 4: Workflow Integration and Solution Design | New 4: Workflow Design and Integration |
> | Old 5: Configuration and Knowledge Management | New 5: Configuration and Knowledge Management |
> | Old 6: Governance, Risk, and Responsible Use | New 6: Responsible Use, Data Protection, and Governance |
> | Old 7: Troubleshooting and Optimization | **Retired** → appears to have been folded into New 1 (diagnosis/iteration) and New 5 (configuration-degradation diagnosis) |
>
> Questions are ordered to follow the flow of the old Domains 1 through 7.

### Question 1 (Domain 2: Output Evaluation and Verification) — Official sample question (V1.0)

**Question**: An associate asks Claude to summarize a new regulation, and Claude produces a confident-sounding summary that cites specific section numbers. What is the most appropriate action to take before sending this summary to the compliance team?

- A. Send it as-is, since Claude expresses high confidence.
- B. Before sharing it, verify the cited sections against the official regulatory text. **(Correct answer)**
- C. Have Claude rate its own confidence, and send it if the rating is high.
- D. Rewrite the summary to sound more formal before sending it.

**Explanation**: Language models can fabricate specific-looking details such as citation numbers — this is hallucination. The required step is to verify factual claims, especially citations headed to a compliance team, against a reliable source. Self-reported confidence (A, C) is not a reliable indicator of accuracy, and changing the tone (D) does not address the correctness issue.

### Question 2 (Domain 3: Product and Model Selection) — Official sample question (V1.0)

**Question**: An associate needs to generate a large volume of short draft customer replies, where speed and cost matter more than deep reasoning. What is the best choice for this task?

- A. Use the most capable, most expensive model for every reply to maximize quality.
- B. Use a faster, lower-cost model suited to simple, high-volume tasks. **(Correct answer)**
- C. Disable all product features to reduce cost.
- D. Switch to a different AI platform.

**Explanation**: Matching model selection to task requirements means assigning faster, lower-cost models to simple, high-volume work and reserving the most capable model for complex reasoning. Always using the top-tier model (A) wastes cost and latency budget. Disabling features (C) or switching platforms (D) does not address this trade-off.

### Question 3 (Domain 6: Governance, Risk, and Responsible Use) — Official sample question (V1.0)

**Question**: A project manager wants to upload a spreadsheet containing customer names and account numbers so Claude can analyze trends. Organizational policy restricts the sharing of regulated personal data. What is the most appropriate action?

- A. Upload the file as-is, since the analysis is for internal use.
- B. Follow policy and remove or anonymize personally identifying information before uploading. **(Correct answer)**
- C. Upload the file, but instruct Claude not to retain it.
- D. Abandon the analysis altogether.

**Explanation**: Applying data sensitivity and privacy safeguards means removing or anonymizing regulated identifying information before use, which allows the analysis to proceed without exposing protected data. Uploading as-is (A) violates policy. Instructing the model not to retain the data (C) does not satisfy the policy's control requirements. If anonymization makes the analysis possible, abandoning the task (D) is unnecessary.

### Question 4 (Domain 1: Prompt Construction and Task Execution — task decomposition) — Original

**Question**: What is the correct order for decomposing a request to "create a customer journey map"?
(1) Identify the touchpoints at each stage (2) Define the persona and mapping scope (3) Identify the pain points/opportunities at each touchpoint (4) Integrate the results into a final deliverable (5) Identify the key stages the persona passes through

- A. 2, 5, 1, 3, 4 **(Correct answer)**
- B. 2, 1, 5, 3, 4
- C. 5, 2, 1, 3, 4
- D. 4, 3, 2, 1, 5

**Explanation**: The correct order moves from broad scope to detail: "define scope → broad (stages) → detailed (touchpoints) → analysis (extracting pain points) → integration."

### Question 5 (Domain 1: Prompt Construction and Task Execution — iterative refinement) — Original

**Question**: You've been refining a prompt across several iterations, but with each change the output drifts further from the requested template. What is the most appropriate next step?

- A. Stop iterating and accept the most-drifted version
- B. Discard all prior versions, keep no record of what worked, and start over from scratch
- C. Keep stacking large changes simultaneously until the output happens to match
- D. Revert to the version of the prompt that produced the closest result, and adjust from that baseline **(Correct answer)**

**Explanation**: This is the basic posture of systematic debugging — return to the best known state, then make small changes from there.

### Question 6 (Domain 2: Output Evaluation and Verification — fact-checking) — Original

**Question**: A marketing staffer has Claude produce a report containing competitors' market-share figures. What is the top-priority action before using this report as-is in external-facing material?

- A. Use it as-is, since Claude's output is reliable enough
- B. Check specific figures in the report (such as market share) against primary sources **(Correct answer)**
- C. Regenerating with a more capable model eliminates the need for verification
- D. It's enough to just check that the writing reads smoothly

**Explanation**: Verifiable specific figures carry hallucination risk, so checking against primary sources is the top priority. Same logic as official sample question 1.

### Question 7 (Domain 2: Output Evaluation and Verification — escalation judgment) — Original

**Question**: A customer success manager is considering whether a Claude-generated response should be escalated before external use. Which factor most strongly supports escalation?

- A. It's an unrevised draft for a paying customer that includes service-level commitments **(Correct answer)**
- B. It's a brief internal announcement about an upcoming all-hands meeting
- C. It's an internal draft summarizing a call with a customer, for the rep's own reference
- D. It's a casual paraphrase of an internal status update

**Explanation**: The combination of being external, for a paying customer, carrying contractual implications (SLA), and unrevised represents the highest impact (= risk), making escalation necessary. B, C, and D are all internal, low-risk contexts.

### Question 8 (Domain 5: Configuration and Knowledge Management — timing of configuration updates) — Original

**Question**: A senior manager is reconsidering a colleague's habit of never updating the team's Project configuration because "once it works, it works forever." What is the most reasonable feedback?

- A. If the team is satisfied with current output, the configuration can stay as-is, and any needed updates can be handled at the chat level
- B. Configuration should be updated on a regular, fixed schedule regardless of whether the underlying policy or reference documents have changed
- C. Proactive updates risk breaking a working configuration, so it should only be updated once output quality has visibly degraded
- D. Because policies, terminology, and reference documents change over time, configuration should be reviewed and updated periodically even without visible degradation in output quality **(Correct answer)**

**Explanation**: D is most reasonable because it ties the need for updates to actual changes (policy, terminology, reference documents) rather than to "visible degradation." A leaves the problem unaddressed, C is purely reactive, and B is an inefficient mechanical schedule unrelated to whether anything has actually changed.

### Question 9 (Domain 6: Governance, Risk, and Responsible Use — data to include in prompts) — Original

**Question**: An HR staffer is considering which data items to include in a Claude prompt for a routine task. Which **two** of the following are appropriate data items to include? (Each correct answer stands on its own.)

- A. Employee ID numbers and start dates from a team roster, to help personalize onboarding communications
- B. A summary of compensation bands for a specific team, including employee names and current salary amounts
- C. An anonymized summary of HR policy that the model will rephrase **(Correct answer)**
- D. Notes on accommodation requests pulled from an employee's HR file, needed to draft a role-adjustment memo
- E. A redacted job description that the model will tailor for a posting **(Correct answer)**

**Explanation**: C and E both include content in the prompt only after personally identifying information has been removed or anonymized. A (employee ID + start date), B (name + salary amount), and D (unredacted sensitive accommodation notes) all contain raw personal information and are inappropriate.

### Question 10 (Domain 7: Troubleshooting and Optimization — scope of review responses) — Original

**Question**: A staffer is addressing a reviewer's feedback on a Claude-drafted document, where the feedback consists of exactly two specific points. The rest of the document has already been approved as-is. Which next step is most likely to trigger a strongly negative revision cycle?

- A. Address the two flagged points, and also fix unrelated sections to maintain a consistent tone after editing
- B. Address the two flagged points, but decide a full rewrite from scratch would be more cohesive, and rewrite the whole document
- C. Address the two flagged points directly, leave unrelated parts untouched, and record what was changed for the next review **(Correct answer)**
- D. Address the two flagged points, plus a third improvement the staffer noticed on their own

**Explanation**: Sticking strictly to the scope of the review feedback and recording the change history is appropriate. A and D go beyond scope, and B is an inefficient full rewrite.

### Question 11 (Domain 7: Troubleshooting and Optimization — designing automation steps) — Original

**Question**: An operations staffer is redesigning the steps of a routine data-processing workflow using code execution. Which **two** of the following design choices best support reliable integration?

- A. Standardize the input file format a step expects, so that every run produces a consistent, verifiable output **(Correct answer)**
- B. Vary the input file format on each run to accommodate different source systems that change weekly
- C. Remove the human-review step after code execution, since the sandbox environment has already verified it ran without errors
- D. Add a code-execution step into the workflow without documenting the expected output format or fields
- E. Define a concise output-validation step in which a human reviewer checks that results fall within an expected range and pass a sanity check before being passed downstream **(Correct answer)**

**Explanation**: Standardizing inputs (A) combined with a human validity-check step (E) is the basis of reliable automation integration. B (inconsistent formats), C (removing human review), and D (undocumented formats) all undermine reliability.

### Question 12 (Domain 2: Output Evaluation and Verification — checking before distribution) — From the Udemy practice exam

**Question**: An operations director asks Claude to summarize new packaging regulations. The summary is based on an industry newsletter written before the final rule was published. The director has the final rule in hand, and warehouse supervisors are set to change labeling practices starting next week. What should the director do before distributing the summary?

- A. Check every obligation, date, and scope statement against the final rule, and correct the summary before it reaches the warehouse supervisors **(Correct answer)**
- B. Send it as-is with a note that "details may change," and update it when a newsletter follow-up is published
- C. Upload the final rule, have Claude regenerate the summary from it, and send it to the supervisors next week as-is
- D. Use research to find new articles about the regulation and swap them in as the summary's sources

**Explanation**: Checking against and correcting from a primary source (the final rule) — a "verify"-type action — is correct. C is reasonable in using the final rule, but its weakness is distributing the regenerated result without any human check in between (regenerating doesn't bring hallucination risk to zero). B defers verification, and D is an ad hoc swap of citations; neither is sufficient.

### Question 13 (Domains 2 & 5: Output Evaluation and Verification / Configuration and Knowledge Management — designing a review handoff) — From the Udemy practice exam

**Question**: A tour-booking team uses Claude to draft replies to school-group booking requests. Staff must verify dates, fees, and cancellation policy before sending. A workflow analyst is designing the "handoff" to the staffer who approves each draft. Which design best defines responsibility and review scope?

- A. Have a second Claude chat approve the draft, and have the reviewer confirm the two chats' conclusions agree before sending
- B. Have the reviewer only check closely when Claude flags uncertainty, and spot-check drafts that weren't flagged
- C. Have Claude generate an approval checklist from its own draft, and have the human reviewer treat that checklist as the full review criteria for every booking reply
- D. Document what Claude should include in each draft, and specify which items — booking facts, policy checks, and approval conditions — the human reviewer must verify **(Correct answer)**

**Explanation**: A and C create a circular structure in which "AI itself (or another AI instance) sets the review criteria," which is not independent human verification. B relies too heavily on Claude's self-reported flags. Only D explicitly and independently defines the items a human must verify.

### Question 14 (Domain 6: Governance, Risk, and Responsible Use — AI Fluency/Diligence) — From the Udemy practice exam

**Question**: A heritage-program manager used Claude to create a draft partner-facing document to be sent outside the organization. Before distribution, the manager wants to apply the "Diligence" competency from the AI Fluency Framework. Which action best reflects Diligence?

- A. Have an experienced colleague proofread for tone, clarity, and formatting, and confirm it matches the organization's house style
- B. Have a different Claude chat review it for errors, unsupported claims, and numerical inconsistencies, apply the suggested fixes as-is, and send it to the partner with a short cover note explaining the changes
- C. Add a line disclosing that the document was created with Claude's help, explain which parts Claude produced and how they were used, and offer to provide a source list on request
- D. Identify claims that require independent confirmation, check them against records from authoritative sources before distribution, and take professional responsibility for the version the manager sends **(Correct answer)**

**Explanation**: Diligence is fundamentally about "taking personal responsibility for AI use." Only D explicitly demonstrates both "independent verification" and "taking ownership as the responsible professional." A is general proofreading (style checks only), B hands the job off to another AI (no human ownership), and C is a transparency disclosure, which is a separate axis from verification and responsibility.

### Question 15 (Domain 3: Product and Model Selection — matching capability to task) — From the Udemy practice exam

**Question**: A planning analyst has access to Claude's long-context capability and an approved calculation tool. Rather than using these unnecessarily for simple language tasks, which **two** of the following tasks genuinely require that capability?

- A. Use the calculation tool to judge which phrasing sounds more welcoming
- B. Use long-context analysis to synthesize an annual review from a large number of approved source documents **(Correct answer)**
- C. Use the calculation tool to perform a multi-step allocation calculation involving multiple rates and quantity constraints **(Correct answer)**
- D. Use long-context analysis to look up a single formula within a short, approved procedure document
- E. Use long-context analysis to draft a short reply to a colleague's one-line question

**Explanation**: B and C are "tasks that genuinely need the strength of that capability" (synthesizing a large volume of sources, complex multi-step calculation). A (the calculation tool is irrelevant to judging phrasing), and D/E (long context is excessive and unnecessary for a short document or a one-line question) are all examples of the "capability-task mismatch" distractor pattern.

### Question 16 (Domain 6: Governance, Risk, and Responsible Use — scope of human authority) — From the Udemy practice exam

**Question**: A regional internship program team is exploring Claude use within an approved workflow in which **humans retain authority over external publication and personnel decisions**. Choose the **two** activities that fall within Claude's "assistive" role.

- A. Draft a structured project update for human reviewers, based on approved meeting notes **(Correct answer)**
- B. Post the final external announcement to the organization's public site once Claude's draft meets house style and the required word count
- C. Update internship placement records directly whenever Claude identifies a better-matched placement
- D. Send an email accepting delivery terms proposed by a vendor, on the organization's behalf
- E. Synthesize a literature review from approved, uploaded research materials while preserving attribution **(Correct answer)**

**Explanation**: A and E are purely assistive work — drafting and synthesis intended to be handed off to a human. B (executing external publication), C (executing a personnel decision), and D (accepting external contractual terms) all involve Claude performing, in place of a human, exactly the areas the question states humans must retain authority over — all inappropriate.

### Question 17 (Domain 7: Troubleshooting and Optimization — root-cause diagnosis) — From the Udemy practice exam

**Question**: A weekly sales report built on a Claude Project had run reliably for six months. This week, the finance team renamed two columns and added a region column, and the file in the Project's knowledge was also replaced with the new version. The report now omits the region column and mislabels two metrics. What is the most appropriate diagnosis?

- A. The Project's knowledge still references last month's spreadsheet, and Claude is reading old figures instead of the new file
- B. The model behind the Project was changed after the report was created, causing Claude to interpret the same (unchanged) instructions differently than before
- C. Adding the region column made the report longer, causing Claude to truncate later rows to stay within an output limit
- D. The Project's instructions still reference the old column names and region list, which no longer match the restructured spreadsheet **(Correct answer)**

**Explanation**: Since the question states the file "was replaced with the new version," A (referencing the old file) is incorrect. B (model change) and C (output limit) are also unrelated to the clues given in this scenario. D is the only option that matches the actual cause: the data was updated, but the Project's instructions did not keep up. This is a more concrete illustration of the same lesson as Question 8 (the warning against neglecting configuration).

### Question 18 (Domain 2: Output Evaluation and Verification — organizing information and choosing output format) — From the Udemy practice exam

**Question**: A program office has 80 sets of meeting minutes containing decisions, owners, deadlines, open issues, and a lot of repetitive background context. Leadership needs an actionable summary for Monday's planning meeting. Which instruction produces the most actionable summary?

- A. Summarize all 80 sets of minutes in their original order, so nothing is lost
- B. Group verified decisions, owners, deadlines, and open issues into separate sections each, and omit the repetitive background context **(Correct answer)**
- C. Weave decisions, deadlines, and open issues together with the background context into a single chronological narrative
- D. Keep only a list of final decisions, since owners, deadlines, and open issues will keep changing anyway

**Explanation**: B — "organize by category and strip out noise (the repetitive background context)" — is a model answer that directly matches Domain 2's objective to "organize and curate information and select an appropriate output format." A stays redundant (unorganized), C is a narrative format that's hard to act on, and D is self-defeating, since it cuts owner and deadline information that is essential for a planning meeting.

### Question 19 (Domain 6: Governance, Risk, and Responsible Use — correct order of an approval flow) — From the Udemy practice exam

**Question**: A marketing team wants to use a newly released Claude capability on customer data. Organizational AI policy has not yet approved this capability for customer data, and the team is under a campaign deadline. What is the correct order of steps?

(1) Submit the capability and data-use plan through the organization's approval process
(2) Temporarily pause the plan to use the capability on customer data
(3) Run the approved workflow under authorized data and controls
(4) Check what the AI policy requires for new capabilities and customer data
(5) Apply the conditions set by the approval (data minimization, review steps, etc.)

- A. 3, 5, 2, 1, 4
- B. 1, 3, 4, 2, 5
- C. 2, 4, 1, 5, 3 **(Correct answer)**
- D. 5, 4, 3, 1, 2

**Explanation**: Even under deadline pressure, the logical order is to first **(2) pause**, then **(4) check the policy → (1) submit for approval → (5) apply the resulting conditions → (3) run the approved workflow**. The other orderings either execute (3) too early or proceed to submission without first pausing, both of which risk unauthorized use. This question turns Domain 6's "follow organizational AI policy and governance standards" directly into a sequencing exercise.

### Question 20 (Domain 1: Prompt Construction and Task Execution — adjusting strategy by task type / brainstorming) — From the Udemy practice exam

**Question**: An instructor wants new ideas for boosting attendance at an optional evening seminar, and will later judge the top candidates against a fixed venue budget and a two-hour time slot. Past requests to Claude have produced only safe, generic suggestions. What is the most appropriate prompting strategy?

- A. Ask Claude for just one fully fleshed-out proposal, complete with an implementation plan, since a single detailed proposal is easier to check against the constraints
- B. Share the budget and time-slot constraints up front, so Claude only generates ideas that already fit them, avoiding wasted time on ideas that will be rejected
- C. Have Claude research evening-seminar attendance statistics before generating any ideas
- D. First ask for a broad range of diverse ideas, then apply the budget and time-slot criteria afterward to narrow down and refine **(Correct answer)**

**Explanation**: The clue is the stated problem — "only safe, generic suggestions so far." Imposing constraints up front, as in B, pushes Claude toward playing it safe, which would make the existing problem worse. D — "diverge (broad ideation) then converge (narrow with constraints)" — is the textbook correct pattern for Domain 1's "adjust strategy to the task type (brainstorming)." A forecloses the divergent step, and C is an unrelated tangent.

### Question 21 (Domain 1: Prompt Construction and Task Execution — balancing constraints with creativity) — From the Udemy practice exam

**Question**: A marketing team needs original campaign ideas that align with approved product claims and legally mandated required language. The previous batch was creative but included two claims that legal rejected. Which approach best balances creativity and compliance?

- A. Request maximally creative ideas with no constraints in the prompt, and have legal rewrite whatever the team likes before the campaign launches
- B. Give Claude the approved claims and prohibited language as constraints up front, generate multiple options, and then review them for both creativity and compliance **(Correct answer)**
- C. Remove brand claims from the prompt entirely, so Claude's ideas aren't tied to existing language
- D. Have Claude closely imitate past approved campaigns, so every proposal reuses legal's already-approved language

**Explanation**: This may appear to contradict Question 20 ("introducing constraints up front leads to safe output"), but here the constraints (approved claims, prohibited language) are **mandatory compliance requirements**, not preference-based filters. Stating them up front prevents a repeat of the earlier "rejected by legal" outcome, while "generate multiple options, then review" in B still leaves room for creativity. A invites rework later, C removes the very compliance constraint that's needed and raises the risk of repeating the problem, and D leans too far into imitation to satisfy the "original" requirement.

### Question 22 (Domain 4: Workflow Integration and Solution Design — communicating value and limitations) — From the Udemy practice exam

**Question**: A team is introducing a Claude-powered research workflow to executives who expect immediate cost savings and error-free output. A pilot cut research time by a third, but reviewers were still correcting multiple factual errors in each report. What is the most appropriate message?

- A. Lead with the one-third time savings and projected annual cost savings, and save discussion of limitations and the need for review for a later technical briefing
- B. Explain the model architecture and prompt design in detail, so executives can judge the workflow's value themselves
- C. Present the time savings alongside the continued need for fact-checking review, the metrics measured during the pilot, and the human judgment that remains **(Correct answer)**
- D. Explain that because the workflow uses citations from multiple independent sources and senior reviewers, error-free reports can be expected once it's fully rolled out

**Explanation**: C honestly conveys both the value (time savings) and the limitation (fact-checking still required) — exactly Domain 4's "communicate Claude's value and limitations to stakeholders." A defers disclosure of the limitation and leaves the executives' mistaken "error-free" assumption unaddressed. B is too technical a level of detail for an executive audience. D promises "error-free" output despite the fact that reviewers are actually finding errors — a classic distractor that overstates capability.

### Question 23 (Domain 5: Configuration and Knowledge Management — organizing a knowledge base) — From the Udemy practice exam

**Question**: A shared Project has 70 files with vague names, duplicate procedure documents, expired policies, and mixed regional versions. Claude frequently retrieves incorrect guidance, and staff in two regions have each received answers based on the other region's rules. What is the most appropriate response?

- A. Delete obsolete and duplicate files, give clear names to what remains, and clearly separate the authoritative version for each region **(Correct answer)**
- B. Upload an additional copy of the most important, up-to-date procedure document, so Claude can find it more easily in each region
- C. Split the Project by region and copy all 70 files as-is into each new Project
- D. Keep every outdated and regional version in the knowledge base, and add an instruction telling Claude to figure out which one is current and which region it applies to

**Explanation**: A is the most basic and fundamental fix for knowledge management: delete what's unneeded and organize what remains. B adds more duplication and makes things worse. C merely duplicates the messy file set without addressing the root problem. D offloads the organizing work — which should be done by a human — onto Claude, which is unreliable.

### Question 24 (Domains 1/4: Prompt Construction and Task Execution / Workflow Integration — addressing root causes) — From the Udemy practice exam

**Question**: An operations team spends six hours every week producing a service report. Staff copy the same data into three documents, manually reconcile conflicting labels, and hand-write similar summaries, and the three versions frequently disagree with each other. What improvement should be prioritized?

- A. Add a fourth document every week that records the discrepancies among the other three versions
- B. Eliminate the weekly review step and have Claude generate the report directly from the raw data extracts
- C. Keep the three documents as they are, but after staff finish copying and reconciling, have Claude rewrite each document so at least the summaries read consistently
- D. Standardize the source fields into a single reviewed dataset, and have Claude generate each needed summary from that single source **(Correct answer)**

**Explanation**: D directly resolves the root cause (inconsistent data sources and duplicate data entry) — the same idea behind input standardization in Question 11 and Question 3's automation-step design. A (adding a discrepancy-tracking document) is a workaround that only adds more work, B (eliminating review) sacrifices quality assurance, and C (fixing only the output stage while keeping the three-document structure) leaves the root cause of duplicate work and inconsistency intact.

### Question 25 (Domain 4: Workflow Integration and Solution Design — correct sequence after redesign) — From the Udemy practice exam

**Question**: A team produces a monthly executive briefing by gathering updates from email, shared documents, and calendar records, reconciling discrepancies, and building a presentation. The process is slow but important, and the team wants to redesign it using Claude. What is the correct order of steps in the redesigned workflow?

(1) Build the presentation slides in Claude
(2) Flag conflicting updates for review
(3) Gather updates from each approved source and record the provenance of each item
(4) Distribute the presentation to executives
(5) Have a reviewer approve the reconciled facts, decisions, and open issues

- A. 3, 2, 5, 1, 4 **(Correct answer)**
- B. 1, 2, 4, 5, 3
- C. 5, 4, 2, 3, 1
- D. 4, 1, 3, 5, 2

**Explanation**: The logical order is **(3) gather, with provenance recorded → (2) flag conflicts → (5) reviewer approval → (1) build the deliverable → (4) distribute** — i.e., gather information → verify → human approval → produce the deliverable → distribute. Every other ordering contains the error of moving to a later step — building the deliverable or distributing it — before verification is complete.

### Question 26 (Domains 2/6: Output Evaluation and Verification / Governance — transparency of evidence and accountability) — From the Udemy practice exam

**Question**: A communications team uses Claude to produce a public-facing impact report based on internal analysis. Leadership wants readers to be able to understand the basis for each conclusion, and wants it to be clear who is accountable for the content. Choose the **two** most appropriate approaches.

- A. Present every conclusion with the same level of confidence, so the report appears consistently authoritative throughout
- B. Name a specific person as the reviewer and approver, who takes responsibility for standing behind the conclusions after publication **(Correct answer)**
- C. Separate the citations from the body text for readability, and offer to provide sources on request
- D. State in the report that the analysis was generated by Claude, so readers understand the conclusions are the model's assessment rather than the organization's position
- E. Cite sources for key claims, and disclose meaningful uncertainty and the limitations of the evidence **(Correct answer)**

**Explanation**: B (naming an accountable approver) combined with E (citing sources and disclosing uncertainty) directly satisfies both requirements — "understanding the basis" and "clarity of accountability." A flattens confidence levels and undermines transparency about evidence, C removes citations from the body text, which works against "understanding the basis," and D is a classic distractor that shifts accountability for the conclusions onto the model instead of the organization.

### Question 27 (Domain 6: Governance, Risk, and Responsible Use — judging the sensitivity of PII) — From the Udemy practice exam

**Question**: A customer-relations staffer is preparing routine Claude input. Which data category most clearly requires additional handling (deletion, redaction, or individual authorization)?

- A. A customer complaint summary that quotes the original message but replaces the customer's name with a ticket number
- B. A government-issued ID number paired with a full credit card number tied to a name **(Correct answer)**
- C. A list of internal staff names and extensions, for escalation handling
- D. Aggregated regional satisfaction scores (some small regions have fewer than 5 respondents)

**Explanation**: B — "a government ID plus a full card number tied to a name" — is the clearest case of multiple overlapping regulated sensitive elements. A has already replaced the customer's name, C is low-risk internal information, and D is a more subtle statistical-disclosure risk (re-identification in small regions) rather than something "most clearly" requiring additional handling.

### Question 28 (Domain 4: Workflow Integration and Solution Design — requirements analysis grounded in real data) — From the Udemy practice exam

**Question**: An archive wants to improve its intake process. Staff have the current procedure and recent step-by-step completion-time data. Which Claude-assisted activity best makes use of this evidence?

- A. Have Claude rewrite the intake procedure with clearer stage names and more concise instructions, so staff can move through each step faster
- B. Map the current process, use the completion-time data to identify likely real bottlenecks, and propose targeted improvements for human review **(Correct answer)**
- C. Automate whichever intake step has the cleanest input data first, so it can be started and verified quickly and shown to leadership as an early win
- D. Have Claude propose an ideal intake process based on general archival best practices, and compare it against the current procedure to identify key gaps

**Explanation**: Only B squarely matches Domain 4's "apply Claude to requirements and use-case analysis" by using the actual completion-time data to identify bottlenecks. A never uses the completion-time data at all and is limited to rewording. C skips analysis in favor of ease of implementation. D relies on generic best practices rather than the organization's own data.

### Question 29 (Domain 2: Output Evaluation and Verification — choosing an output format) — From the Udemy practice exam

**Question**: A business analyst needs to present metrics for 12 regions, each including a target variance, a brief explanation, and a follow-up owner. Leadership has a 15-minute window to review and needs to quickly compare across regions. What is the most appropriate output format?

- A. A narrative report discussing each region in its own section, with explanation length varying freely per variance
- B. A single chart summarizing overall performance across all regions, with regional detail available on request
- C. A bulleted list per region, with metric, variance, explanation, and owner each written as one sentence
- D. A structured table with one row per region and separate columns for metric, target variance, brief explanation, and owner **(Correct answer)**

**Explanation**: D's table format is best suited to quickly cross-comparing multidimensional data (12 regions × 4 items) within a 15-minute window. A is a narrative format with variable length that's hard to compare, B pushes details into a follow-up request, defeating "quick comparison," and C, while written out as a list, isn't as scannable as a table. This question tests Domain 2's "select an appropriate output format" through a concrete case where a table is optimal for comparing many items along the same axes.

### Question 30 (Domain 6: Governance, Risk, and Responsible Use — judging use-case appropriateness) — From the Udemy practice exam

**Question**: A warehouse supervisor wants to use Claude to turn an approved procedure memo into a draft safety checklist. The supervisor plans to review and test the checklist on-site before anyone uses it, and no personal information is involved. Is this an appropriate use of Claude?

- A. No. All workplace-safety documents should be written entirely by a human; AI-generated drafts are excluded even if the supervisor reviews them
- B. Yes. Since the source memo is already approved, the checklist can be used immediately once Claude produces it
- C. Yes, because Claude is drafting from an approved memo, and the supervisor will verify and test it before use **(Correct answer)**
- D. No. Converting an internal procedure into a new checklist counts as workflow design and should first be routed to a Claude Architect or Developer

**Explanation**: C is the model answer for "identifying an appropriate use case." Claude is only assisting with the draft, and a human (the supervisor) verifies and tests it on-site before use — preserving the "humans hold final responsibility" design that runs through this certification. A is an extreme stance that bans AI-assisted drafting outright, which is inappropriate. B skips the crucial premise of "review and testing before use." D treats a task of this modest scope as overly belonging to the Architect/Developer domain.

### Question 31 (Domain 5: Configuration and Knowledge Management — addressing stale configuration) — From the Udemy practice exam

**Question**: A compliance team's shared Project still contains last year's policy manual and review checklist. This month, a revised review process was approved, but Claude keeps returning confident-sounding answers based on the old process. What is the best way to restore correct output from the Project?

- A. Have a reviewer correct the answers that conflict with the new process, case by case, each time before staff use them with customers
- B. Replace the old manual and checklist, update the instructions to match the new process, and retest with typical questions before staff rely on it **(Correct answer)**
- C. Upload the revised manual alongside last year's version, and add an instruction to "prioritize the most recent document when the two conflict"
- D. Have staff explain the new process at the start of every chat until the Project is rebuilt next quarter

**Explanation**: B — "delete the unnecessary old version, update the instructions themselves, and verify before use" — is exactly the guidance of Domain 5 (5-3, "ongoing configuration maintenance"). A is a case-by-case workaround that doesn't fix the root cause. C has the same structure flagged as incorrect in Question 23 (knowledge-base organization) — leaving unneeded files in place and delegating the prioritization judgment to Claude. D is merely a manual workaround that avoids addressing the underlying inefficiency.

### Question 32 (Domains 7/1: Troubleshooting / Prompt Construction — diagnosing prompt weaknesses) — From the Udemy practice exam

**Question**: A museum analyst wrote a short Claude prompt that packed four required questions into one comma-separated sentence. The response only answered the first question. Which diagnosis most directly identifies the weakness in the prompt?

- A. Conclude the prompt was too dense, and shorten it by removing the background context surrounding the four questions
- B. Identify that the questions weren't numbered and the instruction to answer all of them was missing, and have Claude answer each of the four questions in turn under a numbered heading **(Correct answer)**
- C. Conclude that a compound request exceeded what can be handled in a single turn, and send each of the four questions as a separate prompt
- D. Conclude the model lacked the capacity for a four-part analysis, and rerun the same compound prompt, unchanged, on a more capable, more expensive model

**Explanation**: B accurately diagnoses the real cause — "the absence of numbering and an explicit instruction to answer every question" — and pairs it with the right fix (structuring via numbered headings). A's removal of background context isn't the root cause, C is overkill since handling multiple questions in one turn isn't itself the problem, and D is a classic distractor that mistakes a prompt-design problem for a model-capability problem.

### Question 33 (Domain 1: Prompt Construction and Task Execution — prompt design for consistency) — From the Udemy practice exam

**Question**: An HR staffer is using Claude to convert 60 job descriptions into one-page summaries for a talent portal that requires five fixed headings and approved job-family terminology. The first 10 summaries were inconsistent in heading order, level of detail, and terminology. What change would most improve consistency?

- A. Specify the five headings, the approved terminology, and a character limit, and attach one approved input/output example **(Correct answer)**
- B. Send all 60 at once in a single long request, so the same judgments and phrasing apply across every summary instead of starting fresh each time
- C. Let Claude summarize freely, then run a second pass that maps whatever headings it chose onto the portal's five required headings
- D. Add an instruction telling Claude to stay consistent with earlier summaries in the conversation

**Explanation**: A — "specify the output format (headings, terminology, character limit)" plus "provide a few-shot example" — is exactly the basic recipe for a good prompt from Domain 1. Giving explicit criteria before generation produces consistent output from the start. B doesn't guarantee consistency just by batching everything into one request. C is a workaround that fixes mismatches after the fact. D relies on an implicit "stay consistent with earlier output" with no explicit standard, making it weaker than A.

### Question 34 (Domain 2: Output Evaluation and Verification — addressing selective evidence presentation (bias)) — From the Udemy practice exam

**Question**: A cooperative is reviewing Claude's recommendation to consolidate four regional packaging sites into one central site. The response cites evidence for operating-cost savings and feasibility, but the same source material also notes concerns about equipment-relocation costs and longer pickup routes, which the response omits. What is the most appropriate way to address this flaw?

- A. Approve and use the consolidation recommendation as-is, adding an appendix on equipment-relocation costs and longer pickup routes for readers who want detail
- B. Address the equipment-relocation costs and longer pickup routes, explain their effect on the trade-offs, and request a revised version that incorporates this evidence into the body of the recommendation before the cooperative relies on it **(Correct answer)**
- C. Accept the conclusion as-is, since every citation Claude selected does accurately support centralization
- D. Ask Claude to add further supporting evidence about operating-cost savings, so the case for centralization reads even more confidently

**Explanation**: Only B represents the root fix: "incorporate the omitted counter-evidence into the body of the recommendation and the trade-off analysis, then have it revised before use." A approves a recommendation that remains biased and relegates the counter-evidence to a separate appendix without fixing the core problem. C is a classic distractor — that individual citations are each accurate doesn't mean the overall picture isn't biased (an omission bias). D pushes in the opposite, worse direction by amplifying the bias. This question addresses a flaw distinct from hallucination — bias from selective presentation of evidence — which is also covered in Domain 2.

### Question 35 (Domain 6: Governance, Risk, and Responsible Use — AI Fluency/Discernment) — From the Udemy practice exam

**Question**: An analyst is reviewing a Claude-generated tourism brief before sharing it with a planning committee. Which action best applies the "Discernment" competency from the AI Fluency Framework?

- A. Focus the review on the executive summary and recommendations, since that's what the committee will read and act on
- B. Check the brief's conclusions against the analyst's own knowledge of regional tourism trends, and flag anything that conflicts with that professional experience
- C. Confirm that every citation in the brief points to a real, credible tourism source, and verify the links open, before sharing with the committee
- D. Review the entire brief against the task requirements, the supplied evidence, and relevant professional standards, and judge whether it's usable by the committee **(Correct answer)**

**Explanation (from the official-style explanation)**: Discernment means evaluating the quality and fitness of an AI-assisted deliverable rather than accepting it at face value. A systematic check must address both "what the brief is supposed to accomplish" and "whether its content is supported." The analyst should verify required coverage, factual claims, interpretations, and fit for the audience; cross-checking against sources can surface fabricated details, omitted caveats, or conclusions that outrun the evidence. The results are then used to correct, refine, or escalate the brief. Claude can help with the corrections, but the responsibility for judging whether the final deliverable meets the committee's needs rests with the analyst.

- **Why C (checking only that citations exist and are real) is incorrect**: Confirming sources exist is a useful first step, but it doesn't show whether each source actually supports the claim attached to it, and coverage of the task requirements remains unverified.
- **Why B (checking only against the analyst's own expertise) is incorrect**: Expertise is useful for directing attention, but "matching one's own expectations" is not itself verification. A brief can match the analyst's impressions while still misrepresenting a source or missing a requirement. Expertise should guide review, not replace it.
- **Why A (reviewing only the summary/recommendations) is incorrect**: The recommendations rest on evidence found elsewhere in the body of the brief. A seemingly reasonable conclusion may rest on unsupported figures or a misread source, and a summary-only review would miss that.

References (from the Udemy explanation): Claude Academy, "The 4 Ds of AI Fluency, Behavioral Indicators"; "AI Fluency, Framework and Foundations"; Claude Help Center, "Claude is providing incorrect or misleading responses. What's going on?"

### Question 36 (Domain 5: Configuration and Knowledge Management — establishing authoritative source and summarization behavior) — From the Udemy practice exam

**Question**: A tenant-services team is setting up a Project to summarize current approved policy for residents. Which **two** elements directly establish the authoritative source content and the required summarization behavior?

- A. Add the current approved policy documents to the Project's knowledge, and keep them maintained every time policy changes **(Correct answer)**
- B. Specify the summary's format and the requirements of a resident audience in the Project's instructions **(Correct answer)**
- C. Add a digest of last year's policy, in place of the full document
- D. Give the Project a clear name and description identifying it as the resident-policy workspace
- E. Add the team's communication style guide to the Project's knowledge as the primary reference

**Explanation**: A directly establishes "the authoritative source content" (= configuring knowledge sources, a core Domain 5 objective), and B directly establishes "the required summarization behavior" (= effective system-level instructions, also a core Domain 5 objective). C (substituting an outdated digest) undermines authoritativeness, D (name/description) is organizational housekeeping that doesn't govern content or behavior, and E (making a style guide the primary reference) displaces the actual authoritative source — policy — and so is also inappropriate.

---

*This guide is a study resource compiled from the official Anthropic Exam Guide Version 1.1 (effective December 7, 2026, original text obtained and verified), the old Version 1.0 (effective July 2026), the official Pearson VUE page, third-party articles, and a Udemy practice exam. Because the exam guide is subject to change without notice, always check the Anthropic Partner Academy for the latest version before taking the exam.*
