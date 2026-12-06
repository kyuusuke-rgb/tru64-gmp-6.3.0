# GMP 6.3.0 for Tru64 UNIX V5.1B / Alpha EV56

Native build and portable development/runtime package of GNU MP 6.3.0
for Tru64 UNIX V5.1B on Alpha.

## Validated environment

- Physical Alpha600-class system
- Alpha EV56
- Tru64 UNIX V5.1B
- GCC 4.9.4
- GMP 6.3.0

Compiler:

    /usr/local/gcc494/bin/gcc -std=gnu99

Compiler flags:

    -O2 -mcpu=ev56

Configure detected:

    Host type: alphaev56-dec-osf5.1b
    ABI: standard
    Static libraries: yes
    Shared libraries: yes

GMP selected Alpha-specific mpn assembly and the EV5 parameter set,
including mpn/alpha/ev5/gmp-mparam.h.

## Installation

The validated installation is located under:

    /usr/local/gmp630

Installed components include:

    include/gmp.h
    lib/libgmp.a
    lib/libgmp.so
    lib/libgmp.so.10
    lib/libgmp.so.15.5.0

## Test suite

The upstream GMP 6.3.0 test suite completed successfully on the physical
Alpha EV56 system.

Combined test results:

    TOTAL: 178
    PASS: 177
    SKIP: 1
    XFAIL: 0
    FAIL: 0
    XPASS: 0
    ERROR: 0

## Installed-library validation

An external test program was compiled and linked against the installed
/usr/local/gmp630 headers and shared library.

Runtime output:

    GMP runtime version: 6.3.0
    2^256 = 115792089237316195423570985008687907853269984665640564039457584007913129639936

This verifies compile, link, runtime loading, and basic arbitrary-precision
integer operation using the installed GMP 6.3.0 environment.

## Portable package

The portable development/runtime package is:

    gmp-6.3.0-tru64-alphaev56-portable.tar.gz

It contains:

    include/gmp.h
    lib/libgmp.a
    lib/libgmp.so -> libgmp.so.15.5.0
    lib/libgmp.so.10 -> libgmp.so.15.5.0
    lib/libgmp.so.15.5.0

It also contains the applicable upstream COPYING and README material.

## SHA256

    194b7cc7bfa370f3abed22faa79d78de912854d2dbc95f9392ce426e6629af12  gmp-6.3.0-tru64-alphaev56-portable.tar.gz

The checksum is also preserved in:

    checksums/SHA256SUMS

## License

GNU MP retains its upstream copyright and licensing terms.

The license material from the GMP 6.3.0 source distribution is preserved
under:

    licenses/

## Purpose

This port provides a modern arbitrary-precision arithmetic library for
native software development on Tru64 UNIX / Alpha while preserving the
existing historical operating-system environment.
