# IntraForge: Final Product Requirements Document

Ben Kiely · Final project · December 2026 · Back to the [README](README.md)

This PRD describes the prototype submitted at the checkpoint ([`index.html`](index.html), live at [benkiely1.github.io/Gen-AI-Class](https://benkiely1.github.io/Gen-AI-Class/)). The prototype has not changed since the checkpoint. Anything not in that file is listed as **planned**.

---

## 1. Problem and primary user

**Primary user:** an operator or technician on the shop floor of a GMP-regulated manufacturing site (pharma, medtech, food).

**The need.** Frontline workers see waste every day: a slow changeover, labels thrown away at every reel change, a filler that jams on nights. Most of these ideas are never acted on. Site leaders approve spending on business cases, and every change has to be checked against the site's SOPs. A frontline worker has neither the time nor a template to turn "we lose ages hunting for change parts" into a costed, SOP-checked proposal. The idea dies at the line.

**Context.** The people who decide are **site leadership**. The people who must confirm compliance are **QA**. Both read the output, but the submitter writes the input. The product has to work for someone writing on a break, in their own words.

**Intended benefit.** A rough idea becomes a decision-ready business case: what changes, what it saves, how fast it pays back, which SOPs it touches, and what happens next. The submitter gets a 5% share of the saving, which gives them a reason to speak up.

## 2. Central user journey

| Step | What the user does | How IntraForge responds | Result |
| --- | --- | --- | --- |
| **1. Describe** | Picks an area (required) and writes the idea in their own words, or taps an example. | A live checklist shows whether the idea says *where* it happens, *what is lost* and *what would change*. Missing or empty input gets a specific error and focus on the field. | A described idea. |
| **2. Answer questions** (only if needed) | Answers five short questions: where, what is lost, how often, how much, what would change. | Shown only when no template matches the idea. IntraForge asks instead of guessing. | The details a business case needs. |
| **3. Check and send** | Reads the case, edits any figure, opens the SOP clauses, ticks that they checked it, presses **Send to site leadership**. | Builds the business case: summary strip (saving, payback, SOP status, share), problem and change, editable estimate, SOP checks with clauses, next step. Sending is blocked until the box is ticked; editing a figure clears the tick. | A draft case marked "Sent for review". Sending is simulated. |

**Alternative path.** An idea that would remove a GMP control (for example, skipping the second-person line-clearance check) is not turned into a case. It is returned with the conflicting clause, a safer alternative, and no Send button.

## 3. Features and status

| Feature | Status | Notes |
| --- | --- | --- |
| 3-step flow, required area, live idea checklist, input validation | **Functional** | Five invalid-input cases tested, each with a specific message. |
| Follow-up questions when no template matches | **Functional** | The case is built from the user's own answers. |
| Saving, payback and share arithmetic | **Functional** | Deterministic code, recalculated on every edit. |
| Editable figures; AI estimates marked (dashed amber) until changed | **Functional** | |
| Review tick-box gating Send | **Functional** | |
| Share hidden until a cost is entered | **Functional** | Fixed during checkpoint testing. |
| Understanding the idea and writing the case | **Simulated** | Area + keywords select one of three prewritten cases (changeover, cleaning, labels). |
| SOP check with quoted clause | **Simulated** | Sample SOP numbers and invented clause text. |
| GMP-conflict detection | **Simulated** | A keyword list ("skip", "bypass", "remove the check" and similar). |
| Default cost rates | **Simulated / sample values** | $950 per line-hour, $45 per labour-hour, $2.50 per unit. |
| Sending to leadership or QA | **Manual / not built** | Shows a confirmation only. Nothing is saved; the case is lost on refresh. |
| Live model reading a real SOP library | **Planned** | Next priority (section 7). |
| QA sign-off as a separate step, site-set cost rates, leadership view | **Planned** | |

## 4. AI role

| | |
| --- | --- |
| **Task** | Read a free-text improvement idea, ask for missing details, draft the business case, and check the idea against the site's SOPs, citing the clause each check relies on. |
| **Inputs** | The idea and its area; answers to follow-up questions. In the full product, also the site's SOP library and cost rates. |
| **Outputs** | Problem statement, proposed change, estimate assumptions, SOP checks with cited clauses, a recommended next step, and a conflict verdict with a safer alternative when needed. |
| **Place in the flow** | Between Describe and Check and send. The AI drafts; the user reviews. Nothing reaches leadership without the user's confirmation. |
| **Intended value** | Turns a 2-line idea into a proposal a leader can decide on, in minutes, without the worker learning finance or document control. |
| **User control** | Every figure is editable. Each SOP check shows its clause. "Not what you meant?" lets the user reject the template. Sending requires a review tick. The money arithmetic is done by code, not the model. |

**Why AI instead of rules, search or templates.** The prototype answers this question itself. It runs on rules and three templates, and the testing shows the limit: any idea outside those three goes to the follow-up questions, and in v1 the keyword rules matched the word "water" in a canteen complaint to the cleaning-validation case. Real ideas are unstructured, varied and written in shop-floor language, so rules and templates only cover the ideas someone already anticipated. Search over an SOP library could find the right document, but it cannot judge whether a specific change conflicts with a specific clause, or write that up for a leader. A language model can read the idea as written, decide what is missing, and map the change to the relevant clauses. That is the part that needs AI. The arithmetic does not, so it stays in code where it is predictable.

## 5. Implementation overview

IntraForge is a single HTML file (HTML, CSS and plain JavaScript) hosted on GitHub Pages. There is no backend, database, API key or connected model.

```mermaid
flowchart LR
  A[Idea + area] --> B{Keyword match<br/>on selected area?}
  B -- GMP-conflict words --> C[Conflict response<br/>clause + safer alternative]
  B -- matches 1 of 3 templates --> D[Prewritten case<br/>+ sample SOP clauses]
  B -- no match --> E[5 follow-up questions]
  E --> F[Case built from answers<br/>× default cost rate]
  D --> G[Editable estimate<br/>saving, payback, 5% share]
  F --> G
  G --> H{Review box ticked?}
  H -- no --> G
  H -- yes --> I[Simulated send<br/>'Nothing was actually sent']
```

**How the simulation works.** A short "AI working" loading view runs, then the code checks the idea for GMP-conflict phrases first, then for template keywords that agree with the selected area. A matched template supplies prewritten text, sample SOP checks and default figures. With no match, the follow-up answers fill a generic case: times per period × amount lost × 48 weeks × a default rate. A "How the simulated AI read this" line shows which keywords matched, so the simulation is visible to the user. A banner on the page states that the AI, SOPs, rates and share are sample values.

**Manual steps.** Routing to leadership and QA, and QA's actual review, would be manual today.

## 6. Evidence and decisions

Full evidence: [test table](revision.md#3-evaluation) (6 cases, all passed on 21 Nov 2026), [response to peer feedback](revision.md#2-response-to-peer-feedback), [before-and-after comparison](revision.md#before-and-after-a-vague-idea), [risk response](revision.md#4-risk-response-leaders-acting-on-figures-and-sop-checks-nobody-verified), [screenshots](evidence/).

**Decision 1: ask follow-up questions instead of guessing.** A reviewer asked whether the tool asks useful follow-up questions. In v1, the vague idea "the filler on Line 4 keeps jamming" produced a static list of questions and a dead end. In v2 the same input leads to five questions and a $76,000-a-year case built from the user's own numbers, with an honest "no SOP matched, QA must confirm". *Supports:* every path now ends in a result or a specific instruction. *Uncertain:* whether shop-floor workers will answer five questions on a break.

**Decision 2: require the area, and only use a template when area and keywords agree.** v1 sent a canteen water-fountain complaint to the cleaning case because it contained "water". Requiring the area fixed this. *Supports:* the matching is less fragile. *Uncertain:* everything about real idea understanding. Three templates are not a model.

**Decision 3: make every assumption editable and block sending until reviewed.** A reviewer said a person must still check the result when procedures are involved. In the risk test, changing one figure ("minutes saved each" from 18 to 8) cut the saving from $82,080 to $36,480 and pushed payback from 2 to 5 weeks. In the challenge test, the default $950/line-hour rate produced most of the $76,000 figure. *Supports:* the safeguards work mechanically, and the estimate is visible rather than hidden. *Uncertain:* whether anyone reads before ticking, and whether real figures or SOP citations would be accurate.

**What the evidence does and does not show.** The tests check the user experience and the example outputs. They are evidence that the flow is understandable and that the safeguards behave as designed. Because the AI is simulated, they are **not** evidence of model performance: no test shows that a real model would write accurate cases or cite the right clause. No one who works on a GMP shop floor has used the prototype yet; the feedback came from two classmates.

## 7. Limitations and next priorities

**Supported uses.** A demonstration of the central flow with sample inputs: the three examples on the page, any idea that goes through the follow-up questions, and the GMP-conflict example. Use sample information only.

**Known constraints.**
1. The AI is simulated with three templates; most real ideas take the follow-up path.
2. SOP checks and clauses are sample text. The feature reviewers valued most is not built.
3. Default cost rates dominate the headline saving and are easy to miss.
4. Conflict detection is a keyword list; a reworded conflict ("the double check is pointless") would get through.
5. The submitter ticks the review box on QA's behalf; nothing is saved or routed.

**Most valuable next step.** Connect a live model to a small library of sample SOPs, keeping the follow-up questions, editable figures and review step. Run each input three times for consistency and compare the model's SOP checks with a human QA reviewer's. This tests the assumption the whole product rests on: that the AI can cite the right clause. In parallel, put the prototype in front of two or three people who work on GMP shop floors, and let a site set its own cost rates.
