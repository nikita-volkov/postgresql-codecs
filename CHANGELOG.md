# Upcoming

- Initial release.
- Upgraded to `postgresql-types` v0.2 and `postgresql-types-algebra` v0.4, adapting to the range-type redesign upstream. Range values over plain Haskell types (e.g. `Scientific`) are now lifted from the wrapper-typed ranges, since the new upstream API constructs ranges only over proper range-element types.
