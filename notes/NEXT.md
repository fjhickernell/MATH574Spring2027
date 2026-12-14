# Next Work

## Current State

MATH 574 Spring 2027 has its canonical public checkout in SoftwareRepositories with a local Quarto website, a short Why Bayesian? draft, seven Agresti-aligned chapter outlines, a blank dated schedule, pinned dependencies, and a prepared publishing workflow. Welcome follows the MATH 565 Fall 2026 model with course sections and collapsible unit outlines. Schedule holds the proposed 15-teaching-week plan with a 40-hour content sketch and a 37.5-hour version for 30 75-minute meetings. MATH 574 meets Tuesday and Thursday, 11:25 AM–12:40 PM; the room will be announced. The official academic calendar is verified; course policies remain provisional. Agresti et al. is the confirmed required textbook; Gelman et al. (BDA), Reich–Ghosh, and Efron–Hastie are additional references, listed on Resources with software and access details. The intended origin is configured and the repository is registered for sync-active. The public GitHub repository and gh-pages publishing target are created. The initial deployment was verified with its UNDER CONSTRUCTION notice. The revised website and all decks render locally and pass assembled link/metadata checks. The revised Welcome, Schedule, and Lecture Slides pages pass desktop and narrow-width browser checks, including expanded sections and table wrapping. Check each new remote deployment independently.

## Immediate Next Task

Use the notes below to revise [*Why Bayesian?*](../slides/00-why-bayesian.qmd), then render and review the deck with the instructor. The current deck uses a coin toss. [Issue #2 — Revise the opener around a small clinical trial](https://github.com/fjhickernell/MATH574Spring2027/issues/2).

Review the Welcome outline and proposed teaching weeks, then develop the Foundations deck and validate its Python demonstration of prior sensitivity. Confirm the assessment approach and assign dated topic coverage. Confirm the room, Canvas, staffing, and final examination slot when available.

## Clinical Trial Opener

Use a hypothetical single-arm trial with a prespecified binary response.
Let $X$ count the patients for whom the treatment was successful, and let
$\theta$ be the response probability for a comparable patient receiving
that treatment. Start with a proposed eight successes among ten patients
and model $X\mid\theta\sim\operatorname{Binomial}(10,\theta)$. Assume
outcomes are independent given the common $\theta$, including the next
patient's outcome $Y_{11}$.

Ask the same three questions in each analysis.

1. What is our estimate of $\theta$?
2. How uncertain are we about that estimate?
3. What probability should we give to success for the next patient?

- **Frequentist.** Start with the observed proportion $8/10=0.80$.
  Plot the binomial distribution of $X$ at fixed candidate values of
  $\theta$ to show what changes when the study is repeated. Use the exact
  95% Clopper–Pearson interval $[0.444,0.975]$ and explain coverage
  across repeated studies. The fitted model gives a plug-in prediction of $0.80$.
- **Likelihood.** Hold the observed count at eight and plot
  $L(\theta)/L(0.80)$ on $[0,1]$. Mark the maximum likelihood estimate
  $0.80$ and use the curve's width to explain relative support for nearby
  values. A proposed $1/8$ relative-likelihood threshold gives a support
  interval of $[0.488,0.967]$.
  Using the MLE in the Bernoulli model gives the same plug-in
  prediction of $0.80$.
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
