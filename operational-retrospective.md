# Operational Retrospective

This document is not about the platform architecture. It is about what building and operating two versions of this platform taught me, and how that shaped the way I approach engineering work.

---

## Two Different Intents

V1 and V2 were not the same project done twice. They had different goals from the start.

V1 was a learning platform. The core platform technologies — Proxmox, ZFS, Kubernetes, BGP, pfSense — were new to me when the project started. Not unfamiliar. Unknown. I had no prior exposure to most of what V1 required, and the project was deliberately chosen because of that gap. The intent was to learn these systems by building with them, under constraints close enough to production to make the learning meaningful. Build it to a standard — HIPAA-level rigor, production-worthy where possible — but understand that the primary output was knowledge, not a production platform.

V2 was a production platform. Built intentionally, from the start, to run real workloads. The knowledge V1 produced became the foundation V2 was built on. Every good decision from V1 carried forward. Every gap V1 exposed got addressed in the design. The documentation standard, the operational discipline, the architectural choices — all of it reflects what V1 taught and V2 applied.

That distinction matters. V1 was not a failed attempt at V2. It was the prerequisite for it.

---

## Bad Documentation Is Worse Than No Documentation

This is the most operationally significant lesson from V1, and it applies well beyond this platform.

When you have no documentation, you know you are operating without a map. You proceed carefully, verify each step, and treat the unknown as unknown. When you have documentation that is incomplete or ambiguous, you assume it is correct. You follow it with confidence. When it leads you wrong — mid-recovery, with a system that is not coming back up — the cost of that false confidence is higher than if you had started with nothing.

V1's documentation served its purpose for a learning platform. The gaps became visible when the platform was stressed in ways a learning project does not anticipate — real recovery scenarios where the guides needed to be followed by someone under pressure, not by someone who already knew the answer. That experience established the standard V2 was held to.

---

## V2: Documentation as a Deliverable

The V2 bootstrap guides were written to a different standard from the beginning. Every guide has an explicit sequence. Commands are written in full. Assumptions are stated rather than implied. When a step requires context to understand why — not just what — that context is included.

The standard was enforced by use. Each time the platform was rebuilt from scratch, ambiguities surfaced and were corrected before the next rebuild. The guides were not written once and filed — they were iterated against real recovery runs. The bar was not "comprehensive enough." It was: followable and trustworthy under actual recovery conditions, by someone who did not write them.

That bar was met. The platform has been rebuilt from scratch multiple times using these guides.

---

## Verification as a Standard

Something is not done because it was implemented. It is done when it has been tested under conditions close enough to the real failure scenario that the result is trustworthy. A DR plan that has never been executed is a theory. A backup that has never been restored is an assumption. A runbook that has never been followed under real pressure is a draft.

This discipline comes from working in domains where the gap between "should work" and "does work" has consequences that cannot be undone — where complacency is not a vague caution but a specific thing that causes specific failures. In platform operations the consequences are usually recoverable. But the habit — not treating something as done until it has been tested, not trusting documentation until it has been followed, not accepting "it worked last time" as a substitute for checking — belongs in any domain where systems matter.

---

## What the Progression Demonstrates

Going from no prior knowledge of any of these systems to a production platform with operational procedures that hold up under real recovery pressure is the output of this work. V1 is where that knowledge was built. V2 is where it was applied.

A platform that cannot be rebuilt reliably is not a production platform — it is a system with an undocumented single point of failure. A platform whose operational procedures exist only in the operator's memory has the same problem. The goal was not just to build something that runs, but something that can be recovered by someone following documented procedures, without relying on knowledge held by a single person.

That is a different and harder goal. It is also the correct goal for any system other people depend on.
