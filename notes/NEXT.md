# Next Work

## Current State

MATH 574 Spring 2027 has its canonical public checkout in SoftwareRepositories with a local Quarto website, the [*Why Bayesian?*](../slides/00-why-bayesian.qmd) draft, seven Agresti-aligned chapter outlines, pinned dependencies, and a prepared publishing workflow. Welcome follows the MATH 565 Fall 2026 model with course sections and collapsible unit outlines. Schedule holds the proposed 15-teaching-week plan with a 40-hour content sketch and a 37.5-hour version for 30 75-minute meetings. MATH 574 meets Tuesday and Thursday, 11:25 AM–12:40 PM; the room will be announced. The official academic calendar is verified; course policies remain provisional. Agresti et al. is the confirmed required textbook; Gelman et al. (BDA), Reich–Ghosh, and Efron–Hastie are additional references, listed on Resources with software and access details. The intended origin is configured and the repository is registered for sync-active. The public GitHub repository and gh-pages publishing target are created. The initial deployment was verified with its UNDER CONSTRUCTION notice. The revised website and all decks render locally and pass assembled link/metadata checks. The revised Welcome, Schedule, and Lecture Slides pages pass desktop and narrow-width browser checks, including expanded sections and table wrapping. Check each new remote deployment independently.

The trial opening links to the response model, the three perspectives, and their comparison. The frequentist and likelihood slides cover repeated sampling, the exact confidence interval, relative likelihood, the $1/8$ support interval, and plug-in prediction. The Bayesian continuations explain Bayes’ theorem for $\theta$, the conjugate update, posterior estimates and credible intervals, and posterior prediction under the uniform (flat) $\operatorname{Beta}(1,1)$ and optimistic $\operatorname{Beta}(3,2)$ priors. The synthesis uses the trial to discuss predictive calibration and checking the common-response-probability assumption. A separate normal-mean slide shows when a flat-prior credible interval and a confidence interval agree exactly. The title slide links the readings from Efron and Hastie, Casella and Berger, and Agresti et al. Additional open readings are in the presenter notes.

## Immediate Next Task

Review the new course logistics, the explicit motivation for Bayesian inference, and the Gaussian process quadrature example in the opener. The example uses the shared notebook’s absolute-distance kernel to derive the trapezoidal rule and an integral credible interval for three evaluations of $e^{-10x^2}$ on $[0,1]$. Check how it fits the proposed introductory hour.

Review the complete clinical trial sequence with the instructor, including the comparisons of the three perspectives, the second trial, and the stopping-rule example. [Issue #2 — Revise the opener around a small clinical trial](https://github.com/fjhickernell/MATH574Spring2027/issues/2).

Review the Welcome outline and proposed teaching weeks, then develop the Foundations deck and validate its Python demonstration of prior sensitivity. Confirm the assessment approach and assign dated topic coverage. Confirm the room, Canvas, staffing, and final examination slot when available.

## Clinical Trial Opener

The hypothetical single-arm trial observes eight responses among ten
patients using a prespecified binary response. The model is
$X\mid\theta\sim\operatorname{Binomial}(10,\theta)$, with independent
outcomes given the common response probability $\theta$, including the
next comparable patient's outcome $Y_{11}$.

Ask the same three questions in each analysis.

1. What is our estimate of $\theta$?
2. How uncertain are we about that estimate?
3. What probability should we give to a response for the next patient?

- **Frequentist.** The slides define the random Clopper–Pearson endpoints
  as Beta quantiles. The procedure covers the fixed response probability
  in at least 95% of repeated trials, and this trial gives the interval
  $[0.444,0.975]$. The sample proportion gives a plug-in response
  probability of $0.80$.
- **Likelihood.** The MLE is $0.80$ and the $1/8$ relative-likelihood
  support interval is $[0.488,0.967]$. The notes connect the MLE to the
  same plug-in prediction of $0.80$.
- **Bayesian.** The slides plot the posteriors for the uniform $\operatorname{Beta}(1,1)$
  and asymmetric $\operatorname{Beta}(3,2)$ priors on the same $\theta$ scale.
  The prior predictive integral normalizes the product of the binomial
  likelihood and the prior. Eight responses and two nonresponses give
  $\operatorname{Beta}(9,3)$ and $\operatorname{Beta}(11,4)$, with MAP
  estimates $0.800$ and $0.769$. The posterior means and next-patient
  response probabilities are $0.750$ and $0.733$, with equal-tailed 95%
  credible intervals $[0.482,0.940]$ and $[0.492,0.916]$. Prediction averages
  the conditional response probability $\theta$ over its posterior.
  Save evaluation of the Beta normalizing constant for a later chapter.

The comparison table brings together each perspective’s point estimate,
uncertainty summary and interpretation, and next-patient prediction.

The synthesis compares advantages and drawbacks, then adds a second planned
trial with six responses in ten patients. With a common response probability
and conditional independence, pooling gives 14/20, multiplying the likelihoods
gives the same MLE, and sequential Beta updates give $\operatorname{Beta}(15,7)$
and $\operatorname{Beta}(17,8)$. A separate two-look example shows why repeated
testing can use more of the error budget than either look alone. Review the
distinction between the likelihood for the observed data and calibration of
the whole stopping procedure.

## Questions to Resolve

- What are the confirmed Canvas course, room, staffing, and assessment policies?
- Which optional extensions should use the limited time: mixtures and multivariate models, selected Agresti chapter 7 applications, or further Gaussian process applications?
- When discussing prior specification, consider returning to the quadrature example to show how to choose the kernel scale $\sigma$.
- How much regular class time will examinations and project presentations require? Reduce the content budget accordingly.

## Definition of Done for the Head Start

Both local website and slide projects render; assembled navigation and library adoption are checked; no reference repository is changed. Initial publication is configured; verify the first remote deployment when needed.

## Confirmed Project Requirements

MATH 574 uses the Spring 2026 MATH 563 article-review or computational-study project, presentation and handout requirements, and two-peer assessment requirement. Prepare the Spring 2027 forms and scheduling links. Dates remain TBD.

## End-of-Fall Preparation

The December transition updated the Spring author workflows after reviewing MATH 332 and MATH 565. The initialized `classlib`, `qmcpy`, and `assets/tests/archive` Git links match MATH 565 Fall 2026 as reviewed on December 11. Confirm Spring-specific course destinations, schedules, and policies during the course preparation above.
