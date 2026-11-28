# The Bedi–Suagee arrow-matrix Hessian rank

This work is preserved in the [supporting research archive](https://github.com/4ndrxxs/formal-combinatorics/blob/main/archive/README.md#permanent-and-hessian-results).

Does the Hessian rank observed in Remark 2.2.18 at orders 3 through 25 extend to all orders?

## Theorem

For every order m at least two over a field of characteristic different from two, the Hessian rank of the Bedi–Suagee arrow matrix is m squared minus m plus two.

## Proof

The main Lean files are listed in reading order.

- [PermanentArrowRank](verification/permanent/PermanentArrowRank.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://eccc.weizmann.ac.il/report/2024/015/download/)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
