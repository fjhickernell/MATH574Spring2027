# MATH 574 Spring 2027 Plan

## Purpose and References

Build a coherent Bayesian Computational Statistics course using the current HickernellAcademicLib course-site family. MATH 563 Spring 2026 supplies the MATH 563 content model; MATH 565 Fall 2026 supplies the more recent infrastructure and teaching workflow model.

Develop general teaching improvements in the active course's `classlib/` checkout. Keep course-specific work in the two Spring 2027 repositories. At Checkpoint, publish reusable changes through the canonical HickernellAcademicLib checkout before advancing course pins. Prior courses, SharedConfigs, GitTracked, and other canonical libraries serve as read-only references.

## Architecture

Use a root Quarto website, an independent RevealJS slide project, course-specific pages and assets, and the pinned `classlib` dependency. Render both projects and assemble slides beneath the website output. Keep schedules and assessment policies semester-specific; never carry forward old Canvas identifiers, staffing, deadlines, or private assessments.

HickernellAcademicLib at `classlib/`, HickernellTestArchive at `assets/tests/archive/`, and QMCSoftware/QMCPy at `qmcpy/` are pinned dependencies. Keep the test archive and QMCPy read-only. Use `git submodule status` to check their initialized revisions against the recorded Git pins.

## Development Direction

Use Agresti et al., *Foundations of Bayesian Statistics for Data Scientists: With R and Python* (2026), as the required textbook. Use Gelman et al. (BDA), Reich–Ghosh, and Efron–Hastie as additional references; the maintained book list and links are in `pages/resources.qmd`.

The slide sequence is *Why Bayesian?* followed by seven decks aligned with Agresti chapters 1–7. Use a small hypothetical clinical trial to introduce estimation of a treatment response probability, uncertainty about that probability, and prediction for the next comparable patient. Work through frequentist, likelihood, and Bayesian answers using the same data, then reflect on the three viewpoints in Efron–Hastie chapters 2–4. Introduce the conjugate Beta update in the opener and return to formal derivations, including the posterior normalizing constant, later in the course.

Use the opener to orient students to the course website, explain what a posterior enables, and show how to check the model that produced it. Follow the trial example with Gaussian process quadrature to illustrate how uncertainty about a function carries through to its integral.

The proposed course outline combines the historical syllabus with Agresti: foundations → 00/01; single-parameter inference → 01/02; multiparameter normal models and asymptotics → 03/04; hierarchical models → 05; posterior computation → 06 with an earlier software primer; regression → 04/05; mixtures and selected multivariate topics → 07 supplements. Promote appropriate starred sections on exchangeability, large-sample behavior, matrix formulations, and hierarchies to core course material.

Use the Welcome page for the course overview and collapsible unit outlines, following the MATH 565 Fall 2026 model. Maintain the proposed 15-teaching-week plan and detailed timing budgets on Schedule, with deck identities and hour allocations in `course-metadata.yml`; maintain book and software details on Resources. The approximate content budget totals 40 hours; its 37.5-hour version fits 30 Tuesday/Thursday 75-minute meetings. In-class assessments reduce that budget further. Preserve the balance of Bayesian inference, modeling, interpretation, computation, and criticism; do not turn the course into a predominantly Monte Carlo course. Further Gaussian process applications compete with the other optional extensions.

Next review the proposed roadmap and develop a representative chapter deck and Python notebook. The chapter decks are scope outlines. The Canvas course and January 15 diagnostic deadline are confirmed. The classroom, staffing, and remaining assessment arrangements are pending.

Private assessments use the shared fh-exam workflow in a separate private workspace. Public assessment release follows the global grading-complete boundary.

## Storage Boundary

`~/SoftwareRepositories/MATH574Spring2027` is the canonical public-source repository. The corresponding OneDrive Spring 2027 folder is private and is not a Git repository.

## Schedule and Pending Logistics

MATH 574 meets Tuesday and Thursday, 11:25 AM–12:40 PM; the room will be announced. The official Illinois Tech calendar, checked September 18, 2026, gives Spring Break March 15–20 and the examination period May 3–8. MATH 574's proposed teaching-week plan and timing budgets are on Schedule; dated topic coverage and assessment arrangements remain provisional.

## Course Projects

Both courses retain the Spring 2026 MATH 563 project structure and assessment form. Topics are due February 12 and sign-ups March 26. Separate presentation sessions run April 19–21 outside regular meetings. Verify the course-specific submission forms, approval lists, and presentation schedules before release.

## End-of-Fall Transition

The December transition carried the relevant Fall 2026 practices into [the Spring author workflow](AUTHOR_WORKFLOW.md). Use the current Spring course's targets and verified policies for publication and lecture pacing. Keep public sources in SoftwareRepositories and private course records in OneDrive. The Fall repositories remain read-only references for Spring preparation.
