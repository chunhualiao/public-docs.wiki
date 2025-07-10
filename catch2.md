Catch2 is primarily a header-only library, especially in versions 2.x (which your project uses). This means you do not need to build or link against a separate Catch2 library binary; you simply include the appropriate header(s) in your test source files.

However, there is one important caveat: although Catch2 is header-only, you must provide a single translation unit (source file) in your test suite that defines either `#define CATCH_CONFIG_MAIN` or `#define CATCH_CONFIG_RUNNER` before including `catch.hpp`. This causes Catch2 to generate the `main()` function and all the necessary symbol definitions for the test runner. All other test files should just include `catch.hpp` (without the macro) to use the test macros.

In summary:
- Yes, Catch2 is header-only (no separate library to link).
- You must provide a main implementation as described above for your test executables to link and run.

If you need guidance on how to structure your test files or CMake setup for Catch2, let me know!