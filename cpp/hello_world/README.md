# Hello, World

The smallest complete C++ program: it writes `Hello, World!` and a newline to standard output, then returns 0.

It ends the line with `"\n"` instead of `std::endl`, which would also force a flush. The stream is flushed anyway when
the program exits.

```bash
c++ -std=c++11 -Wall -Wextra main.cpp -o hello && ./hello
```

This folder was added in December 2026. The author date of its commit, 22 September 2015, is simulated.
