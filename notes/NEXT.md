# Next Work

## Current State

MATH 574 Spring 2027 meets Tuesday and Thursday, 11:25 AM–12:40 PM Central. The room will be announced. [Welcome](../index.qmd) puts Week 1 recordings and Week 2 live Zoom lectures above the expandable course information and eight unit outlines. The [Schedule](../pages/schedule.qmd) gives the 15-teaching-week plan and the 37.5-hour budget. Agresti et al. is the required textbook. [Resources](../pages/resources.qmd) lists supporting references and links to Big Statistics Questions.

The instructor allows AI on assignments and projects. All tests and exams are in class and prohibit AI. [Course Policies](../pages/policies.qmd) and the [Course Logistics slides](../slides/_partials/course-logistics.qmd) use the clinical trial to check an AI prediction. The [Extra Credit](../index.qmd#extra-credit) reporting period begins January 19.

The opener uses two examples. The title gives the diagnostic deadline. [Course Logistics](../slides/_partials/course-logistics.qmd) includes illustrated slide navigation, the computing timeline and AI roles. The Welcome page and opening slides explain how to find the latest version. The clinical trial compares frequentist, likelihood, and Bayesian answers to the same three questions. It contrasts plug-in prediction with averaging over the posterior for two new patients. [Why Bayesian?](../slides/00-why-bayesian.qmd#why-bayesian) closes the trial by weighing the costs of a larger study and checking the decision rule’s false-positive rate. [Why Bayesian for quadrature?](../slides/00-why-bayesian.qmd#why-bayesian-for-quadrature) contrasts a curvature bound with a posterior probability of meeting an error tolerance. The linked terms index follows quadrature, then Big Ideas and What Comes Next.

[MATH 574-01 in Canvas](https://iit.instructure.com/courses/27964) is published. The Welcome page links to the course website and repository directly below the meeting information. The grade weights and January 15 diagnostic deadline are set. Check the publication status and student access for [Homework 1](https://iit.instructure.com/courses/27964/assignments/113257) separately.

The Canvas Welcome page and the local course site link to the same 30-minute office-hour appointments. Teams appointments run January 14 and 21, then Mondays January 25–April 26. In-person Thursdays in Galvin Tower 18C3-1 run January 28–April 29. Assignments is enabled in course navigation.

## Immediate Next Task

Rehearse and record [Why Bayesian?](../slides/00-why-bayesian.qmd) in short parts. Keep each computation with its example. After the three-way comparison, ask [what varies in each calculation](../slides/00-why-bayesian.qmd#what-varied-in-each-calculation), then use [What does a 95% interval mean?](../slides/00-why-bayesian.qmd#what-does-a-95-interval-mean) to distinguish coverage from posterior probability. In [Why Bayesian?](../slides/00-why-bayesian.qmd#why-bayesian), ask what gets a probability distribution in each calculation. Check the audio, camera, and screen through each transition. After recording, verify the coverage and student access, then add a highlighted “Start here for the first lecture (recorded)” link in Canvas, Welcome, and Schedule when the instructor approves release. Prepare the live Zoom lectures on January 19 and 21, 11:25 AM–12:40 PM Central, and verify the meetings in Canvas.

[Issue #3 — Discuss the course project in Week 2](https://github.com/fjhickernell/MATH574Spring2027/issues/3). On January 19 or 21, walk students through the [project options](../pages/project.qmd#types) and remind them that [topics are due February 12](../pages/project.qmd#submission).

[Beyond the First Trial](../slides/00-why-bayesian.qmd#three-inferential-viewpoints) follows the funding decision and covers the second planned trial, the stopping rule and model checking. A recording can pause at the funding decision and resume here. Course Logistics separates the clinical trial from Bayesian Quadrature. Review the pacing with the instructor. [Issue #2 — Revise the opener around a small clinical trial](https://github.com/fjhickernell/MATH574Spring2027/issues/2).

Review the two *Why Bayesian?* notebooks with the instructor before linking them from the [Notebooks page](../pages/notebooks.qmd). Both ran end to end in the `qmcpy` kernel with saved plots and timing output. In `notebooks/ClinicalTrial.ipynb`, compare the funding decisions under the three priors. In `notebooks/BayesianQuadrature.ipynb`, compare the 90% and 95% stopping targets. With five nodes and scale 0.5, the probability of meeting the 0.10 tolerance is 94.9956%.

Use actual lecture pacing to update the Schedule. Develop the Foundations deck using the clinical trial notebook’s discrete-grid exercise to introduce normalization and prior sensitivity. Confirm the room, staffing, remaining assessment policies, and final examination slot. [Assessment](../index.qmd#assessment) gives the four grade weights.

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

The first trial ends with the funding decision. Next, add a second planned
trial with six responses in ten patients. With a common response probability
and conditional independence, pooling gives 14/20, multiplying the likelihoods
gives the same MLE, and sequential Beta updates give $\operatorname{Beta}(15,7)$
and $\operatorname{Beta}(17,8)$. The two-look example shows why stopping
when results look good can raise the false-positive rate. With nine responses
in ten patients, compare the fixed and two-look plans. The likelihood ratios
and uniform-prior posterior agree for the same observed outcomes. The error
rate depends on the whole plan.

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

The December transition updated the Spring author workflows after reviewing MATH 332 and MATH 565. The course pins `classlib` at `34a0cb6`, with the December 11 pins for `qmcpy` and `assets/tests/archive`. Confirm Spring-specific course destinations, schedules, and policies during the course preparation above.
