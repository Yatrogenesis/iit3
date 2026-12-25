# iit

Unfinished code for Integrated Information Theory (IIT) 3.0.
This repository holds the source of the crate [`iit`](https://crates.io/crates/iit).

**Do not use the results of this crate.** The function that must read the transition probability matrix was never
implemented. It returns a uniform probability for every system and every state. For this reason, the exact value of Phi
is always 0 and no concept is ever found. If you published or used a value of Phi from this crate, it is not valid.

Version 0.1.2 is a notice. It corrects the documentation and the package metadata. It does not change any numerical result.
Versions 0.1.0 and 0.1.1 have been yanked from crates.io.

For IIT 4.0 there is a separate crate, [`iit4`](https://crates.io/crates/iit4). IIT 3.0 and IIT 4.0 are different theories
and give different values, so `iit4` is not a direct replacement.

## Known defects

All of these were measured with the published version 0.1.1.

- **`calculate_phi` with the exact method returns 0 for every system.** This was measured for two elements that copy each
  other, an OR-COPY-XOR system, a cycle of three elements and a fully connected parity system of four elements.
  `identify_concepts` finds no concept with a Phi above 0 in any of them. The cause is `compute_conditional_prob` in
  `src/repertoire.rs`, which ignores the matrix and the state.
- **`set_connection` does not change the transition matrix.** The default matrix is uniform.
- **`earth_movers_distance`** returns the total variation distance. It does not use the Hamming distance between states that
  IIT 3.0 requires. Between the states 00 and 11 it returns 1; the correct value is 2.
- **The spectral method depends on the numbering of the elements.** The same cycle of three elements gives 1 or 1.414.
- **The geometric, spectral, mean field and tau methods are not approximations of Phi.** They are simple formulas on the
  connection matrix, or on the mean state and the number of connections. None of them reads the transition matrix.

The tests of this crate did not find these defects because none of them compares Phi with a known value.

## License

MIT OR Apache-2.0.
