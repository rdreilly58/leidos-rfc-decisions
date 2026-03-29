# RFC-NNN: [Title of Decision]

**Status:** DRAFT  
**Author(s):** [Your Name]  
**Date Created:** [Date]  
**Decision Deadline:** [Date — 1-2 weeks out]  
**Decision Maker:** [Name/Title of person who makes final decision]  
**Related Tickets:** [JIRA-123, JIRA-456, or "None"]  

---

## Summary

[Write 1 paragraph (max 3-4 sentences) that explains this RFC at a 30,000-foot level.
A VP or executive should be able to understand what's being proposed.
Example: "Migrate from manual deployment to Jenkins CI/CD by June 30 to reduce lead time
from 2 weeks to 2 days and enable weekly releases."]

---

## Motivation

### Current State
[What is the current situation? What are the pain points?
- Problem 1: [concrete impact]
- Problem 2: [concrete impact]
- Current cost/impact: [quantified]
]

### Why Now?
[Why does this matter now? What's changed?
- Deadline/pressure: [context]
- Market opportunity: [context]
- Risk if we don't act: [context]
]

### Opportunity
[What's the upside if we do this?
- Benefit 1: [how we measure]
- Benefit 2: [how we measure]
- Expected outcome: [quantified improvement]
]

---

## Proposed Solution

### High-Level Approach
[What exactly are we proposing? In 2-3 paragraphs:
- What we'll do
- How it works
- Who's involved
- Timeline overview
]

### Key Components
[Break down into 3-5 main pieces:
1. Component A: [what, why, how]
2. Component B: [what, why, how]
3. Component C: [what, why, how]
]

### Technical Details (if applicable)
[If this is technical, include:
- Architecture diagram or ASCII diagram
- Key APIs or interfaces
- Data flow
- Constraints or limitations
]

---

## Alternatives Considered

[Analyze ≥2 other options. Format:]

### Alternative A: [Name]
**Pros:**
- Pro 1
- Pro 2

**Cons:**
- Con 1
- Con 2

**Why not chosen:** [Reason]

---

### Alternative B: [Name]
**Pros:**
- Pro 1
- Pro 2

**Cons:**
- Con 1
- Con 2

**Why not chosen:** [Reason]

---

### Alternative C (Chosen): [Name]
**Pros:**
- Pro 1: [specific advantage]
- Pro 2: [specific advantage]
- Pro 3: [specific advantage]

**Cons:**
- Con 1: [specific tradeoff]
- Con 2: [specific tradeoff]

**Why chosen:** [Rationale comparing to alternatives A & B]

---

## Implementation Plan

### Phase 1: [Name] — [Duration]
**Goal:** [What we accomplish in this phase]

**Work:**
- Task 1: [Owner, deadline]
- Task 2: [Owner, deadline]
- Task 3: [Owner, deadline]

**Success Criteria:**
- ✓ [Measurable criterion]
- ✓ [Measurable criterion]

**Dependencies:**
- [External dependency 1]
- [External dependency 2]

---

### Phase 2: [Name] — [Duration]
[Repeat above format]

---

### Phase 3: [Name] — [Duration]
[Repeat above format]

---

### Timeline & Milestones

| Milestone | Date | Owner | Status |
|-----------|------|-------|--------|
| Phase 1 kickoff | [Date] | [Name] | Not started |
| Phase 1 complete | [Date] | [Name] | Not started |
| Phase 2 complete | [Date] | [Name] | Not started |
| Full launch | [Date] | [Name] | Not started |

---

### Resource Requirements

**Personnel:**
- [Role]: [Person], [% time or hours/week]
- [Role]: [Person], [% time or hours/week]

**Budget:**
- [Item]: $[Amount]
- [Item]: $[Amount]
- **Total:** $[Amount]

**Infrastructure:**
- [What we need from infrastructure team]
- [What we need from security team]
- [What we need from compliance team]

---

## Risks & Mitigations

### Risk 1: [Description]
**Severity:** High / Medium / Low  
**Likelihood:** High / Medium / Low  
**Impact if occurs:** [What happens, how bad]  
**Mitigation:**
1. [Prevention strategy]
2. [Detection strategy]
3. [Recovery strategy]

---

### Risk 2: [Description]
[Repeat format above]

---

### Risk 3: [Description]
[Repeat format above]

---

## Tradeoffs

[What are we giving up? What are we gaining?]

### Performance vs Simplicity
**Tradeoff:** We chose [option] over [option]  
**Reason:** [Why this tradeoff makes sense]  
**Impact:** [Specific numbers or description]

Example: "We chose simplicity (all traffic through one gateway) over performance (distributed gateways). This trades 10% latency increase for 80% easier operations."

### Cost vs Capability
**Tradeoff:** [Option] vs [Option]  
**Reason:** [Why]  
**Impact:** [Numbers]

### Speed vs Quality
**Tradeoff:** [Option] vs [Option]  
**Reason:** [Why]  
**Impact:** [Numbers]

---

## Success Metrics

[How will we know this worked? Be specific and measurable.]

### Metric 1: [Name]
- **Current state:** [baseline]
- **Target:** [goal]
- **How measured:** [tool/process]
- **Review date:** [when we assess]

### Metric 2: [Name]
[Repeat above]

### Metric 3: [Name]
[Repeat above]

---

## Compliance & Security Considerations

[If applicable to Leidos.]

### Compliance
- [Requirement 1]: [How we satisfy it]
- [Requirement 2]: [How we satisfy it]
- [Security review needed]: YES / NO
- [Compliance review needed]: YES / NO

### Security
- [Security concern 1]: [Mitigation]
- [Security concern 2]: [Mitigation]
- [Vulnerability assessment]: [Status]

---

## Questions for Reviewers

[What specific feedback do you need? Direct questions to people who can answer them.]

**For @[Name] (Architecture):**
- How does this affect [system]?
- Can we handle [constraint]?

**For @[Name] (Operations):**
- Can we deploy this in our environment?
- What operational burden is this?

**For @[Name] (Security):**
- Are there security risks we missed?
- Does this meet compliance requirements?

**For @[Everyone]:**
- Are we missing any risks?
- Is there a better approach?

---

## Decision & Next Steps

[To be filled in after discussion]

### Decision Made
**Status:** [APPROVED | DEFERRED | REJECTED]  
**Decision Maker:** [Name]  
**Date Decided:** [Date]  

### Reasoning
[Why was this decision made? If rejected or deferred, explain why.]

### Next Steps (if approved)
1. Create tracking issue: [Link to JIRA]
2. Schedule kickoff meeting: [Date]
3. Owner: [Person responsible]
4. Deadline: [Target completion]

### Communication Plan
- Email team announcement: [Draft or link]
- All-hands presentation: [Scheduled?]
- Documentation update: [Link]

---

## Implementation Status

[Track progress here as you execute]

### Progress Update #1 — [Date]
[What was accomplished? Any blockers?]
- [Status 1]
- [Status 2]

### Progress Update #2 — [Date]
[What was accomplished? Any changes to plan?]
- [Status 1]
- [Status 2]

---

## Post-Implementation Review

[After completion, fill this out]

### Results
**Did we achieve the goals?**
- Metric 1: [Result vs target]
- Metric 2: [Result vs target]
- Overall: SUCCESS / PARTIAL / FAILURE

### Lessons Learned
- What went well: [List]
- What didn't: [List]
- What we'd do differently: [List]

### Follow-up Actions
- Action 1: [Owner, deadline]
- Action 2: [Owner, deadline]

---

## Discussion Notes

[Feedback will be captured here as people comment on the PR]

### Feedback from [Name]
[Summary of their feedback and author's response]

### Feedback from [Name]
[Summary of their feedback and author's response]

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | [Date] | Initial draft |
| 1.1 | [Date] | Updated based on feedback from [names] |

---

## Related RFCs

- [RFC-001] — Related decision that this builds on
- [RFC-002] — Related decision that this could affect

---

## Appendices

### Appendix A: Technical Deep Dive
[If needed for technical RFCs]

### Appendix B: Data Analysis
[If decision is based on data analysis]

### Appendix C: Competitive Analysis
[If decision compares to other approaches]

---

## Template Notes

**[Delete before submitting]**

This RFC template has sections for:
- **Summary** — Executive overview (must read)
- **Motivation** — Why we're doing this (must read)
- **Proposed Solution** — What we're proposing (must read)
- **Alternatives** — Why we chose this option (should read)
- **Implementation** — How we'll execute (should read)
- **Risks** — What could go wrong (should read)
- **Tradeoffs** — What we're giving up (good to read)
- **Success Metrics** — How we measure success (important)
- **Decision** — The actual decision and next steps (must read)

**Tips:**
1. Be specific, not vague. "Improve performance" → "Reduce API latency from 500ms to 100ms"
2. Assume readers are smart but busy. Make it scannable.
3. Be honest about tradeoffs. No solution is perfect.
4. Anticipate objections and address them upfront.
5. Keep it focused. If it's getting >3000 words, split into multiple RFCs.

**Review checklist before submitting:**
- [ ] Summary is 1 paragraph (not 3)
- [ ] Motivation explains why NOW
- [ ] ≥2 alternatives with pros/cons
- [ ] Implementation plan has phases and owners
- [ ] Risks section has ≥3 realistic risks
- [ ] Success metrics are measurable
- [ ] No jargon without explanation
- [ ] Tone is collaborative, not dictatorial
- [ ] Questions for reviewers are explicit
- [ ] You proofread for typos/clarity

Good luck with your RFC! 🍑

