# Coverage

![A file with coverage marks in the margin, changed lines marked, and shares in the tree](https://raw.githubusercontent.com/adeptum-labs/spyc/master/docs/code.svg)

spyc reads LCOV, Cobertura, JaCoCo XML and Go cover profiles. Reports are recognised by their content and looked for by
their usual names (`lcov.info`, `coverage.xml`, `jacoco.xml`, `jacocoTestReport.xml`, `cover.out` and so on) up to six
directories down, build output included; `--coverage FILE` names them instead and may be given more than once. Several
reports of a project are merged, and a line counts as often as its most thorough report says. Reports are read whole,
so one over 32 MB is skipped.

## What is shown

In the margin a filled circle (green) is a line that ran, a half one (yellow) a line where some branch was never taken,
and an empty one (red) a line that never ran. The status bar gives the share of the lines of the open file that ran,
and says `(stale)` when the file is newer than its report. The tree shows the share after each file and directory,
and the overview the total. `c` hides and shows the margin and the tree shares, and the choice is remembered.

## Paths

The paths of a report may be relative, absolute in another checkout, Java package paths or Go import paths; they are
matched to the files of the project by their ends. Reports are read again with `R`.
