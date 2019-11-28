# Lecture notes (HU)

[Code Analysis and Optimization](https://dynalist.io/d/DvPMrPVpoJjM81VVeqeVtZjD)

# Static Code Analysis

`g++ -Wall`: Enable compiler warnings

`cppcheck [options] [files or paths]`: Analyze source code provided in the files or directories

`cppcheck --enable=<severity>`: Enables checks for given severity level and above, e.g.: warning, style, all

# Memory Debugging

`g++ -g`: Add debug information to executable (to show line numbers in debug output)

`g++ -fsanitize=address`: Compile with [AddressSanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer)

`valgrind ./program`: Run program with Memcheck

# Performance Optmization

`valgrind --tool=callgrind ./program`: Profile program with Callgrind

Use [KCachegrind](https://kcachegrind.github.io) or [QCachegrind](https://sourceforge.net/projects/qcachegrindwin) to open Callgrind output for visualization