# TinySwift Research Document 08: Risk Register

**Document ID**: TS-RES-08
**Version**: 1.0
**Date**: 2026-03-09
**Status**: Draft
**Related Documents**: TS-RES-01 (Compiler Audit), TS-RES-02 (Deletion/Modification Plan), TS-RES-04 (Existentials/Metadata/Builtins), TS-RES-05 (Grammar Subset Spec), TS-RES-06 (Competitive Analysis), TS-RES-07 (Build System Plan)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Risk Scoring Methodology](#2-risk-scoring-methodology)
3. [Individual Risk Entries](#3-individual-risk-entries)
   - [R-01: ARC Removal Cascade Failures](#risk-r-01-arc-removal-cascade-failures)
   - [R-02: Upstream Swift Divergence](#risk-r-02-upstream-swift-divergence)
   - [R-03: Ownership Checker Soundness Gaps](#risk-r-03-ownership-checker-soundness-gaps)
   - [R-04: Build System Complexity](#risk-r-04-build-system-complexity)
   - [R-05: Stdlib Bootstrap Circularity](#risk-r-05-stdlib-bootstrap-circularity)
   - [R-06: LLVM Backend Assumptions](#risk-r-06-llvm-backend-assumptions)
   - [R-07: WebAssembly Target Limitations](#risk-r-07-webassembly-target-limitations)
   - [R-08: Developer Adoption Risk](#risk-r-08-developer-adoption-risk)
   - [R-09: Test Infrastructure Gap](#risk-r-09-test-infrastructure-gap)
   - [R-10: Performance Regression from Monomorphization](#risk-r-10-performance-regression-from-monomorphization)
   - [R-11: Sema Constraint Solver Breakage](#risk-r-11-sema-constraint-solver-breakage)
   - [R-12: SIL Instruction Set Integrity After ARC Stripping](#risk-r-12-sil-instruction-set-integrity-after-arc-stripping)
   - [R-13: C FFI Replacement Insufficiency](#risk-r-13-c-ffi-replacement-insufficiency)
   - [R-14: Module Serialization Format Incompatibility](#risk-r-14-module-serialization-format-incompatibility)
4. [Risk Heat Map](#4-risk-heat-map)
5. [Top 5 Risks Summary](#5-top-5-risks-summary)
6. [Risk Monitoring Schedule](#6-risk-monitoring-schedule)
7. [Risk Dependencies](#7-risk-dependencies)
8. [Cross-Reference Matrix: Top 10 Modifications to Risks](#8-cross-reference-matrix-top-10-modifications-to-risks)
9. [Appendix A: Risk Scoring Rubric](#appendix-a-risk-scoring-rubric)

---

## 1. Executive Summary

This document is the comprehensive Risk Register for the TinySwift project -- a fork of
`swiftlang/swift` (pinned to `swift-6.1-RELEASE`) that eliminates classes, ARC, Objective-C
interoperability, and runtime metadata to produce a value-type-only, ownership-based embedded
compiler.

TinySwift is an ambitious undertaking that requires modifying or deleting approximately
545,000 lines of C++ across the Swift compiler codebase (per TS-RES-02). The scope of
changes spans every stage of the compilation pipeline: parsing, semantic analysis, SIL
generation, SIL optimization, LLVM IR generation, the standard library, and the build
system. Each of these areas carries risk.

This register identifies, analyzes, and prioritizes **14 risks** across four categories:

| Category       | Count | Highest Score |
|---------------|-------|---------------|
| Technical     | 10    | 9 (Critical)  |
| Organizational| 2     | 6 (High)      |
| External      | 1     | 6 (High)      |
| Schedule      | 1     | 6 (High)      |

**Key findings:**

- **Three risks score at Critical level (9/9):** ARC Removal Cascade Failures (R-01),
  Ownership Checker Soundness Gaps (R-03), and Sema Constraint Solver Breakage (R-11).
  These three risks individually threaten project viability and in combination could be
  catastrophic.
- **Five risks score at High level (6/9):** Upstream Swift Divergence (R-02), Build System
  Complexity (R-04), Stdlib Bootstrap Circularity (R-05), Test Infrastructure Gap (R-09),
  and SIL Instruction Set Integrity (R-12).
- **Risk compounding is significant:** R-01 and R-12 reinforce each other (ARC removal
  corrupts SIL pipeline integrity), and R-03 and R-09 compound (soundness gaps are harder
  to detect without adequate test infrastructure).

The register provides mitigation strategies, contingency plans, trigger conditions, and
early warning indicators for each risk. Section 7 maps risk dependencies to identify
compound failure scenarios.

---

## 2. Risk Scoring Methodology

### 2.1 Probability Scale

| Level  | Value | Definition |
|--------|-------|------------|
| Low    | 1     | Unlikely to occur given planned mitigations (<20% chance) |
| Medium | 2     | Possible; has occurred in similar projects (20-60% chance) |
| High   | 3     | Likely to occur given project complexity (>60% chance) |

### 2.2 Impact Scale

| Level    | Value | Definition |
|----------|-------|------------|
| Low      | 1     | Minor delay or workaround required; no architectural change |
| Medium   | 2     | Significant rework of one component; 2-4 week schedule slip |
| High     | 3     | Major rework across multiple components; 1-3 month schedule slip |
| Critical | 3*    | Project viability threatened; fundamental approach may need revision |

*Note: Critical impact is scored as 3 on the numeric scale but flagged separately in risk
entries.

### 2.3 Risk Score

Risk Score = Probability x Impact, on a 1-9 scale:

| Score | Level    | Action Required |
|-------|----------|-----------------|
| 1-2   | Low      | Monitor; no active mitigation needed |
| 3-4   | Medium   | Mitigation plan required; review quarterly |
| 6     | High     | Active mitigation required; review monthly |
| 9     | Critical | Immediate action required; review weekly |

---

## 3. Individual Risk Entries

### Risk R-01: ARC Removal Cascade Failures

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | High (3) |
| **Impact** | Critical (3) |
| **Risk Score** | 9 |
| **Phase Affected** | Phase 2 (SIL Pipeline Modification), Phase 3 (IRGen Modification) |
| **Owner** | Compiler team (SIL / IRGen sub-teams) |

**Description:** Removing ARC (retain/release semantics) from the compiler may break
seemingly unrelated SIL optimization passes that implicitly depend on ARC instruction
patterns. The ARC infrastructure is deeply woven through `lib/SILOptimizer/`,
`lib/SILGen/`, and `lib/IRGen/`. Per TS-RES-02, approximately 4,700 lines of ARC-specific
optimization code must be deleted from `lib/SILOptimizer/ARC/`,
`lib/SILOptimizer/Transforms/`, and `lib/SILOptimizer/Analysis/`, but non-ARC passes may
still contain implicit assumptions about the presence of retain/release instructions in the
SIL stream.

**Trigger Conditions:**
- A SIL optimization pass (e.g., `DeadObjectElimination.cpp`, `CopyForwarding.cpp`, or
  `SILCombine.cpp`) contains code paths that check for `strong_retain`/`strong_release`
  instructions and behave incorrectly when these instructions are absent.
- `PassPipeline.cpp` defines ordering dependencies where non-ARC passes expect ARC passes
  to have canonicalized the SIL first.
- `IRGenSIL.cpp` encounters a code path that assumes `swift_retain` or `swift_release`
  runtime functions are declared in the LLVM module (via `RuntimeFunctions.def`).

**Mitigation Strategy:**
1. Ensure SILGen never emits ARC instructions (`strong_retain`, `strong_release`,
   `unmanaged_retain_value`, `unmanaged_release_value`) in TinySwift mode. This is the
   primary defense: if no ARC instructions exist in the SIL, ARC passes are no-ops even
   before removal.
2. Leverage the existing ownership mode guard (`if (F->hasOwnership()) return;`) present
   in most ARC passes (documented in TS-RES-01, Section 4.3.4). TinySwift mandates OSSA
   (Ownership SSA) for all functions, which already causes ARC passes to early-return.
3. Add a TinySwift SIL verifier pass that asserts no ARC instructions survive after SILGen.
4. Remove ARC passes from the pipeline only after confirming the verifier passes on all
   test programs.
5. Keep `RuntimeFunctions.def` entries initially but gate their use in `IRGenSIL.cpp`
   behind `#ifdef TINYSWIFT_NO_ARC` guards (per TS-RES-02, Risk 4 mitigation).

**Contingency Plan:** If cascade failures are too numerous to fix individually, adopt a
two-phase approach: (a) keep ARC passes in the pipeline but ensure they have nothing to
operate on (zero ARC instructions in SIL), and (b) delete the passes in a later release
once the compiler stabilizes. This trades code cleanliness for stability.

**Early Warning Indicators:**
- Assertion failures in SIL passes during debug builds with messages referencing
  `RefCountingInst`, `RetainInst`, or `ReleaseInst`.
- Linker errors referencing undefined symbols `swift_retain`, `swift_release`, or
  `swift_allocObject`.
- Silent miscompilations where values are used after their lifetime ends (detectable via
  ASan/MSan in test runs).

---

### Risk R-02: Upstream Swift Divergence

| Attribute | Detail |
|-----------|--------|
| **Category** | External |
| **Probability** | High (3) |
| **Impact** | Medium (2) |
| **Risk Score** | 6 |
| **Phase Affected** | All phases, increasing over time |
| **Owner** | Project lead / Release management |

**Description:** TinySwift is pinned to `swift-6.1-RELEASE`, but upstream `swiftlang/swift`
continues to evolve rapidly. As the fork diverges, cherry-picking bug fixes, LLVM backend
improvements, and new language features (e.g., improvements to noncopyable types, new
embedded Swift capabilities in Swift 6.3+) becomes increasingly difficult. The competitive
analysis (TS-RES-06, Section 2.7) shows that Embedded Swift is actively receiving
improvements in C interop (`@c` attribute), linker attributes (`@section`, `@used`,
`@export`), and debugging support that TinySwift would benefit from.

**Trigger Conditions:**
- Upstream Swift restructures a file that TinySwift has heavily modified (e.g.,
  `lib/Sema/TypeCheckProtocol.cpp`, `lib/IRGen/GenMeta.cpp`), making the patches
  incompatible.
- LLVM version pinned by TinySwift's build system falls behind upstream's LLVM version,
  blocking cherry-picks that depend on new LLVM APIs.
- A critical security vulnerability is found in shared code (e.g., `lib/Parse/`,
  `lib/AST/`) and the fix does not apply cleanly to TinySwift's modified codebase.

**Mitigation Strategy:**
1. Minimize modifications to files that upstream actively changes. Prefer
   `#ifdef TINYSWIFT` guards over wholesale rewrites (as specified in TS-RES-07,
   Section 2.6).
2. Maintain a structured cherry-pick log documenting which upstream commits have been
   applied and which are pending review.
3. Set up automated divergence monitoring: a weekly CI job that attempts to merge upstream
   `main` into TinySwift's `main` and reports conflicts.
4. Concentrate TinySwift-specific logic in new files (e.g., `TypeCheckOwnership.cpp` in
   `lib/Sema/`, per TS-RES-02 Section 3.3.3) rather than modifying existing files where
   possible.

**Contingency Plan:** If divergence becomes unmanageable, rebase TinySwift onto a newer
upstream tag (e.g., `swift-6.2-RELEASE`) and reapply TinySwift patches. This is a major
effort (estimated 2-4 weeks) but resets the divergence clock. Alternatively, accept
permanent divergence and maintain TinySwift as an independent project that shares heritage
but no ongoing code with upstream Swift.

**Early Warning Indicators:**
- The automated merge-conflict CI job fails on more than 20 files.
- Upstream cherry-pick attempts require manual resolution in more than 50% of cases.
- TinySwift's pinned LLVM version is more than two minor versions behind upstream's LLVM.

---

### Risk R-03: Ownership Checker Soundness Gaps

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | High (3) |
| **Impact** | Critical (3) |
| **Risk Score** | 9 |
| **Phase Affected** | Phase 2 (SIL Pipeline), Phase 4 (Ownership Model Rollout) |
| **Owner** | Compiler team (Ownership sub-team) |

**Description:** TinySwift extends the existing `MoveOnlyChecker` (located in
`lib/SILOptimizer/Mandatory/`) to become the sole memory-safety mechanism for all
non-trivial types. Per TS-RES-02, Risk 9, TinySwift makes all non-trivial types `~Copyable`
by default, meaning every struct containing a pointer or non-trivial member is move-only.
The `MoveOnlyChecker`, `MoveOnlyAddressChecker`, `MoveOnlyObjectChecker`, and related files
(`MoveOnlyDiagnostics.cpp`, `MoveOnlyBorrowToDestructureUtils.cpp`, `MoveOnlyUtils.cpp`)
were designed for opt-in `~Copyable` types, not as the universal enforcement layer.
Soundness holes in these checkers could allow use-after-move, double-free, or dangling
borrow violations that ARC would have previously caught.

**Trigger Conditions:**
- A program pattern that the `MoveOnlyChecker` does not analyze correctly (e.g., complex
  control flow with conditional moves, nested struct destructuring, closures capturing
  move-only values) allows a value to be used after it has been consumed.
- The `MoveOnlyAddressChecker` fails to track indirect accesses through
  `UnsafeMutablePointer`, allowing aliased writes to moved-from memory.
- Protocol witness methods on move-only types do not correctly enforce that `self` is
  consumed or borrowed as declared.

**Mitigation Strategy:**
1. Invest in formal verification or model checking of the `MoveOnlyChecker`'s core
   algorithm. At minimum, develop a comprehensive set of adversarial test cases that
   attempt to defeat the checker.
2. Implement a runtime verification mode (debug-only) that instruments move-only values
   with poison bytes after destruction, catching use-after-move at runtime during testing.
3. Study Rust's borrow checker design for edge cases and ensure TinySwift's checker handles
   equivalent patterns. The competitive analysis (TS-RES-06, Section 4) documents Rust's
   mature approach.
4. Phase the rollout: first make `~Copyable` opt-in (matching current Swift behavior),
   then make it the default for types with `deinit`, then universal. Each phase gets
   thorough testing before the next.

**Contingency Plan:** If the `MoveOnlyChecker` proves fundamentally insufficient for
universal enforcement, TinySwift may need to implement a more sophisticated borrow checker
inspired by Rust's NLL (non-lexical lifetimes) analysis. This would be a significant
engineering effort (estimated 3-6 months) but may be necessary for soundness. An
intermediate option is to keep trivial types (those with no pointers or resources) as
implicitly Copyable, reducing the checker's burden.

**Early Warning Indicators:**
- Memory safety violations (ASan/MSan reports) in programs that the `MoveOnlyChecker`
  accepts as valid.
- Frequent false positives (the checker rejects valid programs), indicating the analysis
  is too conservative and may have been "fixed" by relaxing checks that could introduce
  soundness holes.
- Unfixed bugs in the upstream `MoveOnlyChecker` that affect `~Copyable` types in
  standard Swift.

---

### Risk R-04: Build System Complexity

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | Medium (2) |
| **Impact** | High (3) |
| **Risk Score** | 6 |
| **Phase Affected** | Phase 1 (Fork Setup), Phase 5 (Cross-Compilation) |
| **Owner** | Build team |

**Description:** The TinySwift build system (specified in TS-RES-07) requires extensive
CMake modifications: removing `add_subdirectory()` entries for 21 deleted `lib/`
directories, adding conditional compilation guards (`TINYSWIFT_BUILD`,
`TINYSWIFT_NO_CLASSES`, `TINYSWIFT_NO_ARC`, etc.), creating `CMakePresets.json` with 5
configure presets and 5 build presets, and supporting cross-compilation for 4 target
architectures (ARM64, RISC-V, x86_64, WebAssembly). CMake modifications may break when
the pinned LLVM version is updated, when platform toolchains change (e.g., ARM GCC
updates, WASI SDK updates), or when CMake itself introduces breaking changes.

**Trigger Conditions:**
- An LLVM version upgrade changes CMake module paths or exported targets, breaking
  `find_package(LLVM)` or `find_package(Clang)` in the TinySwift build.
- The WASI SDK or ARM GNU Toolchain release changes sysroot paths, breaking the
  cross-compilation presets defined in `CMakePresets.json`.
- A contributor modifies `lib/CMakeLists.txt` for a retained directory (e.g., `lib/AST/`)
  in a way that accidentally references a deleted directory (e.g., `lib/ClangImporter/`),
  causing link failures.
- CMake version upgrade deprecates functionality used in TinySwift's build configuration.

**Mitigation Strategy:**
1. Pin all external toolchain versions in CI (per TS-RES-07, Section 4.3):
   `LLVM_VERSION: "17.0.6"`, `CMAKE_VERSION: "3.28.1"`, `NINJA_VERSION: "1.11.1"`.
2. Use the `CMakePresets.json` approach (already specified) to encapsulate build
   configurations, making them reproducible.
3. Add build verification tests (TS-RES-07, Section 6) that catch broken
   cross-compilation early.
4. Document the exact toolchain versions and download URLs in the build system plan.
5. Maintain a separate CI job that tests with the latest (unpinned) toolchain versions
   to get early warning of breakages.

**Contingency Plan:** If CMake complexity becomes unmanageable, consider migrating to a
simpler build system for TinySwift-specific components (e.g., a Makefile or Meson wrapper)
while retaining CMake only for the LLVM/Clang dependency. This trades build system
consistency for simplicity. Alternatively, pre-build LLVM as a binary dependency and
consume it as a fixed SDK, decoupling TinySwift's build from LLVM's.

**Early Warning Indicators:**
- CI builds fail after a toolchain update with CMake configuration errors.
- Cross-compilation presets produce "compiler not found" or "sysroot not found" errors on
  fresh CI runners.
- Build times exceed the 30-minute target (TS-RES-07, Section 1) for debug builds on an
  8-core machine.
- Contributors report difficulty building TinySwift locally due to toolchain version
  mismatches.

---

### Risk R-05: Stdlib Bootstrap Circularity

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | Medium (2) |
| **Impact** | High (3) |
| **Risk Score** | 6 |
| **Phase Affected** | Phase 3 (Stdlib Development), Phase 4 (Ownership Model) |
| **Owner** | Runtime team / Compiler team |

**Description:** TinySwift replaces the entire Swift standard library with a minimal set of
builtins (per TS-RES-04, Section 5): `Int`, `UInt`, `Int8`-`Int64`, `UInt8`-`UInt64`,
`Float`, `Double`, `Bool`, `Optional`, `UnsafePointer`, `UnsafeMutablePointer`,
`UnsafeBufferPointer`, `MemoryLayout`, and `Never`. These builtins must be compiled with
stock `swiftc` during the bootstrap phase (TS-RES-04, Section 7) because `tinyswiftc` does
not yet exist. ABI incompatibilities between the stock Swift compiler's assumptions (ARC
exists, classes exist, runtime metadata exists) and TinySwift's assumptions (none of these
exist) may cause the bootstrap builtins to contain hidden dependencies on runtime symbols
that do not exist in TinySwift's link environment.

**Trigger Conditions:**
- Stock `swiftc` emits `swift_retain`/`swift_release` calls for closure captures or
  temporary values in the builtins module, even when the source code contains only value
  types.
- Stock `swiftc` emits type metadata records for builtin types (e.g.,
  `StructContextDescriptor` for `Int`), and these records reference runtime functions that
  TinySwift does not provide.
- The `Optional` type implementation in builtins requires existential container support or
  witness tables that TinySwift has eliminated.
- The bootstrap module's serialized format (`.swiftmodule`) contains record types that
  TinySwift's modified deserializer cannot parse.

**Mitigation Strategy:**
1. Compile builtins using stock `swiftc` with `-enable-embedded-swift` and
   `-no-allocations` flags, which already suppress most ARC and metadata emission
   (leveraging Embedded Swift infrastructure documented in TS-RES-06, Section 2).
2. Verify the bootstrap builtins with `nm` and `llvm-objdump` to confirm zero references
   to `swift_retain`, `swift_release`, `swift_allocObject`, or any type metadata accessor
   symbols.
3. Design the builtins module (TS-RES-04, Section 5) to contain only trivially-copyable
   types with no closures, no protocol existentials, and no generic contexts that would
   require witness tables.
4. Add a CI verification step that links the bootstrap builtins against TinySwift's minimal
   runtime (`Runtime.c` -- just `memcpy`, `memset`, `__tinyswift_trap`) and verifies no
   unresolved symbols.

**Contingency Plan:** If stock `swiftc` cannot produce ARC-free builtins even with embedded
flags, write the builtins module directly in SIL (using `-emit-sil` / `-parse-sil`
round-tripping) or in LLVM IR, bypassing the Swift frontend entirely for the bootstrap
phase. This is more labor-intensive but gives complete control over the generated code.

**Early Warning Indicators:**
- `nm` output of the bootstrap builtins object file shows `_swift_retain`,
  `_swift_release`, or `_swift_allocObject` symbols.
- Linker errors when linking test programs against the bootstrap builtins, referencing
  undefined Swift runtime symbols.
- The bootstrap `.swiftmodule` file cannot be loaded by `tinyswift-frontend` after
  serialization format changes.

---

### Risk R-06: LLVM Backend Assumptions

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | Low (1) |
| **Impact** | High (3) |
| **Risk Score** | 3 |
| **Phase Affected** | Phase 3 (IRGen Modification), Phase 5 (Target Bring-up) |
| **Owner** | Compiler team (IRGen sub-team) |

**Description:** LLVM optimization and code generation passes downstream of IRGen may
contain assumptions about ARC-related metadata, Swift calling conventions, or runtime
function availability. The Swift compiler configures LLVM with custom passes
(`lib/LLVMPasses/`), target-specific settings, and metadata annotations. Some LLVM passes
may expect Swift-specific LLVM metadata nodes (e.g., `!swift.refcounted`, ARC contract
annotations) or calling convention markers that TinySwift's modified IRGen no longer emits.
The `IRGenSIL.cpp` file (approximately 8,000+ lines per TS-RES-02, Section 3.3.6) is the
primary translation layer from SIL to LLVM IR, and modifications here directly affect what
LLVM receives.

**Trigger Conditions:**
- An LLVM optimization pass (e.g., `SwiftARCOpt`, `SwiftARCContract` in
  `lib/LLVMPasses/`) crashes or misoptimizes when ARC-related LLVM metadata is absent.
- LLVM's calling convention handling for Swift functions assumes certain parameter
  attributes (e.g., `swiftself`, `swifterror`) that behave differently without ARC.
- Custom LLVM passes registered by the Swift compiler (kept per TS-RES-01:
  `lib/LLVMPasses/` classified as KEEP) reference ARC-related intrinsics that no longer
  exist.

**Mitigation Strategy:**
1. Audit `lib/LLVMPasses/` for ARC dependencies. The `SwiftARCOpt` and
   `SwiftARCContract` passes should be removed or disabled in TinySwift mode since they
   optimize `swift_retain`/`swift_release` patterns at the LLVM IR level.
2. Ensure IRGen does not emit `!swift.refcounted` metadata or ARC contract markers in
   TinySwift mode.
3. Run LLVM's verification passes (`-verify-each`) during testing to catch malformed IR
   early.
4. Test with both debug and release LLVM builds -- debug LLVM has additional assertions
   that catch assumption violations.

**Contingency Plan:** If LLVM backend issues prove persistent, TinySwift can use LLVM's
standard C calling convention instead of Swift's custom calling convention, eliminating
Swift-specific LLVM assumptions entirely. This may reduce performance for some calling
patterns but guarantees LLVM compatibility.

**Early Warning Indicators:**
- LLVM assertion failures during code generation with messages referencing Swift-specific
  metadata.
- Miscompilations detectable only via execution (wrong results, crashes in generated code)
  that do not reproduce when compiling equivalent C code through the same LLVM.
- LLVM IR verification failures (`-verify-each` flag) in TinySwift-compiled programs.

---

### Risk R-07: WebAssembly Target Limitations

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | Medium (2) |
| **Impact** | Medium (2) |
| **Risk Score** | 4 |
| **Phase Affected** | Phase 5 (Target Bring-up), Phase 6 (Optimization) |
| **Owner** | Runtime team / Build team |

**Description:** WebAssembly is a first-class target for TinySwift (per TS-RES-07,
Section 3.3), but Wasm's execution model differs significantly from native platforms. Wasm
lacks POSIX signals, `mmap`/`mprotect` for guard pages, hardware exception handling, and
direct access to the call stack. These limitations may require runtime workarounds for
stack overflow detection, trap handling, and debugging. The competitive analysis
(TS-RES-06, Section 2.6) notes that WebAssembly is notably absent from Embedded Swift's
target list, meaning TinySwift is pioneering this combination and cannot rely on upstream
infrastructure.

**Trigger Conditions:**
- TinySwift's trap handler (`__tinyswift_trap` from `Runtime.c`, per TS-RES-04,
  Section 6) cannot provide meaningful diagnostics on Wasm because there is no
  signal-based crash reporting.
- Stack overflow on Wasm causes an `unreachable` trap with no backtrace, making debugging
  embedded Wasm programs extremely difficult.
- The WASI SDK's `wasi-sysroot` does not provide all the C library functions that
  TinySwift's `Runtime.c` calls (e.g., certain `memcpy` variants, `abort`).
- The `wasm-ld` linker does not support linker scripts in the same format as `ld.lld` for
  ELF targets, requiring separate linking logic (per TS-RES-07, Section 3.7).

**Mitigation Strategy:**
1. Design `Runtime.c` (TS-RES-04, Section 6) with Wasm-specific `#ifdef` paths that use
   `__builtin_trap()` instead of signal-based abort.
2. Use `-D_WASI_EMULATED_SIGNAL` (already specified in TS-RES-07 Wasm preset) to provide
   signal emulation where needed.
3. Implement a Wasm-specific stack size check at function entry for deeply recursive
   programs, using the `--stack-size` flag (TS-RES-07, Section 3.8).
4. Test Wasm output with both `wasmtime` and browser-based Wasm engines to ensure broad
   compatibility.
5. Provide separate Wasm linking configuration in the driver (TS-RES-07 already specifies
   `CMAKE_EXE_LINKER_FLAGS` for Wasm with `-Wl,--strip-all -Wl,--export-dynamic`).

**Contingency Plan:** If Wasm limitations prove too constraining for the initial release,
defer Wasm as a "beta" target in v0.1 and focus on ARM64 and RISC-V as fully supported
targets. Wasm support can be promoted to full support in v0.2 once the Wasm-specific
workarounds are mature.

**Early Warning Indicators:**
- Test programs that work on ARM64/RISC-V fail on Wasm with `unreachable` traps.
- Binary size for trivial Wasm programs exceeds the 4KB target (TS-RES-07, Section 1).
- `wasmtime` or browser engines reject TinySwift-generated Wasm modules due to malformed
  sections or unsupported features.

---

### Risk R-08: Developer Adoption Risk

| Attribute | Detail |
|-----------|--------|
| **Category** | Organizational |
| **Probability** | Medium (2) |
| **Impact** | Medium (2) |
| **Risk Score** | 4 |
| **Phase Affected** | Phase 6 (Developer Preview), Post-release |
| **Owner** | Documentation team / Project lead |

**Description:** TinySwift's ownership model (move semantics, explicit
`consuming`/`borrowing`/`inout` annotations, `~Copyable` by default for non-trivial types)
may be too complex for embedded developers coming from C. The competitive analysis
(TS-RES-06, Section 8) positions TinySwift as offering "the safety of Rust's ownership
model, expressed in the syntax Swift developers already know." However, this value
proposition assumes developers are both familiar with Swift syntax and willing to learn
ownership concepts. Embedded developers who primarily use C may find both the Swift syntax
and the ownership model to be barriers. The grammar subset specification (TS-RES-05)
retains approximately 60% of Swift's syntactic surface, which may confuse developers who
try to use unsupported features.

**Trigger Conditions:**
- Early adopters report that the `~Copyable`-by-default model generates too many compile
  errors for straightforward embedded code (e.g., passing a struct to two functions
  requires explicit `.copy()` calls).
- The error messages for ownership violations are unclear or point to the wrong line of
  code.
- Embedded developers compare TinySwift unfavorably to Zig (TS-RES-06, Section 6), which
  offers similar embedded capabilities with a simpler mental model.
- The lack of `String`, `Array`, and `Dictionary` in TinySwift's builtins (TS-RES-04,
  Section 5) makes even trivial programs verbose.

**Mitigation Strategy:**
1. Provide comprehensive error messages for ownership violations, with suggestions for
   fixes (e.g., "value consumed here; add `.copy()` to create an explicit copy or use
   `borrowing` parameter convention").
2. Write a "TinySwift for Embedded C Developers" guide that maps common C patterns to
   TinySwift equivalents.
3. Implement a "relaxed" mode for prototyping where trivial types are implicitly Copyable
   (matching current Swift behavior), allowing developers to gradually opt into strict
   ownership.
4. Study Hylo's approach to ownership via parameter passing conventions (TS-RES-06,
   Section 3.3), which is considered more ergonomic than Rust's lifetime annotations.

**Contingency Plan:** If adoption is critically low, TinySwift can pivot to a model closer
to Embedded Swift (ARC for explicitly-opted-in types, ownership for others), sacrificing
the "zero hidden reference counting" guarantee for a gentler learning curve. This would be
a significant philosophical change but may be necessary for viability.

**Early Warning Indicators:**
- Developer preview feedback consistently cites ownership errors as the primary
  frustration.
- Stack Overflow / forum questions about TinySwift are predominantly about ownership
  errors rather than embedded-specific topics.
- Adoption metrics (GitHub stars, downloads, community projects) plateau early compared to
  comparable projects.

---

### Risk R-09: Test Infrastructure Gap

| Attribute | Detail |
|-----------|--------|
| **Category** | Organizational |
| **Probability** | High (3) |
| **Impact** | Medium (2) |
| **Risk Score** | 6 |
| **Phase Affected** | All phases |
| **Owner** | QA team / Compiler team |

**Description:** Swift's existing test suite (under `test/` and `validation-test/`) assumes
ARC, classes, Objective-C interop, and runtime metadata. Per TS-RES-02, Section 6,
approximately 500+ test files and 50,000+ lines of tests must be deleted because they test
features TinySwift removes. Creating equivalent ownership-based tests for the remaining
compiler functionality is a massive effort. Without adequate test coverage, subtle bugs
from ARC removal (R-01), ownership checker gaps (R-03), and SIL pipeline modifications
(R-12) will go undetected until they manifest as miscompilations in user code.

**Trigger Conditions:**
- The TinySwift test suite covers less than 50% of the retained compiler code paths,
  leaving large swaths of `lib/Sema/`, `lib/SILGen/`, and `lib/IRGen/` untested.
- Regression testing cannot detect when a SIL optimization pass introduces a
  miscompilation for value-type-only programs.
- Cross-compilation tests (ARM64, RISC-V, Wasm) are limited to "does it compile?" without
  runtime verification on target hardware or emulators.
- Tests for the ownership model cover only simple cases (single struct, linear control
  flow) but miss complex patterns (nested closures, generic contexts, protocol witnesses).

**Mitigation Strategy:**
1. Prioritize test development for the highest-risk modifications (per TS-RES-02,
   Section 7): `lib/Sema/` class rejection, `lib/SILGen/` dispatch removal,
   `lib/IRGen/` metadata stripping, and `lib/SILOptimizer/` ARC pass deletion.
2. Port applicable tests from Swift's existing suite. Many struct/enum-focused tests can
   be adapted by removing class-related expectations.
3. Use QEMU for ARM64 and RISC-V runtime testing and `wasmtime` for Wasm runtime testing,
   as specified in TS-RES-07 CI pipeline.
4. Implement a binary-size regression CI job (TS-RES-07, Section 4.2:
   `binary-size.yml`) and a symbol-absence verification test (no
   `swift_retain`/`swift_release` in any compiled binary).
5. Develop a property-based testing framework for the ownership checker that generates
   random valid and invalid programs.

**Contingency Plan:** If test development falls behind, temporarily use the stock Swift
test suite as a "negative test" -- run it against TinySwift and verify that
class/ARC/ObjC tests fail with the expected rejection diagnostics rather than crashes.
This provides partial coverage of the rejection paths even without dedicated positive
tests.

**Early Warning Indicators:**
- Code coverage metrics show less than 60% line coverage for modified files.
- Bug reports from users describe issues that should have been caught by existing tests.
- The CI binary-size job or symbol-absence job is not yet implemented two months into
  development.

---

### Risk R-10: Performance Regression from Monomorphization

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | Medium (2) |
| **Impact** | Medium (2) |
| **Risk Score** | 4 |
| **Phase Affected** | Phase 4 (Generics Specialization), Phase 6 (Optimization) |
| **Owner** | Compiler team (SILOptimizer sub-team) |

**Description:** TinySwift mandates full monomorphization of all generic code (per
TS-RES-04, Section 4: "All generic code is specialized at compile time. No witness tables
at runtime."). While this eliminates runtime overhead from witness table dispatch, it can
cause significant code size explosion on embedded targets with constrained flash memory. A
generic function instantiated with 10 different type arguments produces 10 copies of the
machine code. On embedded targets where TS-RES-07 sets a 4KB binary target for trivial
programs and flash memory may be as small as 32KB (per TS-RES-04, Section 2.1),
monomorphization bloat can be catastrophic.

**Trigger Conditions:**
- A standard library utility function (e.g., a generic `swap`, `min`, `max`) is
  instantiated with many different types across a program, producing dozens of copies.
- A user-defined generic data structure (e.g., `StaticArray<T, N>`) is used with multiple
  element types, each generating a full copy of all methods.
- The `-Osize` optimization level (default for embedded targets per TS-RES-07,
  Section 3.2) does not sufficiently deduplicate identical monomorphized instances.
- Whole-module optimization cannot merge structurally identical function bodies because
  they differ only in type metadata references that TinySwift has stripped.

**Mitigation Strategy:**
1. Rely on LLVM's `MergeFunctions` pass (in `lib/LLVMPasses/`, classified KEEP per
   TS-RES-01) to identify and merge structurally identical function bodies after
   monomorphization.
2. Implement a "monomorphization budget" diagnostic that warns when total code size from
   generic specialization exceeds a configurable threshold.
3. Use `-Osize` as the default for all embedded targets (already specified in TS-RES-07
   presets), which enables aggressive function outlining and size-focused inlining
   heuristics.
4. Enable dead function elimination (`DeadFunctionElimination.cpp`, classified KEEP per
   TS-RES-02, Section 3.3.5) to remove unused specializations.
5. Explore "partial monomorphization" where type-agnostic portions of a function are
   shared, similar to C++ template instantiation with outlined cold paths.

**Contingency Plan:** If code size bloat is unacceptable, TinySwift can introduce a
limited form of type-erased generics for specific standard library functions (e.g.,
functions that only need the type's size and alignment, not its full layout). This would
add a small amount of runtime dispatch but drastically reduce code duplication. This is a
partial retreat from the "zero runtime overhead" philosophy.

**Early Warning Indicators:**
- The binary-size CI job (TS-RES-07, `binary-size.yml`) shows size regressions as more
  generic code is compiled.
- A test program with 5+ generic type instantiations exceeds 4KB on any embedded target.
- `llvm-nm` output shows many function symbols with identical assembly but different
  mangled names.

---

### Risk R-11: Sema Constraint Solver Breakage

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | High (3) |
| **Impact** | Critical (3) |
| **Risk Score** | 9 |
| **Phase Affected** | Phase 2 (Sema Modification) |
| **Owner** | Compiler team (Sema sub-team) |

**Description:** The Swift type checker's constraint solver (`ConstraintSystem.cpp`,
`CSSolver.cpp`, `CSSimplify.cpp`, `CSApply.cpp`) is the most complex subsystem in the
compiler, estimated at 15,000-20,000 lines requiring modification per TS-RES-02,
Section 3.3.3. The constraint solver handles type inference, overload resolution, literal
convertibility, and generic specialization. Removing class-specific type relationships
(class subtype checking, implicit class-to-`AnyObject` conversions, class literal
convertibility) from `CSSimplify.cpp::matchTypes()` risks breaking the solver for valid
value-type programs. The constraint solver's behavior is emergent -- removing one rule can
change how seemingly unrelated constraints are resolved, leading to type inference failures
or incorrect type assignments.

**Trigger Conditions:**
- Removing class subtype relationships from `CSSimplify.cpp::matchTypes()` causes the
  solver to fail on valid struct programs where the solver previously fell through a class
  branch to reach the struct branch (control flow coupling).
- Removing `AnyObject` constraint handling breaks protocol composition constraints
  (`P1 & P2`) in unexpected ways because the constraint simplification code shares logic
  between `AnyObject` and non-class protocol compositions.
- Overload resolution changes because the removal of class initializer candidates alters
  the scoring of struct initializer candidates.
- Type inference for closures or generic return types fails because the solver relied on
  class-related constraint generation to create the necessary type variables.

**Mitigation Strategy:**
1. Do NOT delete class-related constraint rules initially. Instead, make them unreachable
   by rejecting `ClassDecl` early in `TypeCheckDecl.cpp` before the constraint solver is
   invoked (per TS-RES-02, Risk 1 mitigation).
2. Add comprehensive regression tests for struct/enum type inference BEFORE modifying the
   constraint solver.
3. Modify the constraint solver incrementally: remove one class-specific rule at a time,
   running the full test suite after each removal.
4. Use the constraint solver's existing debug output (`-debug-constraints`) to trace
   changes in solver behavior after each modification.
5. Keep class-related `DeclKind` enum cases in exhaustive switches (per TS-RES-02, Risk 6
   mitigation) to avoid non-exhaustive switch compilation errors.

**Contingency Plan:** If the constraint solver proves too fragile to modify safely,
TinySwift can keep the class-related constraint rules in place as dead code (never
triggered because `ClassDecl` is rejected at parse time). This wastes some code space in
the compiler binary but eliminates the risk of solver breakage. The dead code can be
cleaned up in a later release after thorough analysis.

**Early Warning Indicators:**
- Type inference tests that previously passed begin failing with "could not infer type" or
  "ambiguous use of" errors after constraint solver modifications.
- The constraint solver's debug trace shows different solution paths for unchanged test
  cases before and after modifications.
- Compile times for type-inference-heavy programs increase significantly (the solver is
  exploring more branches due to removed constraints).

---

### Risk R-12: SIL Instruction Set Integrity After ARC Stripping

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | Medium (2) |
| **Impact** | High (3) |
| **Risk Score** | 6 |
| **Phase Affected** | Phase 2 (SIL Pipeline), Phase 3 (IRGen) |
| **Owner** | Compiler team (SIL sub-team) |

**Description:** The SIL instruction set includes approximately 15+ ARC-related
instructions (`strong_retain`, `strong_release`, `unmanaged_retain_value`,
`unmanaged_release_value`, `autorelease_value`, `set_deallocating`, `begin_dealloc_ref`,
`end_init_let_ref`, `alloc_ref`, `dealloc_ref`, etc.) and class-specific instructions
(`class_method`, `super_method`, `objc_method`, `objc_super_method`, `upcast`,
`unconditional_checked_cast_addr` for class types). Per TS-RES-02, Section 3.3.5, these
must be removed from the SIL instruction set or made unreachable. The SIL verifier
(`lib/SIL/`), SIL printer, SIL parser, and SIL serializer all switch over instruction
kinds. Removing instruction kinds from the enum in `SILInstruction.h` propagates to every
file that handles SIL instructions.

**Trigger Conditions:**
- Removing an instruction kind from `SILInstructionKind` causes compilation failures in
  50+ files that switch over instruction kinds.
- The SIL verifier (which TinySwift retains for correctness checking) contains
  verification rules for ARC instructions that crash if the instructions are absent from
  the grammar but present in legacy test inputs.
- SIL serialization (TS-RES-02, Section 3.3.11: `SerializeSIL.cpp` /
  `DeserializeSIL.cpp`) uses instruction kind numbers as serialization keys. Removing
  instruction kinds renumbers remaining kinds, breaking deserialization of previously
  serialized modules.
- Optimization passes in `lib/SILOptimizer/` use `isa<StrongRetainInst>()` or
  `dyn_cast<ClassMethodInst>()` checks that compile but behave differently when the types
  are present-but-unconstructible versus removed entirely.

**Mitigation Strategy:**
1. Do NOT remove instruction kinds from the enum initially. Instead, make their
   constructors unreachable in TinySwift mode (emit a diagnostic or `llvm_unreachable()`
   if SILGen attempts to create one).
2. Add a TinySwift-specific SIL verifier rule: after SILGen, verify that zero ARC or
   class instructions exist in the SIL for any function.
3. Keep instruction serialization IDs stable to avoid breaking module format
   compatibility.
4. In SIL optimization passes, add early returns for functions that do not contain relevant
   instructions rather than removing the handling code.
5. In a later cleanup phase (after the compiler is stable), progressively remove dead
   instruction handling code behind `#ifdef TINYSWIFT` guards.

**Contingency Plan:** If instruction removal proves too disruptive, keep all instruction
kinds in the SIL grammar but ensure they are never produced by TinySwift's SILGen. They
become phantom instruction types -- defined but never instantiated. This preserves all
downstream handling code and is the lowest-risk approach, at the cost of dead code in the
compiler.

**Early Warning Indicators:**
- Compilation failures in files that switch over `SILInstructionKind` after enum
  modifications.
- SIL verifier assertion failures on valid TinySwift programs.
- Module deserialization failures after changing instruction kind numbering.
- `MoveOnlyChecker` or `DefiniteInitialization` passes produce incorrect results because
  they encounter unfamiliar instruction patterns.

---

### Risk R-13: C FFI Replacement Insufficiency

| Attribute | Detail |
|-----------|--------|
| **Category** | Technical |
| **Probability** | Medium (2) |
| **Impact** | Medium (2) |
| **Risk Score** | 4 |
| **Phase Affected** | Phase 3 (C Interop), Phase 5 (Target Bring-up) |
| **Owner** | Compiler team / Runtime team |

**Description:** TinySwift deletes the entire `lib/ClangImporter/` directory
(approximately 40,000+ lines per TS-RES-02, Section 3.2.2) and replaces it with a minimal
C FFI estimated at approximately 2,000 lines. The replacement FFI supports only direct C
function declarations via `@_silgen_name` or `@_extern`, C struct layout import, enum
definitions, typedefs, and pointer types. However, embedded development heavily relies on
C interop for vendor SDKs, HAL (Hardware Abstraction Layer) libraries, CMSIS headers, and
RTOS APIs. If the minimal FFI cannot handle common embedded C patterns (e.g., complex
`#define` macros, bitfield structs, function pointer typedefs, variadic functions, inline
functions), developers will be unable to interface with existing embedded ecosystems.

**Trigger Conditions:**
- A vendor SDK header (e.g., STM32 HAL, Nordic nRF SDK, ESP-IDF) uses C patterns that
  TinySwift's minimal FFI cannot import (e.g., deeply nested `#define` macros that expand
  to struct initializers).
- Bitfield structs common in embedded register definitions cannot be represented in
  TinySwift's type system without manual layout.
- Function pointers with complex signatures (e.g., callback registrations in RTOS APIs)
  cannot be expressed through `@_silgen_name` alone.
- The lack of a `module.modulemap` mechanism (deleted with ClangImporter) means every C
  function must be declared manually, which is impractical for large SDKs.

**Mitigation Strategy:**
1. Develop a `tinyswift-importc` companion tool that parses C headers using `libclang` and
   generates TinySwift-compatible `@_silgen_name` declarations automatically.
2. Support the `@c` attribute from Swift 6.3 (documented in TS-RES-06, Section 2.7) for
   defining C-compatible functions and enums.
3. Provide pre-generated TinySwift bindings for common embedded SDKs (STM32 HAL, nRF SDK)
   as reference packages.
4. Keep the minimal FFI focused on the most common patterns and iterate based on user
   feedback.

**Contingency Plan:** If the minimal FFI is insufficient, reintroduce a subset of
ClangImporter that handles C-only imports (no Objective-C, no C++) at approximately
5,000-10,000 lines. This is significantly smaller than the full 40,000-line ClangImporter
but provides robust C header parsing via Clang's infrastructure.

**Early Warning Indicators:**
- Users report that they cannot interface with their target's vendor SDK.
- The `tinyswift-importc` tool (if built) fails on standard embedded headers.
- More than 30% of early adopter issues are related to C interop rather than TinySwift
  language features.

---

### Risk R-14: Module Serialization Format Incompatibility

| Attribute | Detail |
|-----------|--------|
| **Category** | Schedule |
| **Probability** | Medium (2) |
| **Impact** | High (3) |
| **Risk Score** | 6 |
| **Phase Affected** | Phase 3 (Serialization Modification), Phase 5 (Multi-module Programs) |
| **Owner** | Compiler team (Serialization sub-team) |

**Description:** TinySwift's module serialization format (`lib/Serialization/`, per
TS-RES-02, Section 3.3.11) must diverge from standard Swift's format to accommodate the
removal of class declarations, ARC instructions, ObjC references, and the addition of
ownership annotations. The serialization format is a complex binary format with dozens of
record types, and changes to it affect both `Serialization.cpp` and `Deserialization.cpp`
(approximately 4,000-6,000 lines of modifications). The format change must ensure: (a)
TinySwift modules cannot be loaded by stock `swiftc`, (b) stock Swift modules cannot be
loaded by `tinyswiftc`, and (c) TinySwift modules maintain forward/backward compatibility
across TinySwift versions. Getting any of these wrong leads to difficult-to-diagnose
crashes during module loading.

**Trigger Conditions:**
- A developer accidentally links a stock Swift `.swiftmodule` with TinySwift code, causing
  a deserialization crash rather than a clean diagnostic.
- Removing class-related record kinds from `ModuleFormat.h` renumbers existing record
  kinds, breaking deserialization of modules serialized before the renumbering.
- Ownership annotations added as new record types collide with existing record type IDs.
- Cross-module generic specialization fails because the serialized generic signature format
  assumes features (e.g., class constraints, existential types) that TinySwift has removed.

**Mitigation Strategy:**
1. Change the module magic number first (per TS-RES-02, Risk 8 mitigation), providing
   immediate incompatibility detection between TinySwift and stock Swift modules.
2. Keep all existing record type IDs stable. Mark class-related records as "rejected on
   load" rather than removing their IDs from the format.
3. Add new ownership annotation records using new, non-conflicting record type IDs.
4. Add a version field to the TinySwift module format that enables forward compatibility
   for future TinySwift releases.
5. Implement graceful error messages when loading incompatible modules ("this module was
   compiled with standard Swift; TinySwift requires modules compiled with tinyswiftc").

**Contingency Plan:** If the module format changes prove too complex to maintain backward
compatibility, TinySwift v0.1 can require whole-module compilation only (no separate
compilation with module imports). All source files are compiled together in a single
invocation. This eliminates the need for module serialization in v0.1, deferring the
serialization work to v0.2.

**Early Warning Indicators:**
- Crashes during module deserialization with messages about "unknown record kind" or
  "unexpected end of block."
- Tests that serialize and deserialize a module produce different ASTs before and after
  format changes.
- Multi-module test programs fail to link or produce incorrect behavior when modules are
  compiled with different TinySwift versions.

---

## 4. Risk Heat Map

The following matrix plots all 14 risks by probability and impact:

```
                         IMPACT
                 Low (1)    Medium (2)    High (3) / Critical
              +----------+-------------+--------------------+
  High (3)    |          |   R-09      |  R-01, R-03, R-11  |
  Probability |          |             |                    |
              +----------+-------------+--------------------+
  Medium (2)  |          | R-07, R-08  | R-04, R-05, R-12   |
              |          | R-10, R-13  | R-14               |
              +----------+-------------+--------------------+
  Low (1)     |          |             |  R-06              |
              |          |             |                    |
              +----------+-------------+--------------------+
```

### Quadrant Analysis

**Top-Right (High Probability, High/Critical Impact) -- Immediate Action Required:**
- R-01: ARC Removal Cascade Failures (Score: 9)
- R-03: Ownership Checker Soundness Gaps (Score: 9)
- R-11: Sema Constraint Solver Breakage (Score: 9)

These three risks demand immediate mitigation plans and weekly monitoring. They represent
the highest threat to project success.

**Middle-Right (Medium Probability, High Impact) -- Active Mitigation Required:**
- R-04: Build System Complexity (Score: 6)
- R-05: Stdlib Bootstrap Circularity (Score: 6)
- R-12: SIL Instruction Set Integrity (Score: 6)
- R-14: Module Serialization Format Incompatibility (Score: 6)

These risks require active mitigation and monthly monitoring. They are likely enough and
impactful enough to warrant dedicated engineering attention.

**Middle-Center (Medium Probability, Medium Impact) -- Mitigation Plans Required:**
- R-07: WebAssembly Target Limitations (Score: 4)
- R-08: Developer Adoption Risk (Score: 4)
- R-10: Performance Regression from Monomorphization (Score: 4)
- R-13: C FFI Replacement Insufficiency (Score: 4)

These risks are manageable with planned mitigations and quarterly review.

**Lower-Right (Low Probability, High Impact) -- Monitor:**
- R-06: LLVM Backend Assumptions (Score: 3)

Low probability but high impact if it occurs. Monitor quarterly; no active mitigation
needed beyond standard testing.

---

## 5. Top 5 Risks Summary

| Rank | ID   | Title                                  | Score | One-Line Summary |
|------|------|----------------------------------------|-------|------------------|
| 1    | R-01 | ARC Removal Cascade Failures           | 9     | Removing retain/release from SIL may break non-ARC optimization passes that implicitly depend on ARC instruction patterns. |
| 2    | R-03 | Ownership Checker Soundness Gaps       | 9     | The `MoveOnlyChecker`, designed for opt-in noncopyable types, may have soundness holes when promoted to universal enforcement for all non-trivial types. |
| 3    | R-11 | Sema Constraint Solver Breakage        | 9     | Removing class-specific type inference rules from the constraint solver may break type inference for valid value-type programs through emergent behavior changes. |
| 4    | R-09 | Test Infrastructure Gap                | 6     | Deleting 50,000+ lines of ARC/class-assuming tests without creating equivalent ownership-based replacements leaves critical compiler code paths untested. |
| 5    | R-04 | Build System Complexity                | 6     | CMake modifications for 21 deleted directories, 12 modified directories, 5 cross-compilation presets, and conditional compilation guards create a fragile build configuration. |

---

## 6. Risk Monitoring Schedule

### 6.1 Review Cadence by Category

| Category       | Review Frequency | Review Forum          | Participants |
|---------------|------------------|-----------------------|--------------|
| Technical     | Weekly           | Engineering standup   | All sub-team leads |
| Organizational| Bi-weekly        | Project status meeting| Project lead, QA lead, Doc lead |
| External      | Monthly          | Architecture review   | Project lead, upstream liaison |
| Schedule      | Bi-weekly        | Project status meeting| Project lead, all sub-team leads |

### 6.2 Risk-Specific Review Schedule

| Risk ID | Review Frequency | Key Metric to Track | Dashboard/Report |
|---------|-----------------|---------------------|------------------|
| R-01    | Weekly          | Count of SIL verifier failures in CI | CI dashboard |
| R-02    | Monthly         | Number of upstream commits since last sync | Git divergence report |
| R-03    | Weekly          | ASan/MSan violation count in test suite | CI test results |
| R-04    | Bi-weekly       | Build success rate across all presets | CI dashboard |
| R-05    | Bi-weekly       | Undefined symbol count in bootstrap link | Build verification test |
| R-06    | Quarterly       | LLVM assertion failure count | CI test results |
| R-07    | Monthly         | Wasm test pass rate vs native test pass rate | CI comparison report |
| R-08    | Quarterly       | Developer feedback survey results | Community report |
| R-09    | Weekly          | Code coverage percentage for modified files | Coverage report |
| R-10    | Monthly         | Binary size for reference programs on all targets | Binary size CI job |
| R-11    | Weekly          | Type inference test pass rate | Sema test suite results |
| R-12    | Bi-weekly       | SIL instruction count per program (no ARC/class instructions) | SIL verifier CI step |
| R-13    | Monthly         | Count of C interop issues reported | Issue tracker |
| R-14    | Bi-weekly       | Module round-trip serialization test pass rate | Serialization test suite |

### 6.3 Escalation Criteria

A risk should be escalated from its regular review forum to an architecture review when:

1. Its probability increases by one level (e.g., Low to Medium).
2. It materializes (trigger conditions are observed).
3. Its mitigation strategy is found to be ineffective.
4. It begins compounding with another risk (see Section 7).

---

## 7. Risk Dependencies

Risks do not exist in isolation. The following dependency map identifies compound failure
scenarios where multiple risks reinforce each other.

### 7.1 Compound Risk Chains

#### Chain 1: ARC-SIL-IRGen Cascade (R-01 + R-12 + R-06)

```
R-01 (ARC Removal)
  |
  +--> R-12 (SIL Instruction Integrity)
         |
         +--> R-06 (LLVM Backend Assumptions)
```

**Scenario:** ARC removal (R-01) introduces invalid SIL instruction patterns. These
corrupt the SIL stream, causing SIL optimization passes to produce incorrect canonical
SIL. The corrupted SIL is lowered to invalid LLVM IR by `IRGenSIL.cpp`, triggering LLVM
backend assertion failures (R-06). This chain is especially dangerous because the root
cause (in SILGen) manifests in a completely different subsystem (LLVM backend), making
diagnosis difficult.

**Combined probability:** High. If R-01 materializes, R-12 is almost certain to follow,
and R-06 becomes likely.

**Combined impact:** Critical. The compiler produces incorrect code or crashes during code
generation, and the bug is difficult to localize.

**Mitigation for the chain:** The TinySwift SIL verifier (proposed in R-01 mitigation) is
the critical break point. If it catches invalid SIL before optimization and IRGen, the
cascade is halted at the source. Invest heavily in SIL verification.

#### Chain 2: Soundness-Testing Gap (R-03 + R-09)

```
R-03 (Ownership Checker Soundness)
  |
  +--> R-09 (Test Infrastructure Gap)
```

**Scenario:** The `MoveOnlyChecker` has soundness holes (R-03) that allow use-after-move
or double-free patterns. These holes go undetected because the test infrastructure (R-09)
lacks comprehensive ownership-focused test cases. The soundness bugs ship in the developer
preview, are discovered by users, and damage TinySwift's credibility as a "safe"
alternative to C.

**Combined probability:** High. R-03 is High probability and R-09 is High probability;
together they are near-certain.

**Combined impact:** Critical. Memory safety bugs in a language that promises safety are
existentially threatening to the project.

**Mitigation for the chain:** Prioritize ownership checker testing above all other test
development. Develop property-based tests that generate random programs and verify the
checker's soundness via runtime instrumentation (ASan/MSan).

#### Chain 3: Bootstrap-Serialization Circularity (R-05 + R-14)

```
R-05 (Stdlib Bootstrap)
  |
  +--> R-14 (Module Serialization)
         |
         +--> R-05 (circular: bootstrap module cannot be loaded)
```

**Scenario:** The bootstrap builtins are compiled with stock `swiftc` (R-05), producing a
`.swiftmodule` in standard Swift format. TinySwift's modified deserializer (R-14) cannot
load this module because the format has changed. But the deserializer cannot be tested
without a valid module, and a valid module cannot be produced without a working compiler.
This is a classic bootstrap circularity.

**Combined probability:** Medium. Likely if serialization format changes are made before
the bootstrap path is stabilized.

**Combined impact:** High. The project cannot produce its first compiled program until the
circularity is broken.

**Mitigation for the chain:** Stabilize the serialization format (R-14) BEFORE modifying
the bootstrap path (R-05). Alternatively, bypass serialization entirely in the bootstrap
phase by using `-parse-sil` to provide builtins as raw SIL text rather than serialized
modules.

#### Chain 4: Adoption-Complexity Feedback Loop (R-08 + R-10 + R-13)

```
R-08 (Developer Adoption)
  |
  +--> R-10 (Monomorphization Bloat)
  |      |
  |      +--> R-08 (developers blame TinySwift for large binaries)
  |
  +--> R-13 (C FFI Insufficiency)
         |
         +--> R-08 (developers cannot use their existing C libraries)
```

**Scenario:** Developer adoption (R-08) is hindered by two technical issues: code size
bloat from monomorphization (R-10) makes TinySwift impractical for small microcontrollers,
and inadequate C FFI (R-13) prevents developers from using existing vendor SDKs. Both
issues feed back into adoption risk, creating a negative feedback loop where technical
limitations erode the user base.

**Combined probability:** Medium. Each technical risk is Medium probability, and their
adoption impact is additive.

**Combined impact:** High. If both R-10 and R-13 materialize simultaneously, the adoption
risk may become fatal.

**Mitigation for the chain:** Address R-10 and R-13 before the developer preview. Binary
size and C interop are the two most user-visible quality metrics for an embedded compiler.

### 7.2 Risk Dependency Matrix

The following matrix shows which risks amplify each other (marked with "X"):

```
       R01 R02 R03 R04 R05 R06 R07 R08 R09 R10 R11 R12 R13 R14
R-01    -       X               X           X       X
R-02        -                                   X
R-03    X       -                       X   X
R-04                -   X           X
R-05                    -               X               X
R-06    X                   -
R-07                            -   X
R-08                    X           X   -       X       X
R-09    X       X                           -
R-10                                X       -
R-11                                            -
R-12    X               X                           -
R-13                                X                   -
R-14                    X                                   -
```

**Most connected risks:** R-01 (5 connections), R-08 (5 connections), R-03 (4
connections). These are the risks most likely to trigger cascading failures.

---

## 8. Cross-Reference Matrix: Top 10 Modifications to Risks

Per TS-RES-02, Section 7, the 10 highest-risk modifications are:

| # | Modification (from TS-RES-02) | Addressing Risk(s) | Notes |
|---|-------------------------------|---------------------|-------|
| 1 | lib/Sema/ -- Rejecting Classes While Keeping Protocols | **R-11** (Constraint Solver Breakage) | The constraint solver is the primary target. `TypeCheckProtocol.cpp`, `ConstraintSystem.cpp`, `CSSimplify.cpp` all contain class-interleaved logic. |
| 2 | lib/SILGen/SILGenApply.cpp -- Removing Virtual Dispatch | **R-01** (ARC Cascade), **R-12** (SIL Integrity) | The `Callee` class with 6+ dispatch kinds must have ClassMethod/SuperMethod/DynamicMethod removed without breaking StandaloneFunction/WitnessMethod paths. |
| 3 | lib/IRGen/GenMeta.cpp -- Stripping Metadata Emission | **R-06** (LLVM Backend Assumptions), **R-05** (Bootstrap) | `IRGenModule::getAddrOfTypeMetadata()` is called from 50+ locations; returning null for class types risks crashes. |
| 4 | lib/IRGen/IRGenModule.cpp -- Removing Runtime Function Declarations | **R-01** (ARC Cascade), **R-06** (LLVM Backend) | `RuntimeFunctions.def` macro expansion must be consistently updated across all sites. |
| 5 | lib/SILOptimizer/ -- Deleting ARC Passes Without Breaking Pipeline | **R-01** (ARC Cascade), **R-12** (SIL Integrity) | `PassPipeline.cpp` ordering dependencies; `MandatoryARCOpts` removal may leave retain/release pairs. |
| 6 | lib/AST/Decl.h -- ClassDecl in AST | **R-11** (Constraint Solver), **R-12** (SIL Integrity) | 100+ files reference `ClassDecl`; removal from AST hierarchy impractical, poisoning approach required. |
| 7 | stdlib Rewrite -- Core Type Assumptions | **R-05** (Bootstrap Circularity), **R-14** (Serialization) | Compiler hard-codes references to `Array`, `String`, `Optional`; `ASTContext` cached decls must return null or be removed. |
| 8 | lib/Serialization/ -- Module Format Changes | **R-14** (Serialization Incompatibility) | Binary format with dozens of record types; incorrect deserialization causes crashes, not graceful errors. |
| 9 | lib/SILGen/ -- Ownership Semantics for All Types | **R-03** (Ownership Soundness), **R-01** (ARC Cascade) | Making all non-trivial types `~Copyable` changes every SILGen emission path from copy-by-default to move-by-default. |
| 10 | lib/Frontend/ -- New Compilation Modes | **R-04** (Build Complexity), **R-02** (Divergence) | New `-tinyswift` flag must correctly set defaults for all existing flag interactions. |

### Coverage Verification

Every top-10 modification from TS-RES-02 is addressed by at least one risk entry:

- Modification 1 (Sema/Classes+Protocols): R-11
- Modification 2 (SILGen/Virtual Dispatch): R-01, R-12
- Modification 3 (IRGen/GenMeta): R-05, R-06
- Modification 4 (IRGen/RuntimeFunctions): R-01, R-06
- Modification 5 (SILOptimizer/ARC): R-01, R-12
- Modification 6 (AST/ClassDecl): R-11, R-12
- Modification 7 (stdlib): R-05, R-14
- Modification 8 (Serialization): R-14
- Modification 9 (SILGen/Ownership): R-01, R-03
- Modification 10 (Frontend/Modes): R-02, R-04

---

## Appendix A: Risk Scoring Rubric

### A.1 Probability Assessment Criteria

**Low (1):**
- The risk has not occurred in comparable projects (Embedded Swift, Hylo, Rust `no_std`).
- The affected code is well-understood and has existing infrastructure to handle the
  change.
- The mitigation strategy is straightforward and proven.

**Medium (2):**
- The risk has occurred in at least one comparable project.
- The affected code is moderately complex with some hidden dependencies.
- The mitigation strategy requires careful execution but is feasible.

**High (3):**
- The risk is inherent to the approach and is expected to manifest in some form.
- The affected code is highly complex with many hidden dependencies.
- The mitigation strategy requires significant engineering effort and may not fully prevent
  the risk.

### A.2 Impact Assessment Criteria

**Low (1):**
- Workaround exists; does not block compilation or testing.
- Affects one file or component.
- Schedule impact: 0-1 weeks.

**Medium (2):**
- Requires rework of one subsystem.
- May produce incorrect but detectable results (test failures, not silent
  miscompilations).
- Schedule impact: 2-4 weeks.

**High (3):**
- Requires rework across multiple subsystems.
- May produce silent miscompilations or prevent the compiler from producing output.
- Schedule impact: 1-3 months.

**Critical (3, flagged):**
- Threatens project viability.
- May require fundamental architectural changes.
- Schedule impact: 3+ months or project pivot.

### A.3 Score Interpretation

| Score | Action | Review Cadence | Escalation |
|-------|--------|---------------|------------|
| 1-2   | Log and monitor | Quarterly | If probability increases |
| 3-4   | Develop mitigation plan | Monthly | If mitigation proves ineffective |
| 6     | Execute mitigation plan | Bi-weekly | If risk materializes |
| 9     | Immediate mitigation, dedicated engineering resources | Weekly | Automatic -- architecture review |

### A.4 Specific File Path References

For traceability, the following key file paths from the Swift compiler (per TS-RES-01
audit) are referenced across risk entries:

**SIL Pipeline (R-01, R-12):**
- `lib/SILOptimizer/ARC/ARCSequenceOpts.cpp`
- `lib/SILOptimizer/ARC/GlobalARCSequenceDataflow.cpp`
- `lib/SILOptimizer/Mandatory/MoveOnlyChecker.cpp`
- `lib/SILOptimizer/Mandatory/MoveOnlyAddressChecker.cpp`
- `lib/SILOptimizer/Mandatory/MoveOnlyObjectChecker.cpp`
- `lib/SILOptimizer/Mandatory/MoveOnlyDiagnostics.cpp`
- `lib/SILOptimizer/Mandatory/DefiniteInitialization.cpp`
- `lib/SILOptimizer/Mandatory/MandatoryARCOpts.cpp`
- `lib/SILOptimizer/PassManager/PassPipeline.cpp`
- `lib/SILOptimizer/PassManager/Passes.def`
- `lib/SILOptimizer/Transforms/DeadObjectElimination.cpp`
- `lib/SILOptimizer/Transforms/CopyForwarding.cpp`
- `lib/SILOptimizer/Transforms/SpeculativeDevirtualization.cpp`
- `lib/SILOptimizer/Analysis/RCIdentityAnalysis.cpp`
- `lib/SILOptimizer/Analysis/EpilogueARCAnalysis.cpp`
- `lib/SILOptimizer/Analysis/ClassHierarchyAnalysis.cpp`

**Sema / Constraint Solver (R-11):**
- `lib/Sema/TypeCheckDecl.cpp`
- `lib/Sema/TypeCheckType.cpp`
- `lib/Sema/TypeCheckProtocol.cpp`
- `lib/Sema/TypeCheckProtocolInference.cpp`
- `lib/Sema/TypeCheckExpr.cpp`
- `lib/Sema/TypeCheckAttr.cpp`
- `lib/Sema/TypeCheckGeneric.cpp`
- `lib/Sema/TypeCheckDeclOverride.cpp`
- `lib/Sema/TypeCheckDeclObjC.cpp`
- `lib/Sema/ConstraintSystem.cpp`
- `lib/Sema/CSSolver.cpp`
- `lib/Sema/CSSimplify.cpp`
- `lib/Sema/CSApply.cpp`

**IRGen (R-01, R-06):**
- `lib/IRGen/GenMeta.cpp`
- `lib/IRGen/GenClass.cpp`
- `lib/IRGen/GenObjC.cpp`
- `lib/IRGen/GenReflection.cpp`
- `lib/IRGen/IRGenModule.cpp`
- `lib/IRGen/IRGenSIL.cpp`
- `lib/IRGen/GenType.cpp`
- `lib/IRGen/GenHeap.cpp`
- `lib/IRGen/GenProto.cpp`
- `lib/IRGen/GenCall.cpp`
- `lib/IRGen/GenCast.cpp`
- `lib/IRGen/Linking.cpp`
- `include/swift/IRGen/RuntimeFunctions.def`

**SILGen (R-01, R-03, R-12):**
- `lib/SILGen/SILGenApply.cpp`
- `lib/SILGen/SILGenConstructor.cpp`
- `lib/SILGen/SILGenDestructor.cpp`
- `lib/SILGen/SILGenExpr.cpp`
- `lib/SILGen/SILGenDecl.cpp`
- `lib/SILGen/SILGenType.cpp`
- `lib/SILGen/SILGenFunction.cpp`
- `lib/SILGen/SILGenBridging.cpp`
- `lib/SILGen/SILGenForeignError.cpp`

**AST (R-11):**
- `include/swift/AST/Decl.h`
- `lib/AST/Decl.cpp`
- `lib/AST/Type.cpp`
- `lib/AST/ASTContext.cpp`
- `lib/AST/ProtocolConformance.cpp`
- `lib/AST/Attr.cpp`
- `lib/AST/Builtins.def`

**Serialization (R-14):**
- `lib/Serialization/Serialization.cpp`
- `lib/Serialization/Deserialization.cpp`
- `lib/Serialization/ModuleFormat.h`
- `lib/Serialization/SerializeSIL.cpp`
- `lib/Serialization/DeserializeSIL.cpp`

**Build System (R-04):**
- `CMakeLists.txt` (root)
- `lib/CMakeLists.txt`
- `tools/CMakeLists.txt`
- `CMakePresets.json`
- `.github/workflows/ci.yml`
- `.github/workflows/binary-size.yml`

**Bootstrap / Runtime (R-05):**
- `stdlib/public/core/` (deleted, replaced by TinySwift builtins)
- `Builtins.swift` (new, per TS-RES-04 Section 5)
- `Runtime.c` (new, per TS-RES-04 Section 6)

---

*End of TinySwift Risk Register -- TS-RES-08 v1.0*
