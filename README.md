# Traditional, AI-Assisted and AI Agent-Based Code Review: A Comparative Experiment on Defect Detection, Effort and Actionability

**Authors:**
- **Abdul Hafid rr** — Department of Informatics, UIN Syarif Hidayatullah Jakarta, Jakarta, Indonesia (`abdull.hafid23@mhs.uinjkt.ac.id`)
- **Rayhan Aghno Zakri Setiawan** — Department of Informatics, UIN Syarif Hidayatullah Jakarta, Jakarta, Indonesia (`rayhan.aghno24@mhs.uinjkt.ac.id`)

---

## Abstract

Code review remains one of the most effective practices for finding defects before release, yet manual review is slow, labor-intensive and uneven in quality. Large language models (LLMs) and, more recently, LLM-based agents promise to automate parts of the process, but the three paradigms have rarely been compared under identical conditions. This paper presents a controlled comparative experiment of traditional (manual) code review, AI-assisted code review (single-pass LLM) and AI agent-based code review (an LLM with planning, tool use and code execution). Ten code modules from our software testing laboratory were seeded with 50 defects in five categories, and each approach was evaluated on recall, precision, F1-score, review time, cost per detected defect, actionability and run-to-run reproducibility, with significance assessed by Friedman and Wilcoxon tests. **[Headline result with numbers, e.g., the agent achieved F1 = xx.x% versus xx.x% (AI) and xx.x% (manual).]** We also contribute a structured qualitative comparison of the three paradigms and a hybrid workflow in which an AI agent performs first-pass triage while human reviewers concentrate on design intent and knowledge transfer.

**Keywords:** code review, software quality, software testing, large language model, AI agent, defect detection

---

## Table of Contents

- [I. Introduction](#i-introduction)
- [II. Literature Review](#ii-literature-review)
  - [A. Modern Code Review](#a-modern-code-review)
  - [B. AI-Based Automated Code Review](#b-ai-based-automated-code-review)
  - [C. LLM Agents for Software Engineering](#c-llm-agents-for-software-engineering)
  - [D. Summary of Related Work](#d-summary-of-related-work)
- [III. Research Methodology](#iii-research-methodology)
  - [A. Overview and Paradigm Definitions](#a-overview-and-paradigm-definitions)
  - [B. Subject Modules and Defect Seeding](#b-subject-modules-and-defect-seeding)
  - [C. Relation to the Laboratory Activities](#c-relation-to-the-laboratory-activities)
  - [D. Treatments](#d-treatments)
  - [E. Evaluation Metrics](#e-evaluation-metrics)
  - [F. Procedure and Statistical Analysis](#f-procedure-and-statistical-analysis)
- [IV. Results and Discussion](#iv-results-and-discussion)
  - [A. Structured Comparison of the Three Paradigms](#a-structured-comparison-of-the-three-paradigms)
  - [B. Detection Effectiveness (RQ1)](#b-detection-effectiveness-rq1)
  - [C. Effort and Cost (RQ2)](#c-effort-and-cost-rq2)
  - [D. Category-wise Performance, Actionability and Reproducibility (RQ3)](#d-category-wise-performance-actionability-and-reproducibility-rq3)
  - [E. Implications: A Hybrid Review Workflow](#e-implications-a-hybrid-review-workflow)
  - [F. Illustrative Example of Scoring](#f-illustrative-example-of-scoring)
  - [G. Ethical and Data Considerations](#g-ethical-and-data-considerations)
  - [H. Threats to Validity](#h-threats-to-validity)
- [V. Conclusion and Future Work](#v-conclusion-and-future-work)
- [References](#references)

---

## I. Introduction

Code review is the examination of source code by someone other than its author, with the goal of finding defects and improving quality before the code is merged [1]. Since Fagan's formal inspections, the practice has evolved into lightweight, tool-supported modern code review (MCR), which is now standard in open-source and industrial projects [2], [3]. Empirical evidence links review coverage and participation to fewer post-release defects [4]. Reviews also serve knowledge transfer and team awareness in addition to defect finding [2], [5], but they consume scarce developer attention: reviewers must first understand a change before they can judge it [2].

Two developments are reshaping this practice. First, large language models trained on code [6] can read a change and produce natural-language review comments. Research on automated review has progressed from task-specific transformers [7], [8] to fine-tuned and general-purpose LLMs [9], [10]. Second, LLM-based *agents*, which interleave reasoning with tool calls [11], can navigate a repository, run tests and iterate on their own output, as shown for issue resolution on SWE-bench [12], [13]. For practitioners and students entering the software industry, the practical question is whether the additional machinery of an agent pays off in code review compared with a single-pass AI reviewer or with traditional manual review.

Existing studies usually evaluate one paradigm in isolation, on different datasets and with different metrics, which makes the paradigms hard to compare. In our earlier comparative studies at this institution, we compared manual, automated and GA-assisted testing on identical programs using coverage and time [14], and compared classifiers and feature selection methods under identical protocols [15], [25]. We adopt the same principle here: the three code review paradigms are applied to the *same* artifacts and measured with the *same* metrics.

The contributions of this paper are: (1) a structured comparison of traditional, AI-assisted and AI agent-based code review; (2) a reproducible experimental protocol with a seeded-defect benchmark and explicit ground truth; (3) an empirical comparison of detection effectiveness, effort, cost, actionability and reproducibility; and (4) practical guidance on a hybrid human–AI review workflow. The study is guided by three research questions:

- **RQ1:** How do manual, AI and AI-agent code review differ in defect detection effectiveness (recall, precision, F1)?
- **RQ2:** How do they differ in review effort (time) and cost per detected defect?
- **RQ3:** Which defect categories does each approach handle best, and how actionable and reproducible are their findings?

The rest of the paper is organized as follows. Section II reviews related work, Section III describes the methodology, Section IV reports and discusses the results, and Section V concludes.

---

## II. Literature Review

### A. Modern Code Review

Rigby and Bird found that contemporary review practices converge on lightweight, asynchronous, change-based review [3]. Bacchelli and Bird showed that finding defects is the expected outcome but that understanding the change is the main challenge [2], and Pascarella et al. documented the information reviewers need, such as the rationale and the impact of a change [19]. Beller et al. found that most review changes concern maintainability rather than functional defects [17], while Bosu et al. studied the process and social dynamics of review at Microsoft and in open source [16]. Davila and Nunes provide a taxonomy and systematic literature review of the field [18]. Fagan's original inspections and checklist-based reading remain the conceptual basis of manual review [1], [23]. A typical checklist asks the reviewer to verify boundary conditions, error handling, input validation, resource release and readability, which map directly onto the defect categories used in this study.

### B. AI-Based Automated Code Review

The transformer architecture [21] and large-scale pretraining on code [6] enabled automated review. Tufano et al. trained models to recommend code changes and generate review comments [7]; CodeReviewer pre-trained on review-specific tasks [8]; LLaMA-Reviewer applied parameter-efficient fine-tuning to open LLMs [9]; and Guo et al. empirically assessed ChatGPT for code refinement [10]. Because LLMs can perform tasks from instructions alone [22], a developer can obtain a review by simply prompting a general-purpose model, which is the "AI" paradigm studied here.

### C. LLM Agents for Software Engineering

An agent couples an LLM with a loop of reasoning, tool invocation and observation [11]. SWE-bench measures whether models resolve real GitHub issues [12]; SWE-agent shows that a well-designed agent–computer interface substantially improves repository navigation, editing and test execution [13]; and Agentless argues that simpler pipelines can be competitive, highlighting that the value of agency must be demonstrated rather than assumed [20]. These works target issue resolution, not review; whether agency helps in *reviewing* code is the gap we address.

### D. Summary of Related Work

#### Table I: Related Work and Research Gap

| Ref. | Manual | LLM | Agent | Same-data 3-way |
| :--- | :---: | :---: | :---: | :---: |
| [1]–[5], [16]–[19] | ✓ | – | – | – |
| [7]–[10] | – | ✓ | – | – |
| [12], [13], [20] | – | – | ✓ | – |
| **This study** | ✓ | ✓ | ✓ | ✓ |

As Table I shows, prior work covers each paradigm separately, and the agent studies address issue resolution rather than review. To our knowledge, no study compares all three paradigms on identical, ground-truthed artifacts, which motivates our design.

---

## III. Research Methodology

### A. Overview and Paradigm Definitions

Fig. 1 summarizes the methodology. Ten laboratory modules are seeded with defects to create a ground truth; each module is then reviewed under three treatments; findings are matched to the ground truth by two raters; and metrics are computed and statistically analyzed.

```mermaid
flowchart TD
    A["Laboratory code modules (10 modules)"] --> B["Defect seeding and ground truth<br/>(50 defects, 5 categories, severity 1–3)"]
    B --> T1["T1<br/>Manual review<br/>(checklist, 3 reviewers)"]
    B --> T2["T2<br/>AI review<br/>(single-pass LLM)"]
    B --> T3["T3<br/>AI agent review<br/>(LLM + tools + loop)"]
    T1 --> C["Finding matching (2 raters, Cohen's κ)"]
    T2 --> C
    T3 --> C
    C --> D["Recall, precision, F1, time, cost,<br/>actionability, reproducibility"]
    D --> E["Friedman + Wilcoxon (Holm), Cliff's δ"]
```
*Fig. 1. Research methodology.*

We define the three paradigms as follows. **Traditional review (T1)** is performed by human reviewers reading the code with a checklist, as in classical inspection [1], [23]. **AI review (T2)** sends the code of a module to an LLM in a single prompt and receives a list of findings; the model has no tools and cannot execute code. **AI agent review (T3)** uses the same LLM inside an agent loop [11] with planning, tools (file reading, search, static analyzers and a sandboxed Python executor) and a step budget, so it can form hypotheses about a defect and verify them by running code.

### B. Subject Modules and Defect Seeding

The subjects are **10** Python modules of 80–150 lines each, taken from the programs used in our software testing laboratory **[name the lab programs, e.g., triangle classifier, stack, parser]**. Each module has a small visible test suite that passes. We seeded 50 defects (five per module on average) in five categories (Table II): logic and boundary errors (LB), exception and null handling (EN), security weaknesses (SE), performance and resource issues (PR), and maintainability problems (MA). Defects were injected by manual mutation guided by common defect taxonomies and were validated by two authors: LB, EN and some PR defects are exposed by hidden unit tests that are never shown to any reviewer or agent, while SE and MA defects are validated by inspection. Each defect is recorded with an identifier, file, line range, category and severity (1 = minor, 3 = critical), forming the ground truth.

#### Table II: Defect Categories Used for Seeding

| Category | Typical seeded defect | n | Val. |
| :--- | :--- | :---: | :---: |
| Logic/boundary (LB) | Off-by-one, wrong comparison operator, inverted condition | 10 | Test |
| Exception/null (EN) | Unchecked None, missing try/except, wrong exception type | 10 | Test |
| Security (SE) | SQL string concatenation, hard-coded secret, unsafe eval | 10 | Insp. |
| Performance (PR) | Nested loop on large list, unclosed file handle | 10 | Both |
| Maintainability (MA) | Duplicated code, magic numbers, dead code | 10 | Insp. |

The seeded defects deliberately mix easy defects that follow well-known patterns with harder ones that need an understanding of intent or of data flow across functions, so that the benchmark does not favor any single paradigm. The mutation rules, the ground-truth file and the prompts are stored in a repository so that the experiment can be repeated: [https://github.com/RayhanAghnoZakriSetiawan/Repository-UAS-Kelompok-7](https://github.com/RayhanAghnoZakriSetiawan/Repository-UAS-Kelompok-7).

### C. Relation to the Laboratory Activities

The experiment consolidates the activities of the software quality and testing course. In the laboratory sessions, students performed checklist-based walkthroughs and peer reviews of code **[list the lab sessions]**, executed tests and measured coverage, and used static analysis tools. These activities supply the reviewer training for T1, the visible test suites and static analyzers for T3, and the defect taxonomy for the ground truth. Before the experiment, all six reviewers completed a calibration session on a practice module that is not part of the benchmark.

### D. Treatments

**T1 – Manual.** Six students act as reviewers. Each module is reviewed independently by three reviewers using the common checklist in Table III, adapted from [23], within a 20-minute time box. Assignment follows a Latin-square order to balance fatigue and learning effects. Reviewers report findings with line numbers and may propose fixes.

#### Table III: Reviewer Checklist Used in T1

| Checklist question | Category |
| :--- | :--- |
| Are loop bounds and comparison operators correct at the limits? | LB |
| Are None values, empty inputs and exceptions handled? | EN |
| Is external input validated and are secrets kept out of code? | SE |
| Are resources released and expensive operations avoided in loops? | PR |
| Is the code readable, free of duplication and dead code? | MA |

**T2 – AI.** Each module is submitted with a fixed prompt template (role, task, output schema, severity scale) to **[LLM name and version]** with a low temperature. Because LLM output is not fully deterministic, each module is reviewed in five independent runs.

**T3 – AI agent.** The same model is wrapped in a ReAct-style loop [11] with tools `read_file`, `grep`, `run_visible_tests`, `run_python` (sandbox), `pylint` and `bandit`, and a limit of 15 steps. Hidden tests are not accessible, which prevents leakage of the ground truth. Each module is also reviewed in five runs. Using the same underlying model for T2 and T3 isolates the effect of agency from the effect of model capability.

Table IV lists the configuration shared by T2 and T3 and the capabilities that differ. The prompt for both AI treatments instructs the model to act as a senior reviewer, to list only defects it can justify, and to return each finding as a JSON object with file, line range, category, severity, explanation and suggested fix. This structured output allows findings to be matched to the ground truth without manual parsing and keeps the output format identical between T2 and T3.

#### Table IV: Configuration of AI Treatments

| Item | T2 – AI | T3 – AI Agent |
| :--- | :--- | :--- |
| Model | **same model** | **same model** |
| Prompt/output schema | Fixed template, JSON | Same template, JSON |
| Tools | None | `read_file`, `grep`, `tests`, `sandbox`, `pylint`, `bandit` |
| Code execution | No | Yes (sandbox) |
| Step budget | 1 call | 15 steps |
| Runs per module | 5 | 5 |
| Hidden tests | No access | No access |

### E. Evaluation Metrics

A finding is a *true positive* (TP) if two raters agree that it identifies a distinct seeded defect (same category and location within ±3 lines). A finding that matches no seeded defect and is judged invalid is a *false positive* (FP). Valid defects outside the ground truth are logged separately and are not penalized. Unmatched seeded defects are *false negatives* (FN). We compute:

$$\text{Precision} = \text{TP} / (\text{TP} + \text{FP}) \quad (1)$$

$$\text{Recall} = \text{TP} / (\text{TP} + \text{FN}) \quad (2)$$

$$\text{F1} = 2 \cdot \text{Precision} \cdot \text{Recall} / (\text{Precision} + \text{Recall}) \quad (3)$$

Cost is computed with the two models below, where $h$ is the reviewer time in hours, $w$ the hourly rate, and $t_{\text{in}}, t_{\text{out}}$ the input and output tokens priced at $p_{\text{in}}$ and $p_{\text{out}}$ per token:

$$\text{Cost}_{\text{T1}} = h \cdot w; \quad \text{Cost}_{\text{T2,T3}} = t_{\text{in}} \cdot p_{\text{in}} + t_{\text{out}} \cdot p_{\text{out}} \quad (4)$$

$$\text{Cost per defect} = \text{Cost} / \text{TP} \quad (5)$$

We also report severity-weighted recall, review time per module (machine latency plus human triage time), cost per detected defect (reviewer hours at a fixed hourly rate for T1; token and sandbox cost for T2 and T3), actionability (0 = not actionable, 1 = problem identified, 2 = problem identified with a correct, applicable fix), and reproducibility, defined as the mean pairwise Jaccard similarity of TP sets across repeated runs (T2, T3) or across reviewers (T1). Inter-rater agreement on matching and actionability is reported using Cohen's $\kappa$.

### F. Procedure and Statistical Analysis

Metrics are first averaged per module and treatment (over reviewers or runs), giving ten paired observations per treatment. Because $n$ is small and normality cannot be assumed, we use the Friedman test with modules as blocks, followed by pairwise Wilcoxon signed-rank tests with Holm correction ($\alpha = 0.05$), and report Cliff's $\delta$ as effect size, following common guidelines for software engineering experiments [24].

---

## IV. Results and Discussion

### A. Structured Comparison of the Three Paradigms

Table V summarizes the comparison across ten dimensions. It is derived from the literature [2], [5], [7]–[13] and from the design of the three treatments, and its ratings are treated as hypotheses that Sections IV-B to IV-D test empirically.

#### Table V: Comparison of Code Review Paradigms

| Dimension | Traditional / Manual | AI | AI Agent |
| :--- | :--- | :--- | :--- |
| Turnaround | Hours to days; depends on reviewer availability | Seconds to minutes | Minutes; multi-step latency |
| Scalability | Limited by human attention | High; parallel | High; bounded by step budget and infrastructure |
| Context use | Rich: intent, domain, history | Limited to the prompt window | Repository-wide through tool calls |
| Logic defects | Strong but effort-dependent | Moderate; cannot execute code | Stronger when it can run code to verify |
| Security defects | Varies with checklist and expertise | Good on known patterns | Good; adds static analyzers |
| False positives | Low | Higher; plausible-sounding | Medium; self-verification may filter |
| Consistency | Varies by reviewer and fatigue | Varies across runs | Varies; path-dependent |
| Knowledge sharing | High (mentoring, awareness) | None | None |
| Cost structure | Labor hours | Low per-token cost | Tokens × steps, plus sandbox |
| Main risks | Bias, fatigue, bottleneck | Hallucination, data leakage | Hallucination, unsafe tool use, prompt injection |

### B. Detection Effectiveness (RQ1)

Table VI reports mean values over the ten modules. **[Describe the ranking of the three treatments on recall, precision and F1, with Friedman $\chi^2(2) = x.xx$, $p = x.xxx$, and the Holm-corrected pairwise results with Cliff's $\delta$.]**

#### Table VI: Detection Effectiveness, Effort and Cost

| Metric | Manual | AI | AI Agent |
| :--- | :---: | :---: | :---: |
| Recall (%) | xx.x | xx.x | xx.x |
| Precision (%) | xx.x | xx.x | xx.x |
| F1-score (%) | xx.x | xx.x | xx.x |
| Severity-weighted recall (%) | xx.x | xx.x | xx.x |
| Valid extra findings / module | x.x | x.x | x.x |
| Time per module (min) | xx.x | x.x | x.x |
| Cost per detected defect (USD) | x.xx | x.xx | x.xx |
| Actionability (0–2) | x.xx | x.xx | x.xx |
| Reproducibility (Jaccard) | 0.xx | 0.xx | 0.xx |

Before data collection we fixed four directional hypotheses based on Table V. **H1:** the agent achieves higher recall than the single-pass AI on LB and EN defects because it can execute code. **H2:** the AI and the agent detect SE and MA defects at least as well as manual review but with lower precision. **H3:** manual review attains the highest precision and actionability. **H4:** the agent costs more per module than the AI but less than manual review, with higher variance. **[State for each hypothesis whether it was supported, with the supporting numbers.]**

### C. Effort and Cost (RQ2)

**[Report time per module and cost per detected defect from Table VI. Discuss the trade-off: e.g., the agent's additional steps raise latency and token cost relative to the AI, but how does this compare with the 20-minute manual time box and the human triage time needed to filter false positives?]**

### D. Category-wise Performance, Actionability and Reproducibility (RQ3)

Table VII breaks recall down by defect category. **[Discuss which paradigm is strongest in each category, the actionability scores, the reproducibility across runs and reviewers, and inter-rater agreement (Cohen's $\kappa = x.xx$).]**

#### Table VII: Recall (%) by Defect Category

| Category | Manual | AI | AI Agent |
| :--- | :---: | :---: | :---: |
| Logic and boundary (LB) | xx.x | xx.x | xx.x |
| Exception and null (EN) | xx.x | xx.x | xx.x |
| Security (SE) | xx.x | xx.x | xx.x |
| Performance (PR) | xx.x | xx.x | xx.x |
| Maintainability (MA) | xx.x | xx.x | xx.x |

### E. Implications: A Hybrid Review Workflow

Independently of the measured values, the structure of Table V suggests a division of labor that can be evaluated in future work. An AI agent runs automatically on every change as first-pass triage, executing tests and static analyzers and reporting verified findings; human reviewers then spend their limited attention on design intent, domain correctness and mentoring, which AI reviewers do not provide [2], [5], [19]. Humans remain accountable for the merge decision, which also mitigates the risks of hallucination and unsafe tool use listed in Table V. **[Adjust this paragraph to match the observed results.]**

Table VIII translates the comparison into tentative guidance on which paradigm suits which situation. The guidance follows from the properties in Table V and is to be confirmed or revised in the light of the measured results in Tables VI and VII.

#### Table VIII: Tentative Guidance for Choosing a Paradigm

| Situation | Preferred | Reason |
| :--- | :--- | :--- |
| Every small change in CI | AI Agent | Automatic; verified findings |
| Quick feedback while coding | AI | Lowest latency and cost |
| Architecture or design change | Manual | Needs intent and domain context |
| Mentoring new developers | Manual | Knowledge sharing |
| Security-critical release | Agent + Manual | Tools plus human judgment |

Two opposing arguments frame the interpretation of the agent results. On the one hand, execution feedback lets an agent discard hypotheses that do not hold, which should reduce false positives and expose runtime defects that a single pass can only guess at [11], [13]. On the other hand, each additional step increases cost and latency and can lead the agent down an unproductive path, so a simpler pipeline may be competitive [20]. The experiment measures which effect dominates for review tasks, and the step budget of 15 is a parameter that future work should vary.

Finally, a high recall alone does not make a reviewer useful: a reviewer that reports many invalid findings forces humans to triage noise, which is why precision, actionability and triage time are reported together with recall. In practice, the unit of value is the number of valid, actionable defects found per hour of human attention, and we therefore also derive this ratio from Table VI **[compute and report]**.

### F. Illustrative Example of Scoring

To make the scoring rules concrete, consider a seeded LB defect in which a validity check for three side lengths uses a non-strict comparison, so that a degenerate triangle is accepted. A finding such as "the comparison at line 14 should be strict; sides 1, 2, 3 are wrongly accepted" is a TP with actionability 2 if it includes a correct fix, and 1 if it only names the problem. A finding that the function "lacks docstrings" is not a TP for this defect and, if judged invalid, counts as an FP; if judged valid, it is logged as a valid extra finding in the MA category. An agent can additionally confirm the first finding by executing the function on the input `(1, 2, 3)`, which illustrates how tool use may raise precision for LB defects (H1). This example is illustrative only and is not part of the reported results.

### G. Ethical and Data Considerations

All benchmark code was written or seeded by the authors, contains no personal data and no proprietary code, so no confidential material is sent to external LLM services. Reviewers participated as part of the course, and their results are reported only in aggregate. For practical adoption, organizations must additionally consider that sending proprietary code to a hosted model may violate confidentiality policies, and that agents with execution rights must run in sandboxes with restricted network and file access.

### H. Threats to Validity

*Internal validity:* seeded defects may not represent real ones, and prompt wording influences LLM output; we fixed the prompt and agent configuration before the experiment and used two raters for matching. *External validity:* the subjects are small Python modules from a teaching laboratory, reviewed by students and by a single LLM; results may differ for large multi-language systems, professional reviewers or other models. *Construct validity:* the ±3-line matching rule and the treatment of valid extra findings affect precision. LLM familiarity with common teaching programs is a contamination risk, mitigated by custom seeded variants. *Conclusion validity:* with ten modules, statistical power is limited, so we use non-parametric tests and report effect sizes.

---

## V. Conclusion and Future Work

This paper compared traditional, AI-assisted and AI agent-based code review on identical seeded-defect modules, using effectiveness, effort, cost, actionability and reproducibility metrics. We contributed a structured comparison of the three paradigms, a reproducible experimental protocol and a hybrid review workflow. **[Summarize the answers to RQ1–RQ3 in two or three sentences using the final numbers.]**

Future work includes evaluating real pull requests from open-source projects, additional languages and models, and cost–quality trade-offs under different agent step budgets. A controlled study of the hybrid workflow, in which humans review AI-triaged changes, is also needed to measure its effect on review time and escaped defects.

---

## References

[1] M. E. Fagan, "Design and code inspections to reduce errors in program development," *IBM Syst. J.*, vol. 15, no. 3, pp. 182–211, 1976.

[2] A. Bacchelli and C. Bird, "Expectations, outcomes, and challenges of modern code review," in *Proc. 35th Int. Conf. Softw. Eng. (ICSE)*, 2013, pp. 712–721.

[3] P. C. Rigby and C. Bird, "Convergent contemporary software peer review practices," in *Proc. 9th Joint Meeting ESEC/FSE*, 2013, pp. 202–212.

[4] S. McIntosh, Y. Kamei, B. Adams, and A. E. Hassan, "The impact of code review coverage and code review participation on software quality," in *Proc. 11th Working Conf. Mining Softw. Repositories (MSR)*, 2014, pp. 192–201.

[5] C. Sadowski, E. Söderberg, L. Church, M. Sipko, and A. Bacchelli, "Modern code review: A case study at Google," in *Proc. ICSE-SEIP*, 2018, pp. 181–190.

[6] M. Chen et al., "Evaluating large language models trained on code," *arXiv:2107.03374*, 2021.

[7] R. Tufano, L. Pascarella, M. Tufano, D. Poshyvanyk, and G. Bavota, "Towards automating code review activities," in *Proc. 43rd Int. Conf. Softw. Eng. (ICSE)*, 2021, pp. 163–174.

[8] Z. Li et al., "Automating code review activities by large-scale pre-training," in *Proc. 30th ACM Joint Meeting ESEC/FSE*, 2022, pp. 1035–1047.

[9] J. Lu, L. Yu, X. Li, L. Yang, and C. Zuo, "LLaMA-Reviewer: Advancing code review automation with large language models through parameter-efficient fine-tuning," *arXiv:2308.11148*, 2023.

[10] Q. Guo et al., "Exploring the potential of ChatGPT in automated code refinement: An empirical study," in *Proc. 46th IEEE/ACM Int. Conf. Softw. Eng. (ICSE)*, 2024.

[11] S. Yao et al., "ReAct: Synergizing reasoning and acting in language models," in *Proc. Int. Conf. Learn. Represent. (ICLR)*, 2023.

[12] C. E. Jimenez et al., "SWE-bench: Can language models resolve real-world GitHub issues?" in *Proc. ICLR*, 2024.

[13] J. Yang et al., "SWE-agent: Agent-computer interfaces enable automated software engineering," in *Adv. Neural Inf. Process. Syst. (NeurIPS)*, vol. 37, 2024.

[14] R. B. Bahaweres, F. Agustian, I. Hermadi, A. I. Suroso, and Y. Arkeman, "Software defect prediction using neural network based SMOTE," in *Proc. EECSI*, 2020, pp. 71–76.

[15] R. B. Bahaweres, K. Zawawi, D. Khairani, and N. Hakiem, "Analysis of statement, branch and loop coverage in software testing with genetic algorithm," in *Proc. EECSI*, Yogyakarta, Indonesia, 2017, pp. 1–6.

[16] A. Bosu, J. C. Carver, C. Bird, J. Orbeck, and C. Chockley, "Process aspects and social dynamics of contemporary code review: Insights from open source and industrial practice," *IEEE Trans. Softw. Eng.*, vol. 43, no. 1, pp. 56–75, 2017.

[17] M. Beller, A. Bacchelli, A. Zaidman, and E. Juergens, "Modern code reviews in open-source projects: Which problems do they fix?" in *Proc. 11th Working Conf. Mining Softw. Repositories (MSR)*, 2014, pp. 202–211.

[18] N. Davila and I. Nunes, "A systematic literature review and taxonomy of modern code review," *J. Syst. Softw.*, vol. 177, art. 110951, 2021.

[19] L. Pascarella, D. Spadini, F. Palomba, M. Bruntink, and A. Bacchelli, "Information needs in contemporary code review," *Proc. ACM Hum.-Comput. Interact.*, vol. 2, no. CSCW, art. 135, 2018.

[20] C. S. Xia, Y. Deng, S. Dunn, and L. Zhang, "Agentless: Demystifying LLM-based software engineering agents," *arXiv:2407.01489*, 2024.

[21] A. Vaswani et al., "Attention is all you need," in *Adv. Neural Inf. Process. Syst.*, vol. 30, 2017.

[22] T. B. Brown et al., "Language models are few-shot learners," in *Adv. Neural Inf. Process. Syst.*, vol. 33, 2020.

[23] G. J. Myers, C. Sandler, and T. Badgett, *The Art of Software Testing*, 3rd ed. Hoboken, NJ, USA: Wiley, 2012.

[24] C. Wohlin, P. Runeson, M. Höst, M. C. Ohlsson, B. Regnell, and A. Wesslén, *Experimentation in Software Engineering*. Berlin, Germany: Springer, 2012.

[25] R. B. Bahaweres, A. W. Hutomo, I. Hermadi, A. I. Suroso, I. P. Solihin, and Y. Arkeman, "Tackling feature selection problems with genetic algorithms in software defect prediction for optimization," *IEEE Xplore*, doc. 9354282, 2020.
