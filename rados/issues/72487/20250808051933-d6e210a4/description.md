Umbrella will be based on C++23, so we should replace TartanLlama’s `tl::expected` with the standard `std::expected`. The migration is mostly straightforward but requires handling a few API differences.

There are two main tasks for this issue:
1. Namespace change: Replace `tl::expected` to `std::expected` and `tl::unexpected` to `std::unexpected`
2. Monadic API renames, tl::expected offered a rich monadic interface early on, with functions like map, map_error, and_then, and or_else for fluent error/value handling. The initial C++23 std::expected lacked some of these, but later proposals (e.g., P2505R5) brought it in line with tl::expected, adding and_then, or_else, transform (replacing map), and transform_error (replacing map_error). The main difference now is the naming change for value and error transformations.

My investigation regarding compatibility analysis:
Our development and CI environments use GCC 13 and Clang 17, both of which fully support C++23 monadic operations for std::expected. (ref: https://en.cppreference.com/w/cpp/compiler_support.html). This ensures that all required functions are available. Currently, we do not use monadic operations in Umbrella, so there is no functional impact. Future code can safely use the standard monadic API.
