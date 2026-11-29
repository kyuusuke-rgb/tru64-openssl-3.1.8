# OpenSSL 3.1.8 for Tru64 UNIX V5.1B / Alpha

Native build, validation record, and runtime package of **OpenSSL 3.1.8** for **Tru64 UNIX V5.1B on Alpha**.

This port was built and validated natively on a physical Alpha system using GCC 4.8.5.

The repository preserves the runtime archive, Tru64 compatibility changes, build and test logs, dependency information, checksums, and reproduction notes.

## Status

- OpenSSL 3.1.8 native build: **successful**
- Installed runtime under `/usr/local/ssl3`: **verified**
- Default Provider: **active**
- Legacy Provider: **active**
- TLS 1.3 connection to GitHub: **verified**
- RSA, ECDSA, AES, SHA, RAND, X.509: **verified**
- Full upstream regression baseline: **259 files / 2,938 tests**
- Runtime archive: **created and integrity-tested**

## Validated environment

- Physical Alpha system
- Tru64 UNIX V5.1B (Rev. 2650)
- Alpha EV56-class hardware
- GCC 4.8.5
- Perl 5.20.3
- Tru64 native assembler and linker
- `/usr/ccs/bin/ar`
- `/usr/ccs/bin/ranlib`

## Installed version

```text
OpenSSL 3.1.8 11 Feb 2025
Library: OpenSSL 3.1.8 11 Feb 2025
Built on: Sun Nov 29 02:03:10 2026 UTC
Platform: tru64-alpha-gcc
Compiler: gcc -std=c9x -pthread -O3 -DOPENSSL_PIC -D_XOPEN_SOURCE=500 -D_OSF_SOURCE -DOPENSSL_BUILDING_OPENSSL -DNDEBUG
OPENSSLDIR: /usr/local/ssl3/ssl
ENGINESDIR: /usr/local/ssl3/lib/engines-3
MODULESDIR: /usr/local/ssl3/lib/ossl-modules
```

## Build configuration

The build used the upstream `tru64-alpha-gcc` target and a separate installation prefix.

```sh
perl ./Configure tru64-alpha-gcc \
  no-shared \
  --with-rand-seed=devrandom \
  --prefix=/usr/local/ssl3 \
  AR=/usr/ccs/bin/ar \
  RANLIB=/usr/ccs/bin/ranlib
```

Build:

```sh
make -j1
```

Install:

```sh
make install
```

## Tru64 compatibility changes

The OpenSSL libraries and command-line application built after two small compatibility changes in test code.

### Integer conversion functions

Tru64 libc does not provide `strtoimax()` and `strtoumax()`.

The affected OpenSSL test code was adjusted to use `strtol()` and `strtoul()`, which match Alpha Tru64's 64-bit `long` and `unsigned long` types.

### `complex.h` test assumption

The Tru64 environment does not provide the modern C complex-number support expected by one RSA test.

The unsupported test path was excluded for `__osf__`. This change affects test compatibility and does not remove RSA functionality from OpenSSL itself.

## Functional validation

The following operations were validated on the physical Alpha system:

- OpenSSL CLI startup and `version -a`
- Default Provider loading
- Legacy Provider loading
- Random-byte generation
- SHA-256 and SHA-512 digests
- AES-256-CBC encryption and decryption with PBKDF2
- RSA-2048 key generation
- RSA signing and verification
- ECDSA P-256 key generation
- ECDSA signing and verification
- X.509 self-signed certificate generation and verification
- TLS 1.3 external connection
- Performance measurements with `openssl speed`

## TLS 1.3 validation

A live connection to GitHub completed with:

```text
Protocol: TLSv1.3
Cipher: TLS_AES_128_GCM_SHA256
Key exchange: X25519, 253 bits
Certificate signature: ECDSA with SHA-256
```

The TLS handshake succeeded. Public CA verification requires a trusted CA bundle to be configured under the OpenSSL 3 installation.

A CA trust bundle is not included in this runtime archive.

## Provider validation

Default Provider:

```sh
/usr/local/ssl3/bin/openssl list -providers
```

Expected result:

```text
default
  version: 3.1.8
  status: active
```

Default and Legacy Providers:

```sh
LD_LIBRARY_PATH=/usr/local/ssl3/lib/tru64-runtime:/usr/shlib \
/usr/local/ssl3/bin/openssl list -providers \
  -provider legacy \
  -provider default
```

Expected result:

```text
default  active
legacy   active
```

## Regression-test results

The full upstream test suite completed on the physical Alpha system.

```text
Files: 259
Tests: 2,938
Wallclock: 15,443 seconds, approximately 4 hours 17 minutes
Initial failed recipes: 4
```

The initial failed recipes were classified as follows.

### `02-test_lhash.t`

The first run failed after the lhash stress test exhausted memory at approximately 1,957,131 entries.

The active Tru64 process limits were:

```text
per_proc_data_size = 134217728
max_per_proc_data_size = 1073741824
```

The default 128 MiB process data limit was increased permanently to 1 GiB in `/etc/sysconfigtab`:

```text
proc:
        per_proc_data_size = 1073741824
        max_per_proc_data_size = 1073741824
```

After rebooting, the individual test passed:

```text
02-test_lhash.t .. ok
All tests successful.
Result: PASS
```

This failure was caused by the Tru64 process data limit, not by an OpenSSL lhash defect.

### `03-test_params_api.t`

The failure is limited to `test_param_time_t`.

The observed differences are in the upper or unused bytes of converted `time_t` values, consistent with sign-extension or zero-extension differences on Tru64.

The failure does not indicate a failure of the cryptographic primitive implementations.

### `04-test_params_conversion.t`

The test stops while parsing a double value in `native_types.txt`:

```text
Line 336: extra characters at end 'inf' for double
```

This is recorded as a Tru64 libc floating-point string-conversion difference involving `inf`.

### `80-test_cmp_http.t`

The individual recipe completed six subtests:

```text
Passed: 5
Failed: 1
```

The only failure was the IPv6 loopback case:

```text
Server: [::1]:1041
Result: connect timeout
```

The recipe itself identifies this case as unsupported by some host IP configurations. IPv4 CMP/HTTP cases completed, and the separate CMP fuzz test passed.

## Performance samples

Representative measurements from the physical Alpha system include:

```text
AES-128-CBC, 16 KiB: 14.138 MB/s
AES-256-CBC, 16 KiB: 10.901 MB/s
SHA-256, 16 KiB:     11.879 MB/s
RSA-2048:            20.7 sign/s, 736.8 verify/s
ECDSA P-256:         75.5 sign/s, 90.5 verify/s
```

These figures are validation data for this hardware and build. They are not general performance guarantees for every Alpha system.

## Runtime dependencies

### OpenSSL CLI

`odump -Dl /usr/local/ssl3/bin/openssl` reports only Tru64 system libraries:

```text
librt.so
libpthread.so
libmach.so
libexc.so
libc.so
```

The build uses `no-shared`, so the OpenSSL CLI does not require `libcrypto.so` or `libssl.so`.

Static development libraries are included:

```text
/usr/local/ssl3/lib/libcrypto.a
/usr/local/ssl3/lib/libssl.a
```

### Legacy Provider

The Legacy Provider is installed as:

```text
/usr/local/ssl3/lib/ossl-modules/legacy.so
```

It requires:

```text
libgcc_s.so.1
```

The required GCC runtime library is bundled in:

```text
/usr/local/ssl3/lib/tru64-runtime/libgcc_s.so.1
```

The bundled `libgcc_s.so.1` depends only on the Tru64 system `libc.so`.

GCC 4.8.5 does not need to be installed separately on the target system when the bundled runtime library and the documented `LD_LIBRARY_PATH` are used.

## Runtime archive

```text
openssl-3.1.8-tru64-alpha-runtime.tar.gz
```

SHA-256:

```text
aa647f6eeab1eebc2852a43ecad95d24def8b81d565057b9e8bb1f53192a58fa
```

Archive integrity was checked with:

```sh
gzip -t openssl-3.1.8-tru64-alpha-runtime.tar.gz
```

Result:

```text
0
```

## Runtime archive layout

The archive contains the complete `/usr/local/ssl3` prefix, including:

```text
ssl3/
  bin/
    openssl
  include/
  lib/
    libcrypto.a
    libssl.a
    pkgconfig/
    ossl-modules/
      legacy.so
    tru64-runtime/
      libgcc_s.so.1
  ssl/
    openssl.cnf
    openssl.cnf.dist
    ct_log_list.cnf
    certs/
    private/
    misc/
  share/
    doc/
    man/
```

## Installation

Review the archive before installation.

Install under `/usr/local`:

```sh
cd /usr/local
gzip -dc /path/to/openssl-3.1.8-tru64-alpha-runtime.tar.gz | tar xf -
```

Set the runtime path required by the Legacy Provider:

```sh
LD_LIBRARY_PATH=/usr/local/ssl3/lib/tru64-runtime:/usr/shlib:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH
```

Verify the installation:

```sh
/usr/local/ssl3/bin/openssl version -a
/usr/local/ssl3/bin/openssl list -providers
/usr/local/ssl3/bin/openssl list -providers \
  -provider legacy \
  -provider default
```

## CA trust store

A public CA trust bundle is not bundled.

To validate public HTTPS certificates, install or reference a current CA bundle and configure it for the OpenSSL 3 installation.

Example:

```sh
/usr/local/ssl3/bin/openssl s_client \
  -connect github.com:443 \
  -servername github.com \
  -CAfile /path/to/cacert.pem \
  -verify_return_error \
  </dev/null
```

## Repository contents

The repository is intended to preserve:

- `README.md`
- Tru64 compatibility patches
- configure command and build notes
- build log
- full test-suite log
- individual lhash, parameter, and CMP/HTTP test logs
- runtime dependency records
- runtime archive checksum
- reproduction and installation instructions

The binary runtime archive is best distributed as a GitHub Release asset, while the repository retains the readable documentation, patches, logs, and checksums.

## Known limitations

- A CA trust bundle is not included.
- IPv6 loopback testing failed on the validation host configuration.
- Two parameter conversion recipes exhibit Tru64-specific type or libc differences.
- Stack and process limits on default Tru64 installations may be too small for modern stress tests.
- The build has not been validated on every Alpha CPU model or every Tru64 patch level.

## Purpose

This port is part of an effort to preserve and modernize the native development environment available to Tru64 UNIX users on Alpha.

OpenSSL 3.1.8 provides a usable OpenSSL 3 provider architecture and API base for additional modern software ports, while OpenSSL 1.1.1 can remain installed separately for existing software.

Please preserve the checksums, compatibility patches, build logs, and test records alongside redistributed binaries whenever possible.
