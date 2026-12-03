# Chapter 15 — Security Engineering

**Plan authority.** `outline.md` §4.4, “Chapter 15 — Security Engineering.” **Word target:** 9,000.

**Guiding question.** How do we design software that resists realistic attacks?

**Provisional claim.** Security is a property of a system under a threat model. Authentication, authorization, secrets management, dependency hygiene, and secure defaults reduce risk more reliably than bolt-on tools.

**Coverage and framing.** Threat modeling with STRIDE; authentication and authorization; session management; secrets; OWASP risks; dependency and supply-chain security; vulnerability management; a threat model for a Python web service.

**Exclusions and companion boundary.** Cryptographic definitions and proofs are the companion’s Ch. 15. This chapter applies security engineering; it does not invent or certify cryptography.

**Companion anchor.** *The Shape of Computation*, Ch. 14, “Randomness and Probabilistic Computation,” and Ch. 15, “Foundations of Cryptography.”

**Languages and environment.** Python with a standard auth library; an OWASP example; no production secrets in the repository.

**Roadmap.** The chapter proceeds through six numbered sections: (1) Threat modeling; (2) Authentication and authorization; (3) Secrets and configuration; (4) Input and output; (5) Dependencies and supply chain; (6) The debate.

## Planning brief

**Stage 2 plan.** This brief holds the chapter’s module plan. Stage 3 replaces the placeholders with researched notes; Stage 4 turns them into prose and removes the brief.

### Opening

**Stage 2 plan.** A service that trusts an internal header and is exposed through a proxy. Ask where the trust boundary actually is.

### Feature box

**The code.** A threat model for a FastAPI endpoint, with controls mapped to threats. The box shows one control that does not address the stated threat.

### Worked example

**Stage 2 plan.** A threat model for a FastAPI service. The example maps assets, entry points, threats, and controls, and shows one control that does not address its stated threat.

### Action checklist

**Stage 2 plan.** The outline fixes five actions. Make each one testable in Stage 4.

1. List assets.
2. Draw boundaries.
3. Name adversaries.
4. Map threats.
5. Test one control.

### Visuals and tables

**Stage 2 plan.** `ch15-figure-01` (Figure 10): a threat-model boundary diagram for a web service. Table 1: a threat-model worksheet.

The registered figure is `ch15-figure-01` (Figure 10), “A threat-model boundary.” Its registered caption is “Figure 10. A threat-model boundary diagram for a web service.” Its registered alt text is “A system boundary with assets inside and threats and controls marked at entry points.” Repeat both in the figure block when the asset is produced in Stage 6.

### Required modules

**Stage 2 plan.** The full computing genre set from `outline.md` §9.3 plus the practical worked example and action checklist: title, opening, framing, roadmap, numbered sections, feature box, debate, implications, summary, exercises, answer key, further reading, closing note and bridge, notes. No omission.

### Backward connection

**Stage 2 plan.** Chapter 14 tuned performance; this chapter constrains it with security.

### Next-unit hand-off

**Stage 2 plan.** Chapter 16 asks what obligations accompany the data and decisions the system handles.

## 1. Threat modeling

**Stage 2 plan.** Assets, adversaries, trust boundaries, and STRIDE. A control without a threat is security theater.

## 2. Authentication and authorization

**Stage 2 plan.** Sessions, OAuth/OIDC, RBAC, and ABAC. Least privilege is a design principle, not a setting.

## 3. Secrets and configuration

**Stage 2 plan.** Vaults, rotation, environment variables, and the rule against secrets in git. The chapter includes a leaked-key incident.

## 4. Input and output

**Stage 2 plan.** Injection, XSS, SSRF, and deserialization. Validation and encoding are different defenses.

## 5. Dependencies and supply chain

**Stage 2 plan.** SBOMs, pinning, provenance, and vulnerability response. A dependency is code you did not write but still ship.

## 6. The debate

**Stage 2 plan.** Is security a feature or a property? Positions: user-visible control versus system-wide property. Lesson: start with the threat model.

### 6.1 What is settled

**Stage 2 plan.** State the shared ground the chapter has established before the disagreement. The question is: Is security a feature or a property?

### 6.2 What is open

**Stage 2 plan.** State the strongest version of each position. The positions are: User-visible control versus system-wide property.

### 6.3 The lesson

**Stage 2 plan.** State the lesson the chapter draws: Start with the threat model.

### 6.4 The map of positions

**Stage 2 plan.** Map each position to the evidence it explains and the evidence it cannot. The positions are: User-visible control versus system-wide property.

## Implications

**Stage 2 plan.** State what follows for practice, safety, or policy, supported by the chapter. Draft in Stage 4.

## Summary

**Stage 2 plan.** One bullet per major claim already argued; add no new evidence. Draft in Stage 4.

## Exercises

**Stage 2 plan.** The outline fixes four exercise types. Expand them into 10–20 graded exercises in Stage 4, covering implementation, debugging, analysis, and test design.

1. Threat model a feature.
2. Test authorization.
3. Scan dependencies.
4. Fix an injection.

**Answer key.** Selected solutions appear in Appendix B.

## Further reading

**Stage 2 plan.** The candidate works below are copied from the chapter outline. Select exact editions and annotate each entry in Stage 3.

- OWASP ASVS.
- Shostack.
- The NIST SSDF.
- Anderson.

## Closing note and bridge

**Stage 2 plan.** Close on what the chapter established, then bridge to the next unit: Chapter 16 asks what obligations accompany the data and decisions the system handles.

## Notes

**Stage 2 plan.** No citations yet. The combined note list, using the `ch15-` prefix, is completed in Stage 3.
