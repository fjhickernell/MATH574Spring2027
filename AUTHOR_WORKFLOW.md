# Author Workflow

## Initialization and Preview

Initialize the recorded dependencies with `git submodule update --init --recursive`, then run `python3 classlib/tools/bootstrap_consumer.py check .`. Never use `git submodule update --remote` for a routine build.

Use `quarto preview` for the website. The *Why Bayesian?* deck generates its clinical trial and Gaussian process quadrature figures with NumPy, SciPy, Matplotlib, and the pinned `classlib` palette in the standard `qmcpy` Jupyter kernel at `/opt/miniconda3/envs/qmcpy`. The Python setup below supplies these dependencies. When notebooks are added, document their packages, validate full local execution and timing output, and record instructor review.

## Complete Build

```bash
quarto render
(cd slides && quarto render)
mkdir -p _site/slides
rsync -a --delete slides/_site/ _site/slides/
```

Review the assembled output, including navigation, shared assets, slide links, and mobile layout. Rendered files and caches are ignored.

## Publication

The GitHub workflow mirrors this website/slide assembly and publishes `gh-pages`. Before initial publication, create the intended GitHub repository, configure its `origin` and upstream, and set GitHub Pages to deploy from the `gh-pages` branch root. The public GitHub repository exists and Pages is configured for `gh-pages`. The initial remote deployment succeeded and the live website was verified. Continue to treat local and remote validation as separate checks.

An exact `Checkpoint` command authorizes the global validation, handoff review, assessment-confidentiality audit, commit, and push workflow. Do not edit reference or infrastructure repositories as part of this project's checkpoint. Canvas assignment and announcement publication requires the instructor's explicit authorization.

## Schedule, Canvas, and Grades

Use the current Spring course's Schedule for dates students act on and the relevant course page for detailed instructions. Confirm the date, any specified time, and the intended Canvas course before configuring an item. Reconcile changed dates across the Schedule and the authoritative instructions together. Record the grading-completion deadline as six calendar days after the submission deadline or administration date, using the global Dashboard workflow. Prepare each course's project forms and scheduling links separately and verify the destinations before release.

Validate any course-site changes and verify live links before using them in Canvas. Obtain the instructor's explicit authorization before publishing a Canvas assignment or announcement. Keep grading materials in the private course workspace and follow the pinned [grading tracker guidance](classlib/AGENTS.md#grading-tracker-progress). Before entering scores, verify that Canvas manual posting and the actual visibility of scores and feedback will allow instructor review. Verify the saved upload before requesting separate approval to release scores and eligible feedback. Verify the release before publishing an approved announcement.

## Lecture Pacing

After the instructor requests a pacing review, use the verified Spring lecture recording to identify actual coverage and where to resume. Update that meeting and the next instructional meeting in the Schedule with the corresponding material links. If an assessment-only meeting intervenes, use the next instructional meeting for the continuation. For an authorized calendar note, verify the Spring course and the single Illinois Tech calendar occurrence. Record the recording, continuation, and verification in the course's pacing handoff once the evidence is available.

## Private Assessments

Keep assessment construction and student records outside this public-source repository. Use the global shared fh-exam helper in the private workspace. Until grading is complete, publish no assessment PDF; afterward release only the answer version with an anonymous score distribution, placing the same released PDF in the course current-assessment directory and the matching archive course folder when an archive is used. Publish the archive commit before advancing the course archive pointer. Follow the global take-home final exception when expressly applicable.

## Semester Guidance

Consult the Obsidian vault notes `GitTracked/Workflows/Triannual Maintenance Checklist.md` (course setup and teaching refresh), `MasterLists/Semester Architecture Policy 2026.md`, `GitTracked/Reference/Quarto Workflow.md`, and `GitTracked/Reference/Quarto Website and RevealJS Lessons.md`. The newer Quarto workflow supersedes the checklist’s manual gh-pages initialization: the included action initializes that branch. This course workflow covers the two Spring repositories. Follow the shared academic-cycle checklist for infrastructure maintenance and the semester-start retirement of prior course registry entries.

## Definite Pinned Dependencies

HickernellAcademicLib (`classlib/`), HickernellTestArchive (`assets/tests/archive/`), and QMCSoftware/QMCPy (`qmcpy/`) are required submodules. Develop reusable changes in `classlib/` and validate them in the course before library publication. Keep the test archive and QMCPy read-only. The parent repository records their exact commits. Verify that `git submodule status` reports the recorded revisions and initialize recursively for fresh clones and builds.

## Python Dependency Setup

In the existing `qmcpy` environment, install the recorded dependency sources:

```bash
python -m pip install -e classlib
python -m pip install -e "qmcpy/.[class]"
python -m ipykernel install --user --name qmcpy --display-name "qmcpy"
```

Keep each consumer's pinned sources distinct from the canonical standalone development checkouts; validate imports against the intended pin. CI initializes all three recorded submodules recursively and installs these sources before rendering.
