# Leidos RFC Repository

**Leidos Airborne & Mission Solutions - Request for Comments (RFC) Process**

An organized decision-making process for significant technical and organizational changes across Leidos engineering teams.

---

## 📋 What is RFC?

RFC (Request for Comments) is a **structured decision-making process** used to:

- **Propose** significant changes before implementation
- **Gather feedback** from stakeholders and experts
- **Build consensus** across teams and functions
- **Create permanent records** of architectural decisions
- **Improve communication** in scaled organizations

## 🎯 Why RFC for Leidos?

- ✅ **Compliance & audit**: Decisions documented with reasoning
- ✅ **Risk mitigation**: Major decisions reviewed by experts
- ✅ **Cross-team alignment**: Clear expectations before work starts
- ✅ **Knowledge preservation**: Future teams understand why decisions were made
- ✅ **Scaled communication**: Clear process as team grows

---

## 🚀 Quick Start

### Write Your First RFC

1. **Copy the template:** [RFC-0000-TEMPLATE.md](./template/RFC-0000-TEMPLATE.md)
2. **Fill it out:** Answer each section
3. **Create PR:** Submit PR to `rfc/xxx-title` branch
4. **Get feedback:** Team reviews and comments
5. **Decide:** Get approval from decision-maker
6. **Implement:** Track implementation and follow up

### Read Existing RFCs

- **In Discussion:** [rfc/open](./rfc/open) — Open for feedback
- **Approved:** [rfc/approved](./rfc/approved) — Ready to implement
- **Implemented:** [rfc/implemented](./rfc/implemented) — Completed
- **Archived:** [rfc/archived](./rfc/archived) — Deprecated or superseded

---

## 📚 Learn More

### Training Materials

- **[RFC Training Plan](../training/RFC_TRAINING_PLAN.md)** — Complete 4-week curriculum
  - When to write RFCs
  - How to write good RFCs
  - Common mistakes and fixes
  - Leidos-specific implementation guide

- **[DORA Training Plan](../training/DORA_TRAINING_PLAN.md)** — Companion metrics guide
  - How to measure deployment performance
  - How DORA + RFC work together

### Best Practices

- **[RFC Guidelines](./docs/RFC_GUIDELINES.md)** — Leidos-specific RFC standards
- **[Decision-Making Guide](./docs/DECISION_MAKING.md)** — How to choose and communicate
- **[Feedback Best Practices](./docs/FEEDBACK.md)** — Giving and receiving feedback

---

## 📖 Template

Every RFC uses this structure:

```markdown
# RFC-NNN: [Title]

**Status:** DRAFT | DISCUSSION | APPROVED | IMPLEMENTED | SUPERSEDED
**Author:** [Name]  
**Created:** [Date]  
**Decision Deadline:** [Date]  
**Decision Maker:** [Name]

## Summary
[1 paragraph executive summary]

## Motivation
[Why we're doing this, current pain points, opportunity]

## Proposed Solution
[What we're proposing, high-level approach]

## Alternatives Considered
[What other options we evaluated and why we rejected them]

## Implementation Plan
[How we'll execute: phases, timeline, success criteria]

## Risks & Mitigations
[What could go wrong and how we'll prevent/handle it]

## Tradeoffs
[What we're giving up, what we're gaining]

## Success Metrics
[How we'll measure if this worked]

## Decision
[Final decision, rationale, next steps]
```

See [RFC-0000-TEMPLATE.md](./template/RFC-0000-TEMPLATE.md) for complete template.

---

## 📊 Current RFCs

### In Discussion

| RFC | Title | Author | Deadline |
|-----|-------|--------|----------|
| RFC-001 | Implement RFC Process for Leidos | Robert Reilly | April 15 |

### Approved

(None yet — first RFC in progress!)

### Implemented

(None yet)

---

## 🛠️ Process

### Step 1: Create RFC
- Copy template
- Fill out all sections
- Save as `RFC-NNN-title.md`
- Create pull request to `rfc/open`

### Step 2: Discussion (1-2 weeks)
- Team reviews and comments
- Author responds to feedback
- Update RFC based on discussion
- Extend deadline if major changes

### Step 3: Decision
- Decision-maker approves or rejects
- Document decision and reasoning
- Move to `rfc/approved` or `rfc/archived`

### Step 4: Implementation
- Create tracking ticket (Jira)
- Update RFC with progress
- Report back at 3 months and 6 months
- Archive when complete

### Step 5: Review
- Post-implementation assessment
- Document lessons learned
- Update RFC-related processes if needed

---

## 📁 Repository Structure

```
leidos-rfc-decisions/
├── README.md                          # This file
├── template/
│   └── RFC-0000-TEMPLATE.md          # RFC template (copy this!)
├── rfc/
│   ├── open/                         # In discussion
│   │   └── RFC-001-...md
│   ├── approved/                     # Approved, ready to implement
│   │   └── RFC-002-...md
│   ├── implemented/                  # Completed
│   │   └── RFC-003-...md
│   └── archived/                     # Deprecated or superseded
│       └── RFC-004-...md
├── docs/
│   ├── RFC_GUIDELINES.md             # Leidos RFC standards
│   ├── DECISION_MAKING.md            # Decision-making guide
│   ├── FEEDBACK.md                   # Feedback best practices
│   └── MISTAKES.md                   # Common mistakes to avoid
├── training/
│   ├── RFC_TRAINING_PLAN.md          # 4-week training curriculum
│   └── DORA_TRAINING_PLAN.md         # DORA metrics (companion guide)
└── .github/
    ├── ISSUE_TEMPLATE.md             # RFC feedback template
    └── PULL_REQUEST_TEMPLATE.md      # RFC submission template
```

---

## 🤝 How to Contribute

### Submitting an RFC

1. **Discuss idea first** — Talk to team informally
2. **Check existing RFCs** — Don't duplicate
3. **Copy template** — Use [RFC-0000-TEMPLATE.md](./template/RFC-0000-TEMPLATE.md)
4. **Fill it out** — Be thorough, clear, honest
5. **Submit PR** — Create PR with detailed description
6. **Wait for feedback** — Team will comment
7. **Iterate** — Update RFC based on feedback
8. **Get approval** — Decision-maker approves
9. **Implement** — Track and report progress

### Providing Feedback

- **Be specific** — Explain your concern, not just "disagree"
- **Ask questions** — Help author think through details
- **Suggest alternatives** — Offer concrete options
- **Be respectful** — Assume good faith, focus on ideas not people

---

## 📈 Key Success Factors

✅ **Trust** — Team trusts each other, no politics  
✅ **Clarity** — Clear decision-making, not endless discussion  
✅ **Time** — Real time allocated for review  
✅ **Follow-up** — Track implementation, report back  
✅ **Culture** — Celebrate good RFCs and feedback  

---

## ⚠️ Common Mistakes to Avoid

❌ **No decision maker** → Endless discussion  
❌ **Author decides first** → RFC feels like notification  
❌ **No deadline** → Discussion drifts forever  
❌ **Ignore dissent** → Lose trust, poor decision  
❌ **No follow-up** → Nobody knows if it worked  

See [docs/MISTAKES.md](./docs/MISTAKES.md) for full list and fixes.

---

## 📞 Questions?

- **Getting started?** Read [RFC_TRAINING_PLAN.md](../training/RFC_TRAINING_PLAN.md)
- **Writing your first RFC?** Use [RFC-0000-TEMPLATE.md](./template/RFC-0000-TEMPLATE.md)
- **Need help?** Ping Robert Reilly (robert@leidos.com)

---

## 📜 License

These materials are internal to Leidos. For questions on usage outside Leidos, contact leadership.

---

**Last Updated:** March 29, 2026  
**Maintained By:** Robert Reilly, Team Lead - Principal Software Engineer

