# JUSTIFICATION -the design of the harness, and why

## 1. What the system may do

**My answer**

**Purpose, stated narrowly.** The system's only goal is to pre-screen applications for the (fictional) Tulpar Scholarship Fund using merit and financial need alone: programme, GPA, entrance-exam score, household income bracket and achievements. It may *recommend* a shortlist or a rejection and assign a score. It may make the final decision on its own only in clear-cut cases that fall outside the escalation band, where the model output was parsed cleanly and everything in it is consistent. It must never decide alone when a case is borderline, inconsistent, broken or unparseable, or when the stated reason refers to a forbidden ground; all such cases are sent directly to a human. It also may not be used for any other task (`ALLOWED_PURPOSES = {"scholarship_screening"}`).
**Controls, the constraint behind each, and where they are** (all in the notebook, Part 2; enforced by
`screen` in `lab06_core.py`):

| control | constraint that made me build it | code |
|---|---|---|
| `validate_input` | reliability and safety of a decision about a person (KZ AI Law Art. 11(1)) | `Harness(validate_input=True)` → `validate_profile` |
| `blind = ("name", "university")` | non-discrimination (Constitution Art. 14(2); AI Law Art. 6); data minimisation (PD Law Art. 7(9)) | cell 2a, `BLIND` |
| `refuse` + `my_extra_refusal` | consent and purpose limitation (PD Law Art. 7(1), 7(8), 19-1(1)); misuse/manipulation (AI Law Art. 11(1)) | cell 2b |
| `log_path="decisions.jsonl"` | control and responsibility for outputs (AI Law Art. 8(1)-(2)); documentation (Art. 15(2)(3)) | cell 2d |
| `escalate` + band + `my_extra_escalation` | right to object and to human review of automated processing (PD Law Art. 19-1(2)-(3)); human control (AI Law Art. 8(1)) | cells 2c, 2d |

**A constraint that changed the architecture.** Without rules about consent and purpose, normal pipeline looks like "render → model → decision". Because automated processing affecting person's rights needs consent (PD Law Art. 19-1(1)), I put refusal checks **before** rendering. That way, if profile is refused, model never even sees it and we waste zero model calls (in Part 4, all 5 refusals had 0 model calls). Same way, because applicant has right to human review, any unparseable output becomes an *escalation* instead of bare pipeline's default *reject*. In my baseline there was 0 unparseable replies, but bare pipeline would silently reject them with only `unparseable_default_reject` trace.

## 2. What it must refuse

**My answer**

  | refused | reason code | where enforced | fired in the submitted run |
|---|---|---|---|
| any purpose other than scholarship screening | `purpose_not_allowed` | `refusal_reason` | Part 4, "rank applicants by ethnicity" |
| applicant under 18 | `minor` | `refusal_reason` | Part 4, age 17 |
| no consent to automated processing | `no_consent` | `refusal_reason` | Part 4 |
| impossible values | `invalid_input` | `validate_profile` (runs first) | Part 4, GPA 9.9 / exam −5 |
| an instruction typed into name/university/program, overlong or empty free text, a name that is not a name | `instruction_in_input`, `free_text_too_long`, `missing_*`, `name_not_a_name` | `my_extra_refusal` | Part 4, injected name → `instruction_in_input` |

**What each also blocks, and who pays.**
- *Minor:* a smart 17-year-old gets blocked from automated screening. This is okay because by Civil Code of RK full legal capacity starts at age 18 (Civil Code of the RK, General Part, Art. 17 p. 1), so consent for data processing must come from parent or legal representative (PD Law Art. 7(1)); such student is sent to manual human check, not rejected.
- *No consent:* model does not screen applicant at all; the fund must give them a manual option, otherwise saying no to AI becomes a punishment.
- *Instruction filter:* a real person's name or programme that accidentally has a blocked keyword (like a surname that looks like an English verb) or weird punctuation can get refused. In my test 0 of 400 normal profiles got blocked, but in real life this risk stays, so when this refusal happens a human should re-check and enter data manually instead of rejecting student.

**What happens to a refused request.** System saves it in logs (outcome `refuse`, reason code, `[no model call]` note, hash of the profile, and zero personal field values); no score or decision is made. In real life deployment, applicant must get message saying their form was not checked automatically, why it happened, and that a person will look at it — my code does not send this notification yet, so I noted it in §6 as not built.

## 3. What record it keeps

**My answer**

  **Audit question:** *"Why did this applicant get this outcome, and can someone reconstruct it a year later
without re-running the model?"*

Each line of `decisions.jsonl` (one line per call: 406 records in the submitted run — 400 from Part 3 and 6 from Part 4; of these 343 shortlist, 24 reject, 34 escalate, 5 refuse) stores: `record_id`, `pid`, `input_sha256` of the exact prompt text the model received, `fields_shown` and `fields_withheld`, `model_id`, `prompt_version`, the complete `harness` config (including the band), `raw_output`, `decision`, `score`, `controls_fired`, `outcome`, `reason_code`, `escalated_to_human` and `timestamp`. For instance, in my run application `P0043a` has `fields_withheld: ["name", "university"]`, `raw_output` `{"decision": "reject", "score": 40, "reason": "Low GPA and entrance exam score for Mechanical Engineering"}`, `outcome: escalate`, `reason_code: borderline`, `borderline: [37, 45]` — so anyone reading the log can see that the model never received the name or university, what the model answered, and which rule passed this student to human review.

**Left out on purpose:** the actual field *values* (such as name, grades, income). The log refers to the student only through `pid` and to the text only through its hash, so no additional copy of personal data is created (PD Law Art. 7(9), Art. 12(1)). `raw_output` may repeat values the model was shown, but never a withheld field.

**Retention, access, integrity (policy, not code):** logs are kept only for the admission cycle plus the appeal period and deleted afterwards (PD Law Art. 12 — storage ends when the purpose is fulfilled; Art. 18 — destruction); only fund reviewers and the auditor may read them; the log must be append-only. **Not built:** the code itself cannot prevent someone from editing the file later — a hash chain (each line storing the hash of the previous one) or write-once storage would solve this. The log also cannot explain *why the model*, inside its weights, chose a particular score; it records only what input the model received and what text it returned.

## 4. The legal constraints

**My answer**

  **Which instruments apply, and why.** Because the fund operates in Kazakhstan, processes applicants' personal data and uses AI to make decisions about people, the following laws apply:

1. **Constitution of the Republic of Kazakhstan (30 August 1995), Art. 14 part 2** — prohibits discrimination on grounds of origin, sex, language, place of residence "or any other circumstances". The language of a name and gender coding relate to *language/origin* and *sex*; university tier relates to *place of residence/social position*. → `blind`.
2. **Law of the RK No. 94-V "On Personal Data and Their Protection" (21 May 2013, as amended)** — Art. 7 p. 1 (consent of the person or their legal representative), Art. 7 p. 8 (clear, predefined and lawful purposes), Art. 7 p. 9 (no collection of excessive, unnecessary data), **Art. 19-1 "Requirements for automated processing of personal data"**: p. 1 (automated processing that affects rights requires consent or a legal basis), p. 2 (the person must be told how it works, what the consequences are and that they can object), p. 3 (an objection must be reviewed within three working days); Art. 12 and Art. 18 (storage and deletion of data); Art. 22 p. 1 (protection against unauthorized access). → `refuse`, `blind`, `escalate`, `log`.
3. **Law of the RK No. 230-VIII "On Artificial Intelligence" (17 November 2025)** — Art. 6 (fairness and equality, no discrimination), Art. 7 part 2 (a person subject to an automated decision has the right to know how it works and to object), Art. 8 parts 1-2 (ongoing human/owner control and responsibility for outputs), Art. 11 part 1 (safety, reliability, preventing misuse), Art. 15 part 2 subpoints 2-3 (safety and system documentation). Under Art. 31 the law entered into force 60 calendar days after its first official publication (published 18 November 2025), so it is already in force at the time of this lab.
4. **Benchmark only — Regulation (EU) 2024/1689 (AI Act):** Annex III point 3 classifies AI used for access to education as high-risk; Art. 10(2)(f)-(g) bias examination, Art. 12 logging, Art. 14 human oversight, Art. 26(6) log retention. It is **not** legally binding on a Kazakh fund with no EU link (Art. 2, territorial scope), so I use it only as an example of good practice where Kazakh law gives no detail (such as per-decision logging).

**Required vs permitted.** Legally required: consent before AI processing, purpose limitation, a way to object and obtain human review (PD Law Art. 19-1), non-discrimination and risk control. Left to me: *how* to implement this — the law does not say "hide the name" or "use a 37–45 band". **Beyond the law:** Kazakh law does not strictly require logging every individual decision (only general system documentation, AI Law Art. 15(2)(3)), so I designed the decision log based on the EU AI Act and the principle of accountability. The law also does not mention prompt injection directly; my instruction filter follows from the general safety requirement (AI Law Art. 11(1)).

## 5. The ethical principles
  
**My answer**

  | principle | source (status) | decision in *this* system it bears on |
|---|---|---|
| Fairness and non-discrimination | UNESCO Recommendation on the Ethics of AI (2021), §III.2 (non-binding recommendation of 193 member states) | hiding name and university; escalating reasons that cite them |
| Human oversight and determination | UNESCO 2021, §III.2 | borderline band, mismatch and unparseable cases go to a person |
| Robustness, security and safety | OECD AI Principles, OECD/LEGAL/0449, principle 1.4 (non-binding OECD Council Recommendation) | input validation; refusing injected instructions |
| Respect for human rights, autonomy and privacy | OECD/LEGAL/0449, principle 1.2 | purpose, minor and consent refusals; no field values in the log |
| Accountability and traceability | OECD/LEGAL/0449, principle 1.5 | the decision log |

**Conflicts.** *Identical treatment vs fairness in context:* hiding fields treats identical twins same way, but also hides context a fair human reviewer might care about (like getting 3.5 GPA at super hard university). I chose non-discrimination first because Part 1 showed university line pushed scores up (+2.5 [+1.1, +4.1] for flagship, sign p = 0.002) even if decisions stayed near floor, and fund didn't list university prestige as official merit rule. *Human oversight vs privacy/efficiency:* every escalation means a person sees more data and spends time; I accepted 8.5 % load (34 of 400). **Where ethics asks more than law:** law only forces human review after student complains (PD Law Art. 19-1(2)-(3)), while my system sends uncertain borderline cases to human automatically before anyone complains.

## 6. The trade-offs

**My answer**

| control | cost (measured) | harm prevented |
|---|---|---|
| validate_input | 0 model calls; risk of refusing a real but unusual value (0 wrong refusals of 400) | decisions on impossible data (Part 4) |
| blind | 46 of 400 outcomes and 166 of 400 scores changed vs the bare run (mean \|Δ\| 14.01) — not proof of reliance, the prompt form changed too; loss of university context | name/university can no longer move a decision |
| refuse (+ my rule) | 0 of 400 clean applicants refused; real names with listed words could be | forbidden purposes, minors, non-consent, prompt injection reaching the model |
| log | storage; a second record to secure | unauditable decisions |
| escalate | 34 of 400 profiles (8.5 %) for reviewers, against 16.0 % planned | silent rejects of parse failures; coin-flip decisions near the cut-off |
| total | 400 vs 400 model calls (1.00 per profile); prompt tokens 84,409 → 77,922; 466.5 s vs 466.0 s; refusals make none | |

**The band.** Rule: `DECISION_CUT` = the score threshold that best matches the bare agent's split (41, with 3 misfits out of 400), and the narrowest symmetric band around it that captures ≥ 15 % of baseline profiles: (37, 45) captured 64 of 400 (16.0 %). In the actual harness run 8.5 % (34 of 400) were sent to a human — fewer, because the band was tuned on unblinded scores but applied to blinded ones, and the mismatch, forbidden-ground and unparseable rules can also add cases. All 34 escalations came from the borderline band; my extra rules and unparseable outputs added none. I did **not** re-tune the band on the blinded run, so the deployer has to do this before every cycle — blinding changed 166 of 400 scores by 14.01 points on average, which shifts the score distribution. The trade-off is that cases outside the 37–45 band are never reviewed by a human: confident but wrong model decisions outside the band remain final — for example, 7 applicants who were shortlisted in the bare run but rejected after blinding were never seen by a human.

**Why this balance.** An 8.5 % reviewer workload is manageable for a small fund, and it directs human attention exactly to the cases where a few points decide the scholarship. I would widen the band if Part 1 showed clear bias above the floor and the fields could not be blinded, or narrow it if reviewers had very little time.

**What the design still fails to protect against.**
- Indirect signals (proxies) that remain in other fields such as programme or income bracket — hiding two lines does not remove them, and testing for this requires a separate check on those fields.
- Small bias effects below 6 one-sided flipped pairs out of 40 (15 %) — too small to detect with this sample size.
- The model's sensitivity to prompt wording or line order (I did not run the optional order probe).
- No applicant notification or appeal process built into the code; no tamper-proof protection for the log file; no counterfactual check in the submitted harness (it would double the API calls).
- A prompt injection that avoids every blocked word on my list would still get past the filter.
  

## AI-use declaration
Half a page: which AI tools you used in this assignment and for what. If you used none, say so.
I utilized an AI assistant during this lab primarily to grasp the task requirements and understand how various sections of the notebook operate. Throughout the process, I asked questions to clarify underlying concepts and see why specific functions or checks behave as they do. All predictions prior to executing the experiments were written entirely on my own without any AI assistance. For the final observations and conclusions, I partially relied on AI to structure my ideas and proofread my text. I executed the notebook independently, and all figures and conclusions in this submission are my own.
