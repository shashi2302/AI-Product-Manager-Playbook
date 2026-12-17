# 01 — Product Thinking: Concept Notes

## 1. What is product thinking?

Product thinking is the ability to reason from user needs and desired outcomes rather than starting with a feature or technology.

A simplified product-thinking loop:


flowchart TD
 A[Understand user and context] --> B[Identify problem]
 B --> C[Collect evidence]
 C --> D[Define desired outcome]
 D --> E[Explore solutions]
 E --> F[Prioritise assumptions]
 F --> G[Test and learn]
 G --> H{Does evidence support it?}
 H -->|Yes| I[Iterate or scale]
 H -->|No| J[Reconsider problem or solution]
 J --> C


## 2. Problem vs feature request

| Term | Meaning | Example |
|---|---|---|
| User problem | Difficulty or unmet need | Customer cannot understand order progress |
| Feature request | Proposed solution | Add a live tracking map |
| Output | What the team ships | Tracking screen |
| User outcome | What changes for the user | Less uncertainty |
| Business outcome | What changes for the company | Fewer avoidable support contacts |

A feature request is input, not proof that the problem is understood.

Ask: What is the user trying to achieve, and what makes that difficult?

## 3. Four dimensions of a product opportunity

**Desirability:** Do users need or want it?

**Viability:** Can it support a sustainable business?

**Feasibility:** Can the organisation build and operate it?

**Responsibility:** Can it be delivered safely, fairly, legally and with appropriate user trust?

Responsibility is especially important in AI products.

## 4. How to write a problem statement

Use this structure:

> [User segment] needs a way to [achieve a goal] when [specific context], because [evidence-backed friction or consequence].

Illustrative example:

> A first-time food-delivery customer needs to understand whether an order is progressing normally after checkout, because unclear status can create uncertainty.

Weak statement:

> Users need an AI chatbot.

Better statement:

> Users struggle to find reliable answers to order-status questions without waiting for support.

The first jumps to a solution. The second identifies a problem.

## 5. Evidence, assumptions and unknowns

**Evidence:** Something directly observed or reliably measured.

**Assumption:** Something you believe but have not verified.

**Unknown:** Something you do not yet have enough information to answer.

| Statement | Classification |
|---|---|
| The product displays four order-status labels | Observation, if personally inspected |
| Customers are confused by these labels | Assumption until investigated |
| Confusion causes cancellations | Unknown until supported by data |

Never turn an assumption into a fact by repeating it confidently.

## 6. Outcomes and metrics

Possible measures for an order-status problem:

- Task success rate.
- Percentage of users who correctly understand order status.
- Order-status-related support contacts per 1,000 orders.
- Customer trust or satisfaction.
- Cancellation rate as a possible guardrail.

A metric should connect to the actual user problem.

Do not invent baselines or targets. If you have no data, say that the baseline has not yet been measured.

## 7. Finding the riskiest assumption

Assess each assumption on two dimensions:

- Impact if wrong: 1–5.
- Uncertainty: 1–5.

A simple prioritisation score:

Risk priority = Impact × Uncertainty

This is a discussion tool, not scientific precision.

Example assumptions:

1. Users experience meaningful uncertainty.
2. The uncertainty is caused by unclear information.
3. Better information reduces uncertainty.
4. Users trust the information provided.
5. The product can provide sufficiently accurate updates.

Investigate high-impact, high-uncertainty assumptions early.

## 8. Why this matters more in AI products

An AI PM must ask:

- Is AI necessary, or would a better interface solve the problem?
- What happens when the model is wrong?
- Can users verify or correct the answer?
- What data is required?
- What are the privacy implications?
- How will answer quality be evaluated?
- What should the system do when it does not know?
- What is the cost and latency per successful task?

Never add AI merely to make a product sound innovative.

## 9. Worked example: Food delivery

This is an illustrative scenario, not empirical research.

**Feature request:** Add an AI order assistant.

**Possible problem:** Customers cannot easily interpret order progress or know what to do when a delivery is delayed.

Possible solutions:

1. Improve status labels.
2. Display clearer timestamps.
3. Explain delays using reliable operational data.
4. Provide a support escalation path.
5. Consider an AI assistant for flexible questions that structured information cannot answer.

AI-specific risk: The assistant might invent a delivery estimate.

A safer design should ground answers in current order data, communicate uncertainty and escalate when necessary.

What remains unknown? Whether the problem occurs frequently and whether AI actually improves the outcome.

## 10. Knowledge check

Answer in your own words:

1. Why is "Build a chatbot" not a good problem statement?
2. What is the difference between an output and an outcome?
3. Give one example of evidence and one assumption.
4. What would make you decide not to use AI?
5. Why does an AI product need a fallback path?

## Learning resources

- The Lean Startup: https://theleanstartup.com/
- IDEO Design Thinking: https://designthinking.ideo.com/
- Nielsen Norman Group UX Research: https://www.nngroup.com/articles/which-ux-research-methods/
- Google People + AI Guidebook: https://pair.withgoogle.com/guidebook/
- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework

## Your assignment

Write 5–7 sentences explaining product thinking.

Include one example from a product you have personally used. Clearly label assumptions.
