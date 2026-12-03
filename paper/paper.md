---
title: 'STEMKit: browser tools and a tested JavaScript library for computational chemistry'
tags:
  - JavaScript
  - computational chemistry
  - molecular dynamics
  - GROMACS
  - LAMMPS
  - PLUMED
  - statistics
  - reproducibility
authors:
  - name: Olanrewaju M. Daramola
    orcid: 0009-0006-3327-2047
    affiliation: 1
affiliations:
  - name: Independent Researcher
    index: 1
date: December 2026
bibliography: paper.bib
---

# Summary

Much of the work around a molecular simulation is routine: checking that a run
has equilibrated, converting a structure between unit conventions, writing and
checking the run's input files, comparing replicates, fitting an equation,
drawing a figure and tidying the references. STEMKit is a set of 18 research
tools for this work that run in a web browser, together with `stemkit-core`,
the JavaScript library that does their computation. Every computation runs on
the user's machine, and files are read locally and never uploaded. The same
library runs under Node.js, and the plotting and data tools write the Python
script (NumPy, SciPy, matplotlib or pandas) that repeats what was done on the
page, so a result from the page can be reproduced, version-pinned and kept under
version control.

# Statement of need

Each existing route to this work has a cost. A Python environment covers it for
researchers who script, but it has to be installed and kept working, and
managed workstations often forbid both. A web service needs nothing installed,
but the data have to be uploaded, and unpublished, embargoed or confidential
data often may not be. A desktop program needs neither, but it is hard to
script, so its results are hard to reproduce.

STEMKit is for researchers who need a correct answer without installing
anything or sending data elsewhere, and who still want the result to be
reproducible. Its simulation set-up tools serve two groups:

- those learning GROMACS [@abraham2015], LAMMPS [@thompson2022] or PLUMED
  [@tribello2014; @plumed2019], who need to know what each setting does and why;
- experienced users, who want an input checked before a queued job fails on it.

# State of the field

MDAnalysis [@michaud-agrawal2011mdanalysis] and MDTraj [@mcgibbon2015mdtraj]
analyse trajectories from Python. CHARMM-GUI [@jo2008charmmgui] builds
simulation inputs on a web server, to which the structure is uploaded.
WebPlotDigitizer [@rohatgi_webplotdigitizer] digitises figures in the browser.
SciPy [@virtanen2020], statsmodels [@seabold2010], pandas [@mckinney2010] and
matplotlib [@hunter2007] serve general statistics and plotting. The simulation
programs check their own inputs, but only where they are installed, and their
messages assume the user knows the program. None of these offers the checks,
the explanations and the validated numerics below in one place that needs
nothing installed and keeps the data local.

STEMKit does not replace these tools. It brings together the checks the
simulation programs make, an explanation of every setting with a link to the
program's manual, and validated statistics, fitting and plotting. Where an
established library exists, STEMKit treats it as the reference its results must
agree with rather than as a dependency, which keeps the tools usable offline.

# Software design

The pages are thin: they read the form, call the library and draw the result.
The computation lives in `stemkit-core`, 42 domain modules that use no browser
interfaces (\autoref{fig:architecture}). Four vendored libraries (jStat, Papa
Parse, regression.js and bibtex-parse-js) are passed to the modules at start-up
rather than imported, so the same code runs in the browser, where the page
registers them, and under Node.js, where the package's entry point does. The
library is published on npm, and each release is archived on Zenodo.

![Architecture of STEMKit. Both hosts run the same core modules; the only
code specific to each host is the call that registers the vendored
libraries.\label{fig:architecture}](figures/architecture.png){ width=90% }

A numerical method re-implemented in JavaScript is worth having only if its
results are right, so each result is checked against an independent
implementation rather than against STEMKit's own expectations:

- statistics against SciPy and statsmodels, and fits against
  `scipy.optimize.curve_fit`;
- the generated figure scripts are run under matplotlib and their axis limits
  compared with the browser's preview, and the data cleaner's pandas scripts
  must give the page's output cell for cell;
- every preset of the GROMACS set-up passes `grompp` of releases 2022 to 2025;
- the LAMMPS input checker agrees with LAMMPS on 806 example inputs and 479
  deliberately broken copies, and the generated workflows run in LAMMPS;
- the PLUMED inputs are parsed by PLUMED 2.9, 2.10 and 2.11.

The reference data are generated from the programs' own sources rather than
typed by hand: the GROMACS option tables, the PLUMED keyword tables and the
LAMMPS command reference. The 5060 tests run in continuous integration on two
Node.js versions with Python installed, so the scripts are checked too. A
Content-Security-Policy on every page lets the browser itself refuse every
request except those the user triggers: a DOI lookup, a Protein Data Bank
download and, once a tutorial video is played, YouTube's player. No user data
or result leaves the browser, although the host of stemkit.net may log page
requests, as any web server does.

# Research impact statement

STEMKit was first released in 2026, so its uptake cannot yet be measured. It
contributes to research in four ways.

- **Analysis where data may not leave the machine.** Nothing is uploaded, so
  the tools can be used on unpublished, embargoed or confidential data.
- **Reproducible results from the browser,** through the scripts the tools
  write and the version-pinned library behind them.
- **More trustworthy numbers.** The validation exposed defects that had changed
  results in earlier versions, among them $p$-values floored at zero, the mass
  of haem iron taken as fluorine's, small-sample rank tests reported as
  significant when the exact test is not, and force-unit conversions off by
  factors of 10 and 25. Each is corrected, covered by a test and marked in the
  changelog, so that affected figures can be re-checked.
- **Simulations set up correctly at lower cost.** Every GROMACS, LAMMPS and
  PLUMED setting the tools write is explained, and existing inputs are checked
  before they are run.

The tools build no simulation systems, MDAnalysis remains the tool for scripted
trajectory analysis, and files much larger than a few hundred megabytes would
need a streaming reader that the library does not have.

# AI usage disclosure

The author conceived STEMKit and decided its scope and design: which tools to
build, what each should do, the methods they use, and the independent
references and programs each has to agree with. The author also tested the
tools and decided what was released. Claude (Anthropic), used through Claude
Code, assisted with the implementation, writing code, tests and documentation
to the author's specifications, and helped revise this paper. The correctness
of the software does not depend on the model: every numerical routine is tested
against an independent reference or against the programs themselves, the tests
run in continuous integration, and the author reviewed the results. The author
takes full responsibility for the software and this paper.

# Acknowledgements

I thank the maintainers of jStat, Papa Parse, regression.js, bibtex-parse-js,
Plotly, KaTeX, MathLive and 3Dmol.js, whose libraries STEMKit builds on, and the
GROMACS, LAMMPS and PLUMED developers, whose source code and documentation the
bundled reference tables are generated from.

# References
