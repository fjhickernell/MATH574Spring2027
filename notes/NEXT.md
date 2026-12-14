# Next Work

## Current State

MATH 574 Spring 2027 has its canonical public checkout in SoftwareRepositories with a local Quarto website, the [*Why Bayesian?*](../slides/00-why-bayesian.qmd) draft, seven Agresti-aligned chapter outlines, a blank dated schedule, pinned dependencies, and a prepared publishing workflow. Welcome follows the MATH 565 Fall 2026 model with course sections and collapsible unit outlines. Schedule holds the proposed 15-teaching-week plan with a 40-hour content sketch and a 37.5-hour version for 30 75-minute meetings. MATH 574 meets Tuesday and Thursday, 11:25 AM–12:40 PM; the room will be announced. The official academic calendar is verified; course policies remain provisional. Agresti et al. is the confirmed required textbook; Gelman et al. (BDA), Reich–Ghosh, and Efron–Hastie are additional references, listed on Resources with software and access details. The intended origin is configured and the repository is registered for sync-active. The public GitHub repository and gh-pages publishing target are created. The initial deployment was verified with its UNDER CONSTRUCTION notice. The revised website and all decks render locally and pass assembled link/metadata checks. The revised Welcome, Schedule, and Lecture Slides pages pass desktop and narrow-width browser checks, including expanded sections and table wrapping. Check each new remote deployment independently.

The trial opening now includes the binomial model, repeated-trial sampling plots, the exact two-sided confidence interval, and the fitted prediction for the next patient. The likelihood slides show the MLE, relative likelihood $L_{\mathrm{rel}}(\theta)$, and the $1/8$ support interval. The headings and notes link to Efron and Hastie, Casella and Berger, Agresti et al., and open readings. The earlier coin example remains in the draft.

## Immediate Next Task

Develop the Bayesian trial slides and the three-way comparison, then render and review the completed opener with the instructor. Use the worked values below. [Issue #2 — Revise the opener around a small clinical trial](https://github.com/fjhickernell/MATH574Spring2027/issues/2).

Add a short reading list to the *Why Bayesian?* title slide. Include Efron and Hastie (EH), Chapters 2–4, Casella and Berger (CB), §§7.2.2 and 9.2.1, and Agresti et al., §§2.1–2.3. Use the links on [Readings for the three perspectives](../slides/00-why-bayesian.qmd#perspective-readings).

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
3. What probability should we give to success for the next patient?

- **Frequentist.** The sample proportion is $0.80$, the exact two-sided
  95% Clopper–Pearson interval is $[0.444,0.975]$, and the fitted
  Bernoulli model gives a plug-in response probability of $0.80$.
- **Likelihood.** The MLE is $0.80$ and the $1/8$ relative-likelihood
  support interval is $[0.488,0.967]$. The notes connect the MLE to the
  same plug-in prediction of $0.80$.
- **Bayesian.** Plot the diffuse uniform $\operatorname{Beta}(1,1)$ prior
  and the broad, non-flat $\operatorname{Beta}(2,2)$ prior, then plot their
  posteriors on the same $\theta$ scale. Add eight to the first shape
  parameter and two to the second to get $\operatorname{Beta}(9,3)$ and
  $\operatorname{Beta}(10,4)$. Use posterior means $0.750$ and $0.714$
  as estimates and shade the equal-tailed 95% credible intervals
  $[0.482,0.940]$ and $[0.462,0.909]$. To predict the next response, average
  its conditional success probability $\theta$ over the posterior.
  This gives $\Pr(Y_{11}=1\mid X=8)=\mathrm{E}(\theta\mid X=8)$ under
  each prior. Use the Beta update and standard quantiles directly.
  Save the derivation of the normalizing constant for a later chapter.

Close with a three-row comparison table for the frequentist, likelihood,
and Bayesian approaches. Give each approach's point estimate, uncertainty
summary and its interpretation, and next-patient prediction. Use the plots
to reinforce the distinction between repeated-sampling coverage, relative
likelihood support, and posterior probability.

## Questions to Resolve

- What are the confirmed Canvas course, room, staffing, and assessment policies?
- Which optional extensions should use the limited time: mixtures/multivariate depth, selected Agresti chapter-7 applications, or a Gaussian-process illustration?
- How much regular class time will examinations and project presentations require? Reduce the content budget accordingly.

## Definition of Done for the Head Start

Both local website and slide projects render; assembled navigation and library adoption are checked; no reference repository is changed. Initial publication is configured; verify the first remote deployment when needed.

## Confirmed Project Requirements

Both courses use the Spring 2026 MATH 563 article-review or computational-study project, presentation/handout requirements, and two-peer assessment requirement. Prepare new course forms and scheduling links; MATH 563 dates remain a draft and MATH 574 dates remain TBD.

## End-of-Fall Preparation

The December transition updated the Spring author workflows after reviewing MATH 332 and MATH 565. The initialized `classlib`, `qmcpy`, and `assets/tests/archive` Git links match MATH 565 Fall 2026 as reviewed on December 11. Confirm Spring-specific course destinations, schedules, and policies during the course preparation above.
