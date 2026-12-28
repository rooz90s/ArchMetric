# Chapter 1: Four Key Metrics Unleashed

- **Book:** Software Architecture Metrics
- **Chapter author:** Andrew Harmel-Law
- **In one line:** the four metrics don't judge your architecture. They show where it hurts, so the people who can fix it start talking.

> Sections marked **Discussion** are our own points, not the book's. Examples use invented numbers.

## Contents

1. [Core idea](#1-core-idea)
2. [Mental model and the four metrics](#2-mental-model-and-the-four-metrics)
3. [Choosing the scope](#3-choosing-the-scope)
4. [Pipeline shapes](#4-pipeline-shapes)
5. [Instrumentation points](#5-instrumentation-points)
6. [Capture and calculation](#6-capture-and-calculation)
7. [Dashboard](#7-dashboard)
8. [Conversations and ownership](#8-conversations-and-ownership)
9. [Discussion: release coupling between microservices](#9-discussion-release-coupling-between-microservices)
10. [Open questions](#10-open-questions)
11. [Checklist](#11-checklist)

---

## 1. Core idea

- The four key metrics come from the book *Accelerate*. This chapter is about using them in practice.
- They measure **delivery performance**, not architecture directly.
- Architecture shows up through its effects: a tangled system is slow and risky to change.
- The architect moves from dictating and controlling to **starting conversations with data**.
- Target architecture: loosely coupled, testable, observable, fault tolerant, easy to deploy.

---

## 2. Mental model and the four metrics

![Figure 1-1: a change flows through the pipeline to production](images/chapter1/figure-1-1.png)

- Delivery is a **flow through a pipe**: it starts when code is pushed and ends when the change runs for users.
- Manual steps such as approvals and QA are part of the pipe.

| Metric | Meaning | Measures |
|---|---|---|
| Deployment frequency | How many changes leave the pipe over time | Throughput |
| Lead time for changes | Time for one finished change to get through | Throughput |
| Change failure rate | Share of changes that cause a failure | Stability |
| Time to restore service | Time to notice a failure and restore service | Stability |

- This is **not lean lead time**, which also includes writing the code and sometimes starts at the idea.
- **Watch all four together.** Speed gained by losing stability doesn't last.

**Example: a fix to the redemption fee calculation**

| Time | Event |
|---|---|
| Mon 10:00 | Pushed |
| Wed 10:00 | In production: **lead time 48 h** |
| Wed 14:00 | Redemptions start failing |
| Wed 16:00 | Team notices |
| Wed 17:00 | Fix is live: **time to restore 3 h** |

- Two of the three restore hours were detection, so better alerting would help most.

---

## 3. Choosing the scope

- Map the generic pipe to **your own** delivery process, and define each metric for your situation.
- Decide:
  - **Whose changes?** Whole organization, or one program of work
  - **What kind?** Software only, or infrastructure too
- **Strict rule: use the same scope for all four metrics.** If infrastructure changes count as deployments, the outages they cause count as failures.

**Example: the same month, three results**

| Scope | Change failure rate | Valid? |
|---|---|---|
| Services only | 2 / 40 = 5% | Yes |
| Services and infrastructure | 5 / 50 = 10% | Yes |
| Service deployments, all failures | 5 / 40 = 12.5% | No, mixed scope |

- Always write the scope next to the number.

---

## 4. Pipeline shapes

- **Include** pipelines that react to a code or config change and lead to production.
- **Exclude** CI jobs that deliver no change, such as database backups.

### Shape 1: single end-to-end

![Figure 1-2: one repository, one pipeline, one deployable](images/chapter1/figure-1-2.png)

- One repo, one pipeline, no handoffs. Easiest to measure, but rare.

### Shape 2: multiple end-to-end

![Figure 1-3: several independent pipelines side by side](images/chapter1/figure-1-3.png)

- One independent pipeline per service. **Ideal for microservices.**

### Shape 3: subpipelines in sequence

![Figure 1-4: one pipeline made of three subpipelines](images/chapter1/figure-1-4.png)

- For example: build and unit test, then integration test, then CAB approval and deploy.
- You must **link the runs** to follow one change from start to finish.

### Shape 4: fan-in

![Figure 1-5: several pipelines merge into one shared stage](images/chapter1/figure-1-5.png)

- Each repo has its own first stage, then all share the path to production.
- One deployment can carry changes from many repos.

**Example: where lead time hides (shape 3)**

| Step | Time |
|---|---|
| Build and unit test | 10 min |
| Waiting for the test environment | 5 h |
| Integration test | 30 min |
| Waiting for approval | 43 h |
| Production deploy | 5 min |

- Pipelines run for 45 minutes, but lead time is about 49 hours. **The delay is in the gaps.**

---

## 5. Instrumentation points

| Clock | Start | Stop |
|---|---|---|
| Lead time | Change committed | Production deployment finishes |
| Time to restore | Failure ticket opened | Ticket closed |

**Commit timestamp**
- Ideal: when the developer's change is complete and committed, on any branch.
- Acceptable shortcut: the merge to main. It hides time spent on branches and in pull requests.
- Trunk-based development makes the two nearly the same.

**Deployment timestamp**
- When the final production pipeline completes.
- Add a manual checkpoint if you want to include smoke testing.

**Which runs count**
- Only successful runs that deliver a change to users. Fast failed builds would make lead time look better than it is.
- Skip time-triggered runs. Infrastructure builds are optional.

**Failure**
- A consumer can't finish their job, or gives up trying. Severe slowness counts; cosmetic defects don't.
- Close the ticket when **service is restored**, even if the root cause remains. A rollback counts.
- Manual tickets are fine at first.

**Not in production yet?**
- Use the highest shared environment and treat testers and other teams as its users.

### Tracing changes in a fan-in

![Figure 1-6: deploy 264 could come from repo A, B or C](images/chapter1/figure-1-6.png)

- Trace every change in a deployment back to its own commit.

**Example: Deploy 264 finishes Thursday at 16:00**

| Change | Committed | Lead time |
|---|---|---|
| Repo A | Mon 16:00 | 72 h |
| Repo B | Wed 16:00 | 24 h |
| Repo C | Thu 14:00 | 2 h |

- One deployment, three lead times. Using only the latest commit would hide A's three-day wait.

---

## 6. Capture and calculation

- Starting **manually is fine**. Don't cherry-pick, and state how accurate your estimates are.

| Metric | Calculation | Window |
|---|---|---|
| Deployment frequency | Successful deployments per day, averaged | 31 days |
| Lead time | Mean of all individual lead times | 31 days |
| Change failure rate | Resolved failures / deployments | 31 days |
| Time to restore | Mean or median of ticket durations | 120 days |

- Include days with **zero** deployments.
- Don't report only the latest lead time, because it jumps around.
- The failure rate assumes one failure comes from one deployment. Imperfect, but usually good enough.
- Open failures are left out of the calculations, but stay visible.
- Share the raw data, calculations and definitions with everyone.

**Example: never average averages**

| Day | Deployments | Lead time each |
|---|---|---|
| Monday | 1 | 72 h |
| Tuesday | 9 | 2 h |

- Wrong: (72 + 2) / 2 = 37 h
- Right: (72 + 9 × 2) / 10 = **9 h**

**Example: mean or median**
- Restore times of 1, 1, 2, 2 and 24 hours: mean **6 h**, median **2 h**.
- The median shows the usual case. The mean warns that something once went badly.

---

## 7. Dashboard

**Start with a minimal viable dashboard**
- A wiki page is enough: current values, definitions with time periods, history, data sources.
- Automate after that.

**Audience**
- **First: delivery teams.** Easy to find, with drill-down to their own services.
- **Second: management.** Rolled-up and read-only. For details, they talk to the teams.

### Deployment frequency

![Figure 1-7: deployments per day over 31 days](images/chapter1/figure-1-7.png)

- The badge is green at 26 per day, but the trend line is **falling**. A badge shows the level, not the direction.

### Lead time for changes

![Figure 1-8: average lead time per day over 31 days](images/chapter1/figure-1-8.png)

- One blocked build (about 882 minutes) pulls up the 60-minute mean.
- Book mismatch: the text rates this "Low", but the caption says "High".

### Change failure rate

![Figure 1-9: failures and deployments over 31 days](images/chapter1/figure-1-9.png)

- Plotting deployments behind failures answers "was it just a busy day?"
- 0.12% is 1 restored failure in 821 deployments, while **4 failures are still active**.

### Time to restore service

![Figure 1-10: median time to restore over about 120 days](images/chapter1/figure-1-10.png)

- It uses a longer window because failures are much rarer than deployments.
- This became the author's main focus once throughput had settled.

---

## 8. Conversations and ownership

- The author's team met **weekly** to review spikes, ADRs and the four metrics.
- The questions matured over time:
  1. **What** does this metric mean?
  2. **Why** is the number like this?
  3. **How** do we improve it?

| Stage of ownership | Typical request |
|---|---|
| 1. Process | "Can we release more often?" |
| 2. Quality | "Test earlier, automate more" |
| 3. Team structure | "Can we have cross-functional teams?" |
| 4. Architecture | Real design problems become visible |

**Architectural problems this reveals**
- Coupling tighter than expected, or unclear domain boundaries
- Frameworks that slow teams down
- Modules and infrastructure that are hard to test
- Microservices that can't be observed under real traffic

**Example: linking a metric to an ADR**
- **What:** NAV lead time rose from 3 to 8 days.
- **Why:** five days were spent in Beta, waiting for a Portfolio change.
- **How:** test NAV against Portfolio's production version and add contract tests.
- **ADR expectation:** Beta waiting time falls below 1 day within two months.

---

## 9. Discussion: release coupling between microservices

**Question:** if services need coordination, is the system a distributed monolith?

**Conclusion:** not by itself. The problem is services that **must be released together**.

- **Business collaboration** is legitimate: NAV needs data from Portfolio and DebtSecurity at cutoff.
- **Release coupling** is the warning sign: NAV can't go live unless Portfolio goes live at the same time.
- **Test:** can I deploy Portfolio today and NAV next week, with production correct in between?

| | Legitimate dependency | Distributed monolith |
|---|---|---|
| Release | In order, any gap | Same window |
| Old and new versions | Work side by side | Break each other |
| Rollback | One service alone | All together |
| Frequency | For some features | For most changes |

**Our case: a new asset type in NAV**
1. Portfolio and DebtSecurity add the new field. The old NAV ignores it.
2. Deploy NAV with the new calculation **switched off**.
3. Check that the data arrives correctly.
4. Switch it on from a chosen NAV date.

- Order matters, but timing doesn't, so this is healthy.

**Schema Registry compatibility**

| Mode | Deploy first |
|---|---|
| `BACKWARD` | Consumers |
| `FORWARD` | Producers |
| `FULL` | Either |

- Adding a field with a default satisfies `FULL`.
- **Schema-safe isn't business-safe.** A default of `0` crashes nothing, but NAV could be wrong. NAV should hold the calculation when required data is missing.

**Our pipeline**
- Flow per service: Dev → Alpha (integration) → Beta (QA) → Stage (PO acceptance) → Production.
- With QA and PO handoffs, this looks like **shape 3 repeated per service**.
- Hidden fan-in risk: if Beta tests NAV against an **unreleased** Portfolio, it doesn't prove that NAV can go live alone.

---

## 10. Open questions

Raised while reading, not decided yet:

- **What is one change?** The book counts changes; counting deployments is easier but hides large batches.
- **What is a failure for NAV?** A slightly wrong NAV blocks no user, but may be worse than an outage.
- **Unnoticed failures:** the book doesn't count them. Alternative: record when a failure started, was detected and was restored.
- **Open failures:** should they count in the failure rate? In Figure 1-9 that could mean 0.61% instead of 0.12%, if all four belong to the same period.
- **Gaming:** the author says the metrics aren't gameable. But teams could avoid tickets or split deployments, especially if the metrics become targets.
- **Cross-service failures:** if a Trades event breaks Portfolio, which service owns the failure? Proposal: the one whose change caused it.
- **Averages across services:** a total hides services nobody dares to deploy. Proposal: measure per service, then roll up.
- **Proof of cause:** long lead time may come from approvals or manual QA, not architecture. How do we tell?

---

## 11. Checklist

- [ ] Choose one scope for all four metrics and write it down
- [ ] Identify the pipeline shape of each service
- [ ] Decide where the lead time clock starts and stops
- [ ] Define "failure", including wrong business results
- [ ] Start with a few services and a manual wiki page
- [ ] Record waiting time per stage
- [ ] Show trends and open failures beside the headline numbers
- [ ] Review the metrics weekly and link decisions to ADRs
