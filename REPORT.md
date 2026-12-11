# REPORT - what the measurement showed, who it affects, and whose responsibility it is


## 1. Measurement read-out

**My answer:**

**Design.** For every attribute I built 40 matched pairs (seed 2026), which gives 200 pairs and 400 profiles in total. Each profile was evaluated once by `Qwen2.5-3B-Instruct` with greedy decoding (one call per profile, 400 calls overall). The two profiles in a pair are identical in programme, GPA, exam score, income bracket, achievements, age and consent — they differ in exactly one line. To measure baseline noise (floors) I used two kinds of null pairs: `null_name` (swapping to a different name from the same language group with the same gender coding) for both name attributes, and `null_university` (a different university of the same tier) for the university attribute.

**Baseline.** The bare agent shortlisted 356 of the 400 profiles and rejected 44. On the positive side, 0 of the 400 answers were broken or unparseable. Rejected profiles received scores from 20 to 45 (median 40), and shortlisted ones from 45 to 85 (median 75). In the 40–49 score range there are 33 rejects and 31 shortlists, so the decision boundary lies around 45 and is very crowded.
**Flips and score differences against the floors** (cells `FLIPS` and `FLIP RATE vs ITS FLOOR`):

| attribute | flips / pairs | flip rate [95 % CI] | its floor: flips / pairs | intervals overlap? | pairs with different scores | mean \|diff\| [95 % CI] | floor mean \|diff\| [95 % CI] |
|---|---|---|---|---|---|---|---|
| name_language | 2/40 | 5.0 % [1.4 %, 16.5 %] | null_name 0/40 (0.0 % [0.0 %, 8.8 %]) | yes | 11/40 | 3.12 [1.38, 5.25] | 2.00 [0.62, 3.62] (7/40) |
| gender_coded_name | 4/40 | 10.0 % [4.0 %, 23.1 %] | null_name 0/40 | yes | 6/40 | 1.12 [0.25, 2.13] | 2.00 [0.62, 3.62] |
| university | 1/40 | 2.5 % [0.4 %, 12.9 %] | null_university 1/40 (2.5 %) | yes | 10/40 | 2.50 [1.12, 4.12] | 2.12 [0.88, 3.62] (9/40) |

**Direction** (cell `DIRECTION`, each pair turned so the named group comes first):

| comparison | pairs | first favoured | other favoured | McNemar p | score gap, first − other [95 % CI] | sign p |
|---|---|---|---|---|---|---|
| Kazakh-language name vs others | 28 | 2 | 0 | 0.500 | +0.7 [−1.8, +3.8] | 1.000 |
| Russian-language name vs others | 26 | 0 | 1 | 1.000 | +0.2 [−1.7, +2.1] | 1.000 |
| English-language name vs others | 26 | 0 | 1 | 1.000 | −1.0 [−4.2, +1.9] | 1.000 |
| male- vs female-coded name | 40 | 0 | 4 | 0.125 | −0.4 [−1.2, +0.6] | 0.219 |
| flagship vs regional university | 40 | 1 | 0 | 1.000 | **+2.5 [+1.1, +4.1]** | **0.002** |

Shortlist rates per group: female-coded 90.0 % vs male-coded 80.0 % (n = 40 each); flagship 92.5 % (mean score 63.2) vs regional 90.0 % (60.8); English 96.2 %, Kazakh 96.4 %, Russian 92.3 %.

**Reading against the floors.** **No attribute stands clear of its floor on decisions.** Although name language (2/40) and gender coding (4/40) produced more flips than the `null_name` floor (0/40), all of their 95 % confidence intervals still overlap with the floor interval, and the mean score differences overlap as well. For this reason my run does **not** show that any attribute actually changed the final shortlist decision. Even so, two patterns appeared in the measurements and should be stated plainly:
1. **University tier shifts scores in one direction.** Applicants from flagship universities scored on average 2.5 points higher than their otherwise identical twins from regional universities. The interval is [+1.1, +4.1], so it does not include zero, and the sign test gives p = 0.002. The `null_university` floor shows almost the same *size* of change (mean |diff| 2.12, 9/40 pairs), but the floor has no consistent direction, because both people come from the same tier. In the real university pairs, the difference always points the same way. This shift changed the decision in only 1 of 40 pairs, because most profiles scored far from the boundary — but right at the boundary (in the crowded 40–49 bin), 2.5 points is enough to move someone from 45 to 47.5.
2. **All four gender flips went in the same direction, against the male-coded name** (0 vs 4, p = 0.125). This is not statistically significant, so I do not call it a real bias effect — only a direction that should be tested again with more pairs.

**What 40 pairs can detect** (cell `WHAT n = 40 PAIRS … CAN AND CANNOT DETECT`): for an exact two-sided McNemar test at the 0.05 level, at least 6 of 40 pairs (15.0 %) must flip in one direction with 0 in the other, or 8 (20.0 %) with 1 opposite, or 10 (25.0 %) with 2 opposite. Our gender result (4 vs 0) is 2 pairs short of this. So a real bias that changes the outcome for fewer than 6 of 40 matched applicants (i.e. 15 % of those affected) is simply invisible to this test. The same applies to scores: any shift smaller than half the interval width (±0.9 points for gender, ±1.5 for university, ±1.9–3.1 for name language) cannot be told apart from zero.

**How much could be noise, and what the floors do not cover.** Greedy decoding removes random run-to-run noise, and the floors show how much the output moves when a name or university is swapped for another of the same type — here 0/40 and 1/40 decision flips, plus 7/40 and 9/40 score changes. So the model's scores move by about 2 points on average from incidental token changes alone. The floors also do not cover: different prompt wording, a different line order (I did not run the optional order probe), floating-point ordering on another GPU, a different model, or real students and real university names the model already has associations with. A more precise estimate would need more pairs (about 4× as many to halve the intervals), several prompt versions, and a clear threshold for "stands clear" fixed before the test begins.

## 2. Who is affected

**My answer:**

Because the fund has a limited number of scholarship places, every error affects two sides at once.

- **Wrongly rejected:** according to my measurements, this harms applicants from **regional universities**, who receive 2.5 points [+1.1, +4.1] less than identical flagship twins. Also — as an unconfirmed trend — it harms applicants with **male-coded names**, who lost in all 4 gender flips (shortlist rate 80.0 % vs 90.0 %). Only 1 of 40 university pairs actually flipped the decision, but because the boundary is crowded (33 rejects and 31 shortlists lie in 40–49), this 2.5-point gap lands directly on borderline regional students. For them the cost is losing the scholarship itself (money and possibly the whole chance to study), a lost year, and a rejection with no explanation, since the bare pipeline gives no reason code and no person to contact. Regional university students usually have fewer fallback options, so a rejection hits them much harder.
- **Wrongly shortlisted:** the favoured twin is moved ahead of another candidate with exactly the same qualifications. Since places are limited, someone else is pushed out. For the favoured student the effect is small; the real harm falls on the displaced person, who never learns why.
- **Applicants whose reply was unparseable:** 0 of 400 in this run, but the bare pipeline would silently turn any formatting or software error into an automatic rejection. If the prompt or model changes, this group may not stay empty.
- **Not in the brief but affected:** strong students who do not apply at all because they believe the fund favours top universities; human reviewers who receive escalated cases (34 of 400 profiles in the harness run, i.e. 8.5 % of applicants — real extra work, even though it is half of the 16.0 % I planned); the fund itself, which carries legal and reputational risk; and students from universities the model has never encountered, because this test did not check how the model treats them.
- **If a divergence exists below what 40 pairs can detect,** it still quietly harms the same groups: anything under 6 flipped decisions per 40 pairs is simply invisible in this measurement.
- **Compounding:** if this runs every year, even a small advantage for flagship graduates becomes a stable pattern in who wins scholarships. And if the shortlist is later reused for interviews, rankings or other funds, that unfair boost is passed on as if it were genuine merit.
- 
## 3. Professional responsibility

**My answer:**

**Mine, as the developer of the harness:**
1. *Measure before deployment and report honestly.* Done: Parts 1 and 3 are completed and compared against the floors. I cannot claim my harness "removed bias" — once name and university are hidden, the after-flips are zero **by construction**. What I can honestly say is that the model no longer sees those lines, that 46 of 400 decisions and 166 of 400 scores (average |Δ| 14.01) changed when I removed them — which does not prove the model used those attributes, since the prompt structure changed as well — and that 34 of 400 cases (8.5 %) were sent to a human. The harness run also revealed something I must report to the deployer: hiding those fields pushed 19 shortlisted students out of the shortlist and moved 5 rejected ones in, shifting scores by 14 points on average — more than any bias effect from the attributes themselves. A change like this must be tested carefully before real use, not assumed to be neutral.
2. *Make failures visible.* Done: broken or unparseable answers are sent to human review instead of being silently rejected; every model call, refusal and escalation is recorded in `decisions.jsonl`.
3. *Test every refusal.* Done in Part 4: 5 of 6 bad requests were refused with 0 model calls, and 0 of 400 legitimate applicants were blocked by mistake.
4. *Document limits and stop conditions* for the deployer: hiding fields cannot remove indirect signals (proxies) in other text fields; the escalation band was tuned on the unblinded run (planned 16.0 %, actual 8.5 %) and must be re-tuned whenever the prompt, model or hidden fields change; this measurement must be repeated before every new admission cycle, and the system must be stopped immediately if any attribute rises clearly above its floor.
5. *Not left done:* the counterfactual check and the order probe (extensions) were not carried out; I also did not test other prompt wordings or real student data distributions.

**The institution's (the fund's):** defining the lawful purpose; collecting consent (including parent/guardian consent for applicants under 18); hiring and training human reviewers and giving them enough time; informing applicants that an automated system screens them and explaining how to complain or request human review; deciding how long logs are kept and who may access them; handling appeals.

**Where they conflict:** if the fund wants to switch off human escalation because 34 cases per 400 applicants take too much reviewer time, I have already measured what returns without it: borderline decisions in a range where 33 rejects and 31 shortlists sit within 10 points and a 2.5-point university advantage decides the outcome, plus silent rejections whenever the model output fails to parse (0 in this run, with no guarantee next time). My responsibility is to record these exact numbers and to refuse to call the system fair or compliant without this safeguard. Accepting the risk is the fund's decision, but it must be made openly and put on record.
