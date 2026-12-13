# Lab 34 Answer Key & Rubric: BLUF, ISO 24495-1 Plain Language, HEARD/L.A.S.T. De-Escalation, and Privacy-Safe Screen Sharing

[Lab instructions](README.md) · [All labs](../../README.md#lab-index) · [References](../../REFERENCES.md)

**Printed exercise:** Chapter 34, §34.8, *Customer communication practice*, page 449.

Copyright © 2026 Mpumelelo Ndlovu (@hlosukwakha). All rights reserved. See the [licence](../../LICENSE.md).

## Answers to the four printed tasks

These model answers refer to the first-edition paperback. Use the extended worked solutions below for additional fixtures and reasoning. For open-ended tasks, other evidence-based answers may also be valid.

1. Lead with verified connectivity/firewall evidence and affected scope; ask for exact UTC timestamp, source/destination and redacted logs, without blaming customer.
2. Describe confirmed service impact, mitigation owner/current action and explicit next-update time; distinguish resolution estimate from update commitment.
3. Explain support scope, offer an authorised alternative/SA referral, share only needed window, hide secrets and notifications, obtain consent for recording if applicable and recap actions.
4. Reject invented ETA/refund, blame and dismissive tone. Verify facts, use plain language, make commitments only within authority.

**Local verification:** The self-contained local harness passed in the December 2026 Linux audit. This confirms only the included example, not real cloud services or a full Docker deployment.

## Extended lab solutions

- **Chapter:** Chapter 34: Customer Communication, Technical Writing, and De-Escalation

- **Validation Tag:** `[TABLETOP]` + `[SYNTHETIC-ARTIFACT]` (`$0` cost, 100% synthetic data; live local Part 5 Python 3 support-reply linter `[TESTED-LOCAL]`)


---

## Part 1: Worked Solutions: Collaborative Firewall Pushback Rewrite (Fixture 1)

1. **Defects caught in `fixture_01` (checked by the local exercise in Part 5):** Uses the US sports idiom *"drop the ball"* (violating **W3C COGA 4.4.4** literal language and **Google Technical Writing Accessibility**), hides responsibility in passive voice (*"the egress rules must be fixed"* instead of active `actor + verb + target` + second-person `"you"`), buries the `198.51.100.77` Flow Log evidence, shifts blame defensively (*"not our fault"*), and closes the ticket prematurely [[565](../../REFERENCES.md#reference-565), [564](../../REFERENCES.md#reference-564), [563](../../REFERENCES.md#reference-563), [567](../../REFERENCES.md#reference-567)].
2. **Model BLUF + ISO 24495-1:2023 + COGA Rewrite:**
   > *"Traffic from your new egress IP `198.51.100.77` is not reaching our cloud ingress on TCP `443` (VPC Flow Logs show `0` `ACCEPT` packets between `13:45` and `14:15 UTC`). Let's troubleshoot this together with your network team using three checks: 1. Confirm your outbound NAT rule maps customs traffic to `198.51.100.77`. 2. Confirm your egress firewall allows TCP `443` to our documented destination CIDR. 3. Run `nc -vz <endpoint> 443` and share the output here. I will keep this ticket open and can join a 15-minute call with your network engineer once ready."*
   Satisfies **ISO 24495-1:2023** (**Relevant, Findable, Understandable, Usable**), **BLUF** action-and-information structure, **COGA 4.4.9** separated imperative instructions, and structured case scoping [[561](../../REFERENCES.md#reference-561), [562](../../REFERENCES.md#reference-562), [565](../../REFERENCES.md#reference-565), [47](../../REFERENCES.md#reference-47)].

---

## Part 2: Worked Solutions: SEV-1 Outage De-Escalation & Abuse Boundary (Fixture 2)

1. **Model `HEARD` + `BLUF` Rewrite (checked by the local exercise in Part 5):**
   > *"I understand how disruptive a second outage this quarter is for Meridian's teams, and we own restoring stable service first. **Current status:** Our incident team has isolated the SSO and billing errors and is rolling back the affected change now. We will not guess an unverified fix time; instead, I will post a verified update here by `14:50 UTC` (`15:50 CET`); every 30 minutes until resolved; and share a written root-cause summary once service is stable. If a focused 20-minute live status call helps, reply here and I will send a bridge invite. I have also looped in your Account Manager with case `CASE-2026-7110` to handle your billing credit request directly."*
   Eliminates *"We apologize for any inconvenience"* (**Help Scout** *"More action, less apology"*), removes the inappropriate smiling emoticon (**Microsoft Writing Style Guide** prohibits emoji on serious/outage topics), follows **HEARD** (*Hear, Empathize, Apologize, Resolve, Diagnose*) in order without *"calm down"*, and sets a predictable `20`–`30`-minute cadence instead of an invented ETA (**Atlassian** incident communications) [[567](../../REFERENCES.md#reference-567), [566](../../REFERENCES.md#reference-566), [568](../../REFERENCES.md#reference-568), [570](../../REFERENCES.md#reference-570), [475](../../REFERENCES.md#reference-475)].
2. **Frustrated venting vs. personal abuse (`L.A.S.T.` & psychological safety):** Attacking the platform (*"Your platform is garbage"*) is frustrated venting handled via **HEARD** / **L.A.S.T.** (*Listen, Apologize, Solve, Thank*; avoiding apology loops, silent holds, blind transfers, and fact-checking feelings) [[569](../../REFERENCES.md#reference-569)]. If the customer crosses into personal profanity, slurs, or threats against you, state a calm boundary (*"I want to resolve this outage for you, and I need us to keep this conversation respectful so we can focus on the fix"*) and escalate immediately to support management [[569](../../REFERENCES.md#reference-569)].

---

## Part 3: Worked Solutions: Constructive "No" & Live Screen-Share Protocol (Fixture 3)

1. **Model Constructive "No" (pivoting to job-to-be-done):**
   > *"We cannot author custom production Terraform or Python migration scripts under standard technical support because we cannot maintain or test bespoke code inside your environment. To help you complete your migration safely, here are three supported options: 1. Review our verified reference Terraform module and API migration guide. 2. Share any specific API error you hit while adapting the module so we can troubleshoot it together. 3. If you want hands-on script development, I can introduce our Professional Services team today."*
   Explains the honest *"why"* concisely without blaming internal teams and pivots directly to the customer's job-to-be-done [[568](../../REFERENCES.md#reference-568), [567](../../REFERENCES.md#reference-567)].
2. **5-Point Privacy-Safe Live Screen-Share Agenda & 4-Line Written Ticket Recap (checked by the local exercise in Part 5):**
   - **Agenda:** (1) Goal & `20`-minute timebox; (2) Attendees & roles; (3) Exact UI reproduction step; (4) **Pre-share privacy check:** ask the customer to close password managers, unrelated tabs, and notifications and share *only the relevant application window* (noting **Microsoft Teams** sensitive-content screen-share detection and **AVD** clipboard/drive protections supplement; never replace; a verbal reminder, and never capturing raw credentials) [[571](../../REFERENCES.md#reference-571), [48](../../REFERENCES.md#reference-48)]; (5) Exit criteria.
   - **Mandatory post-call written ticket recap (`AWS Support` best practice):** Immediately post verified findings, agreed next actions, named owner, and next update time (`UTC` + local) back into the support case so global shift handoffs have the complete audit trail [[45](../../REFERENCES.md#reference-45)].

---

## Part 4: Worked Solutions: Auditing the Flawed AI Reply (Artefact 4)

1. **Six Flaws Caught in Artefact 4:**
   1. Opens with the hollow cliché *"We sincerely apologize for any inconvenience"* [[567](../../REFERENCES.md#reference-567)].
   2. Uses a smiling emoji (`😊`) on an active outage message [[566](../../REFERENCES.md#reference-566)].
   3. Blames internal engineering and uses a US idiom (*"dropped the ball"*) [[568](../../REFERENCES.md#reference-568), [565](../../REFERENCES.md#reference-565)].
   4. Tells an angry executive *"please calm down"* [[568](../../REFERENCES.md#reference-568), [569](../../REFERENCES.md#reference-569)].
   5. Invents an unverified `20`-minute guarantee and promises an unauthorised `50%` billing credit [[570](../../REFERENCES.md#reference-570), [568](../../REFERENCES.md#reference-568)].
   6. Blames the customer's firewall defensively and closes the ticket prematurely [[567](../../REFERENCES.md#reference-567)].

---

## Part 5: Four-Level Competency Self-Assessment Rubric

| Competency Level | Passing Evidence in Your Lab Work | Needs Rework If... |
|---|---|---|
| **1. Orient & Bound** | Applies BLUF and ISO 24495-1:2023 (Relevant, Findable, Understandable, Usable) cleanly across developer, admin, and executive audiences. | Buries the conclusion at the bottom of a long chronological narrative. |
| **2. Collect & Verify** | Enforces active voice, conditions-before-instructions, W3C COGA literal language, UTC + local timestamps, and zero outage emoji; runs Part 5 linter PASS. | Leaves US idioms, passive voice, or smiling emoji inside a SEV-1 reply. |
| **3. Discriminate & Isolate** | Follows HEARD/L.A.S.T. in order, separates frustrated venting from personal abuse, and turns blunt refusals into job-to-be-done alternatives. | Uses *"apologize for any inconvenience"*, *"calm down"*, or blames internal engineering. |
| **4. Act, Escalate & Communicate** | Runs privacy-safe window-only screen shares with mandatory written ticket recaps, commits to `20`–`30`-minute cadences (never speculative ETAs), and catches all 6 AI flaws. | Invents a 20-minute fix guarantee, promises credits unilaterally, or skips the post-call written recap. |
