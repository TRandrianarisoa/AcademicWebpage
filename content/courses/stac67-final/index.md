---
title: "STAC67 Fall 2026 - Final Exam"
date: 2026-12-02
lastmod: 2026-12-02
author: "Thibault Randrianarisoa"
description: "What the STAC67 final exam covers, what to bring, and what is provided."
hidemeta: true
showToc: false
_build:
  list: never
---

<h2>Final exam: what to know, and what is provided</h2>

<p>
  <strong>Thursday 17 December 2026, 9:00 to 12:00, IA 1150.</strong> A three-hour handwritten exam, on paper.
  It is cumulative: it covers <strong>Lectures 1 to 22</strong>, the whole term.
</p>

<hr>

<h3>What you may bring</h3>
<ul>
  <li><strong>One aid sheet</strong>, written on both sides, handwritten with a pen on paper (not typed, not printed,
      not written on a tablet and printed). The same rule as for the midterm: you may reuse your midterm sheet and add to it.</li>
  <li>A <strong>non-programmable, non-communicating calculator</strong>.</li>
</ul>

<h3>What is provided</h3>
<ul>
  <li><strong>Statistical tables</strong>: the standard normal, the <em>t</em> distribution and the <em>F</em> distribution
      (α = 0.05), as on the midterm.</li>
  <li><strong>Any other quantile</strong> a question needs is given in the question: for example a Bonferroni
      <em>t</em> quantile, or percentiles of <em>F</em>(<em>p</em>, <em>n</em> − <em>p</em>) for Cook's distance.</li>
  <li><strong>R output</strong>: you will not run R, and you will not be asked to write R code. Questions give R output
      (<code>summary</code>, <code>anova</code>, <code>vcov</code>, <code>confint</code>, <code>predict</code>,
      <code>regsubsets</code>, <code>step</code>, the influence measures, <code>vif</code>, …) or the numbers you need.
      You should be able to read it, and compute what is asked from it.</li>
  <li><strong>Formulas you do not need to know by heart</strong> are printed in the question that needs them.
      These are: the formulas of the studentized deleted residual <em>t<sub>i</sub></em> (computed from
      <em>e<sub>i</sub></em>, <em>h<sub>ii</sub></em> and <em>SSE</em>), of DFFITS, Cook's distance and DFBETAS (their
      cut-offs, however, must be known); the formulas of Mallows' <em>C<sub>p</sub></em>, AIC and BIC (as in Quiz 3); the theorem
      on quadratic forms and <em>E</em>(<strong>Y′AY</strong>) = tr(<strong>AΣ</strong>) + <strong>μ′Aμ</strong>; and any
      inequality or result that was not seen in class, stated with the question.</li>
  <li><strong>No formula sheet</strong> otherwise: that is what your aid sheet is for.</li>
</ul>

<hr>

<h3>What you should know</h3>
<p>For each topic: the definitions and formulas, how to compute them from data or R output, how to interpret the
result in context, and the assumptions behind it.</p>

<p>
  <strong>Derivations done in class</strong> (on the slides or on the board) can be asked: you should be able to do them
  again yourself, not only to quote their result. Short derivations of the kind done in the problem sets and assignments
  (with sums, or with matrices) can be asked too.
</p>

<h4>1. Simple linear regression (Lectures 1 to 7)</h4>
<ul>
  <li>Covariance and correlation; the test of ρ = 0, <em>t</em> = <em>r</em>√(<em>n</em> − 2)/√(1 − <em>r</em>²) with
      <em>n</em> − 2 degrees of freedom. With observational data, a regression shows an association, not a cause.</li>
  <li>The model <em>Y<sub>i</sub></em> = β<sub>0</sub> + β<sub>1</sub><em>X<sub>i</sub></em> + ε<sub><em>i</em></sub> and its assumptions.
      Least squares: deriving β̂<sub>0</sub> and β̂<sub>1</sub>; fitted values, residuals and their properties;
      <em>MSE</em> as the estimate of σ². The Gauss-Markov theorem: what it says and what it needs.</li>
  <li>Sampling distributions of β̂<sub>0</sub> and β̂<sub>1</sub>; <em>t</em> tests and confidence intervals.</li>
  <li>Confidence interval for the mean response <em>E</em>(<em>Y<sub>h</sub></em>) and prediction interval for a new
      observation: the difference, and why the second is wider. When to avoid extrapolation and why.</li>
  <li>Analysis of variance: <em>SST</em> = <em>SSR</em> + <em>SSE</em>, degrees of freedom, mean squares, the <em>F</em> test,
      <em>F</em> = <em>t</em>² with one predictor, <em>R</em>².</li>
</ul>

<h4>2. Diagnostics and remedial measures (Lectures 7 and 8)</h4>
<ul>
  <li>Which assumption each result needs.</li>
  <li>Residual plots and the normal QQ plot: recognizing curvature, non-constant variance, outliers and non-normality.</li>
  <li>The Shapiro-Wilk test (reading its result); the Brown-Forsythe test (computing <em>t<sub>BF</sub></em> from two groups); lowess curves.</li>
  <li>Remedies: transformations, and the Box-Cox transformation (reading λ̂ and its interval).</li>
</ul>

<h4>3. The matrix approach (Lectures 8 to 12)</h4>
<ul>
  <li>Matrix operations, rank, the inverse of a 2 × 2 matrix, trace. Random vectors: <em>E</em>(<strong>AY</strong>) = <strong>A</strong><em>E</em>(<strong>Y</strong>)
      and Var(<strong>AY</strong>) = <strong>A</strong> Var(<strong>Y</strong>) <strong>A</strong>′.</li>
  <li><strong>Y</strong> = <strong>Xβ</strong> + <strong>ε</strong>; β̂ = (<strong>X′X</strong>)<sup>−1</sup><strong>X′Y</strong>; its mean and variance
      σ²(<strong>X′X</strong>)<sup>−1</sup>, estimated by <em>MSE</em>(<strong>X′X</strong>)<sup>−1</sup>. When <strong>X′X</strong> is invertible.</li>
  <li>The hat matrix <strong>H</strong>: symmetric, idempotent, an orthogonal projection. Ŷ = <strong>HY</strong>,
      <strong>e</strong> = (<strong>I</strong> − <strong>H</strong>)<strong>Y</strong>, Var(<strong>e</strong>) = σ²(<strong>I</strong> − <strong>H</strong>).
      The geometry: Pythagoras and the analysis of variance, degrees of freedom as dimensions.</li>
  <li>Sums of squares as quadratic forms; using <em>E</em>(<strong>Y′AY</strong>) = tr(<strong>AΣ</strong>) + <strong>μ′Aμ</strong>
      (given when needed), for example to show why <em>MSE</em> is unbiased.</li>
  <li>Several predictors: what "holding the other predictors fixed" means, and why separate simple regressions are not enough.</li>
</ul>

<h4>4. Inference in multiple regression (Lectures 10 to 15)</h4>
<ul>
  <li><em>t</em> tests and confidence intervals for one coefficient β<sub><em>k</em></sub>.</li>
  <li>Interval for the mean response at <strong>X</strong><sub><em>h</em></sub> and prediction interval for a new observation;
      hidden extrapolation.</li>
  <li>The ANOVA table, the overall <em>F</em> test, <em>R</em>² and adjusted <em>R</em>², and the link between <em>F</em> and <em>R</em>².</li>
  <li>Why the <em>F</em> test works: the noncentral χ² distribution and the theorem on quadratic forms
      (stated in class without proof, and stated in the question if needed: know how to use it, not how to prove it).</li>
  <li>A linear combination <strong>c′β</strong>: its estimate, its variance <em>MSE</em> <strong>c′</strong>(<strong>X′X</strong>)<sup>−1</sup><strong>c</strong>, test and interval.</li>
  <li>The general linear hypothesis: writing a hypothesis as <strong>K′β</strong> = <strong>m</strong>, with <em>q</em> restrictions.</li>
  <li>Extra sums of squares: the <em>F</em> test from the <em>SSE</em> (or the <em>R</em>²) of a full and a reduced model;
      sequential sums of squares (<code>anova</code>).</li>
</ul>

<h4>5. Multicollinearity (Lectures 14 to 16, and 20)</h4>
<ul>
  <li>What it does to the variances of the estimates, and what it does not do; predictor significant alone, not once the others are in.</li>
  <li>The informal diagnostics of Lecture 20, and the variance inflation factor <em>VIF<sub>k</sub></em> = 1/(1 − <em>R<sub>k</sub></em>²).</li>
</ul>

<h4>6. Qualitative predictors and interactions (Lectures 15 to 17)</h4>
<ul>
  <li>Coding a factor with <em>k</em> levels by <em>k</em> − 1 indicators, each compared with the baseline; why not code the levels 1, 2, …, <em>k</em>.</li>
  <li>One quantitative and one qualitative predictor: parallel lines; Simpson's paradox.</li>
  <li>Interactions: different slopes; testing for the same slope and for the same line; interaction between two
      qualitative predictors; the three rules (keep the main effects, interpret the coefficients where it makes sense,
      count the parameters).</li>
</ul>

<h4>7. Polynomial regression and transformations (Lectures 17 and 18)</h4>
<ul>
  <li>The second-order model with one and two predictors; why we centre; the slope of a parabola; interaction between two
      quantitative predictors; why not extrapolate.</li>
  <li>Transforming <em>Y</em> or transforming <em>X</em>. Reading the coefficients with ln <em>Y</em>, with ln <em>X</em>, and with logs on both sides.</li>
</ul>

<h4>8. Model selection and validation (Lectures 18 to 20, and 22)</h4>
<ul>
  <li>Why <em>R</em>² cannot compare models of different sizes, nor models for <em>Y</em> and for ln <em>Y</em>. Adjusted <em>R</em>²
      (its formula, by heart), Mallows' <em>C<sub>p</sub></em>, AIC, BIC and PRESS: what each measures, which direction is better,
      what a <em>C<sub>p</sub></em> far above <em>p</em> signals, and how strongly each penalizes an extra parameter. Computing them
      from <em>SSE<sub>p</sub></em> with the formulas given, and choosing a model from a table of criteria.</li>
  <li>Forward selection, backward elimination and stepwise regression: carrying out the steps from a table of <em>SSE</em>
      or criteria, and reading <code>step()</code> output. What the criteria and the procedures do not do.</li>
  <li>Validation: training and validation sets, the <em>MSPE</em> compared with the <em>MSE</em>, what to do after validation.
      <em>k</em>-fold cross-validation (Lecture 22).</li>
</ul>

<h4>9. Outlying and influential cases (Lecture 20)</h4>
<ul>
  <li>Outliers in <em>Y</em>, outliers in <em>X</em> and influential cases: the difference between them.</li>
  <li>The studentized residual, the deleted residual and the studentized deleted residual <em>t<sub>i</sub></em>: what each
      measures; testing for an outlier in <em>Y</em> with the Bonferroni correction (the quantile is given).</li>
  <li>Leverage <em>h<sub>ii</sub></em>: its definition from the hat matrix, 0 ≤ <em>h<sub>ii</sub></em> ≤ 1 and
      Σ <em>h<sub>ii</sub></em> = <em>p</em>; outliers in <em>X</em> (2<em>p</em>/<em>n</em>, 0.5).</li>
  <li>Influence: what DFFITS, Cook's distance and DFBETAS measure, and how to conclude from them. Their formulas (and the
      second form of <em>t<sub>i</sub></em>) are given when needed: you do not need to know them by heart, only to use them.
      Their cut-offs must be known: |DFFITS<sub><em>i</em></sub>| &gt; 1 for small or medium <em>n</em>, 2√(<em>p</em>/<em>n</em>)
      for large <em>n</em>; Cook's distance compared with the <em>F</em>(<em>p</em>, <em>n</em> − <em>p</em>) distribution (its
      percentiles are given); |DFBETAS| &gt; 1 for small or medium <em>n</em>, 2/√<em>n</em> for large <em>n</em>.
      What to do with an unusual case.</li>
</ul>

<h4>10. Weighted least squares (Lectures 21 and 22)</h4>
<ul>
  <li>The weighted criterion and estimator, (<strong>X′WX</strong>)<sup>−1</sup><strong>X′WY</strong>, with weights inversely proportional
      to the variances; weighted least squares as ordinary least squares on transformed data.</li>
  <li>Variances known up to a constant; variances estimated from the residuals. Checking the result with the weighted
      residuals. What weighting changes, and what it does not.</li>
  <li>The steps from a question to a final model (Lectures 21 and 22).</li>
</ul>

<h4>11. Ridge regression and the LASSO (Lecture 22)</h4>
<ul>
  <li>Why a biased estimator can be better: mean squared error = variance + bias².</li>
  <li>Ridge regression: the criterion (standardized predictors, intercept not penalized), the estimator
      (<strong>X′X</strong> + λ<strong>I</strong>)<sup>−1</sup><strong>X′Y</strong>, bias and variance with one predictor, the ridge trace,
      choosing λ by cross-validation.</li>
  <li>The LASSO: the criterion, why it sets coefficients exactly to 0 (one predictor), and how least squares, ridge and the LASSO compare.</li>
  <li>Ridge or LASSO, and what neither gives: no <em>t</em> tests or confidence intervals; tools for prediction, not for explanation.</li>
</ul>

<hr>

<h3>Not on the exam</h3>
<ul>
  <li>Anything not covered in Lectures 1 to 22, even if it is in the textbook.</li>
  <li>Writing R code.</li>
  <li>Proofs of the results stated without proof in class.</li>
  <li>Side remarks made in class for your general knowledge, for example the history of regression and Galton's data or
      comments on R packages.</li>
</ul>

<p>
  <strong>Past final exams of this course</strong> are good practice. Three differences to keep in mind: 1) they allowed
  more aid sheets; 2) some of their questions ask for R code, which this exam does not; and 3) some use the Breusch-Pagan
  test, which we did not cover (we used the Brown-Forsythe test).
</p>

<p>
  To prepare: the problem sets and their solutions, the assignments, the quizzes and the midterm. Questions are welcome on Piazza.
</p>
