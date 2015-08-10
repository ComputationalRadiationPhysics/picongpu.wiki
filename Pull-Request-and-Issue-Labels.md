You are here: [[Home|Home]] > [[Maintainer Documentation|Maintainer Documentation]] > Pull Request and Issue Labels

***

These are the meaning so labels that should be used to work with issues and pull requests:

### Regarding the PR/Issue itself

- `question`: the issue is a question. add the milestone regarding to the version of the code that is discussed (usually the current open milestone that is closed next or the last stable release's milestone).
- `duplicate`: the PR/issue *itself* was is open (in an other). Link the previous one, add the label and close.
- `outdated/wontfix`: the PR/issue is not up-to-date (concerning old code, etc.) or unfixable (out-of-scope, not in the goals of the project/lib, concepts broadly missing, etc.)
- `wait-4-author/WIP`: used to signal that the author is still working on it or needs to add/refactor the code during reviews. encourage authors to prefix their PR with `[WIP] ...` instead since they can change this themselves.

### Regarding the code/change

- `warning`: code produces/produced a warning
- `bug`: a bug in the code
- `affects master`: a bug that affects the latest stable release
- `backported to master`: if the patch was backported to create a new stable release (revision), the responsible maintainer sets this flag after the backport
- `C++11 compatibility`: changes/adds code to be compatible with the C++11 standard (after we switched to C++11 one would see this as bugs), see #1004
- `C++11 feature`: needs C++11 support, will only be necessary as soon as we open the C++11-feature merge window, see #1004
- `libPMacc`: in libPMacc
- `core`: in elementary PIConGPU routines (e.g., initalization)
- `plugin`: in a PIConGPU plugin
- `examples`: affects a PIConGPU example (or with the `libPMacc` flag + `examples` for GoL)
- `documentation`: regarding documentation or wiki discussions
- `feature`: new functionality
- `refactoring`: code change to improve performance or to unify a concept
- `tools`: scripts and CMake