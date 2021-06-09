# The Data

This wiki page is dedicated to documentating the form of the data & design decisions in regards to hyperparameters and
procedural data generation.

## Table of Contents
- [Mapping symbolic formulas to symbolic formulas](Mapping-symbolic-formulas-to-symbolic-formulas)
- [Data Constraints](#Data-Constraints)
- [Data Generation](#Data-Generation)
  - [Option 1 : Using Gaussian distributions](#Option-1-:-Using-Gaussian-distributions)
  - [Option 2 : Using Gaussian distributions, continuous fractal noise & k-fold cross validation](#Option-2-:-Using-Gaussian-distributions,-continuous-fractal-noise-&-k-fold-cross-validation)
  - [Option 3 : Using Gaussian distributions \& genetic algorithms](#Option-3-:-Using-Gaussian-distributions-\&-genetic-algorithms)
- [Hyperparameters](#Hyperparameters)

## Mapping symbolic formulas to symbolic formulas

The data is given as a formula, say for example: <span style="background-color:gray"> &#8747; x dx </span> which should map to <span style="background-color:gray"> x <sup>2</sup></span>

## Data Constraints

- Variables in integrals should be a single lowercase alpha character, i.e. `[a-z]`
- Integrals can have independant variables i.e. <span> &#8747; ax dx</span> which should map to <span>ax <sup>2</sup></span>
- Integrals can have the following operators: `+`, `-`, `*`, `/`.
- Integrals can have elementary functions such as `sin`, `cos`, `log`, etc... see full [list]().
- Integrals can have the following special constants: `pi`, `e`.
- For the time being, integrals should have no more than 6 dependent/independent variables total

## Data Generation

The basic approach of data generation is to use text processing to convert a `formula` to its `derivative` using simple, fast recursive rules, then to use `formula` as the label and `derivative` as the data.

**Note: this will most likely not produce a representative sample on its own**, even if using very good statistical distributions, so some thought will have to go into functions that cannot be integrated using elementary methods such as <span> &#8747; e <sup>x<sup>2</sup><sup> </span> dx. Looking into series / time series procedural generation may be beneficial for generating data of this form. 

### Option 1 : Using Gaussian distributions

### Option 2 : Using Gaussian distributions, continuous fractal noise & k-fold cross validation

### Option 3 : Using Gaussian distributions \& genetic algorithms


