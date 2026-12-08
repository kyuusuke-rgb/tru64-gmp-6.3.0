# GMP 6.3.0 for Tru64 UNIX V5.1B / Alpha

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


## Alpha EV67 Build (ES40)

GMP 6.3.0 was also built and validated natively on
Tru64 UNIX V5.1B using the ES40 emulator.

### Build Environment

- Platform: ES40 emulator
- Target: alphaev68-dec-osf5.1b
- CPU optimization: Alpha EV67
- Compiler: GCC 4.9.4 EV67
- Compiler flags: -O2 -mcpu=ev67
- ABI: standard
- Static libraries: yes
- Shared libraries: yes
- Installation prefix: /usr/local/gmp630

### Alpha EV67 Assembly

GMP selected the following optimized assembly paths:

    alpha/ev67
    alpha/ev6
    alpha

The Tru64 native assembler requires an explicit architecture
selection for EV67-specific instructions such as ctpop.

The following option was added to CCAS in mpn/Makefile:

    -Wa,-arch,ev67

The native Tru64 archiver tools were used:

    AR=/usr/bin/ar
    RANLIB=/usr/bin/ranlib

No GMP source-code modifications were required.

### Test Results

The upstream GMP 6.3.0 test suite completed successfully.

    TOTAL: 178
    PASS: 177
    SKIP: 1
    XFAIL: 0
    FAIL: 0
    XPASS: 0
    ERROR: 0

These results match the physical Alpha EV56 validation.

### Installed Library Validation

The installed shared library was tested using GCC 4.9.4 EV67.

    GMP runtime version: 6.3.0

    2^256 = 115792089237316195423570985008687907853269984665640564039457584007913129639936

The test completed successfully with exit status 0.

### EV67 Recovery Packages

Runtime installation:

    gmp-6.3.0-tru64-alphaev67-runtime.tar.gz

Validated build tree:

    gmp-6.3.0-tru64-alphaev67-build-PASS.tar.gz

The runtime archive preserves the installation under:

    /usr/local/gmp630

The build archive preserves the configured build tree,
including the EV67 assembler workaround.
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
