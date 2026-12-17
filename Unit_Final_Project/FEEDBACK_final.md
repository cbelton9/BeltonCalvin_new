# Feedback on the final project

Comments have also been inserted directly into your files. Find them all by
searching '>>'. — lines marked `#CLAUDE>>` are Claude's, `#DAN>>` are Dan's.
(In the prose parts of the `.Rmd` files they appear as `<!--CLAUDE>> ... -->`, and in
the `.tex` file as `%CLAUDE>>`.) Every one is a comment, so your code runs and your
paper compiles exactly as they did before.
No grade is attached to any of this; Dan assigns grades separately.

## Claude Feedback

You took on a hard problem with tools that were new to you: a TabNet-based single-cell
classifier (SIMS), driven from R through `reticulate`, with transfer learning and an
attention-based gene ranking on top. Getting that whole chain to run, three models deep, is
a real piece of work.

**What went well**

- **You split by donor, not by cell.** This is the single most important design decision in
  the project, and you got it right. Cells from one mouse resemble each other, so a by-cell
  split would have rewarded the model for recognizing the mouse.
- **The comparison is well designed.** Same data, same settings, with and without the
  pretrained weights, then a simpler two-class version. That is how a transfer-learning
  claim should be tested.
- **The code is organized.** `Main.Rmd` drives four step files in order, `evaluate_model()`
  is written once and reused for all three models, and results are saved to `Results/` where
  the paper picks the figures up.
- **The Methods describe the shape of the data clearly**: cells by genes, sparse, 16 donors,
  six ages, one age per donor.
- **Your skepticism in the Discussion is well placed.** You say six-way classification is an
  awkward fit for age and that you are not sure M3 told you anything. Both instincts are
  right, and your proposed young/old cutoff is a good next step.

**The main thing to take away: read the confusion matrices against a baseline**

Your saved results say something different from your Discussion.

| Model | What it predicts on the 3000 test cells | Accuracy | Accuracy with no model |
|---|---|---|---|
| M1, from scratch | only 18m or 24m | 19.4% | 16.7% (six equal classes) |
| M2, pretrained | 24m for 2992 cells | 16.6% | 16.7% |
| M3, two classes | "older" for all 3000 | 83.3% | 83.3% (always guess "older") |

So none of the three models has learned age, and pretraining did not help on new mice. The
losses point the same way: 1.61 is about what a model gets by ignoring the genes and guessing
the class frequencies (roughly 1.64). That is a perfectly reportable result for a short
project. What matters is that the paper says it, and then asks why. Three likely reasons,
each flagged in the code:

1. **The sample size for age is mice, not cells.** After holding out one donor per age,
   1m, 3m, 21m and 30m each have a single training mouse, so "age" and "this particular
   mouse" cannot be told apart.
2. **Class imbalance.** 18m and 24m have three training donors each and so three times the
   cells. Those are exactly the two ages the models predict.
3. **Very little training.** Ten epochs on 5000 cells with 17,943 inputs.

It follows that the gene-importance figures cannot yet be read as "genes that matter for
age": `explain()` reports what the network attends to, whether or not its answers are right.
Figure 4 shows nearly the same genes in all six age panels, and Sparc has the same importance
in both M3 groups.

**Other things worth fixing**

- **The text and the figures come from different runs.** The three genes discussed (Ifi204,
  Ctla2a, Mtf2) have importance 0 in the saved results; Figure 3's top three are different
  genes. `set.seed()` only seeds R, not the Python training, so each run gives new weights.
  Seeding torch as well would make the results stable.
- **Reproducibility.** The project cannot be run from a fresh clone: `Data/muscle.h5ad` is not
  in the repo, there is no README (data source, R and Python packages, how the `sims-clean`
  environment was built), and the origin of the pretrained checkpoint is not stated anywhere.
  Meanwhile about 700 MB of unused checkpoints and 52 `lightning_logs` folders are committed.
- **The paper compiles with four errors**, all from two bare URLs containing `_`. The
  citations are typed by hand, `\citep(` prints as "(?)", and the `.bib` file holds only an
  unrelated paper. Putting SIMS, TabNet, Tabula Muris and the gene references in the `.bib`
  and citing them with `\citep{key}` fixes all of this at once. Read each gene source
  yourself before citing it.
- **The Introduction needs the scientific question** stated up front, with a sentence on why
  it matters and a few references.
- **Numbers in the text are typed by hand** (the six loss values). Having the code write them
  to a file in `Results/` that the paper reads keeps text and results in step.

## Dan Feedback

Looks like you took on a very hard problem and it didn't work out great and you made the best of it. Looks like the models really have no predictive capacity beyond just guessing the most common category. Claude has identified a bunch of issues which should be informative if you dig into them. I give you a lot of credit for struggling with a hard problem and making some progress toward a solution. In the short period of time, this much progress on a hard problem is acceptable. I hope you feel you learned as much as it looks like you learned, and are not too disappointed that you could not get a model that actually worked in the time. I take a few points off for:
  - −4 for conclusions not supported by your own results, plus the stale gene discussion.
  - −1 for the paper's compile errors, broken citations and thin Introduction.
Overall 25/30
