There are 3 types of testing for each inplemented function:
* Doc testing;
* Whitebox testing (by making them in the same file as the code);
* Blackbox testing (by importing the code in another file).

Within the former two, there are two approaches:
* Edge case unit testing;
* (Proptesting)[https://docs.rs/proptest/latest/proptest/].

Those must be implemented in such a way to:
* Ensuring Correctness (On both trivial and edge cases);
* Graciously handle unhappy scenarios (garbage data);
* Ensuring unhappy inputs lead to unhappy outputs;

Besides that, a conjunction of configuration are set to reduce the panic possibilities.

For a more information on those decisions, watch those [NoBoilerplate](https://www.youtube.com/@NoBoilerplate) videos:
* [In Search of Code Purity](https://www.youtube.com/watch?v=voRBS0r4EyI)
* [Rust Tests Itself (kind of!)](https://www.youtube.com/watch?v=JIvKgSyvtxI)

Besides that, it is most important to grant the developer the option to access this crate debugging information while also granting minimal size on the crate's implementation.
For this, implementations required only for debugging are compiled only for testing.

Implementation wise, this means keeping those behind `#[cfg(test)]` or using `#[cfg_attr(test, derive(Debug, PartialEq))].
`