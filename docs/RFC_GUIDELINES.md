# RFC Guidelines for Leidos

---

## When to Write an RFC

### ✅ Always Write RFC For:

- **Architectural Changes** — New microservice, major refactoring, tech stack change
- **Organizational Changes** — Process changes, team structure, reporting changes
- **Compliance/Security** — New security requirements, compliance procedures
- **Resource-Intensive** — Requires >2 weeks dev time, >1 engineer, significant budget
- **Cross-Team Impact** — Affects >1 team, requires coordination
- **Long-Term Decision** — Impact will last >6 months
- **High Risk** — Significant cost if wrong, important to document reasoning

### ❌ DON'T Write RFC For:

- **Routine Features** — Normal sprint work, small features
- **Bug Fixes** — Unless fixing reveals deeper architectural issue
- **One-Person Work** — Changes only affecting you
- **Reversible Decisions** — Can be undone in <1 day
- **Obvious Improvements** — "Add logging to function" — just do it
- **Urgent Incident Response** — Fix the problem, RFC the prevention afterwards

### 🤔 Uncertain? Ask Yourself:

```
If we decide wrong, will this cost >$10K or >10 days of work?
  → YES: Write RFC
  
Does this decision affect >1 team?
  → YES: Write RFC
  
Could this cause a production outage?
  → YES: Write RFC
  
Is the team unclear on how to do this?
  → YES: Write RFC
  
Has this been done before?
  → NO: Write RFC
```

---

## How to Structure an RFC

### The Five Key Sections

Every RFC should have these:

**1. Summary** (1 paragraph)
- What are we proposing?
- Why does it matter?
- When do we want to do it?
- Can a VP understand this without reading the rest?

**2. Motivation** (1-2 pages)
- Current pain points (concrete, quantified)
- Why now? (timing, market opportunity, deadline)
- What's the upside? (benefits, impact)

**3. Proposal** (1-2 pages)
- What exactly are we doing?
- How will it work?
- What are the key components?

**4. Alternatives** (1 page)
- What else could we do?
- Why didn't we choose them?
- (Show your thinking)

**5. Implementation** (1-2 pages)
- How will we execute?
- What are the phases?
- Who owns what?
- What could go wrong?

---

## Writing Style

### ✅ DO:

- **Be specific** — "Deploy Jenkins on Monday" not "improve deployment"
- **Use concrete numbers** — "50% faster" not "much faster"
- **Explain your reasoning** — "We chose X because Y, not Z"
- **Address concerns upfront** — "We know compliance is strict, here's how we satisfy it"
- **Write for skeptics** — Convince someone who's unsure
- **Use headers and bullets** — Make it scannable
- **Be honest about tradeoffs** — "This costs $50K but enables..."

### ❌ DON'T:

- **Be vague** — "Improve infrastructure" is too broad
- **Use jargon without explanation** — Explain technical terms
- **Ignore alternatives** — Show you've thought about other options
- **Gloss over risks** — Name the risks and how you'll handle them
- **Make it too long** — If >3000 words, split into multiple RFCs
- **Present decision as foregone** — Frame as decision to be made
- **Blame people** — Focus on solving problems, not assigning blame

---

## Timeline

### Recommended RFC Lifecycle

| Phase | Duration | What Happens |
|-------|----------|--------------|
| **Draft** | 2-3 days | Author writes, refines, gets internal feedback |
| **Discussion** | 1-2 weeks | Team reviews, asks questions, provides feedback |
| **Decision** | 1 day | Decision-maker approves/rejects/defers |
| **Implementation** | Variable | Execute plan, track progress |
| **Review** | 1 day | Post-implementation assessment |

### Setting a Deadline

- **Set explicit deadline** — "Decision by April 15"
- **Default:** 1 week from creation to decision
- **For complex RFCs:** 2 weeks
- **For urgent:** 3-5 days
- **For blocked decisions:** Extend if major new feedback emerges

---

## Feedback & Discussion

### Who Should Provide Feedback?

**Must include:**
- ✅ Direct team members
- ✅ Affected teams
- ✅ Subject matter experts

**Should include:**
- ✅ Skeptics and potential critics
- ✅ Cross-functional (product, security, ops, compliance)

**Nice to have:**
- ✅ Mentors or experienced engineers
- ✅ People who've done similar projects

### How to Ask for Feedback

**DON'T say:**
> "Here's my decision, any feedback?"

**DO say:**
> "@Alice, what's the security impact? @Bob, can we do this in 2 weeks? @Carol, how does this affect billing?"

### How to Respond to Feedback

| Feedback Type | Response | Example |
|---------------|----------|---------|
| **Clarification** | Answer directly | "What's the cost?" → Calculate & share |
| **Minor concern** | Fix and acknowledge | "Typo on page 3" → Fix, thank them |
| **Major concern** | Discuss async or call meeting | "Security issue!" → Call team meeting |
| **Alternative idea** | Add to alternatives section | "Use tool B instead?" → Analyze together |
| **Approval** | Record in RFC status | "Looks good!" → Note who approved |
| **Disagreement** | Document, explain trade-offs | "I think this is wrong" → Record dissent |

---

## Making Decisions

### The Decision Process

**Before deciding:**
- ✅ Have ≥1 week of discussion (or deadline reached)
- ✅ All major concerns have been raised
- ✅ Alternatives clearly evaluated
- ✅ Risks understood
- ✅ Clear owner identified
- ✅ Implementation plan realistic

**When deciding:**
- ✅ Mark status: APPROVED, DEFERRED, or REJECTED
- ✅ Explain reasoning (even if obvious)
- ✅ Document dissenting opinions
- ✅ Thank reviewers
- ✅ Set next steps: who implements, deadline

**After deciding:**
- ✅ Create tracking issue (Jira)
- ✅ Schedule kickoff meeting if needed
- ✅ Communicate to broader team
- ✅ Track implementation progress
- ✅ Report results at 3 & 6 months

### Handling Disagreement

**If someone disagrees:**

1. **Listen** — Understand their concern
2. **Document** — Record their position in RFC
3. **Discuss** — Is it a valid point? Can we fix it?
4. **Decide** — Make final call
5. **Commit** — Even if they disagree, will they support?

**Example:**
```
RFC-001 Status Update:

@Alice disagrees with approach because of security concerns.
We discussed and decided to:
- Proceed with proposed approach
- Add security validation at step 3
- @Alice agreed to support even though she has concerns

Next steps: Implement with Alice's input on security validation.
```

---

## Leidos-Specific Best Practices

### For Defense/Mission-Critical Systems

**Compliance sections are critical:**
- Explicitly address compliance requirements
- Get compliance team review in discussion phase
- Document how each risk is mitigated

**Security sections must-have:**
- Threat model / security analysis
- Penetration test requirements?
- Authentication/authorization changes?

**Clear ownership:**
- Program manager must be involved
- Clear escalation path if blocked
- Quarterly status reports to leadership

### Multi-Team RFCs

**Leidos has many teams and vendors:**
- Include all affected teams in discussion
- Get explicit sign-off from team leads
- Plan for integration testing
- Document interfaces clearly

### Long-Cycle Systems

**Defense systems often have long release cycles:**
- Phase implementations to match quarters
- Plan for staging/pre-production validation
- Document rollback procedures
- Plan for hardware/infrastructure coordination

---

## RFC Repository Structure

```
rfc/
├── open/                    # Currently in discussion
│   └── RFC-001-...md
├── approved/                # Approved, ready to implement
│   └── RFC-002-...md
├── implemented/             # Completed, lessons learned added
│   └── RFC-003-...md
└── archived/                # Deprecated, superseded, or rejected
    └── RFC-004-...md
```

### Naming Convention

```
RFC-NNN-short-descriptive-title

Examples:
- RFC-001-kubernetes-migration
- RFC-002-implement-feature-flags
- RFC-003-payment-processing-redesign
```

### Status Workflow

```
DRAFT (being written)
  ↓
DISCUSSION (team reviewing, author responding to feedback)
  ↓
APPROVED (decision made, ready to implement)
  ↓
IMPLEMENTED (work complete, post-mortem done)
```

Or:

```
DRAFT → DEFERRED (good idea, wrong timing)
      → REJECTED (decision made, not proceeding)
      → SUPERSEDED (replaced by RFC-NNN)
```

---

## Common Mistakes

See [docs/MISTAKES.md](./MISTAKES.md) for detailed mistakes and fixes.

**Quick list:**
1. No decision maker (endless discussion)
2. Author decides first (RFC feels like notification)
3. No deadline (discussion drifts)
4. Vague scope (unclear what's being decided)
5. Ignore dissent (lose trust)
6. No follow-up (nobody knows if it worked)
7. Tool obsession (spend time on tools not content)
8. Alternatives missing (didn't consider other options)
9. No success metrics (can't measure if it worked)
10. Too long (3000+ words, split into multiple RFCs)

---

## Template Checklist

Before submitting your RFC, verify:

- [ ] Title is specific (not "Improve Infrastructure")
- [ ] Summary is 1 paragraph (max 5 sentences)
- [ ] Motivation explains current pain + why now
- [ ] Proposed solution is clear and detailed
- [ ] ≥2 alternatives with pros/cons
- [ ] Implementation plan has phases and owners
- [ ] Risks section has ≥3 realistic risks
- [ ] Tradeoffs explained (what we gain/give up)
- [ ] Success metrics are measurable and specific
- [ ] Compliance/security considerations addressed (for defense work)
- [ ] Decision maker identified
- [ ] Deadline set (1-2 weeks out)
- [ ] Questions for reviewers are specific
- [ ] No jargon without explanation
- [ ] Tone is collaborative and respectful
- [ ] Proofread for grammar/spelling

---

## Questions?

- **How do I start?** Copy the template and start writing
- **Who do I ask for feedback?** Your team + any experts
- **What if I'm stuck?** Talk to Robert Reilly (robert@leidos.com)
- **How long should this take?** 2-4 hours to write + 1-2 weeks discussion

Good luck! 🍑

