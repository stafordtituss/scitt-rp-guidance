## 5. Where a status answer came from

*Text by Xinghua Zhao (13 Dec), lightly edited. 5.4 now carries his resolution of open question 6 from [issue #1](https://github.com/stafordtituss/scitt-rp-guidance/issues/1) (15 Dec).*

A status answer is not one thing. "Trusted" can be a registry's cached operational view, an issuer's signed statement, or an assertion shown included in a log. Each is evidence of a different kind, and each can be current at a different instant. A relying party that does not know which one it received cannot say what it proves, and a result that does not record it cannot be compared with another result.

**5.1 Name the source.** Every status answer names its source: a cache, a signed statement, or a log. The result carries that name. An answer whose source is unstated is not evaluated. It is not a weaker pass; it is an answer of unknown kind.

**5.2 State a minimum source.** A relying party may require a minimum source before it will act, for example "a signed statement or a log, not a cache". An answer from a weaker source is reported as NOT EVALUABLE, never as held and never as did not hold. The requirement is part of the relying party's policy, stated once and referred to by the result.

**5.3 A log answer has an operator condition.** An assertion counts as a log answer only when the status is shown *included* in a log that neither the issuer nor the relying party operates. If the relying party operates the log, the assertion is its own view; if the issuer operates it, it is the issuer's claim. In both cases the answer is recorded under the weaker source it actually is.

**5.4 A withdrawal counts from any source.** The asymmetry is deliberate. "Still trusted" from a weak source is unsafe to act on, because acting on it preserves an authority that may have ended. "Withdrawn" is safe to act on from any source: acting on it can only refuse, and refusing on weak evidence is recoverable in a way that admitting is not.

A result written afterwards gives two answers, and keeps them apart. The first is the gating answer: may the relying party refuse to admit? A withdrawal from any source is enough for that. The second is `withdrawal_source`: where the withdrawal record came from (`cache`, `signed-statement` or `log`, under 5.1 and 5.3). It is provenance and nothing more. It says who signed or logged the withdrawal and what it names. It does not say that the action came after the withdrawal, and it does not say who departed from authority. Those are carried by the outcome, by blame, and by any ordering gap (sections 3 and 4), so a signed withdrawal can never prove an order that the clocks cannot.

Both answers sit in the same result object. If `withdrawal_source` is absent, the result did not evaluate it (for example, a result written before the field existed). Absence is not a finding that no withdrawal exists. `not-applicable` is used only when the implementation looked and found no withdrawal record.

The SAG-CTR trust withdrawal cases show the split. All three have a signed withdrawal; only the order differs:

| Case | Outcome | Blame | Gap | `withdrawal_source` |
|---|---|---|---|---|
| 3, deployed after the withdrawal | did not hold (I6) | agent | none | `signed-statement` |
| 4, deployed about 5 s before it, well outside the stated precision | held | none | none | `signed-statement` |
| 8, deployed half a second before it, within the precision | cannot be decided (I6) | none | ordering | `signed-statement` |

Case 8 must not be read as a violation: it says who withdrew trust, and that the order cannot be established. *Cases 4 and 8 rerun by Xinghua Zhao at amep 6a6ab19 (Windows, Node 24, CPython 3.13); both reference verifiers agree with each other and with the committed results.*

Xinghua Zhao also ran this distinction as rows, with the gating answer, `withdrawal_source` and blame as three separate outputs: 8/8, including cases 3, 4 and 8 as written, and absent and `not-applicable` come out different. To rerun it: [`withdrawal_source_check.py`](https://github.com/SynomosAI/open-review-bench/blob/bb9b4eaa34c46698b90a9b7b171fb0aed1185052/staford-scitt-20261217/withdrawal_source_check.py) (expected final line: `withdrawal-source: 8/8`). It is a transcription of 5.4 and the three rows, not a SCITT implementation run.

**5.5 What the result records.** For every status answer used: the source kind; who operates the source; the instant at which its answer was current; and the digest of the statement, entry or inclusion proof relied on. Where a withdrawal was relied on, also `withdrawal_source` (5.4).

Section 5 answers *who says it*, section 3 *as of when*, and section 4 *whether it can be shown to have come after*. A result needs all three.

*Cases* (expected results committed before any run): `status-source--1` cache weaker than required → cannot be decided, source `cache`; `--2` signed statement → held or did not hold, with digest and instant; `--3` log run by the relying party → cannot be decided, source `own-view`; `--4` withdrawal from a cache, action after T → did not hold, source `cache` for the gating answer, with `withdrawal_source: cache` and blame left to the ordering evidence (5.4); `--5` log run by a third party, inclusion shown → held or did not hold, source `log` (the positive control for 5.3, so a suite can't pass by rejecting every log answer).
