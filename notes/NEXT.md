# Next Work

## Current State

MATH 574 Spring 2027 has its canonical public checkout in SoftwareRepositories with a local Quarto website, the [*Why Bayesian?*](../slides/00-why-bayesian.qmd) draft, seven Agresti-aligned chapter outlines, pinned dependencies, and a prepared publishing workflow. Welcome follows the MATH 565 Fall 2026 model with course sections and collapsible unit outlines. Schedule holds the proposed 15-teaching-week plan with a 40-hour content sketch and a 37.5-hour version for 30 75-minute meetings. MATH 574 meets Tuesday and Thursday, 11:25 AM–12:40 PM; the room will be announced. The official academic calendar is verified; course policies remain provisional. Agresti et al. is the confirmed required textbook; Gelman et al. (BDA), Reich–Ghosh, and Efron–Hastie are additional references, listed on Resources with software and access details. The intended origin is configured and the repository is registered for sync-active. The public GitHub repository and gh-pages publishing target are created. The initial deployment was verified with its UNDER CONSTRUCTION notice. The revised website and all decks render locally and pass assembled link/metadata checks. The revised Welcome, Schedule, and Lecture Slides pages pass desktop and narrow-width browser checks, including expanded sections and table wrapping. Check each new remote deployment independently.

The opener uses two examples. The clinical trial compares frequentist, likelihood, and Bayesian answers to the same three questions. It contrasts plug-in prediction with averaging over the posterior for two new patients. [Why Bayesian?](../slides/00-why-bayesian.qmd#why-bayesian) closes the trial by weighing the costs of a larger study and checking the decision rule’s false-positive rate. [Why Bayesian for quadrature?](../slides/00-why-bayesian.qmd#why-bayesian-for-quadrature) contrasts a curvature bound with a posterior probability of meeting an error tolerance. The linked terms index follows quadrature, then Big Ideas and What Comes Next.

[MATH 574-01 in Canvas](https://iit.instructure.com/courses/27964) and [Homework 1](https://iit.instructure.com/courses/27964/assignments/113257) are unpublished. The grade weights and January 15 diagnostic deadline are set. Wait until after recording for the instructor’s publication decision. Verify student access to Homework 1 after publication.

The Canvas Welcome page and the local course site link to the same 30-minute office-hour appointments. Teams appointments run January 14 and 21, then Mondays January 25–April 26. In-person Thursdays in Galvin Tower 18C3-1 run January 28–April 29. Assignments is enabled in course navigation.

## Immediate Next Task

Rehearse and record the opener. The trial now includes [two probability slides](../slides/00-why-bayesian.qmd#what-gets-a-probability-distribution) on the meaning of probability and the interpretation of confidence and credible intervals. After recording, add a highlighted “Start here for the first lecture (recorded)” link in Canvas, Welcome, and Schedule. Check playback and student access. Prepare Week 2 online study materials.

Review the complete clinical trial sequence with the instructor, including the comparisons of the three perspectives, the second trial, and the stopping-rule example. [Issue #2 — Revise the opener around a small clinical trial](https://github.com/fjhickernell/MATH574Spring2027/issues/2).

Use actual lecture pacing to update the Schedule. Develop the Foundations deck and validate its Python demonstration of prior sensitivity. Confirm the room, staffing, remaining assessment policies, and final examination slot. [Assessment](../index.qmd#assessment) gives the four grade weights.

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

- What are the confirmed room, staffing, and remaining assessment policies?
- Which optional extensions should use the limited time: mixtures and multivariate models, selected Agresti chapter 7 applications, or further Gaussian process applications?
- When discussing prior specification, consider returning to the quadrature example to show how to choose the kernel scale $\sigma$.
- How much regular class time will examinations require? Reduce the content budget accordingly.

## Definition of Done for the Head Start

Both local website and slide projects render; assembled navigation and library adoption are checked; no reference repository is changed. Initial publication is configured; verify the first remote deployment when needed.

## Confirmed Project Requirements

MATH 574 uses the Spring 2026 MATH 563 article-review or computational-study project, presentation and handout requirements, and two-peer assessment requirement. Topics are due February 12, presenter and observer sign-ups March 26, and separate presentation sessions run April 19–21. Confirm the times and location and verify the Spring 2027 course-specific forms and scheduling links before posting them.

## End-of-Fall Preparation

The December transition updated the Spring author workflows after reviewing MATH 332 and MATH 565. The initialized `classlib`, `qmcpy`, and `assets/tests/archive` Git links match MATH 565 Fall 2026 as reviewed on December 11. Confirm Spring-specific course destinations, schedules, and policies during the course preparation above.
