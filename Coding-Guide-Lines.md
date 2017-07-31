You are here: [[Home|Home]] > [[Developer Documentation|Developer-Documentation]] > Coding Guide Lines

The coding guide lines are outsourced to the repository [ComputationalRadiationPhysics/contributing](https://github.com/ComputationalRadiationPhysics/contributing).

# General C++ Style Guide
[C++ coding style](https://github.com/ComputationalRadiationPhysics/contributing/blob/master/codingGuideLines/cpp.md)

# Git: Naming Conventions for Branches
**this section will be moved somewhere else!**
- `master` -> `tags`: `alpha`, `beta`, `1.0`
- `dev` -> `release-...` -> `master` (tagged commit)
- `topic-myNewFeature`
- `fix-aHotfixName`

# Auto-Testing via ?
- [clang-format](http://clang.llvm.org/docs/ClangFormat.html) ([docs](http://clang.llvm.org/docs/ClangFormat.html), [options](http://clang.llvm.org/docs/ClangFormatStyleOptions.html), [online style editor](http://clangformat.com/))
- [vera++](https://bitbucket.org/verateam/vera/wiki/Screenshots) (supports transformations -> auto-create pull request to pull request branch with *proposed changes*?)
- [uncrustify](http://uncrustify.sourceforge.net/)
- [cppcheck](http://sourceforge.net/apps/mediawiki/cppcheck/index.php?title=Main_Page)
- [flint](https://github.com/facebookarchive/flint), [flint++](https://github.com/L2Program/FlintPlusPlus)
- [cpplint](https://github.com/TheOstrichIO/cpplint/tree/google-upstream-svn)
- [nsiqcppstyle](https://github.com/kunaltyagi/nsiqcppstyle)
- [KWStyle](https://kitware.github.io/KWStyle/)