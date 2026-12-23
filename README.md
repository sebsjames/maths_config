# A config class for Seb's maths library

![Mac OS with LLVM Clang](https://github.com/sebsjames/maths_config/actions/workflows/mac-cmakeninja-clang.yml/badge.svg)
![Windows with VisualStudio](https://github.com/sebsjames/maths_config/actions/workflows/cmake-windows-latest.yml/badge.svg)
![GCC 15](https://github.com/sebsjames/maths_config/actions/workflows/ubuntu-cmakeninja-gcc15.yml/badge.svg)
![GCC 16](https://github.com/sebsjames/maths_config/actions/workflows/ubuntu-cmakeninja-gcc16.yml/badge.svg)
![Clang 18](https://github.com/sebsjames/maths_config/actions/workflows/ubuntu-cmakeninja-clang18.yml/badge.svg)
![Clang 20](https://github.com/sebsjames/maths_config/actions/workflows/ubuntu-cmakeninja-clang20.yml/badge.svg)
![Clang 22](https://github.com/sebsjames/maths_config/actions/workflows/ubuntu-cmakeninja-clang22.yml/badge.svg)

This repository contains `sm::config`, a C++-20 module that reads JSON-encoded configuration files for numerical simulations.
It is a component in many of Seb's scientific programs.

## Dependencies

`sm::config` uses `nlohmann::json` to read/write JSON. The nlohmann code is compiled as a module. It also uses `sm::vec` and `sm::vvec`, so it requires sebsjames/maths.

## Build requirements

The build requirements are the same as sebsjames/maths, so see that readme for details. The build process is identical.
