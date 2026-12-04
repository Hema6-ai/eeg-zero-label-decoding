# Response to Reviewer ajnW, second follow-up (Paper #11562)

We thank the reviewer for the continued careful reading. We address each of the four remaining
points below, quoting the review in italics.

## Point 1

*"The near-chance performance of LaBraM, even with full fine-tuning and within-subject evaluation,
raises concerns about the implementation and training protocol. A successful reproduction of an
established benchmark or additional training diagnostics would strengthen the credibility of these
results."*

You were right to question this result. The near-chance LaBraM numbers came from our input
conventions (8-32 Hz band, per-trial z-scoring, 3 s window), not from the checkpoint. We found and
corrected this as follows.

**(a) Weight-loading fix.** The frozen encoder omitted query/key-normalization and layer-scale
parameters this checkpoint's pretraining uses, discarding 72 trained parameters. Fixed: zero-shot
25.08%→25.98%; best positive control 31.13%→28.36% (a paired test of the fix itself gives +1.93pp,
p=0.0977, not significant).

**(b) braindecode vs. official code.** Repeating every comparison with the official repository's
own model code, instead of `braindecode`'s port, replicated our numbers closely, with no
significant difference on 4 of 5 configurations. Under our narrowband convention specifically,
both implementations stayed near chance.

**(c) Published-benchmark check.** CBraMod and EEG-FM-Bench both fine-tune LaBraM on BCI-IV 2a
under the same fixed subject split, but their own published figures disagree with each other by
about 15pp (48.69% vs. 32-35%). We reproduced their shared split (1-5 train/6-7 validation/8-9
test) with the official code, checkpoint, and preprocessing: 41.98%±0.97%, far above our own LOSO
average.

**(d) Preprocessing-by-split factorial.** Official preprocessing reaches 41.98% (fixed split) and
44.17% (full 9-fold LOSO); our narrowband convention reaches 26.82% (fixed split) and 28.50% (full
LOSO) -- preprocessing, not split structure, separates these two levels. Restricting LOSO's
training pool to the fixed split's 5 subjects leaves the same two held-out subjects' accuracy
unchanged from ordinary full-pool LOSO, ruling out training-set size too.

**(e) Every configuration re-run under official preprocessing:**

| Configuration | Narrowband | Official preprocessing | vs. narrowband | vs. EEGNetv4+EA (4s window) |
|---|---|---|---|---|
| Zero-shot | 26.93%±1.87% | 28.36%±2.56% | +1.43pp, p=0.164 (ns) | p=0.0039 (sig. below) |
| Positive control | 29.75%±3.78% | 29.75%±3.94% | +0.00pp, p=1.0 (ns) | p=0.0039 (sig. below) |
| Last-2-blocks | 26.70%±1.51% | 31.33%±2.80% | +4.63pp, p=0.0039 (sig.) | p=0.0039 (sig. below) |
| Full-backbone | 28.50%±2.00% | 44.17%±5.56% | +15.66pp, p=0.0039 (sig.) | p=0.57 (**not** sig.) |

Full-backbone fine-tuning under official preprocessing is the one configuration not significantly
different from EEGNetv4+EA re-run under the same matched window (46.22%±12.16%): correctly
preprocessed and fully fine-tuned, this checkpoint reaches a level statistically indistinguishable
from a basic supervised CNN baseline.

**(f) Diagnostics.** Training diagnostics (tiny-batch overfit, training curves, a random-init
control, a same-subject binary check), run under the now-superseded narrowband/last-2-blocks
configuration, are reported in the manuscript's appendix.

**(g) Limits.** `braindecode` was not re-run under official preprocessing, and the preprocessing
package (band, notch, scale, window) is treated as one bundled factor, not decomposed further.

We did not identify an established downstream benchmark that is accessible without a data-use
agreement (for example TUAB and TUEV); the access barrier for each candidate is listed in the
anonymized repository.

## Point 2

*"Despite the matched-protocol SPDNet experiments, differences in training populations, learning
objectives, and adaptation protocols still limit direct comparisons across method families."*

We agree, and have made this explicit rather than leaving it implicit. Section 13.2 now opens with
a comparability matrix (Table 6) that groups every method in this paper into five protocol
classes: (a) supervised end-to-end on source subjects, (b) deterministic geometric/domain
adaptation (the reference class), (c) self-supervised pretraining then frozen probe, (d) pretrained
on a different population then frozen probe, and (e) pretrained on an external corpus then
fine-tuned end-to-end on source subjects (LaBraM). For each class it states what is and is not
matched to class (b) on training population and learning objective. Every cross-class comparison
in the paper is scoped against this matrix; Section 13.6 states this principle directly ("a
cross-class statement anywhere in this paper must name the mismatch it carries").

## Point 3

*"The cumulative improvement is no longer statistically significant under nested evaluation.
Moreover, some statements, particularly the title of Figure 4, still reflect the original broader
claim that the authors have withdrawn."*

Figure 4 has been regenerated. Its title now reads "Accuracy of FgMDM, MEKT variants and the
ensemble (BCI-IV 2a)" (previously "Every gain came from signal quality, not method complexity"),
and it now shows the fully nested estimate (49.94%) as its own bar alongside the in-sample estimate
(52.39%), with the caption stating explicitly that the nested improvement over FgMDM (+2.49pp) is
not statistically significant (p=0.0742). We additionally audited every figure-generating script
for baked-in titles reflecting the withdrawn claim and found two more: the statistical forest plot
(Figure 2)'s title has been reworded to state explicitly that only the in-sample comparison reaches
p<0.05, not the nested one; and the pipeline-overview figure (Figure 1)'s step names were brought in
line with Algorithm 1's renamed steps ("Tune signal-quality levers" -> "Select window and covariance
estimator"). The abstract and conclusion now each state explicitly that the nested ensemble's
improvement over FgMDM is not statistically significant. We also reworded Algorithm 1's own title
and one step name, Section 10's title, Figure 3's caption, and one remaining sentence in Section 5.1
that referred to the in-sample result as this paper's "single strongest statistical claim."

## Point 4

*"Given that the effectiveness of Euclidean Alignment is already well established, the authors
should more clearly articulate the additional empirical insights beyond existing findings."*

Added a new subsection, "What this study adds on alignment" (Section 13.6), that reviews the
closest prior systematic evaluation of EA with deep learning (Junqueira et al., 2024) directly
against this paper's own EA results and states four specific additions: (i) a paired,
Holm-corrected EA significance test on a supervised architecture across three populations with
different acquisition hardware, where the prior work tests two; (ii) two negative results --EA
does not rescue a raw-EEG self-supervised encoder, and EA is not additive with MEKT's own domain
adaptation on Cho2017 specifically-- using method families the prior work's roster does not
include; (iii) a new target-data-budget curve (Figure 8) showing that, for FgMDM and MDM on
BCI-IV 2a, point estimates suggest most of alignment's benefit is captured with very little of
the target subject's own data (a strictly causal online update, or as few as 8 trials), a question
the prior work does not test at all -- none of these 8 comparisons (FgMDM and MDM, each against
4 target-data-access conditions) reach Holm significance at this n=9 scale, so we report this as a
scoped, exploratory finding rather than a statistically validated one; and (iv) a leak-free paired
test at a scale (n=109) with real statistical power, where the prior work's largest population is
14 subjects. We state plainly that alignment's basic effectiveness is not this paper's discovery,
only that these four comparisons are not already established by the literature we checked.

## Summary of changes by section

| Section/Item | Change | Driven by |
|---|---|---|
| Abstract, Conclusion | Added explicit non-significance sentence for the nested ensemble vs. FgMDM | Point 3 |
| Algorithm 1, Section 10 title, Figure 1/3/4 | Reworded away from "signal-quality" framing; Figure 4 regenerated with neutral title and nested bar | Point 3 |
| Figure 2 (forest plot) title | Reworded to disclose in-sample-only significance | Point 3 |
| Section 13.2 | New comparability matrix (Table 6) | Point 2 |
| Section 13.6 (new) | "What this study adds on alignment," with new Figure 8 | Point 4 |
| Section 13.4 / Limitations / Abstract / Conclusion / Table 6 / Table 19 / Figure 5 / Appendix | LaBraM weight-loading fix; official-bandwidth input check; embedding cross-check; published-benchmark-protocol check (41.98%±0.97%, between two disagreeing published figures); a preprocessing-by-split-structure factorial isolating official preprocessing (not split structure or training-pool size) as the cause of the LOSO gap; every LOSO configuration re-run under official preprocessing (full-backbone 44.17%±5.56%, now not significantly different from EEGNetv4+EA re-run under a matched window); abstract/conclusion restricted to what was actually tested (frozen probing near chance; fine-tuning tested for LaBraM only); comparability matrix gets a new class (e) for LaBraM's fine-tuned rows; protocol table gets a companion preprocessing-detail table (window/band+notch/amplitude per method); Figure 5 regenerated with all six LaBraM rows and its caption reworded; training diagnostics moved to a new appendix subsection with an explicit scope sentence | Point 1 |

## Remaining limitations we are disclosing directly

- The frozen zero-shot and positive-control LaBraM numbers remain single-seed, single-checkpoint
  under both implementations tested; the fine-tuned numbers now average 3 seeds, but we have not
  extended multi-seed retraining to the frozen-probe numbers.
- The within-subject binary (left-vs-right) diagnostic check is n=3, too small to draw a general
  conclusion from on its own; included for completeness alongside the other diagnostics.
- The source-pool-size curve for EEGNetv4 (suggested as a further check) was not run.
- A population-matched self-supervised control (an MAE pretrained per-fold on training-fold
  subjects only, rather than reusing a single pretrained encoder) was not run; it requires a
  separate pretraining run per fold, a training campaign this paper's self-supervised methods do
  not otherwise need.
- The official-preprocessing re-run (full-backbone fine-tuning reaching a level statistically
  indistinguishable from EEGNetv4+EA) was not repeated under the `braindecode` integration; this
  specific finding is official-implementation only.
- The preprocessing-by-split-structure factorial treats the official preprocessing package (band,
  notch, amplitude scale, and window length) as one bundled factor; it does not further decompose
  which single element within that package is responsible for the gain.
