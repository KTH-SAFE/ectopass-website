---
date: '2026-10-29T10:31:30+01:00'
draft: false
title: 'SymCrypt'
weight: 20
---

[SymCrypt](https://github.com/microsoft/symcrypt) is a cryptographic function library currently used by Windows.

SymCrypt is mitigating against Spectre-V1 by compiling with the Speculative Load Hardening flag of Clang (`-mllvm -x86-speculative-load-hardening`).

After removing false positives, Ectopass found seven files with Spectre-V1 vulnerabilities (when disabling the SLH option). The results of the performance tests were compared with a version of SymCrypt without SLH. A mean overhead of only 11% was observed with SLH activated only on the files with vulnerabilities compared with 48% when activated on all files.

---

To go in a bit more detail:

SymCrypt was first compiled using [the shim script](/docs/using/#integration-in-larger-projects) as a compiler which would produce LLVM IR files with Clang as well as the object files. LLVM IR is the input needed for Ectopass to run. The same compilation flags of the Release build were used to produce those, with the `-g` option added.

Ectopass was then executed on each of those files. In total 17 files containing Spectre-V1 vulnerabilities were found.
The results were manually reviewed and some false positives removed because:

- the indexing variable can not be controlled by an attacker (which is assumed by default by the tool for all parameters)
- the gadget is located inside a `SYMCRYPT_ASSERT` macro, compiled out in `Release` builds
- the indexing variable is the return value of a function and assumed trusted.

After this manual filtering, seven files were found with potential vulnerabilities. Here is one example:

At line 446 of [`lib/composite_mldsa.c`](https://github.com/microsoft/SymCrypt/blob/286762b7730e2b780678f5ab11fef2b1bad639e0/lib/composite_mldsa.c#L446). The double pointer access (`pkCompositeMlDsakey->pParams->eCurveId`) could leak the value `pkCompositeMlDsakey->pParams` via a cache side-channel timing attack. Since this value can be set by the attacker before calling this function, it might be seen as a Spectre-V1 gadget.
The exploitation itself might not be feasible depending on where the function is used, on which processor and on what executing context.

The build script was modified with new options to only activate SLH on the files with vulnerabilities like the following:

```cmake
set_source_files_properties(file.c PROPERTIES COMPILE_OPTIONS "-mllvm;-x86-speculative-load-hardening")
```

Three versions of the library were compiled:
- one with SLH disabled
- one with SLH enabled on all files (the default)
- one with selective SLH, enabled only on the files with detected vulnerabilities

The performance test results were parsed for each test and the overhead of the SLH and selective-SLH versions were calculated.

The following graph s produced. When calculating the mean overhead over all tests, there is 48% with the SLH and 11% with the selective SLH version.

![symcrypt results](/static/images/symcrypt_plot.png)
