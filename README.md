# rattle-rand

Deterministic PRNGs (`SplitMix64`, `Xoshiro256StarStar`, `Pcg64Mcg`), RFC 8439 `ChaCha20Rng` CSPRNG, Lemire unbiased ranges, Fisher-Yates shuffle, Box-Muller Gaussian, Vitter reservoir & Walker-Vose Alias sampling — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_rand`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_rand_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
