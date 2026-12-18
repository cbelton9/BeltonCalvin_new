# Feedback on the Neural networks assignment

Any comments inserted directly into your files are marked `#CLAUDE>>` (written by
Claude, an AI) or `#DAN>>` (written by Dan). Find them all by searching for `>>`;
`grep -rn '>>' .` lists every one. They are ordinary code comments, so your code
runs exactly as it did before. Claude's comments carry no grade and Claude does
not grade; any grade for this assignment comes from Dan, at the end of his
section below.

## Claude Feedback

This assignment has many parts, so most of this feedback is a list: whether the code would run, what is in place, and what I did not find. It is meant as a factual record to work from, nothing more.

### Would it run

The code was read, not run (training takes too long to rerun for everyone). From reading, **`Main.Rmd` would run on your own computer, where the data are, but not from a fresh clone.** Changes needed:

1. `Code/Analysis.Rmd`: it reads `../Data/fashion-mnist_train.csv` and `../Data/fashion-mnist_test.csv`. There is no `Data` folder in the repo and no note of where the files came from. A note with the source, or `keras3::dataset_fashion_mnist()`, would cover it.
2. `Code/Analysis_Part_2.Rmd`: it reads parquet files from `../Data/wt_main/Muscle`. The paper gives the dataset's address, but nothing says which files to download or where to put them.
3. Both files: `install_python("3.11")` and `py_install(...)` run on every render, so every run needs the internet and reinstalls torch.
4. `Code/Analysis_Part_2.Rmd`, "Implement M4" chunk: `model_mice_2 %>% fit(...)` should be `model_mice_C2 %>% fit(...)`. It does not stop the run, but M4 is never trained. The two chunks after it use `mice_history_2` where `mice_history_C2` is meant.
5. `Code/Main.Rmd`: `list.files("Results")`; the folder is `results`.

The paper I did compile, in a scratch copy on Linux. It produced a 5-page PDF with five errors: the bare `&` in "M3 & M4", and four figures not found because the paper asks for `../Results/` and the folder is `results`. On a Mac or Windows the figures would be found.

### In place and working

- `Code`, `results` and `paper` folders, and a `Main.Rmd` that renders the two analysis files in order.
- Fashion-MNIST: data read, reshaped and rescaled; a dense network with dropout; a loss that matches the integer labels; 30 epochs with a validation split; a history plot.
- Mouse muscle data: cells sampled per mouse with a seed; a sparse expression matrix built from the gene-index and expression lists; a split into training and held-out sets **by mouse**; two dense models (M1, M2); two 1-D convolutional models defined (M3, M4); early stopping; a history plot for each saved to `results`.
- A latex write-up with data, methods and results sections and the four history plots.

### Not found, or not working as the assignment describes

- Scripts named by day, and a header in each saying what it is for.
- Fashion-MNIST: a test-set score (the test data are prepared but not used), alternative architectures, and a look at wrong cases with the predicted probabilities.
- Mouse data: M4 trained (item 4 above); a comparison of optimizers on one model; transfer learning (your paper says why); a look at which cases the models get wrong and how much room for improvement there is.
- In the paper: all numbers are typed in, and a few differ from the code (300 cells per mouse against 200; learning rate 0.003 and batch size 128 against 0.003 for M1 only, 0.001 otherwise, and 64). The M4 numbers are M2's. The data are not cited ("(cite this)" is still in the text), and there is no reference list.
- `.Rhistory`, the rendered `.html` files and latex by-products (`.log`, `.synctex.gz`) are committed; none is needed in the repo.

### Things to think about

Two things would change what your results mean. First, the dense models: with an input of shape `(n_genes, 1)` and no flatten layer, each gene's expression value is passed through the network separately, so M1 and M2 never combine information across genes. `summary(model_mice)` will show it in the output shape. Second, the yardstick: for a regression the no-model answer is to predict the mean training age for every cell, and its MAE on the held-out mice is the number each of your models has to beat. If 7.6 months is close to that, the models have learned little so far, and the flatten fix is the first thing to try. Splitting by mouse, which you did, is the part of this that is hardest to get right, and you have it.

## Dan Feedback

Some large chunks are missing.

Grade: S-