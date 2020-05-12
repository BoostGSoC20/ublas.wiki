## New Build Matrix

### Introduction
The current Boost.uBLAS CI service did not cover many compilers nor different OS. The service is also fragmented for instance AppVeyor runs Windows CI and Travis runs Linux CI. So, I planned to add the new build matrix for the CI so that our code is extensively tested and all CI runs are in one place. We have agreed to use Github Actions as our CI provider because it has all the OS and it is official Github's CI

#### Linux: GCC

  * 7.3.0 (Lowest supported for old devices)
  * 8.1.0 (For newer devices debian default)
  * 9.1.0 (Ubuntu 20.04 LTS default GCC version)
  * 10.1 (For C++20 and Arch Linux default GCC version)

#### Linux: clang

  * 6.0.0 (Lowest supported for old devices)
  * 8.0.1 (debian newer)
  * 9.0.1 (ubuntu default)
  * 10.0.0 (Arch linux default)

#### Windows: MSVC

  * 19.14 (Lowest supported MSVC as of now)
  * 19.24 (Latest MSVC as of today)

#### Apple: Xcode

  * macOS 10.15 XCode toolchain
  * *macOS 10.14 (Github actions do not provide this image yet but in future could be added)*

#### C++ Standards
Each of the above compilers will be running in 3 standards:

  * C++11 (Legacy)
  * C++17 (with Tensor Support)
  * C++20 (if and only if compiler supports concepts)

All these will run in parallel and hence should not take much time. If you want to purge any compiler from this list or add one, please let me know.

## Other Enhancements

### Clang Format
Code style is a very important tool for an open-source project as it makes the source code consistent and more readable. As of now, there is no agreed-upon style for uBLAS. In this work, I do not propose a new code style but suggest we use [clang-format](https://clang.llvm.org/docs/ClangFormat.html) for the formatting.

#### Check Code formatting upon `git push` and Auto PR to fix it
`git push` starts the CI to check for compilation and now it will also check for code formatting using the `.clang-format` file in the root of the Boost.uBLAS repository. If the code format does not confer to the style, the CI will fail. In the case of a Pull Request, the failed CI will not allow PR to be merged.

I also wish to add an auto PR bot which will create a Pull Request in the Boost.uBLAS repository with the fixed code style, and in case of a Pull request that does not confer to the style, the bot will create a PR to the PR's author's branch with the fix, this way new contributors even without installing clang-format can propose correctly formatted code.

### Clang Tidy
A static analysis tool is a great option when it comes to checking the quality of code. I also plan to add a new action within the CI that runs [clang-tidy](https://clang.llvm.org/extra/clang-tidy/checks/llvm-namespace-comment.html) checks as per `BOOST` standards. This way we can catch all the semantic issues easily.

#### Clang Tidy check on PR
This check comes in very useful with PR and it quickly lets us know that standard of the PR. When a PR will be proposed, clang-tidy will comment in PR the clang-tidy generated report which can be checked by the reviewer.

## Status of work

You can track the progress of all the above-mentioned feature at [this project kanban board](https://github.com/BoostGSoC20/ublas/projects)