# Wearable Alert Escalation Protocol
### A demonstration of clinical judgement for wearable companies

**Ivan Cris Solis, MD, RN** — GP (5 years), emergency and university clinic physician in the Philippines (2 years), now a nurse in a nursing care home in Finland. Endurance runner and cyclist.

> This document demonstrates how I think about what should happen *after* a wearable detects something. It is not guidance for patient care, makes no diagnostic or treatment claims, and does not describe any company's actual product behaviour.

---

## The problem in one line

Detection is not care. Wearables can now flag more signals than any care team — or user — can safely act on. The product question is disposition: **check, human review, or deliberately no action** — and who owns the follow-up if the user does nothing.

Two recent developments make this concrete:

- **Research is moving wearables toward real disease.** In December 2026 Oura was selected as the primary wearable for ARPA-H's ADVOCATE programme; its CONDUIT-HF project with Wake Forest University School of Medicine will run an IRB-approved observational study of up to 400 people with heart failure over 12 months, studying whether ring signals are associated with fluid build-up (congestion). This is research, not a care product: Oura states its products are not medical devices and are not intended to diagnose or treat heart failure. If signals like these ever reach users or clinicians, escalation design becomes a safety feature, not a notification setting.
- **The data underneath is patchier than the graph suggests.** A University of British Columbia validation study (Guo et al., *JMIR Biomedical Engineering*, 20 November 2026) tested four consumer wearables against lab ECG in 62 healthy young volunteers during stress tasks. Oura Ring 4's HRV (RMSSD) was the most accurate of the devices reporting HRV (mean absolute error 7.17 ms) — yet on average **26.1% of its daytime HRV readings were missing** (10% for heart rate), with individual missingness from 4.8% to 100%, even with participants seated and asked to keep the ring hand still. Missingness was driven by motion rejection and calculation windows. Limits: young, healthy, mostly female, mostly lighter skin; a lab, not daily life; a special unguided-session mode, not background monitoring; the Daytime Stress score itself was not tested. The lesson generalises anyway: **absence of a reading is a data-quality state, never evidence of deterioration — and never evidence of calm.**

## Design principles (from ER, GP and nursing-home practice)

1. **Triage before technology.** In the ER, the first decision is never "what is the diagnosis?" — it is "what can wait, what cannot, and what information would change that?" Alert design should start from the same three buckets.
2. **Symptoms outrank signals.** A user who feels well with an odd reading and a user who feels breathless with a normal reading are not the same risk. Every escalation path asks about symptoms before it acts on numbers.
3. **An alert budget is a safety parameter.** In a nursing home, a feature generating 30 low-value alerts per shift gets switched off, however accurate the sensor. False-positive cost — anxiety, support tickets, clinician time, alert fatigue — belongs in the spec next to sensitivity.
4. **Silence is a designed state.** "No action" must be an explicit, logged decision with a re-check condition, not the absence of a notification.
5. **Ownership is named.** Every tier states who owns follow-up (user, device company, medical group, care team) and what happens on non-response. An alert nobody owns is a liability with a push notification.

## Gate 0 — Validity before disposition

No signal enters Tier 0, 1 or 2 until it passes a validity gate. Escalation
design cannot compensate for defective measurement, and persistence,
longitudinal trends or multi-signal agreement must not launder unreliable
measurements into confidence — correlated errors stay correlated.

A signal is admissible for a given use only when the product can state, in
the interface and not the fine print:

1. **Individual-level error bounds** for that signal in that population and
   context — not group correlation or mean bias alone. Near-zero average
   error can hide large errors in the person in front of you.
2. **Coverage and signal quality** attached to every trend: how many of the
   last N nights/days were usable, and what was rejected and why.
3. **Known artifact states** named and handled: motion, cold hands and
   vasoconstriction, poor fit, tattoos, oedema, tremor, hand position.
   Incorrect data presented as valid is more dangerous than missing data,
   because neither user, AI nor clinician can see the error.
4. **A maximum action ceiling per signal.** Example: consumer PPG trends may
   earn at most a Tier 1 prompt to check. Diagnosis, reassurance and any
   treatment change require independent verification — symptom assessment,
   repeat measurement, a validated cuff, pulse oximeter, ECG, examination or
   labs, as appropriate.
5. **Fail-closed behaviour.** Below a pre-set coverage or quality floor, the
   product shows "insufficient basis" instead of a score, and says what to
   watch instead. Silence about uncertainty is a false claim.
6. **Auditability.** Raw inputs, rejected readings, model version and the
   exact copy shown to the user are retained, so a later reviewer can
   reconstruct what the clinician actually saw.

7. **Inconclusive readings get a disposition, not a deletion.** Accuracy
   claims must keep inconclusives in the denominator. Worked example
   (added 22 Dec 2026): in a 296-person prospective study, Apple Watch AF
   sensitivity was 96.1% on classifiable ECGs but 78.1% when inconclusive
   readings counted as wrong (specificity 97.9% → 81%); PulseAI's AI
   analysis produced 92% fewer inconclusives, sensitivity/specificity up
   to 98.4%/96.1% on the same counting rule (2 Minute Medicine summary,
   9 Dec 2026, of a Heart Rhythm study; teaching-hospital cardiac
   population, classification evidence only, no outcome data). Product
   rule: one inconclusive earns a Tier 1 prompt to re-measure with
   failure guidance; repeated inconclusives in a symptomatic or high-risk
   user earn Tier 2 human review, because inability to classify is itself
   a finding. Never escalate on missing data alone; never silently
   discard it. Report inconclusive rate overall and by subgroup (age,
   tremor, skin tone, rhythm type), plus the exact user-facing copy shown
   when classification fails.

Gate 0 decides whether a signal may speak at all. Tiers 0–2 decide what
happens next, who owns it, and when the product stays silent. Detection is
not care; neither is disposition built on unvalidated measurement, and
neither is a denominator that excludes the readings the product could not
classify.

## The protocol: three tiers

### Tier 0 — No action (log and watch)
**When:** single-signal deviation within plausible noise; poor signal quality; missing/weak readings; deviation fully explained by context (hard training, alcohol, travel, night shift, newborn at home).
**Product behaviour:** no user-facing alert. Log the event with signal-quality and context flags. Set a silent re-check: if the pattern repeats across N nights/days or a second signal joins, promote to Tier 1.
**Copy principle:** say nothing alarming; if the user opens the app, show honest uncertainty — "Not enough good-quality data last night to judge recovery" — rather than a false-precision score.
**Why:** most deviations are noise or life. Alerting here trains users to ignore the product, and in care settings burns the alert budget.

### Tier 1 — Prompt to check (user-led verification)
**When:** persistent or multi-signal deviation with good signal quality (e.g. resting heart rate + temperature + HRV moving together over several nights), no red-flag symptoms reported.
**Product behaviour:** a calm, specific prompt — what changed, over what period, what it commonly means, and a 3–5 question symptom/context check. Branches:
- *Feels well, context explains it* → self-care guidance, defined re-check window, explicit safety-net ("if X happens, seek care").
- *Symptoms present or unexplained* → promote to Tier 2 with the answers packaged.
- *No response* → one reminder, then log as unowned-by-user and apply the pre-agreed default (never silent escalation to emergency services on a wellness signal alone).
**Copy principle:** "Your resting heart rate has been higher than your usual range for three nights, and your temperature trend is up. This often happens with a developing infection, hard training, or poor sleep. How do you feel today?" — observation, common causes, question. No diagnosis, no score-shaming.

### Tier 2 — Human review (clinician or care-team owned)
**When:** red-flag symptoms in the check (e.g. chest pain, severe breathlessness, fainting — these route to urgent care immediately, ahead of any wearable logic); repeated Tier 1 without resolution; deviation pattern matching a validated risk signature in a monitored population (the CONDUIT-HF research question — *if and when* such signatures are validated); vulnerable user (frailty, known cardiac disease) where the threshold for human eyes is lower.
**Product behaviour:** package for the human — trend graph with signal-quality overlay, symptom answers, context, medication-relevant history the user has consented to share — and state the expected response time. The human decides; the wearable does not.
**Why:** this is where GP judgement lives: most presentations need reassurance and safety-netting, some need examination or tests, few need urgency. A protocol that sends everything to Tier 2 collapses the service; one that sends nothing there is a wellness toy pretending to be care.

## Missing and weak data: explicit safeguards

- **Never escalate on missingness alone.** A gap means the device declined to guess — good behaviour. Treat prolonged gaps as a wear/fit/engagement prompt ("check ring fit, charge, cold hands"), not a health alert.
- **Show coverage with every trend.** "Based on 4 of the last 7 nights" next to any readiness or deviation claim. The November findings (26.1% average missing daytime HRV in a seated lab) imply real-world coverage will often be worse; design for it.
- **Stratify missingness in validation.** Report data completeness by subgroup (age, skin tone, oedema, tremor, occupation, climate) alongside accuracy. A signal that is accurate when present but absent in the people who need it most is an equity failure, not a footnote.
- **Degrade gracefully.** When coverage falls below a pre-set floor, replace scores with "insufficient basis — here is what to watch instead." Knowing when to shut up is a clinical feature.

## What I would validate before shipping any tier

- Alert rate per 100 users per month, by tier, and positive predictive value at real-world prevalence — not only correlation with a reference device.
- Time-to-appropriate-care and avoided unnecessary visits, plus user anxiety, as outcomes.
- Subgroup performance and missing-data rates, pre-registered acceptance criteria.
- Non-response behaviour: what fraction of Tier 1 prompts are ignored, and does the default path stay safe?
- Claims boundary: which tier language is wellness, which becomes a medical-device claim (EU MDR / FDA), and what evidence each claim needs.

## Why this judgement, from my background

Emergency medicine taught disposition under uncertainty. General practice taught that reassurance with a safety net is often the correct intervention — and when it is not. Nursing-home nursing taught workflow truth: an alert is only as good as the tired human who must act on it at 3 a.m. Endurance sport taught context: the same HRV drop means different things after a marathon, during a virus, and in a masters athlete with palpitations. Wearable companies are strong on sensors and algorithms; the scarce layer is exactly this — **whether a signal is valid enough to speak at all, what happens after the alert, who owns it, and when the product should stay silent.**

---

### Sources and limits
- Oura / ARPA-H ADVOCATE and CONDUIT-HF announcement, 9 December 2026 (Business Wire; Oura resources page; MedTech Dive). Observational research, up to 400 heart-failure patients, 12 months, Wake Forest University School of Medicine. Not a care product; no diagnostic or treatment claim.
- Guo et al., University of British Columbia, *JMIR Biomedical Engineering*, 20 November 2026, as reported 26 November 2026 (Gadgets & Wearables; iDevice). 62 healthy young volunteers, lab stress tasks, unguided-session mode; Oura Ring 4 HRV mean absolute error 7.17 ms, 26.1% of daytime HRV readings missing on average. Daytime Stress score not tested; results may not generalise to older, unwell, or more diverse populations, or to free-living conditions.
- Apple Watch atrial fibrillation classification study (296 participants, prospective, teaching-hospital cardiac population), as summarised by 2 Minute Medicine, 9 December 2026 (https://www.2minutemedicine.com/smartwatch-ecg-readings-for-atrial-fibrillation/): sensitivity 96.1% on classifiable ECGs, 78.1% when inconclusive readings counted as wrong (specificity 97.9% to 81%); PulseAI analysis produced 92% fewer inconclusives, sensitivity/specificity up to 98.4%/96.1% on the same counting rule. Classification evidence only; no outcome data.
- Clinical experience as stated by the author; no patient cases, employer detail, or endorsements are included.
