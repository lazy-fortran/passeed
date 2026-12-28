# passeed

A Pascal compiler that builds itself from a few bytes, on the way to Free Pascal, without C. This repository holds the plan, no code yet.

| Step | Written in | Translates | State |
|---|---|---|---|
| [fortseed](https://github.com/lazy-fortran/fortseed): seed, A1, A2, F0 | bytes, assembly | the Fortran of F0 | runs on three processors |
| Pa1 | Fortran of F0 | the Pascal of Pa2 | next, after Pa2 |
| Pa2 | Pascal | a subset of Pascal, itself | next |
| Pa3 … | Pascal | what Free Pascal needs | open |
| Free Pascal, downloaded | Pascal | Pascal | |

Each release of Free Pascal is [built with the one before](https://wiki.freepascal.org/Installing_the_Free_Pascal_Compiler). No path from source is known to us, so this would be the first.

## What Free Pascal needs

Counted in the compiler of version 3.2.2, 244 units:

| Part | Tokens |
|---|---:|
| common to all processors | 1,115,700 |
| x86-64 with its part in common with 32 bits | 175,600 |

It uses about 950 classes with 1,400 virtual and 1,800 overriding methods, 170 old objects, 150 sets, 640 lines with `ansistring`, 250 with real numbers, 30 `try`, 20 generics, 5 with assembly, and the units `sysutils`, `baseunix`,
`unix`, `math`, `dos`, `objects` and `strings`. Classes, sets and texts that manage their memory are therefore the main work.

## Plan

1. Pa2 in Pascal, with the size of its counterparts in [C](https://github.com/lazy-fortran/cseed), [Go](https://github.com/lazy-fortran/goseed) and [Ada](https://github.com/lazy-fortran/adaseed): integers, characters, arrays, records, `var` arguments, procedures inside procedures. Free Pascal builds it first.
2. Pa1 in the Fortran of F0, for exactly the Pascal of Pa2.
3. The next files in this order: units, pointers, sets, texts, classes, exceptions, real numbers.
4. Free Pascal translates itself, and the result is compared with a released one.

The [plan for all languages](https://github.com/lazy-fortran/fortseed/blob/main/docs/plan.md) puts this after Lua and C. The result is the command `fpc`. The repository also gets a list `steps` for FortOS.

Open: whether an older and smaller version of Free Pascal shortens the path by more than the additional versions cost.

Rules that all languages share: [fortseed](https://github.com/lazy-fortran/fortseed#rules-for-all-of-them).

Licensed under [MIT](LICENSE-MIT) or the [GPL](LICENSE-GPL-2) from version 2 on, the licence of the compiler Free Pascal, as you like (`MIT OR GPL-2.0-or-later`). MIT applies unless you choose the other one.

## Origin

Everything here was written for this project, by Christopher Albert with the help of AI programs. No code was copied or translated from another compiler. [Origin, prior art and licences](https://github.com/lazy-fortran/fortseed/blob/main/docs/origin.md) names the projects that built compilers from a few bytes before, above all [stage0](https://github.com/oriansj/stage0-posix), [GNU Mes](https://www.gnu.org/software/mes/) and [live-bootstrap](https://github.com/fosslinux/live-bootstrap), and the ideas that come from them.

## No warranty, no liability

This applies whichever licence you choose, and in addition to its own terms:

- Everything here is provided free of charge and as it is, without warranty of any kind, whether express or implied. That includes fitness for a purpose, freedom from errors, security and the rights of others.
- As far as the law permits, the authors and contributors are not liable for any damage, direct or indirect, that arises from this software, from its use, from programs made with it, or from the fact that it
  cannot be used. That includes lost data, lost profit, interrupted work, damaged devices and gaps in security.
- Nobody is obliged to give support, corrections or updates.
- You use it at your own risk and check yourself whether it suits your purpose. It is not made for uses where an error could endanger people, property or the environment.
