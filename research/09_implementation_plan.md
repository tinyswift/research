# TinySwift Research Document 09: Implementation Plan & Roadmap

**Document ID**: TS-RES-09
**Version**: 1.0
**Date**: 2026-03-09
**Status**: Draft
**Related Documents**: TS-RES-01 through TS-RES-08 (all prior research)
**Audience**: Engineering team, project leads, potential contributors

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [v0.1 Scope Definition (MVP)](#2-v01-scope-definition-mvp)
3. [Six-Phase Roadmap](#3-six-phase-roadmap)
   - [Phase 0: Fork & Foundation (Weeks 1-4)](#phase-0-fork--foundation-weeks-1-4)
   - [Phase 1: Language Subsetting (Weeks 5-10)](#phase-1-language-subsetting-weeks-5-10)
   - [Phase 2: ARC Removal & Ownership (Weeks 11-20)](#phase-2-arc-removal--ownership-weeks-11-20)
   - [Phase 3: Metadata & Runtime Stripping (Weeks 21-26)](#phase-3-metadata--runtime-stripping-weeks-21-26)
   - [Phase 4: Embedded Target Bringup (Weeks 27-32)](#phase-4-embedded-target-bringup-weeks-27-32)
   - [Phase 5: Polish & Release (Weeks 33-40)](#phase-5-polish--release-weeks-33-40)
4. [GitHub Issue Titles](#4-github-issue-titles)
5. [Done Criteria per Phase](#5-done-criteria-per-phase)
6. [Effort Estimates](#6-effort-estimates)
7. [Dependencies & Critical Path](#7-dependencies--critical-path)
8. [v0.1 Release Checklist](#8-v01-release-checklist)

---

## 1. Executive Summary

### 1.1 Purpose

This document is the master implementation plan for TinySwift -- a fork of `swiftlang/swift`
(pinned to `swift-6.1-RELEASE`) that produces a value-type-only, ownership-based embedded
compiler. It translates the research findings from documents TS-RES-01 through TS-RES-08 into
a concrete, time-bounded engineering roadmap with measurable milestones, GitHub-trackable
issues, and testable acceptance criteria.

### 1.2 Implementation Approach

TinySwift follows a **subtractive engineering** strategy: begin with a working Swift compiler
and systematically remove, restrict, and replace subsystems until the result matches the
TinySwift specification. This approach was chosen over a ground-up rewrite because:

1. **Leverages battle-tested infrastructure.** The Swift compiler's parser, type checker,
   SIL pipeline, and LLVM integration represent millions of person-hours of engineering.
   Reusing them gives TinySwift correctness and performance that would take years to build
   from scratch.

2. **Enables incremental validation.** At every step, the compiler either compiles
   successfully or it does not. We can run the existing Swift test suite as a regression
   check after each change.

3. **Reduces risk.** The risk register (TS-RES-08) identifies ARC removal cascade failures
   (R-01), Sema constraint solver breakage (R-11), and ownership checker soundness gaps
   (R-03) as critical risks. Incremental subtraction lets us detect and address these
   failures immediately, rather than discovering them all at once in an integration phase.

4. **Preserves an escape hatch.** If any single change proves too disruptive, we can keep
   the problematic code as dead-code-paths and revisit it later, rather than being blocked
   on a single subsystem.

### 1.3 Total Estimated Effort

| Metric | Value |
|--------|-------|
| Total duration | 40 weeks (10 months) |
| Team size assumption | 3-5 engineers |
| Total effort | 100-150 person-weeks |
| Critical path length | 32 weeks (Phase 0 through Phase 4) |
| Lines of code removed | ~515,000 (per TS-RES-02) |
| Lines of code modified | ~80,000 (per TS-RES-02) |
| Lines of new code | ~5,000-8,000 (ownership checker extensions, builtins, runtime, tests) |

### 1.4 Team Structure Assumptions

The plan assumes the following team roles. In a smaller team, individuals may hold multiple
roles.

| Role | Count | Responsibility |
|------|-------|---------------|
| **Compiler Lead** | 1 | Architecture decisions, code review, Sema/SIL expertise |
| **SIL/IRGen Engineer** | 1-2 | ARC removal, SIL pipeline, LLVM IR generation |
| **Sema Engineer** | 1 | Parser restrictions, type checker modifications, constraint solver |
| **Embedded/Platform Engineer** | 1 | Target bringup, linker scripts, cross-compilation, CI/CD |
| **QA/Test Engineer** | 0.5-1 | Test suite development, QEMU testing, binary size tracking |

### 1.5 Key Decisions Made in Prior Research

This plan rests on the following decisions made in TS-RES-01 through TS-RES-08:

| Decision | Source | Implication |
|----------|--------|-------------|
| Value types only (no classes) | TS-RES-01, TS-RES-05 | ClassDecl rejected at parse/sema, not deleted from AST hierarchy |
| Rust-style ownership, ~Copyable by default | TS-RES-03 | MoveOnlyChecker extended to all non-trivial types |
| No ARC | TS-RES-03 | Delete `lib/SILOptimizer/ARC/`, remove ARC SIL instructions |
| No ObjC interop | TS-RES-02 | Delete `lib/ClangImporter/`, `lib/PrintAsClang/` |
| No runtime metadata | TS-RES-04 | Strip GenMeta, GenReflection, GenProto witness tables |
| Full monomorphization | TS-RES-04 | Mandatory generic specialization, no witness tables at runtime |
| Minimal C runtime | TS-RES-04 | `Runtime.c` (~300 lines): trap, memcpy, memset, optional allocator |
| Custom builtins | TS-RES-04 | `Builtins.swift` replaces entire stdlib |
| `tinyswiftc` driver | TS-RES-07 | New driver with embedded-first defaults |
| Four target architectures | TS-RES-07 | ARM64, RISC-V, x86_64 (host), WebAssembly |
| `#ifdef TINYSWIFT` guards preferred | TS-RES-02, TS-RES-07 | Minimize upstream divergence |

### 1.6 Risk Awareness

Three risks are scored at Critical (9/9) in TS-RES-08:

- **R-01: ARC Removal Cascade Failures** -- Mitigated by Phase 2's incremental approach
  and the SIL verifier-first strategy.
- **R-03: Ownership Checker Soundness Gaps** -- Mitigated by phased rollout of ~Copyable
  default (types with deinit first, then all non-trivial types).
- **R-11: Sema Constraint Solver Breakage** -- Mitigated by rejecting ClassDecl early in
  parse/sema so constraint solver class paths become dead code, not deleted code.

Five risks are scored at High (6/9): R-02 (upstream divergence), R-04 (build complexity),
R-05 (stdlib bootstrap circularity), R-09 (test infrastructure gap), R-12 (SIL instruction
set integrity). Each is addressed in the relevant phase.

---

## 2. v0.1 Scope Definition (MVP)

### 2.1 What v0.1 Is

TinySwift v0.1 is the Minimum Viable Product: a compiler that can take a meaningful embedded
program written in the TinySwift subset of Swift and produce a working bare-metal binary for
ARM64 (aarch64-none-elf) with zero runtime dependencies beyond a ~300-line C runtime.

The target demonstration program is a UART "Hello World" on an ARM64 bare-metal board
(e.g., QEMU virt machine or Raspberry Pi), proving that TinySwift can:

1. Parse and type-check TinySwift source
2. Reject classes, actors, existentials, and ObjC constructs with clear diagnostics
3. Enforce ownership (move semantics) for non-trivial types
4. Generate SIL, optimize it, lower to LLVM IR
5. Produce a linked ELF binary with no ARC symbols, no type metadata, no Swift runtime
6. Execute correctly on the target (or QEMU emulator)

### 2.2 What Compiles in v0.1

The following language features are fully supported and tested in v0.1:

**Type Declarations:**
- Struct declarations (including generic structs)
- Enum declarations (including enums with associated values, raw-value enums)
- Protocol declarations (as generic constraints only -- no existential usage)
- Extensions on structs and enums
- Typealias declarations

**Functions:**
- Free functions with full parameter labels
- Methods on structs and enums (including `mutating`)
- Static methods
- Generic functions with `where` clauses
- Parameter conventions: `borrowing`, `consuming`, `inout`
- Typed throws: `throws(E)` with concrete error types

**Ownership:**
- Move semantics for all non-trivial types
- Borrow checking (begin_borrow/end_borrow scopes)
- Exclusive access enforcement (begin_access/end_access)
- `deinit` on non-trivial structs for deterministic destruction
- `copy x` syntax for explicit copies
- Compile-time enforcement: use-after-move errors, double-consume errors

**Control Flow:**
- `if`/`else if`/`else`, `guard`
- `switch` with exhaustive pattern matching
- `for-in` loops (with integer ranges)
- `while` and `repeat-while` loops
- `defer` statements

**Generics:**
- Generic structs and functions
- Protocol constraints (`where T: Protocol`)
- Full monomorphization (all generics specialized at compile time)
- Conditional conformance

**Builtins (from TS-RES-04):**
- Integer types: `Int`, `UInt`, `Int8`-`Int64`, `UInt8`-`UInt64`
- Floating point: `Float`, `Double`
- `Bool`, `Optional<T>`, `Never`
- `UnsafePointer<T>`, `UnsafeMutablePointer<T>`
- `UnsafeRawPointer`, `UnsafeMutableRawPointer`
- `UnsafeBufferPointer<T>`, `UnsafeMutableBufferPointer<T>`
- `MemoryLayout<T>` (size, stride, alignment)

**C Interop (Minimal):**
- `@_silgen_name("c_function_name")` for calling C functions
- `@_cdecl("exported_name")` for exporting Swift functions to C

**Target:**
- ARM64 bare-metal (aarch64-none-elf) -- Tier 1

### 2.3 What Does NOT Compile in v0.1

The following are explicitly out of scope for v0.1 and produce clear error diagnostics:

| Feature | Diagnostic | v0.x Target |
|---------|-----------|-------------|
| `class` declarations | "classes are not supported in TinySwift; use 'struct'" | Never |
| `actor` declarations | "actors are not supported in TinySwift" | Never |
| `any Protocol` existentials | "existential types are not supported; use generic constraints" | Never |
| Protocol-typed variables | "use 'some Protocol' or generic constraint instead" | Never |
| `async`/`await` | "concurrency is not supported in TinySwift v0.1" | v0.3+ |
| `indirect enum` | "use explicit Box<T> for recursive types" | v0.2 |
| Closures capturing non-trivial values | "cannot capture non-trivial value in closure" | v0.2 |
| `weak`/`unowned` references | "weak and unowned references are not supported" | Never |
| `@objc`, `#selector` | "Objective-C interop is not supported" | Never |
| Macros | "macros are not supported in TinySwift v0.1" | v0.3+ |
| `String`, `Array`, `Dictionary` | "type not available; use UnsafeBufferPointer" | v0.2 |
| Dynamic casting (`as?`, `as!`) | "dynamic casting is not supported" | Never |
| `Mirror` / reflection | "reflection is not supported" | Never |
| `import Foundation` | "Foundation framework is not available" | Never |
| Complex closures with escaping captures | "escaping closures with captures not yet supported" | v0.2 |
| Protocol extensions with default implementations | Supported if monomorphizable | v0.1 |
| RISC-V target | Compiles but not fully tested | v0.2 Tier 1 |
| WebAssembly target | Compiles but not fully tested | v0.2 Tier 1 |

### 2.4 v0.1 Target Platform

**Primary target:** ARM64 bare-metal (`aarch64-none-elf`)

Rationale:
- ARM64 is the most mature embedded target in LLVM
- QEMU provides excellent ARM64 emulation for CI testing
- The Raspberry Pi and STM32MP1 families use ARM64 Cortex-A cores
- ARM64 shares architecture with macOS Apple Silicon, simplifying host-side debugging

**Secondary targets (compile-only, not fully validated):**
- RISC-V 32-bit (`riscv32-none-elf`)
- WebAssembly (`wasm32-unknown-wasi`)
- x86_64 Linux (for host testing only)

### 2.5 v0.1 Demonstration Program

The canonical v0.1 demonstration is a UART writer that outputs "Hello, TinySwift!" on an
ARM64 bare-metal target:

```swift
// hello_uart.swift -- TinySwift v0.1 demo

struct UARTPort {
    let baseAddress: UnsafeMutablePointer<UInt8>

    init(base: UInt) {
        baseAddress = UnsafeMutablePointer<UInt8>(bitPattern: base)!
    }

    func write(_ byte: UInt8) {
        baseAddress.pointee = byte
    }

    func writeString(_ s: StaticString) {
        var i: Int = 0
        let buf = s.utf8Start
        while i < s.utf8CodeUnitCount {
            write(buf[i])
            i = i &+ 1
        }
    }
}

@_silgen_name("_start")
func start() -> Never {
    let uart = UARTPort(base: 0x0900_0000) // QEMU virt UART0
    uart.writeString("Hello, TinySwift!\n")
    while true {}
}
```

Build command:
```bash
tinyswiftc --target aarch64-none-elf --cpu cortex-a53 -Osize \
    --linker-script qemu-virt.ld hello_uart.swift -o hello.elf
```

Validation:
```bash
qemu-system-aarch64 -M virt -cpu cortex-a53 -nographic -kernel hello.elf
# Expected output: "Hello, TinySwift!"
```

---

## 3. Six-Phase Roadmap

### Phase 0: Fork & Foundation (Weeks 1-4)

**Objective:** Establish the TinySwift fork, CI/CD pipeline, and build system. Delete all
directories classified as DELETE in TS-RES-02. Verify the remaining code compiles cleanly.

**Duration:** 4 weeks
**Engineers:** 2 (Compiler Lead + Embedded/Platform Engineer)
**Risk level:** Low-Medium (R-04: Build System Complexity)

#### Week 1: Fork Setup

**Tasks:**

1. **Fork `swiftlang/swift` at `swift-6.1-RELEASE` tag.**
   - Create the `tinyswift/tinyswift` GitHub repository.
   - Tag the fork point as `upstream-swift-6.1-RELEASE` for future reference.
   - Create the `main` branch from this tag.

2. **Create `research/` directory and commit all 8 research documents.**
   - These serve as the project's living design documentation.

3. **Set up branch protection rules.**
   - `main` requires PR reviews and CI passing.
   - No force pushes to `main`.

4. **Create `CMakePresets.json` with TinySwift presets.**
   - `tinyswift-debug`, `tinyswift-release`, `tinyswift-embedded-arm64`,
     `tinyswift-embedded-riscv`, `tinyswift-embedded-wasm` (per TS-RES-07, Section 2.4).
   - Add `TINYSWIFT_BUILD` CMake option and conditional compilation guards
     (`TINYSWIFT=1`, `TINYSWIFT_NO_CLASSES=1`, `TINYSWIFT_NO_OBJC=1`,
     `TINYSWIFT_NO_ARC=1`, `TINYSWIFT_NO_RUNTIME_METADATA=1`).

5. **Verify initial build.**
   - The unmodified Swift compiler must build successfully with `--preset tinyswift-debug`.
   - This establishes the baseline.

#### Week 2: Directory Deletion

**Tasks:**

6. **Delete the 21 `lib/` directories classified as DELETE in TS-RES-02.**

   Deletion order follows TS-RES-02, Section 9 (recommended deletion order), which
   prioritizes leaf dependencies first to minimize cascading build failures:

   **Batch 1 -- No internal dependents (safe to delete first):**
   - `lib/APIDigester/`
   - `lib/ConstExtract/`
   - `lib/Localization/`
   - `lib/Markup/`
   - `lib/Migrator/`
   - `lib/Refactoring/`
   - `lib/StaticMirror/`
   - `lib/SwiftRemoteMirror/`
   - `lib/SymbolGraphGen/`
   - `lib/Tooling/`

   **Batch 2 -- Some internal dependents, but dependents are also being deleted:**
   - `lib/IDE/`
   - `lib/IDETool/`
   - `lib/Index/`
   - `lib/RemoteAST/`
   - `lib/SwiftRemoteInspection/`

   **Batch 3 -- Deeper integration, requires `#include` and CMake fixup:**
   - `lib/ClangImporter/` (referenced by Frontend, Sema; requires stub/guard)
   - `lib/Immediate/` (referenced by FrontendTool)
   - `lib/PrintAsClang/` (referenced by Frontend)
   - `lib/Macros/` (referenced by Sema/ASTGen)
   - `lib/CompilerSwiftSyntax/`
   - `lib/SwiftSyntax/`

   For each deletion:
   - Remove `add_subdirectory()` from parent `CMakeLists.txt`.
   - Remove link dependencies from downstream CMake targets.
   - Stub or guard any `#include` references in retained code with
     `#ifndef TINYSWIFT` / `#ifdef TINYSWIFT` guards.

7. **Delete corresponding `include/swift/` headers.**
   - `include/swift/ClangImporter/` -- DELETE
   - `include/swift/IDE/` -- DELETE
   - `include/swift/Index/` -- DELETE
   - `include/swift/Migrator/` -- DELETE
   - `include/swift/PrintAsClang/` -- DELETE
   - `include/swift/Refactoring/` -- DELETE
   - `include/swift/RemoteAST/` -- DELETE
   - `include/swift/StaticMirror/` -- DELETE
   - `include/swift/SwiftRemoteMirror/` -- DELETE
   - `include/swift/SymbolGraphGen/` -- DELETE

8. **Delete corresponding `tools/` binaries that depend on deleted libs.**
   - `tools/swift-api-digester/`
   - `tools/swift-ide-test/`
   - `tools/swift-refactor/`
   - `tools/swift-remoteast-test/`
   - `tools/swift-symbolgraph-extract/`

9. **Fix all compilation errors introduced by deletions.**
   - Expected: 50-100 files will have broken `#include` references.
   - Strategy: Replace with `#ifdef TINYSWIFT` stubs or forward declarations.
   - Target: clean compile with `--preset tinyswift-debug`.

#### Week 3: CI/CD Pipeline

**Tasks:**

10. **Set up GitHub Actions CI pipeline (per TS-RES-07, Section 4).**
    - `.github/workflows/ci.yml` -- Main CI: build on macOS + Linux, test, cross-compile
      smoke tests, binary size tracking.
    - `.github/workflows/nightly.yml` -- Nightly full test suite.

11. **Configure build caching.**
    - `sccache` for C++ compilation caching.
    - GitHub Actions cache for build artifacts.
    - Target: incremental rebuild under 5 minutes.

12. **Set up cross-compilation toolchains in CI.**
    - ARM GNU Toolchain for `aarch64-none-elf`.
    - xPack RISC-V Toolchain for `riscv32-none-elf`.
    - WASI SDK for `wasm32-unknown-wasi`.

13. **Create initial smoke test.**
    - `test/TinySwift/smoke/hello_tinyswift.swift` (infinite loop program).
    - Verify it compiles for x86_64 host.
    - Verify `nm` output contains no `swift_retain`, `swift_release`, `swift_allocObject`.

#### Week 4: Build Verification & Documentation

**Tasks:**

14. **Verify full build pipeline.**
    - Debug build completes in under 30 minutes on 8-core machine.
    - All retained lib/ directories compile without errors.
    - Cross-compilation presets produce object files for all 4 targets.

15. **Implement forbidden-symbol CI check (per TS-RES-07, Section 6.3).**
    - Script that scans compiled object files for forbidden runtime symbols.
    - Runs on every PR.

16. **Create `CONTRIBUTING.md` with build instructions.**
    - Document exact toolchain versions and download URLs.
    - Document CMake preset usage.
    - Document the `#ifdef TINYSWIFT` guard convention.

17. **Create project board with Phase 0 issues marked as complete.**

---

### Phase 1: Language Subsetting (Weeks 5-10)

**Objective:** Implement the TinySwift grammar restrictions from TS-RES-05. The compiler
must reject classes, actors, existentials, and ObjC constructs with clear diagnostics while
continuing to compile all valid TinySwift programs.

**Duration:** 6 weeks
**Engineers:** 2-3 (Sema Engineer + Compiler Lead + partial SIL/IRGen Engineer)
**Risk level:** High (R-11: Sema Constraint Solver Breakage)
**Dependencies:** Phase 0 complete (fork builds cleanly)

#### Weeks 5-6: Parser & AST Restrictions

**Tasks:**

18. **Add TinySwift diagnostic IDs to `include/swift/AST/DiagnosticsSema.def`.**
    - `tinyswift_class_not_supported`: "classes are not supported in TinySwift; use 'struct' for value types"
    - `tinyswift_actor_not_supported`: "actors are not supported in TinySwift"
    - `tinyswift_existential_not_supported`: "existential types ('any %0') are not supported; use generic constraints"
    - `tinyswift_objc_not_supported`: "Objective-C interop is not supported in TinySwift"
    - `tinyswift_async_not_supported`: "concurrency (async/await) is not supported in TinySwift v0.1"
    - `tinyswift_indirect_enum_not_supported`: "indirect enums are not supported; use explicit Box<T>"
    - `tinyswift_weak_not_supported`: "weak references are not supported in TinySwift"
    - `tinyswift_unowned_not_supported`: "unowned references are not supported in TinySwift"
    - `tinyswift_untyped_throws_not_supported`: "bare 'throws' is not supported; use 'throws(ConcreteErrorType)'"
    - `tinyswift_macro_not_supported`: "macros are not supported in TinySwift v0.1"
    - `tinyswift_dynamic_cast_not_supported`: "dynamic casting ('as?', 'as!') is not supported"

19. **Reject `class` declarations in `lib/Sema/TypeCheckDecl.cpp`.**
    - At the top of `visitClassDecl()`, check for TinySwift mode and emit
      `tinyswift_class_not_supported` diagnostic.
    - Skip further type-checking of the class body.
    - Do NOT delete ClassDecl from the AST hierarchy (per TS-RES-02, Section 3.3.1).

20. **Reject `actor` declarations.**
    - Same approach as class rejection in `visitActorDecl()` or equivalent.

21. **Reject `@objc` and related attributes in `lib/Sema/TypeCheckAttr.cpp`.**
    - Reject: `@objc`, `@objcMembers`, `@IBOutlet`, `@IBAction`, `@IBDesignable`,
      `@IBInspectable`, `@NSManaged`, `@NSCopying`, `@dynamic`.
    - Emit `tinyswift_objc_not_supported` for each.

22. **Reject `async` functions and `await` expressions.**
    - In `lib/Sema/TypeCheckDecl.cpp`: reject `async` modifier on function declarations.
    - In `lib/Sema/TypeCheckExpr.cpp`: reject `await` expressions.

23. **Reject `indirect` enum cases.**
    - In `lib/Sema/TypeCheckDecl.cpp`: reject `indirect` keyword on enum/case declarations.

24. **Reject `weak` and `unowned` modifiers.**
    - In `lib/Sema/TypeCheckAttr.cpp` or `TypeCheckDecl.cpp`: reject `weak` and `unowned`
      property modifiers.

#### Weeks 7-8: Existential & Type Restrictions

**Tasks:**

25. **Reject existential types (`any P`) in `lib/Sema/TypeCheckType.cpp`.**
    - When constructing an ExistentialType, check for TinySwift mode.
    - Emit `tinyswift_existential_not_supported`.
    - Allow protocol types only in generic constraints (where clauses) and protocol
      composition constraints.

26. **Reject protocol-typed variables and parameters.**
    - A variable declared as `let x: SomeProtocol` (without `some` or generic parameter)
      must be rejected.
    - Allow `some Protocol` (opaque return types) since they are monomorphized.

27. **Reject `as?` and `as!` dynamic casts for non-trivial types.**
    - In `lib/Sema/TypeCheckExpr.cpp`: reject conditional and forced cast expressions
      that require runtime type metadata.
    - Keep `as` for compile-time-known type coercions.

28. **Reject bare `throws` (require typed throws).**
    - In function signature type-checking: reject `throws` without a concrete error type.
    - Allow `throws(ConcreteErrorType)`.
    - This enforces TS-RES-05's typed throws requirement.

29. **Restrict `import` to TinySwift-compatible modules.**
    - Reject imports of modules that TinySwift cannot process (Foundation, UIKit, etc.).
    - Allow imports of other TinySwift modules and C headers via `@_silgen_name`.

30. **Add comprehensive negative tests for all rejected constructs.**
    - `test/TinySwift/reject/class_rejected.swift`
    - `test/TinySwift/reject/actor_rejected.swift`
    - `test/TinySwift/reject/existential_rejected.swift`
    - `test/TinySwift/reject/async_rejected.swift`
    - `test/TinySwift/reject/indirect_enum_rejected.swift`
    - `test/TinySwift/reject/objc_attributes_rejected.swift`
    - `test/TinySwift/reject/weak_unowned_rejected.swift`
    - `test/TinySwift/reject/bare_throws_rejected.swift`
    - `test/TinySwift/reject/dynamic_cast_rejected.swift`
    - Each test uses `// RUN:` and `// expected-error` annotations for lit-based testing.

#### Weeks 9-10: Positive Tests & Constraint Solver Validation

**Tasks:**

31. **Create comprehensive positive test suite for TinySwift-valid programs.**
    - `test/TinySwift/valid/structs.swift` -- struct declarations, memberwise init,
      computed properties, stored properties.
    - `test/TinySwift/valid/enums.swift` -- raw-value enums, associated-value enums,
      pattern matching.
    - `test/TinySwift/valid/generics.swift` -- generic structs, generic functions,
      where clauses, protocol constraints.
    - `test/TinySwift/valid/protocols.swift` -- protocol declarations, conformance,
      extensions, conditional conformance.
    - `test/TinySwift/valid/functions.swift` -- free functions, methods, static methods,
      parameter labels, default arguments.
    - `test/TinySwift/valid/control_flow.swift` -- if/else, guard, switch, loops, defer.
    - `test/TinySwift/valid/typed_throws.swift` -- typed error handling.
    - `test/TinySwift/valid/operators.swift` -- custom operators, operator overloading.

32. **Validate constraint solver behavior with TinySwift restrictions.**
    - Run the positive test suite and verify type inference works correctly.
    - Test edge cases identified in TS-RES-08, R-11:
      - Protocol composition constraints (`P1 & P2`) without `AnyObject`.
      - Overload resolution with only struct initializer candidates.
      - Generic return type inference in closures.
      - Literal convertibility for integer and float literals.
    - Use `-debug-constraints` to trace solver behavior for complex cases.
    - Strategy per R-11 mitigation: do NOT delete class-related constraint rules; let them
      become dead code via early ClassDecl rejection.

33. **Port applicable tests from Swift's existing test suite.**
    - Scan `test/` for tests that use only structs, enums, and protocols.
    - Copy and adapt (remove any class expectations) to `test/TinySwift/ported/`.
    - Target: 100+ ported tests covering Sema, SILGen, and IRGen for value types.

34. **Verify full test suite passes on CI.**
    - All negative tests produce expected diagnostics.
    - All positive tests compile successfully.
    - No regressions in retained Swift test infrastructure.

---

### Phase 2: ARC Removal & Ownership (Weeks 11-20)

**Objective:** Remove ARC from the compiler pipeline and implement TinySwift's Rust-style
ownership model. This is the CRITICAL PATH of the project -- the most technically
challenging and highest-risk phase.

**Duration:** 10 weeks
**Engineers:** 3-4 (all hands -- SIL/IRGen Engineer + Compiler Lead + Sema Engineer + QA)
**Risk level:** Critical (R-01: ARC Removal Cascade Failures, R-03: Ownership Checker
Soundness Gaps, R-12: SIL Instruction Set Integrity)
**Dependencies:** Phase 1 complete (language subsetting works)

This phase implements the 5-phase ARC removal strategy from TS-RES-03, Section 6, plus the
ownership checker extensions from TS-RES-03, Section 5.

#### Weeks 11-12: ARC Phase A -- SILGen Neutralization

**Goal:** Ensure SILGen never emits ARC instructions in TinySwift mode, even before
removing them from the pipeline.

**Tasks:**

35. **Add TinySwift SIL verifier pass.**
    - Create `lib/SILOptimizer/Mandatory/TinySwiftVerifier.cpp`.
    - Run after SILGen, before any optimization.
    - Assert that zero ARC instructions exist in the function:
      `strong_retain`, `strong_release`, `unmanaged_retain_value`,
      `unmanaged_release_value`, `autorelease_value`, `set_deallocating`,
      `alloc_ref`, `dealloc_ref`, `class_method`, `super_method`,
      `objc_method`, `objc_super_method`.
    - If any are found, emit a compiler internal error with the instruction and location.
    - This is the primary safety net for all subsequent ARC removal work.

36. **Guard SILGen class-specific emission paths.**
    - In `lib/SILGen/SILGenApply.cpp`: guard `ClassMethod`, `SuperMethod`,
      `DynamicMethod` dispatch kinds with `#ifdef TINYSWIFT` rejection.
    - In `lib/SILGen/SILGenConstructor.cpp`: guard `alloc_ref` emission.
    - In `lib/SILGen/SILGenDestructor.cpp`: guard class deinit emission (keep struct deinit).
    - In `lib/SILGen/SILGenExpr.cpp`: guard class instance creation.
    - In `lib/SILGen/SILGenType.cpp`: guard vtable emission (`sil_vtable`).
    - In `lib/SILGen/SILGenBridging.cpp`: guard with `#ifdef TINYSWIFT` (entire file).
    - In `lib/SILGen/SILGenForeignError.cpp`: guard with `#ifdef TINYSWIFT` (entire file).

37. **Verify TinySwift verifier passes on all existing test programs.**
    - The verifier should find zero ARC instructions because Phase 1 already rejected
      classes at the sema level.
    - Any failures indicate SILGen code paths that emit ARC instructions for value types
      -- these must be investigated and fixed.

#### Weeks 13-14: ARC Phase B -- Pipeline Modification

**Goal:** Remove ARC optimization passes from the SIL pipeline and keep OSSA form through
to IRGen.

**Tasks:**

38. **Delete `lib/SILOptimizer/ARC/` directory entirely.**
    - Per TS-RES-03: ~8,000 lines of ARC-specific optimization code.
    - Files: `ARCSequenceOpts.cpp`, `ARCLoopOpts.cpp`, `ARCRegionState.cpp`,
      `GlobalARCSequenceDataflow.cpp`, `RCStateTransition.cpp`, `ARCBBState.cpp`,
      `ARCMatchingSet.cpp`, `RefCountState.cpp`.
    - Remove from `lib/SILOptimizer/CMakeLists.txt`.

39. **Remove ARC passes from the pass pipeline.**
    - In `lib/SILOptimizer/PassManager/PassPipeline.cpp`:
      - Remove `addARCSequenceOpts()` invocations.
      - Remove `addARCOptPasses()` invocations.
      - Remove `addARCLoopOpts()` invocations.
      - Guard with `#ifdef TINYSWIFT_NO_ARC` or remove entirely.

40. **Bypass OwnershipModelEliminator.**
    - Per TS-RES-03, Section 2.3.3: TinySwift keeps OSSA form through to IRGen.
    - In `lib/SILOptimizer/Mandatory/OwnershipModelEliminator.cpp`:
      - Add early return in TinySwift mode: `if (TinySwift) return;`
    - This means `begin_borrow`/`end_borrow`, `copy_value`, `destroy_value`, and
      `move_value` survive to IRGen.

41. **Modify IRGen to handle OSSA instructions directly.**
    - In `lib/IRGen/IRGenSIL.cpp`:
      - `visitCopyValueInst()`: For trivial types, emit bitwise copy. For non-trivial
        types, this should not appear (the ownership checker rejects it). Emit
        `llvm_unreachable` for non-trivial copy_value in TinySwift mode.
      - `visitDestroyValueInst()`: Emit call to the type's destructor (deinit) or no-op
        for trivial types.
      - `visitMoveValueInst()`: Forward the value (no-op in LLVM IR; just update the
        value mapping).
      - `visitBeginBorrowInst()` / `visitEndBorrowInst()`: No-op in LLVM IR (borrow
        scopes are compile-time-only).
    - Remove `visitStrongRetainInst()`, `visitStrongReleaseInst()` emission behind
      `#ifdef TINYSWIFT_NO_ARC`.
    - Remove `visitAllocRefInst()`, `visitDeallocRefInst()` behind guard.
    - Remove `visitClassMethodInst()`, `visitSuperMethodInst()` behind guard.

42. **Remove ARC runtime function declarations from IRGen.**
    - In `include/swift/IRGen/RuntimeFunctions.def` or `lib/IRGen/IRGenModule.cpp`:
      - Guard `swift_retain`, `swift_release`, `swift_allocObject`,
        `swift_deallocObject`, `swift_initClassMetadata` declarations with
        `#ifdef TINYSWIFT_NO_ARC`.

43. **Delete `lib/IRGen/GenHeap.cpp` content (heap object generation).**
    - Guard entire file content with `#ifdef TINYSWIFT` or conditionally remove.
    - No heap objects exist in TinySwift.

44. **Verify compilation and test suite after ARC pipeline removal.**
    - All Phase 1 tests must still pass.
    - The TinySwift SIL verifier must still pass.
    - The forbidden-symbol check must find zero ARC symbols in compiled objects.

#### Weeks 15-17: ARC Phase C -- Ownership Checker Extension

**Goal:** Extend the MoveOnlyChecker to enforce ownership on ALL non-trivial types, not
just explicitly `~Copyable` types.

**Tasks:**

45. **Extend `MarkUnresolvedNonCopyableValueInst` insertion in SILGen.**
    - Per TS-RES-03, Section 5.2.1: Change the guard from `type->isNonCopyable()` to
      `!type->isTrivial(F)`.
    - Locations to modify in `lib/SILGen/`:
      - `SILGenFunction::emitPatternBinding()`
      - `SILGenFunction::emitReturnExpr()`
      - `SILGenApply.cpp`: argument emission for non-trivial parameters
      - Any other site that currently inserts the marker only for `~Copyable`.
    - This single conceptual change makes the MoveOnlyChecker universal.

46. **Phase ownership rollout (per R-03 mitigation).**
    - **Step 1 (Week 15):** Apply to types with explicit `deinit` only.
      Test thoroughly -- these are types that were already likely `~Copyable`.
    - **Step 2 (Week 16):** Apply to all types containing `UnsafeMutablePointer` fields.
      These represent owned resources.
    - **Step 3 (Week 17):** Apply to ALL non-trivial types.
      This is the full TinySwift semantics.

47. **Add TinySwift-specific ownership diagnostics (from TS-RES-03, Section 5.2.3).**
    - `tinyswift_implicit_copy_of_nontrivial`: "implicit copy of non-trivial value '%0';
      use 'copy %0' for explicit copy or restructure to avoid copy"
    - `tinyswift_copy_of_noncopyable`: "cannot copy value of type '%0' which has a deinit;
      provide a 'consuming func copy() -> Self' method"
    - `tinyswift_escaping_capture_of_movonly`: "cannot capture non-trivial value '%0' in
      escaping closure; use 'consuming' closure or borrow explicitly"
    - `tinyswift_partial_consume_with_deinit`: "cannot partially consume struct '%0' which
      has a deinit"

48. **Implement `copy x` expression handling for non-trivial types.**
    - `explicit_copy_value` on trivial types: allowed (no-op).
    - `explicit_copy_value` on non-trivial types without `deinit`: allowed (memberwise copy).
    - `explicit_copy_value` on types with `deinit`: allowed only if type provides
      `consuming func copy() -> Self`.
    - `copy_value` (implicit) on non-trivial types: ERROR.

49. **Develop ownership test suite.**
    - `test/TinySwift/ownership/move_semantics.swift` -- basic move, use-after-move error
    - `test/TinySwift/ownership/borrowing.swift` -- borrow scopes, consume-during-borrow error
    - `test/TinySwift/ownership/consuming_params.swift` -- consuming parameter convention
    - `test/TinySwift/ownership/inout_exclusivity.swift` -- exclusive access enforcement
    - `test/TinySwift/ownership/struct_deinit.swift` -- deterministic destruction
    - `test/TinySwift/ownership/partial_move.swift` -- field-by-field consumption
    - `test/TinySwift/ownership/copy_expression.swift` -- explicit copy syntax
    - `test/TinySwift/ownership/trivial_types.swift` -- trivial types are freely copyable
    - `test/TinySwift/ownership/conditional_move.swift` -- drop flags for conditional moves
    - `test/TinySwift/ownership/closure_capture.swift` -- closure capture of non-trivial values

#### Weeks 18-20: ARC Phase D & E -- Stabilization and SemanticARCOpts

**Goal:** Stabilize the ownership model, canonicalize OSSA, and clean up remaining ARC
artifacts.

**Tasks:**

50. **Modify SemanticARCOpts for TinySwift.**
    - Per TS-RES-03, Section 2.3.2: keep but modify.
    - The pass canonicalizes ownership operations (eliminates redundant copy/destroy pairs,
      converts copies to borrows where possible).
    - In TinySwift mode, it becomes the primary ownership canonicalization pass.
    - Ensure it correctly handles the extended set of non-trivial types.

51. **Implement drop flag elimination optimization.**
    - Per TS-RES-03, Section 5.4: for conditional moves, prefer compile-time analysis over
      runtime drop flags.
    - Definite assignment analysis: insert `destroy_value` only on non-consuming paths.
    - Split-edge destruction: insert cleanup on specific CFG edges.
    - Fallback: stack-allocated boolean flags for complex control flow.

52. **Remove `moveonlyvalue_to_copyable` SIL instruction handling.**
    - Per TS-RES-03, Section 3.6: this conversion makes no sense in TinySwift where all
      non-trivial types are move-only.
    - Guard with `#ifdef TINYSWIFT`.

53. **Handle `alloc_box` for closure captures.**
    - Per TS-RES-03, Section 3.4: `alloc_box` (heap allocation for captures) must be
      stack-promoted where possible.
    - In v0.1, closures that capture non-trivial values are rejected.
    - Closures that capture only trivial values: `alloc_box` becomes `alloc_stack`
      via the existing `AllocBoxToStack` optimization pass (keep this pass).

54. **Run property-based testing on ownership checker (per R-03 and R-09 mitigation).**
    - Develop a test harness that generates random valid and invalid TinySwift programs.
    - Verify: valid programs compile, invalid programs produce ownership diagnostics.
    - Run under ASan/MSan to catch memory safety violations in compiled programs.

55. **Comprehensive Phase 2 regression testing.**
    - All Phase 0 tests pass.
    - All Phase 1 tests pass.
    - All Phase 2 ownership tests pass.
    - Forbidden-symbol check: zero ARC symbols in all compiled objects.
    - Binary size check: trivial programs still under 4KB.

---

### Phase 3: Metadata & Runtime Stripping (Weeks 21-26)

**Objective:** Remove all runtime type metadata emission, implement the TinySwift builtins
(`Builtins.swift`) and minimal C runtime (`Runtime.c`), remove existential container support,
and make generic specialization (monomorphization) mandatory.

**Duration:** 6 weeks
**Engineers:** 2-3 (SIL/IRGen Engineer + Compiler Lead + Embedded/Platform Engineer)
**Risk level:** High (R-05: Stdlib Bootstrap Circularity, R-10: Monomorphization Bloat)
**Dependencies:** Phase 2 complete (ARC removed, ownership working)

#### Weeks 21-22: Metadata Elimination

**Tasks:**

56. **Remove type metadata emission in `lib/IRGen/GenMeta.cpp`.**
    - Per TS-RES-04, Section 2:
      - Remove `ClassContextDescriptorBuilder` (dead code -- no classes).
      - Remove `StructContextDescriptorBuilder` (no runtime struct metadata).
      - Remove `EnumContextDescriptorBuilder` (no runtime enum metadata).
      - Remove `ProtocolDescriptorBuilder` (no runtime protocol descriptors).
    - Guard with `#ifdef TINYSWIFT_NO_RUNTIME_METADATA`.
    - Keep type layout computation (size, stride, alignment) -- these are needed at
      compile time.

57. **Remove reflection metadata emission in `lib/IRGen/GenReflection.cpp`.**
    - Per TS-RES-04, Section 2.1.4:
      - Remove `emitFieldDescriptors()`.
      - Remove `emitReflectionMetadata()`.
      - Remove `emitBuiltinReflectionMetadata()`.
    - Guard entire file's emission with `#ifdef TINYSWIFT_NO_RUNTIME_METADATA`.

58. **Remove metadata record emission in `lib/IRGen/GenDecl.cpp`.**
    - `emitTypeMetadataRecords()` → no-op in TinySwift.
    - `emitProtocolConformances()` → no-op.
    - `emitFieldDescriptors()` → no-op.
    - `emitProtocolConformanceRecord()` → no-op.

59. **Remove witness table emission in `lib/IRGen/GenProto.cpp`.**
    - Per TS-RES-04, Section 2.2.2: no witness tables at runtime.
    - Protocol conformance is checked at compile time only.
    - Guard witness table emission with `#ifdef TINYSWIFT_NO_RUNTIME_METADATA`.

60. **Remove existential container support in `lib/IRGen/GenExistential.cpp`.**
    - Per TS-RES-04, Section 3: existentials eliminated entirely.
    - Guard or remove existential container layout, allocation, and projection code.

61. **Simplify `lib/IRGen/GenCast.cpp`.**
    - Remove dynamic cast support (`as?`, `as!` for class hierarchies).
    - Keep compile-time-known type coercions.

62. **Remove value witness table runtime emission in `lib/IRGen/GenValueWitness.cpp`.**
    - Replace with compile-time value operations.
    - Type layout (copy, destroy, move) is determined statically.

63. **Verify: no metadata sections in compiled binaries.**
    - Use `llvm-objdump --section-headers` to verify absence of:
      `__swift5_types`, `__swift5_proto`, `__swift5_fieldmd`, `__swift5_assocty`,
      `__swift5_reflstr`, `__swift5_typeref`, `__swift5_capture`, `__swift5_builtin`.
    - Add this check to CI.

#### Weeks 23-24: Builtins & Runtime

**Tasks:**

64. **Implement `Builtins.swift` (per TS-RES-04, Section 5).**
    - Location: `stdlib/public/TinySwift/Builtins.swift`.
    - Types to define:
      - `Int`, `UInt`, `Int8`-`Int64`, `UInt8`-`UInt64` -- wrapping Builtin integer types.
      - `Float`, `Double` -- wrapping Builtin float types.
      - `Bool` -- wrapping `Builtin.Int1`.
      - `Optional<Wrapped>` -- two-case enum.
      - `UnsafePointer<Pointee>`, `UnsafeMutablePointer<Pointee>` -- pointer wrappers.
      - `UnsafeRawPointer`, `UnsafeMutableRawPointer`.
      - `UnsafeBufferPointer<Element>`, `UnsafeMutableBufferPointer<Element>`.
      - `MemoryLayout<T>` -- compile-time size/stride/alignment.
      - `Never` -- uninhabited type.
      - `StaticString` -- compile-time string for diagnostics/UART output.
    - All types must be trivially copyable or explicitly `~Copyable`.
    - No closures, no existentials, no generics that require witness tables.

65. **Implement `Runtime.c` (per TS-RES-04, Section 6).**
    - Location: `stdlib/public/TinySwift/Runtime.c`.
    - Functions:
      - `void __tinyswift_trap(void)` -- abort/trap for precondition failures.
      - `void *memcpy(void *, const void *, size_t)` -- if not provided by platform.
      - `void *memset(void *, int, size_t)` -- if not provided by platform.
      - `void *__tinyswift_alloc(size_t)` -- optional bump allocator stub.
      - `void __tinyswift_dealloc(void *)` -- optional deallocator stub.
    - Platform-specific `#ifdef` paths for ARM64, RISC-V, WebAssembly.
    - Total: ~300 lines of C.

66. **Bootstrap the builtins module.**
    - Per TS-RES-04, Section 7 and TS-RES-08, R-05 mitigation:
      - Compile `Builtins.swift` using stock `swiftc -enable-embedded-swift -no-allocations
        -parse-as-library -emit-module`.
      - Verify with `nm` that the object contains zero ARC/metadata symbols.
      - If stock `swiftc` emits unwanted symbols, use SIL round-tripping (emit SIL, edit,
        re-parse) as fallback (per R-05 contingency plan).
    - Produce `.swiftmodule` and `.o` for each target architecture.

67. **Integrate builtins into the TinySwift build system.**
    - Add CMake targets for building the builtins module per target.
    - `tinyswiftc` driver auto-imports the builtins module.
    - The builtins module is linked statically into every TinySwift binary.

#### Weeks 25-26: Monomorphization & Integration

**Tasks:**

68. **Make generic specialization mandatory.**
    - Per TS-RES-04, Section 4: all generic code must be monomorphized.
    - Enable `-enable-mandatory-specialization` (already exists in Embedded Swift).
    - In the SIL pass pipeline, add a verification pass after specialization that asserts:
      no unspecialized generic functions survive to IRGen.
    - If a generic function cannot be specialized (e.g., recursive generic with unbounded
      depth), emit a diagnostic: "cannot monomorphize generic function '%0'; consider
      reducing generic nesting depth."

69. **Delete the Swift standard library from the TinySwift build.**
    - Remove `stdlib/public/core/` from the build (TinySwift uses `Builtins.swift` instead).
    - Remove `stdlib/public/runtime/` from the build (TinySwift uses `Runtime.c` instead).
    - Keep `stdlib/public/TinySwift/` (new directory for builtins + runtime).

70. **Modify module serialization for TinySwift.**
    - Per TS-RES-02, Section 3.3.11 and TS-RES-08, R-14:
      - Add a version discriminator to the `.swiftmodule` format.
      - TinySwift modules cannot be loaded by stock `swiftc` (and vice versa for modules
        containing classes).
      - Strip class metadata, ARC metadata, and existential metadata from serialized output.

71. **Run end-to-end integration test.**
    - Compile a program that uses: structs, enums, generics, protocols, typed throws,
      `UnsafeMutablePointer`, `@_silgen_name` C FFI.
    - Verify: compiles, no ARC symbols, no metadata sections, binary under 4KB for trivial
      programs.

72. **Phase 3 binary size regression check.**
    - Run binary size benchmarks (per TS-RES-07, Section 6.2).
    - Compare against budgets: empty <200B, hello <500B, structs <500B, enums <800B,
      generics <1000B.
    - If monomorphization bloat exceeds budget, investigate with `llvm-nm` and adjust
      `MergeFunctions` pass configuration.

---

### Phase 4: Embedded Target Bringup (Weeks 27-32)

**Objective:** Bring up all four target architectures, implement the `tinyswiftc` driver,
create linker script support, and validate end-to-end compilation and execution on real
hardware or emulators.

**Duration:** 6 weeks
**Engineers:** 2-3 (Embedded/Platform Engineer + SIL/IRGen Engineer + QA)
**Risk level:** Medium (R-06: LLVM Backend Assumptions, R-07: WebAssembly Limitations)
**Dependencies:** Phase 3 complete (builtins and runtime working)

#### Weeks 27-28: tinyswiftc Driver & ARM64 Target

**Tasks:**

73. **Implement the `tinyswiftc` driver (per TS-RES-07, Section 3).**
    - Location: `tools/driver/tinyswiftc_main.cpp`.
    - The driver wraps `tinyswift-frontend` with embedded-first defaults.
    - Implicit flags applied to every invocation:
      `-embedded -no-allocations -static -parse-as-library
       -Xfrontend -disable-objc-interop
       -Xfrontend -enable-experimental-move-only
       -Xfrontend -disable-reflection-metadata
       -Xfrontend -disable-generic-metadata`
    - Implement `--target <triple>` flag with target triple parsing.
    - Implement `--sysroot <path>` flag with resolution order (per TS-RES-07, Section 3.4).
    - Implement all output modes: `-emit-executable`, `-emit-object`, `-emit-ir`,
      `-emit-bc`, `-emit-sil`, `-emit-assembly`, `-emit-library`.
    - Implement `--linker-script <path>` support.
    - Implement `--stack-size`, `--heap-size`, `--entry-point` flags.

74. **ARM64 bare-metal target bringup.**
    - Target triple: `aarch64-none-elf`.
    - Create default linker script: `share/tinyswift/linker-scripts/aarch64-none-elf/default.ld`.
    - Linker script defines: `.text`, `.rodata`, `.data`, `.bss`, `__stack_top`.
    - Use LLVM `lld` as the linker.
    - Test with QEMU `virt` machine (`qemu-system-aarch64 -M virt -cpu cortex-a53`).

75. **UART demo program end-to-end on QEMU.**
    - Compile `hello_uart.swift` (from Section 2.5) with `tinyswiftc`.
    - Run on QEMU virt machine.
    - Verify "Hello, TinySwift!" appears on serial output.
    - This is the primary v0.1 milestone demonstration.

76. **ARM64 CI integration.**
    - Add QEMU-based execution test to CI pipeline.
    - Install `qemu-system-aarch64` in CI runners.
    - Compile + run the UART demo on every PR.

#### Weeks 29-30: RISC-V & Additional ARM64 Tests

**Tasks:**

77. **RISC-V 32-bit bare-metal target bringup.**
    - Target triple: `riscv32-none-elf`.
    - Create default linker script: `share/tinyswift/linker-scripts/riscv32-none-elf/default.ld`.
    - Use RISC-V specific LLVM codegen flags: `-march=rv32imac -mabi=ilp32`.
    - Test with QEMU `virt` machine (`qemu-system-riscv32 -M virt`).

78. **RISC-V UART demo on QEMU.**
    - Adapt `hello_uart.swift` for RISC-V UART base address.
    - Compile with `tinyswiftc --target riscv32-none-elf`.
    - Run on QEMU and verify output.

79. **RISC-V CI integration.**
    - Add QEMU-based RISC-V execution test to CI.

80. **Expand ARM64 test suite.**
    - Test programs exercising:
      - Struct construction and field access
      - Enum pattern matching
      - Generic function instantiation (monomorphization)
      - Typed error handling
      - Ownership (move, borrow, consume)
      - `UnsafeMutablePointer` operations (memory-mapped I/O)
    - Compile + run on QEMU for each.

#### Weeks 31-32: WebAssembly & x86_64 Targets

**Tasks:**

81. **WebAssembly target bringup.**
    - Target triples: `wasm32-unknown-wasi` (WASI) and `wasm32-unknown-unknown` (freestanding).
    - Use `wasm-ld` for linking.
    - Implement Wasm-specific `Runtime.c` paths (per TS-RES-08, R-07 mitigation):
      - `__builtin_trap()` instead of signal-based abort.
      - `-D_WASI_EMULATED_SIGNAL` for WASI compatibility.
    - Test with `wasmtime` runtime.

82. **WebAssembly smoke tests.**
    - Compile trivial programs for both Wasm targets.
    - Run with `wasmtime` and verify correct behavior.
    - Check binary size against budgets.

83. **WebAssembly CI integration.**
    - Add `wasmtime`-based execution tests to CI.
    - Install WASI SDK and `wasmtime` in CI runners.

84. **x86_64 host target finalization.**
    - Ensure TinySwift programs compile and run natively on Linux x86_64.
    - This is the primary development/debugging target.
    - Link against `Runtime.c` compiled for x86_64.

85. **Cross-target binary size comparison.**
    - Run binary size benchmarks for all 4 targets.
    - Produce comparison table in CI summary.
    - Identify any target-specific size anomalies.

86. **Remove LLVM custom passes that depend on ARC (per R-06 mitigation).**
    - Audit `lib/LLVMPasses/` for `SwiftARCOpt` and `SwiftARCContract` passes.
    - Remove or disable these in TinySwift mode.
    - Verify with `-verify-each` LLVM flag that generated IR is well-formed.

---

### Phase 5: Polish & Release (Weeks 33-40)

**Objective:** Prepare TinySwift for a community preview release. Polish documentation,
optimize binary size and compile time, run comprehensive testing, and package the toolchain
for distribution.

**Duration:** 8 weeks
**Engineers:** 3-5 (full team)
**Risk level:** Medium (R-08: Developer Adoption, R-09: Test Infrastructure Gap)
**Dependencies:** Phase 4 complete (all targets working)

#### Weeks 33-34: Documentation

**Tasks:**

87. **Write "Getting Started with TinySwift" guide.**
    - Installation instructions for macOS and Linux.
    - First program walkthrough (blink LED / UART hello).
    - Toolchain layout explanation.
    - Cross-compilation instructions for all targets.

88. **Write "TinySwift Language Guide".**
    - Supported types: structs, enums, protocols (as constraints).
    - Ownership model explanation: move, borrow, consume, inout.
    - Comparison to standard Swift: what is different and why.
    - Error handling with typed throws.
    - C interop via `@_silgen_name`.

89. **Write "TinySwift for Embedded C Developers" guide (per R-08 mitigation).**
    - Map common C patterns to TinySwift equivalents.
    - Memory-mapped I/O in TinySwift.
    - Interrupt handlers.
    - Linker script basics.

90. **Write "TinySwift Ownership Model" reference.**
    - Formal rules (R1-R10 from TS-RES-03, Section 4.7).
    - Examples for each rule.
    - Common pitfalls and solutions.

91. **Document all compiler flags and driver options.**
    - `tinyswiftc --help` output.
    - Man page or markdown reference.

#### Weeks 35-37: Performance Tuning

**Tasks:**

92. **Binary size optimization.**
    - Profile binary output for all benchmark programs.
    - Tune LLVM pass pipeline for `-Osize`:
      - Enable aggressive function outlining.
      - Enable `MergeFunctions` pass.
      - Enable dead function elimination.
    - Verify binary size budgets are met (per TS-RES-07, Section 6.2).
    - If monomorphization bloat is detected, investigate partial monomorphization or
      function merging (per R-10 mitigation).

93. **Compile time optimization.**
    - Profile compiler build time with `ninja -t deps`.
    - Target: debug build under 25 minutes on 8-core machine (per TS-RES-07, Section 2.6).
    - Target: incremental rebuild under 3 minutes.
    - Identify and address any new bottlenecks introduced by TinySwift modifications.

94. **Runtime performance verification.**
    - For each target, compile a set of microbenchmarks:
      - Integer arithmetic throughput
      - Struct construction/destruction
      - Generic function call overhead (should be zero after monomorphization)
      - Memory operation throughput (memcpy, pointer arithmetic)
    - Compare against equivalent C programs to verify no overhead.

95. **Stack usage analysis.**
    - Run `-Xfrontend -emit-stack-sizes` or equivalent.
    - Verify that ownership operations (move, borrow) do not introduce unexpected stack
      growth compared to equivalent C.

#### Weeks 37-39: Comprehensive Testing

**Tasks:**

96. **Ownership checker stress testing.**
    - Develop adversarial programs that attempt to defeat the checker:
      - Complex control flow with conditional moves.
      - Nested struct destructuring.
      - Generic functions with ownership-dependent return types.
      - Closures capturing trivial values in complex patterns.
    - Run under ASan/MSan (per R-03 mitigation).

97. **Cross-target test matrix execution.**
    - Run full test suite on all 4 targets.
    - Verify identical behavior across targets.
    - Document any target-specific limitations.

98. **Test suite coverage analysis.**
    - Measure line coverage for all modified `lib/` files.
    - Target: >70% coverage for modified files.
    - Identify coverage gaps and write targeted tests.

99. **Negative test suite validation.**
    - Verify all rejected constructs produce the expected diagnostic.
    - Verify no crashes on malformed input.
    - Fuzz the parser with random inputs to check for crash bugs.

100. **Module serialization round-trip tests.**
     - Compile a module, serialize, deserialize, recompile.
     - Verify that deserialized modules produce identical code.
     - Test compatibility checks: TinySwift modules rejected by stock `swiftc`.

#### Weeks 39-40: Packaging & Release

**Tasks:**

101. **Create release packaging pipeline (per TS-RES-07, Section 7).**
     - `.github/workflows/release.yml` triggered by version tags.
     - Produce toolchain tarballs for:
       - macOS arm64 (Tier 1)
       - macOS x86_64 (Tier 1)
       - Linux x86_64 (Tier 1)
     - Toolchain layout per TS-RES-07, Section 7.1:
       ```
       tinyswift-v0.1.0-<platform>/
         bin/tinyswiftc, tinyswift-frontend, ld.lld, llvm-objcopy
         lib/swift/tinyswift/<target>/  (builtins .swiftmodule + .a)
         share/tinyswift/linker-scripts/<target>/
         share/tinyswift/examples/
       ```

102. **Create example projects.**
     - `examples/hello-uart/` -- UART hello world (ARM64)
     - `examples/blink-led/` -- GPIO blink (ARM64)
     - `examples/calculator/` -- Generic stack-based calculator (x86_64)
     - `examples/wasm-fibonacci/` -- Fibonacci exported via WASI
     - Each with a `Makefile` and `README.md`.

103. **Run full release validation.**
     - Install the packaged toolchain from tarball (not from build tree).
     - Compile all examples from the installed toolchain.
     - Run all examples on their target platforms.
     - Verify binary sizes from installed toolchain match CI expectations.

104. **Tag v0.1.0-alpha.1 and publish GitHub Release.**
     - Create release notes summarizing:
       - What TinySwift is
       - Supported features
       - Known limitations
       - Installation instructions
       - How to report bugs

105. **Set up community feedback channels.**
     - GitHub Discussions for Q&A.
     - GitHub Issues templates for bug reports and feature requests.
     - Announce on Swift Forums and relevant embedded communities.

---

## 4. GitHub Issue Titles

### 4.1 Phase 0: Fork & Foundation (10 issues)

| # | Issue Title |
|---|-------------|
| 1 | [Phase 0] Fork swiftlang/swift at swift-6.1-RELEASE and create tinyswift repository |
| 2 | [Phase 0] Create CMakePresets.json with TINYSWIFT_BUILD option and all 5 presets |
| 3 | [Phase 0] Delete Batch 1 lib/ directories (APIDigester, ConstExtract, Localization, Markup, Migrator, Refactoring, StaticMirror, SwiftRemoteMirror, SymbolGraphGen, Tooling) |
| 4 | [Phase 0] Delete Batch 2 lib/ directories (IDE, IDETool, Index, RemoteAST, SwiftRemoteInspection) |
| 5 | [Phase 0] Delete Batch 3 lib/ directories (ClangImporter, Immediate, PrintAsClang, Macros, CompilerSwiftSyntax, SwiftSyntax) and fix all include breakage |
| 6 | [Phase 0] Delete corresponding include/swift/ headers and tools/ binaries for deleted libs |
| 7 | [Phase 0] Set up GitHub Actions CI: build on macOS + Linux, sccache, cross-compile smoke test |
| 8 | [Phase 0] Create initial smoke test (hello_tinyswift.swift) and forbidden-symbol CI check |
| 9 | [Phase 0] Verify debug build completes in <30 minutes on 8-core machine |
| 10 | [Phase 0] Create CONTRIBUTING.md with toolchain versions, build instructions, and guard conventions |

### 4.2 Phase 1: Language Subsetting (10 issues)

| # | Issue Title |
|---|-------------|
| 11 | [Phase 1] Add TinySwift diagnostic IDs to DiagnosticsSema.def for all rejected constructs |
| 12 | [Phase 1] Reject class declarations in TypeCheckDecl.cpp with clear diagnostic |
| 13 | [Phase 1] Reject actor declarations, @objc attributes, and async/await in Sema |
| 14 | [Phase 1] Reject existential types (any Protocol) in TypeCheckType.cpp |
| 15 | [Phase 1] Reject weak/unowned modifiers, indirect enum, bare throws, and dynamic casts |
| 16 | [Phase 1] Create negative test suite: 10+ tests for all rejected constructs |
| 17 | [Phase 1] Create positive test suite: structs, enums, generics, protocols, control flow |
| 18 | [Phase 1] Validate constraint solver with TinySwift restrictions using -debug-constraints |
| 19 | [Phase 1] Port 100+ applicable tests from Swift test suite to test/TinySwift/ported/ |
| 20 | [Phase 1] Verify full Phase 1 test suite passes on CI (macOS + Linux) |

### 4.3 Phase 2: ARC Removal & Ownership (15 issues)

| # | Issue Title |
|---|-------------|
| 21 | [Phase 2] Create TinySwiftVerifier SIL pass asserting zero ARC instructions post-SILGen |
| 22 | [Phase 2] Guard all class-specific SILGen emission paths with #ifdef TINYSWIFT |
| 23 | [Phase 2] Delete lib/SILOptimizer/ARC/ directory entirely (~8,000 lines) |
| 24 | [Phase 2] Remove ARC passes from SIL pass pipeline in PassPipeline.cpp |
| 25 | [Phase 2] Bypass OwnershipModelEliminator to keep OSSA through to IRGen |
| 26 | [Phase 2] Modify IRGen to handle OSSA instructions directly (copy_value, destroy_value, move_value, begin_borrow, end_borrow) |
| 27 | [Phase 2] Remove ARC runtime function declarations from RuntimeFunctions.def and GenHeap.cpp |
| 28 | [Phase 2] Extend MoveOnlyChecker to all non-trivial types (change isNonCopyable to !isTrivial) |
| 29 | [Phase 2] Phase ownership rollout: deinit types -> pointer types -> all non-trivial types |
| 30 | [Phase 2] Add TinySwift-specific ownership diagnostics (implicit copy, escaping capture, partial consume) |
| 31 | [Phase 2] Implement copy expression handling for non-trivial types |
| 32 | [Phase 2] Implement drop flag elimination optimization for conditional moves |
| 33 | [Phase 2] Modify SemanticARCOpts for TinySwift ownership canonicalization |
| 34 | [Phase 2] Create ownership test suite: 10+ tests covering move, borrow, consume, deinit, closure capture |
| 35 | [Phase 2] Comprehensive Phase 2 regression: forbidden symbols, binary size, all prior tests pass |

### 4.4 Phase 3: Metadata & Runtime Stripping (10 issues)

| # | Issue Title |
|---|-------------|
| 36 | [Phase 3] Remove type metadata emission in GenMeta.cpp (struct, enum, protocol descriptors) |
| 37 | [Phase 3] Remove reflection metadata emission in GenReflection.cpp |
| 38 | [Phase 3] Remove witness table and existential container emission in GenProto.cpp and GenExistential.cpp |
| 39 | [Phase 3] Remove metadata records, protocol conformance records, and value witness tables in GenDecl.cpp and GenValueWitness.cpp |
| 40 | [Phase 3] Implement Builtins.swift with all primitive types, Optional, pointers, MemoryLayout |
| 41 | [Phase 3] Implement Runtime.c with __tinyswift_trap, memcpy, memset, optional allocator |
| 42 | [Phase 3] Bootstrap builtins module using stock swiftc -enable-embedded-swift and verify zero ARC symbols |
| 43 | [Phase 3] Make generic specialization mandatory and verify no unspecialized generics reach IRGen |
| 44 | [Phase 3] Replace Swift stdlib with TinySwift builtins in build system |
| 45 | [Phase 3] Verify zero metadata sections in compiled binaries and run binary size benchmarks |

### 4.5 Phase 4: Embedded Target Bringup (10 issues)

| # | Issue Title |
|---|-------------|
| 46 | [Phase 4] Implement tinyswiftc driver with embedded-first defaults and full CLI |
| 47 | [Phase 4] ARM64 bare-metal target bringup with default linker script and QEMU validation |
| 48 | [Phase 4] UART demo program: compile and run "Hello, TinySwift!" on QEMU ARM64 |
| 49 | [Phase 4] ARM64 QEMU execution test in CI pipeline |
| 50 | [Phase 4] RISC-V 32-bit bare-metal target bringup with QEMU validation |
| 51 | [Phase 4] RISC-V QEMU execution test in CI pipeline |
| 52 | [Phase 4] WebAssembly target bringup (WASI + freestanding) with wasmtime validation |
| 53 | [Phase 4] WebAssembly execution test in CI pipeline |
| 54 | [Phase 4] Remove SwiftARCOpt and SwiftARCContract LLVM passes in TinySwift mode |
| 55 | [Phase 4] Cross-target binary size comparison report in CI summary |

### 4.6 Phase 5: Polish & Release (10 issues)

| # | Issue Title |
|---|-------------|
| 56 | [Phase 5] Write "Getting Started with TinySwift" guide with installation and first program |
| 57 | [Phase 5] Write "TinySwift Language Guide" covering ownership, types, C interop |
| 58 | [Phase 5] Write "TinySwift for Embedded C Developers" migration guide |
| 59 | [Phase 5] Binary size optimization: MergeFunctions, dead function elimination, -Osize tuning |
| 60 | [Phase 5] Compile time optimization: target <25min debug build, <3min incremental |
| 61 | [Phase 5] Ownership checker stress testing with adversarial programs and ASan/MSan |
| 62 | [Phase 5] Cross-target full test matrix execution and coverage analysis |
| 63 | [Phase 5] Create release packaging pipeline and toolchain tarballs for macOS + Linux |
| 64 | [Phase 5] Create 4 example projects: hello-uart, blink-led, calculator, wasm-fibonacci |
| 65 | [Phase 5] Tag v0.1.0-alpha.1, publish GitHub Release, announce to Swift community |

### 4.7 Summary

| Phase | Issues | Estimated Total |
|-------|--------|----------------|
| Phase 0 | 10 | 10 |
| Phase 1 | 10 | 20 |
| Phase 2 | 15 | 35 |
| Phase 3 | 10 | 45 |
| Phase 4 | 10 | 55 |
| Phase 5 | 10 | 65 |

**Total: 65 GitHub issues across 6 phases.**

---

## 5. Done Criteria per Phase

### 5.1 Phase 0: Fork & Foundation

| # | Criterion | Verification Method |
|---|-----------|-------------------|
| DC-0.1 | TinySwift repository exists at `github.com/tinyswift/tinyswift` forked from `swift-6.1-RELEASE` | GitHub repo inspection |
| DC-0.2 | All 21 `lib/` DELETE directories are removed from the source tree | `ls lib/` shows no deleted directories |
| DC-0.3 | `cmake --preset tinyswift-debug && cmake --build --preset tinyswift-debug` succeeds with zero errors | CI green |
| DC-0.4 | Debug build completes in under 30 minutes on an 8-core machine | CI build time metric |
| DC-0.5 | `hello_tinyswift.swift` compiles to object file for x86_64 | CI smoke test |
| DC-0.6 | `nm hello.o` contains zero forbidden runtime symbols | CI forbidden-symbol check |
| DC-0.7 | CI pipeline runs on every push to `main` and every PR | GitHub Actions status |
| DC-0.8 | Cross-compilation presets produce `.o` files for ARM64, RISC-V, and WebAssembly | CI cross-compile job |
| DC-0.9 | `CONTRIBUTING.md` exists with complete build instructions | Manual review |
| DC-0.10 | Branch protection rules are active on `main` | GitHub settings inspection |

### 5.2 Phase 1: Language Subsetting

| # | Criterion | Verification Method |
|---|-----------|-------------------|
| DC-1.1 | `class Foo {}` produces error: "classes are not supported in TinySwift" | `test/TinySwift/reject/class_rejected.swift` |
| DC-1.2 | `actor Bar {}` produces error: "actors are not supported in TinySwift" | `test/TinySwift/reject/actor_rejected.swift` |
| DC-1.3 | `var x: any Drawable` produces error about existential types | `test/TinySwift/reject/existential_rejected.swift` |
| DC-1.4 | `@objc func foo()` produces error about ObjC interop | `test/TinySwift/reject/objc_attributes_rejected.swift` |
| DC-1.5 | `func foo() async {}` produces error about concurrency | `test/TinySwift/reject/async_rejected.swift` |
| DC-1.6 | `indirect enum Tree` produces error about indirect enums | `test/TinySwift/reject/indirect_enum_rejected.swift` |
| DC-1.7 | `weak var x: Foo?` produces error about weak references | `test/TinySwift/reject/weak_unowned_rejected.swift` |
| DC-1.8 | `func foo() throws {}` (bare) produces error about untyped throws | `test/TinySwift/reject/bare_throws_rejected.swift` |
| DC-1.9 | All positive tests (structs, enums, generics, protocols, etc.) compile | `test/TinySwift/valid/` test suite |
| DC-1.10 | 100+ ported tests from Swift test suite pass | `test/TinySwift/ported/` test suite |
| DC-1.11 | Type inference works correctly for struct/enum programs | `-debug-constraints` trace analysis |
| DC-1.12 | All Phase 0 tests still pass (no regressions) | CI full test run |

### 5.3 Phase 2: ARC Removal & Ownership

| # | Criterion | Verification Method |
|---|-----------|-------------------|
| DC-2.1 | TinySwiftVerifier pass finds zero ARC instructions in SIL for all test programs | CI verifier pass |
| DC-2.2 | `lib/SILOptimizer/ARC/` directory does not exist | `ls lib/SILOptimizer/ARC/` fails |
| DC-2.3 | No ARC passes appear in the SIL pass pipeline in TinySwift mode | Pass pipeline dump |
| DC-2.4 | OSSA form is preserved through to IRGen (begin_borrow/end_borrow survive) | `-emit-sil` output inspection |
| DC-2.5 | IRGen handles copy_value, destroy_value, move_value directly | Compilation of ownership test suite |
| DC-2.6 | Use-after-move produces clear diagnostic: "use of consumed value 'x'" | `test/TinySwift/ownership/move_semantics.swift` |
| DC-2.7 | Consume-during-borrow produces diagnostic: "cannot consume borrowed value" | `test/TinySwift/ownership/borrowing.swift` |
| DC-2.8 | Implicit copy of non-trivial type produces TinySwift-specific diagnostic | `test/TinySwift/ownership/` tests |
| DC-2.9 | `copy x` syntax works for explicit copies of non-trivial types | `test/TinySwift/ownership/copy_expression.swift` |
| DC-2.10 | Trivial types (Int, Bool, Float, etc.) are freely copyable | `test/TinySwift/ownership/trivial_types.swift` |
| DC-2.11 | `deinit` on structs is called deterministically at scope exit | `test/TinySwift/ownership/struct_deinit.swift` |
| DC-2.12 | Partial moves allowed for structs without deinit | `test/TinySwift/ownership/partial_move.swift` |
| DC-2.13 | Zero forbidden ARC symbols in any compiled object file | CI forbidden-symbol check |
| DC-2.14 | All Phase 0 and Phase 1 tests still pass | CI full test run |
| DC-2.15 | Binary size for trivial programs is still under 4KB | CI binary size check |

### 5.4 Phase 3: Metadata & Runtime Stripping

| # | Criterion | Verification Method |
|---|-----------|-------------------|
| DC-3.1 | No `__swift5_types` section in any compiled binary | `llvm-objdump --section-headers` |
| DC-3.2 | No `__swift5_proto` section in any compiled binary | `llvm-objdump --section-headers` |
| DC-3.3 | No `__swift5_fieldmd`, `__swift5_assocty`, `__swift5_reflstr`, `__swift5_typeref` sections | `llvm-objdump --section-headers` |
| DC-3.4 | `Builtins.swift` compiles and defines: Int, UInt, Bool, Optional, UnsafePointer, MemoryLayout, etc. | Module compilation test |
| DC-3.5 | `Runtime.c` compiles for all 4 targets (ARM64, RISC-V, Wasm, x86_64) | Cross-compilation test |
| DC-3.6 | `nm Runtime.o` shows only: `__tinyswift_trap`, `memcpy`, `memset`, `__tinyswift_alloc`, `__tinyswift_dealloc` | Symbol inspection |
| DC-3.7 | Bootstrap builtins module contains zero ARC symbols | `nm` verification |
| DC-3.8 | All generic functions are fully specialized (no unspecialized generics in SIL before IRGen) | SIL verification pass |
| DC-3.9 | Binary size benchmarks: empty <200B, hello <500B, structs <500B, enums <800B, generics <1KB | CI binary size report |
| DC-3.10 | End-to-end test: program using structs, enums, generics, typed throws, pointers compiles and links | Integration test |
| DC-3.11 | All Phase 0, 1, and 2 tests still pass | CI full test run |

### 5.5 Phase 4: Embedded Target Bringup

| # | Criterion | Verification Method |
|---|-----------|-------------------|
| DC-4.1 | `tinyswiftc --help` displays full CLI reference matching TS-RES-07 spec | Manual inspection |
| DC-4.2 | `tinyswiftc --target aarch64-none-elf -Osize hello.swift -o hello.elf` produces valid ELF | `file hello.elf` |
| DC-4.3 | ARM64 UART demo runs on QEMU and prints "Hello, TinySwift!" | QEMU execution test |
| DC-4.4 | RISC-V UART demo runs on QEMU and prints output | QEMU execution test |
| DC-4.5 | WebAssembly hello program runs on `wasmtime` | `wasmtime` execution test |
| DC-4.6 | x86_64 programs compile and run natively on Linux | Native execution test |
| DC-4.7 | Linker script support works: `--linker-script custom.ld` produces valid binary | Linker test |
| DC-4.8 | All 4 targets have CI execution/smoke tests | CI pipeline inspection |
| DC-4.9 | Cross-target binary size report is produced on every PR | CI summary inspection |
| DC-4.10 | No LLVM verification failures with `-verify-each` flag | CI LLVM verification |
| DC-4.11 | All Phase 0, 1, 2, and 3 tests still pass | CI full test run |

### 5.6 Phase 5: Polish & Release

| # | Criterion | Verification Method |
|---|-----------|-------------------|
| DC-5.1 | "Getting Started" guide exists and a new developer can build from it | Manual walkthrough |
| DC-5.2 | "Language Guide" covers all supported features | Review |
| DC-5.3 | Binary sizes meet budgets across all targets | CI binary size report |
| DC-5.4 | Debug build completes in <25 minutes, incremental in <3 minutes | CI timing |
| DC-5.5 | Ownership checker passes ASan/MSan testing on adversarial programs | Stress test results |
| DC-5.6 | Test coverage >70% for modified `lib/` files | Coverage report |
| DC-5.7 | Release tarballs produced for macOS arm64, macOS x86_64, Linux x86_64 | CI release artifacts |
| DC-5.8 | All 4 example projects compile and run from installed toolchain | Installation test |
| DC-5.9 | v0.1.0-alpha.1 tag exists with GitHub Release notes | GitHub Release page |
| DC-5.10 | Community feedback channels (Discussions, Issue templates) are set up | GitHub settings |

---

## 6. Effort Estimates

### 6.1 Phase 0: Fork & Foundation

| Sub-Task | Duration | Engineers | Person-Weeks |
|----------|----------|-----------|-------------|
| Repository setup and branching | 2 days | 1 | 0.4 |
| Batch 1 directory deletion (10 dirs) | 2 days | 1 | 0.4 |
| Batch 2 directory deletion (5 dirs) | 2 days | 1 | 0.4 |
| Batch 3 directory deletion (6 dirs) + include fixup | 5 days | 2 | 2.0 |
| Header and tools/ deletion | 2 days | 1 | 0.4 |
| CI/CD pipeline setup | 3 days | 1 | 0.6 |
| Cross-compilation toolchains in CI | 2 days | 1 | 0.4 |
| Smoke test and forbidden-symbol check | 1 day | 1 | 0.2 |
| Build verification and timing | 2 days | 1 | 0.4 |
| CONTRIBUTING.md and documentation | 1 day | 1 | 0.2 |
| **Phase 0 Total** | **4 weeks** | **2** | **5.4** |

### 6.2 Phase 1: Language Subsetting

| Sub-Task | Duration | Engineers | Person-Weeks |
|----------|----------|-----------|-------------|
| Diagnostic ID definitions | 1 day | 1 | 0.2 |
| Class/actor rejection in Sema | 3 days | 1 | 0.6 |
| ObjC attribute rejection | 2 days | 1 | 0.4 |
| Async/await rejection | 1 day | 1 | 0.2 |
| Existential type rejection | 3 days | 1 | 0.6 |
| Weak/unowned/indirect/bare-throws rejection | 2 days | 1 | 0.4 |
| Dynamic cast restriction | 2 days | 1 | 0.4 |
| Import restriction | 1 day | 1 | 0.2 |
| Negative test suite (10+ tests) | 3 days | 1 | 0.6 |
| Positive test suite (8+ test files) | 5 days | 1 | 1.0 |
| Constraint solver validation | 3 days | 1 | 0.6 |
| Port 100+ existing Swift tests | 5 days | 1 | 1.0 |
| CI integration and full regression | 2 days | 1 | 0.4 |
| **Phase 1 Total** | **6 weeks** | **2-3** | **6.6** |

### 6.3 Phase 2: ARC Removal & Ownership

| Sub-Task | Duration | Engineers | Person-Weeks |
|----------|----------|-----------|-------------|
| TinySwift SIL verifier pass | 3 days | 1 | 0.6 |
| SILGen class path guards | 5 days | 2 | 2.0 |
| Delete lib/SILOptimizer/ARC/ | 2 days | 1 | 0.4 |
| Pass pipeline ARC removal | 2 days | 1 | 0.4 |
| Bypass OwnershipModelEliminator | 2 days | 1 | 0.4 |
| IRGen OSSA instruction handling | 10 days | 2 | 4.0 |
| ARC runtime function removal | 3 days | 1 | 0.6 |
| GenHeap.cpp removal | 1 day | 1 | 0.2 |
| MoveOnlyChecker extension (isTrivial change) | 3 days | 1 | 0.6 |
| Phased ownership rollout (3 steps) | 10 days | 2 | 4.0 |
| TinySwift ownership diagnostics | 3 days | 1 | 0.6 |
| Copy expression handling | 3 days | 1 | 0.6 |
| Drop flag elimination | 5 days | 1 | 1.0 |
| SemanticARCOpts modification | 3 days | 1 | 0.6 |
| Closure capture / alloc_box handling | 3 days | 1 | 0.6 |
| Ownership test suite (10+ tests) | 5 days | 1 | 1.0 |
| Property-based testing harness | 5 days | 1 | 1.0 |
| Regression testing and stabilization | 5 days | 2 | 2.0 |
| **Phase 2 Total** | **10 weeks** | **3-4** | **20.6** |

### 6.4 Phase 3: Metadata & Runtime Stripping

| Sub-Task | Duration | Engineers | Person-Weeks |
|----------|----------|-----------|-------------|
| GenMeta.cpp metadata removal | 5 days | 1 | 1.0 |
| GenReflection.cpp removal | 2 days | 1 | 0.4 |
| GenDecl.cpp metadata record removal | 3 days | 1 | 0.6 |
| GenProto.cpp witness table removal | 3 days | 1 | 0.6 |
| GenExistential.cpp removal | 2 days | 1 | 0.4 |
| GenCast.cpp simplification | 2 days | 1 | 0.4 |
| GenValueWitness.cpp replacement | 3 days | 1 | 0.6 |
| Metadata section absence verification | 1 day | 1 | 0.2 |
| Builtins.swift implementation | 5 days | 1 | 1.0 |
| Runtime.c implementation | 3 days | 1 | 0.6 |
| Builtins bootstrap | 3 days | 2 | 1.2 |
| Build system integration | 3 days | 1 | 0.6 |
| Mandatory monomorphization | 3 days | 1 | 0.6 |
| Delete stdlib/public/core and stdlib/public/runtime | 2 days | 1 | 0.4 |
| Module serialization modification | 3 days | 1 | 0.6 |
| End-to-end integration test | 2 days | 1 | 0.4 |
| Binary size regression check | 1 day | 1 | 0.2 |
| **Phase 3 Total** | **6 weeks** | **2-3** | **8.8** |

### 6.5 Phase 4: Embedded Target Bringup

| Sub-Task | Duration | Engineers | Person-Weeks |
|----------|----------|-----------|-------------|
| tinyswiftc driver implementation | 10 days | 1 | 2.0 |
| ARM64 linker script + QEMU setup | 3 days | 1 | 0.6 |
| ARM64 UART demo end-to-end | 2 days | 1 | 0.4 |
| ARM64 CI integration | 2 days | 1 | 0.4 |
| RISC-V linker script + QEMU setup | 3 days | 1 | 0.6 |
| RISC-V UART demo end-to-end | 2 days | 1 | 0.4 |
| RISC-V CI integration | 2 days | 1 | 0.4 |
| WebAssembly target bringup (WASI + freestanding) | 5 days | 1 | 1.0 |
| WebAssembly CI integration | 2 days | 1 | 0.4 |
| x86_64 host target finalization | 2 days | 1 | 0.4 |
| Expanded ARM64 test suite | 3 days | 1 | 0.6 |
| LLVM custom pass audit (SwiftARCOpt removal) | 2 days | 1 | 0.4 |
| Cross-target binary size comparison | 1 day | 1 | 0.2 |
| **Phase 4 Total** | **6 weeks** | **2-3** | **7.8** |

### 6.6 Phase 5: Polish & Release

| Sub-Task | Duration | Engineers | Person-Weeks |
|----------|----------|-----------|-------------|
| "Getting Started" guide | 3 days | 1 | 0.6 |
| "Language Guide" | 5 days | 1 | 1.0 |
| "Embedded C Developers" guide | 3 days | 1 | 0.6 |
| "Ownership Model" reference | 3 days | 1 | 0.6 |
| Driver docs and man page | 1 day | 1 | 0.2 |
| Binary size optimization | 5 days | 1 | 1.0 |
| Compile time optimization | 3 days | 1 | 0.6 |
| Runtime performance verification | 3 days | 1 | 0.6 |
| Stack usage analysis | 2 days | 1 | 0.4 |
| Ownership stress testing (ASan/MSan) | 5 days | 1 | 1.0 |
| Cross-target test matrix | 3 days | 1 | 0.6 |
| Coverage analysis and gap filling | 5 days | 2 | 2.0 |
| Negative test validation | 2 days | 1 | 0.4 |
| Parser fuzzing | 3 days | 1 | 0.6 |
| Module serialization tests | 2 days | 1 | 0.4 |
| Release packaging pipeline | 3 days | 1 | 0.6 |
| Example projects (4 projects) | 5 days | 1 | 1.0 |
| Full release validation | 3 days | 2 | 1.2 |
| Release tagging and announcement | 1 day | 1 | 0.2 |
| Community channel setup | 1 day | 1 | 0.2 |
| **Phase 5 Total** | **8 weeks** | **3-5** | **13.0** |

### 6.7 Effort Summary

| Phase | Duration | Engineers | Person-Weeks |
|-------|----------|-----------|-------------|
| Phase 0: Fork & Foundation | 4 weeks | 2 | 5.4 |
| Phase 1: Language Subsetting | 6 weeks | 2-3 | 6.6 |
| Phase 2: ARC Removal & Ownership | 10 weeks | 3-4 | 20.6 |
| Phase 3: Metadata & Runtime Stripping | 6 weeks | 2-3 | 8.8 |
| Phase 4: Embedded Target Bringup | 6 weeks | 2-3 | 7.8 |
| Phase 5: Polish & Release | 8 weeks | 3-5 | 13.0 |
| **Total** | **40 weeks** | **3-5 avg** | **62.2** |

**Note:** Person-weeks sum to 62.2, which for a 3-person team translates to approximately
21 calendar weeks -- well within the 40-week schedule. The extra buffer accounts for:
- Ramp-up time for engineers joining mid-project
- Debugging time for risks R-01, R-03, R-11 (each could add 2-4 weeks)
- Integration issues not captured in task estimates
- PR review cycles and iteration time
- Sick leave, holidays, and other schedule friction

With 5 engineers, the person-weeks map to approximately 12.5 calendar weeks of sustained
parallel work, leaving significant margin for the critical risks.

---

## 7. Dependencies & Critical Path

### 7.1 Phase Dependencies

```
Phase 0: Fork & Foundation
    │
    ▼
Phase 1: Language Subsetting
    │
    ▼
Phase 2: ARC Removal & Ownership  ◄── CRITICAL PATH (longest, highest risk)
    │
    ├─► Phase 3: Metadata & Runtime Stripping (depends on ARC removal)
    │       │
    │       ▼
    │   Phase 4: Embedded Target Bringup (depends on builtins & runtime)
    │       │
    │       ▼
    └──► Phase 5: Polish & Release (depends on all prior phases)
```

### 7.2 Task-Level Dependency Graph

Within each phase, some tasks can be parallelized. The following identifies key serial
dependencies and parallelization opportunities.

#### Phase 0: Internal Dependencies

```
Fork repo (Task 1) ──► CMake presets (Task 4) ──► Batch 1 deletion (Task 6)
                                                        │
                                                        ▼
                                                   Batch 2 deletion (Task 6)
                                                        │
                                                        ▼
                                                   Batch 3 deletion (Task 6)
                                                        │
                                                        ▼
                                                   Build verification (Task 14)

PARALLEL:  CI setup (Tasks 10-12) can proceed alongside directory deletion.
           Smoke test (Task 13) can start once Batch 1 deletion compiles.
```

#### Phase 1: Internal Dependencies

```
Diagnostic IDs (Task 18) ──► Class rejection (Task 19) ──► Negative tests (Task 30)
                          ──► Actor rejection (Task 20)
                          ──► ObjC rejection (Task 21)
                          ──► Async rejection (Task 22)
                          ──► Existential rejection (Task 25) ──► Positive tests (Task 31)
                          ──► Other rejections (Tasks 23-29)

PARALLEL:  All rejection tasks (19-29) can be done in parallel once diagnostic IDs exist.
           Negative and positive tests can be written alongside rejections.
           Porting Swift tests (Task 33) can start in parallel with rejection work.
```

#### Phase 2: Internal Dependencies (CRITICAL PATH)

```
SIL verifier (Task 35) ──► SILGen guards (Task 36) ──► Verifier validation (Task 37)
                                                             │
                                                             ▼
                                                        Delete ARC dir (Task 38)
                                                        Pipeline removal (Task 39)
                                                        Bypass OME (Task 40)
                                                             │
                                                             ▼
                                                        IRGen OSSA (Task 41) ────────────────┐
                                                        Runtime removal (Task 42)            │
                                                        GenHeap removal (Task 43)            │
                                                             │                               │
                                                             ▼                               ▼
                                                        MoveOnlyChecker (Task 45) ◄── depends on IRGen OSSA
                                                             │
                                                             ▼
                                                        Phased rollout (Task 46)
                                                             │
                                                             ▼
                                                        Stabilization (Tasks 50-55)

PARALLEL:  IRGen OSSA work (Task 41) can run in parallel with ARC directory deletion (38-39).
           Ownership diagnostics (Task 47) can start alongside MoveOnlyChecker extension.
           Test suite development (Task 49) can start as soon as any ownership work lands.

SERIAL BOTTLENECK:  Tasks 40→41→45→46 form the longest serial chain (~6 weeks).
```

#### Phase 3: Internal Dependencies

```
GenMeta removal (Task 56) ──┐
GenReflection (Task 57)  ──┤
GenDecl (Task 58)        ──┤── PARALLEL metadata removal
GenProto (Task 59)       ──┤
GenExistential (Task 60) ──┤
GenCast (Task 61)        ──┘
                              │
                              ▼
                         Metadata verification (Task 63)

Builtins.swift (Task 64)  ──┐
Runtime.c (Task 65)       ──┤── PARALLEL (independent of metadata removal)
                              │
                              ▼
                         Bootstrap (Task 66)
                              │
                              ▼
                         Build integration (Task 67)
                              │
                              ▼
                         Monomorphization (Task 68)
                              │
                              ▼
                         End-to-end test (Task 71)

PARALLEL:  Metadata removal (56-62) and builtins/runtime (64-67) are INDEPENDENT.
           They can be done by two sub-teams in parallel.
           This saves 2-3 weeks on the phase timeline.
```

#### Phase 4: Internal Dependencies

```
tinyswiftc driver (Task 73) ──► ARM64 bringup (Task 74) ──► UART demo (Task 75)
                                                                  │
                                                                  ▼
                                                             ARM64 CI (Task 76)

                              ──► RISC-V bringup (Task 77)  (parallel with ARM64 CI)
                              ──► Wasm bringup (Task 81)     (parallel with RISC-V)
                              ──► x86_64 finalization (Task 84) (parallel with all)

PARALLEL:  Once tinyswiftc driver is done, all 4 target bringups can proceed in parallel.
           Each target is independent.
```

#### Phase 5: Internal Dependencies

```
Documentation (Tasks 87-91) ──────────────────┐
Performance tuning (Tasks 92-95) ──────────────┤── MOSTLY PARALLEL
Comprehensive testing (Tasks 96-100) ──────────┤
                                                │
                                                ▼
                                           Packaging (Tasks 101-103)
                                                │
                                                ▼
                                           Release (Tasks 104-105)

PARALLEL:  Documentation, performance, and testing are fully independent.
SERIAL:    Packaging depends on all three being complete.
           Release depends on packaging.
```

### 7.3 Critical Path Summary

The critical path through the entire project is:

```
Phase 0 (4 weeks) → Phase 1 (6 weeks) → Phase 2 (10 weeks) → Phase 3 (6 weeks) →
Phase 4 (6 weeks) → Phase 5 (8 weeks) = 40 weeks total

Critical path length: 32 weeks (Phase 0 through Phase 4)
Phase 5 can overlap with late Phase 4 (documentation starts as targets stabilize).
```

The single most critical serial dependency is **Phase 2, Tasks 40→41→45→46** (bypass
OwnershipModelEliminator → IRGen OSSA handling → MoveOnlyChecker extension → phased
rollout). This 6-week chain determines the earliest possible start for Phase 3.

### 7.4 Parallelization Opportunities

| Opportunity | Saves | Prerequisite |
|-------------|-------|-------------|
| Phase 0: CI setup parallel to deletion | 1 week | Fork repo exists |
| Phase 1: All rejection tasks in parallel | 2 weeks | Diagnostic IDs defined |
| Phase 2: IRGen OSSA parallel to ARC deletion | 1 week | SILGen guards done |
| Phase 3: Metadata removal parallel to builtins | 2-3 weeks | Phase 2 complete |
| Phase 4: All target bringups in parallel | 3-4 weeks | tinyswiftc driver done |
| Phase 5: Docs, perf, testing all in parallel | 2-3 weeks | Phase 4 complete |

**Maximum schedule compression with full parallelization:** 28-30 weeks (from 40).
Requires 5 engineers available from Phase 2 onward.

### 7.5 Risk-Adjusted Timeline

Adding risk buffer for Critical risks:

| Risk | Probability | Buffer Added |
|------|------------|-------------|
| R-01: ARC cascade failures | High | +2 weeks in Phase 2 |
| R-03: Ownership checker gaps | High | +2 weeks in Phase 2 |
| R-11: Sema constraint solver | High | +1 week in Phase 1 |
| R-05: Bootstrap circularity | Medium | +1 week in Phase 3 |
| R-07: WebAssembly limitations | Medium | +1 week in Phase 4 |

**Risk-adjusted total:** 47 weeks (worst case, all risks materialize).
**Expected (50% probability):** 42-44 weeks.
**Best case (no risks materialize, full parallelization):** 30-32 weeks.

---

## 8. v0.1 Release Checklist

The following checklist must be fully satisfied before the `v0.1.0-alpha.1` tag is created.
Each item maps to a Done Criterion from Section 5.

### 8.1 Compiler Functionality

- [ ] `tinyswiftc` driver compiles and produces valid output for all supported output modes
  (`-emit-executable`, `-emit-object`, `-emit-ir`, `-emit-sil`, `-emit-assembly`)
- [ ] All struct declarations compile (including generic structs with constraints)
- [ ] All enum declarations compile (raw-value and associated-value; no `indirect`)
- [ ] Protocol declarations compile as generic constraints (no existential usage)
- [ ] Extensions on structs and enums work correctly
- [ ] Generic functions with `where` clauses compile and are fully monomorphized
- [ ] Typed throws (`throws(E)`) compiles and runs correctly
- [ ] `@_silgen_name` C FFI works for calling C functions
- [ ] `@_cdecl` works for exporting TinySwift functions to C

### 8.2 Language Restrictions

- [ ] `class` keyword produces clear error diagnostic
- [ ] `actor` keyword produces clear error diagnostic
- [ ] `any Protocol` existential produces clear error diagnostic
- [ ] `async`/`await` produces clear error diagnostic
- [ ] `@objc` and all ObjC attributes produce clear error diagnostics
- [ ] `weak`/`unowned` modifiers produce clear error diagnostics
- [ ] `indirect enum` produces clear error diagnostic
- [ ] Bare `throws` (without type) produces clear error diagnostic
- [ ] `as?`/`as!` dynamic casts produce clear error diagnostics
- [ ] No crash or assertion failure on any rejected construct

### 8.3 Ownership Model

- [ ] Move semantics work for all non-trivial types
- [ ] Use-after-move produces clear error diagnostic
- [ ] Consume-during-borrow produces clear error diagnostic
- [ ] Implicit copy of non-trivial type produces error with fix suggestion
- [ ] `copy x` syntax works for explicit copies
- [ ] Trivial types (Int, Bool, Float, UnsafeRawPointer, etc.) are freely copyable
- [ ] `deinit` on structs is called deterministically at scope exit
- [ ] Partial moves of structs without `deinit` work correctly
- [ ] Partial moves of structs with `deinit` produce error
- [ ] `inout` exclusivity enforcement works
- [ ] `borrowing`/`consuming` parameter conventions work

### 8.4 Zero Runtime Overhead

- [ ] Zero forbidden runtime symbols in any compiled object file (complete list from
  TS-RES-07, Section 6.3: `swift_retain`, `swift_release`, `swift_allocObject`,
  `swift_deallocObject`, `swift_initClassMetadata`, `swift_getGenericMetadata`,
  `swift_dynamicCast`, `swift_bridgeObjectRetain`, `swift_bridgeObjectRelease`,
  `swift_allocBox`, `swift_deallocBox`, `objc_retain`, `objc_release`, `objc_msgSend`)
- [ ] Zero metadata sections in any compiled binary (`__swift5_types`, `__swift5_proto`,
  `__swift5_fieldmd`, `__swift5_assocty`, `__swift5_reflstr`, `__swift5_typeref`,
  `__swift5_capture`, `__swift5_builtin`)
- [ ] `Runtime.c` contains only: `__tinyswift_trap`, `memcpy`, `memset`,
  `__tinyswift_alloc`, `__tinyswift_dealloc`
- [ ] No LLVM IR references to Swift runtime functions

### 8.5 Target Platforms

- [ ] ARM64 (`aarch64-none-elf`): compiles, links, runs on QEMU -- **Tier 1**
- [ ] RISC-V (`riscv32-none-elf`): compiles, links, runs on QEMU -- **Tier 1 target for v0.2; compile-tested in v0.1**
- [ ] WebAssembly (`wasm32-unknown-wasi`): compiles, runs on `wasmtime` -- **Tier 2 (compile-tested)**
- [ ] x86_64 Linux: compiles, runs natively -- **Development platform**

### 8.6 Binary Size

- [ ] Empty program (infinite loop): <1KB on all targets
- [ ] Hello UART program: <2KB on ARM64
- [ ] Struct operations program: <2KB
- [ ] Enum pattern matching: <3KB
- [ ] Generic (monomorphized) program: <4KB

### 8.7 CI/CD

- [ ] CI runs on every push to `main` and every PR
- [ ] CI builds on macOS (Apple Silicon) and Linux (x86_64)
- [ ] CI runs full lit test suite
- [ ] CI performs cross-compilation smoke tests for all 4 targets
- [ ] CI checks binary sizes against budgets
- [ ] CI checks for forbidden runtime symbols
- [ ] CI runs ARM64 QEMU execution test
- [ ] Release workflow produces toolchain tarballs on version tags

### 8.8 Test Suite

- [ ] 10+ negative tests for rejected constructs (all pass)
- [ ] 8+ positive test files for valid TinySwift programs (all pass)
- [ ] 10+ ownership tests covering move, borrow, consume, deinit, copy, partial move
- [ ] 100+ ported tests from Swift test suite (all pass)
- [ ] QEMU execution tests for ARM64 and RISC-V
- [ ] `wasmtime` execution test for WebAssembly
- [ ] Zero test regressions across all phases

### 8.9 Documentation

- [ ] "Getting Started with TinySwift" guide
- [ ] "TinySwift Language Guide"
- [ ] "TinySwift for Embedded C Developers" guide
- [ ] "TinySwift Ownership Model" reference
- [ ] `tinyswiftc` CLI reference documentation
- [ ] `CONTRIBUTING.md` with build instructions
- [ ] 4 example projects with Makefiles

### 8.10 Distribution

- [ ] Toolchain tarball: macOS arm64
- [ ] Toolchain tarball: macOS x86_64
- [ ] Toolchain tarball: Linux x86_64
- [ ] Each tarball contains: `bin/tinyswiftc`, `bin/tinyswift-frontend`, `bin/ld.lld`,
  `lib/swift/tinyswift/<target>/`, `share/tinyswift/linker-scripts/`, `share/tinyswift/examples/`
- [ ] Tarball can be extracted and used without additional setup (self-contained)
- [ ] `VERSION` file contains `0.1.0-alpha.1`
- [ ] `LICENSE` file is present (Apache 2.0 with Runtime Library Exception, matching Swift)

### 8.11 Release Artifacts

- [ ] Git tag `v0.1.0-alpha.1` on `main` branch
- [ ] GitHub Release with:
  - Release notes summarizing supported features and known limitations
  - Links to all 3 toolchain tarballs
  - Link to "Getting Started" guide
  - Known issues list
  - How to report bugs

---

## Appendix A: Risk-to-Phase Mapping

| Risk | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 |
|------|---------|---------|---------|---------|---------|---------|
| R-01: ARC Cascade | - | - | **PRIMARY** | secondary | - | - |
| R-02: Upstream Divergence | low | low | medium | medium | medium | medium |
| R-03: Ownership Gaps | - | - | **PRIMARY** | secondary | - | tertiary |
| R-04: Build Complexity | **PRIMARY** | - | - | - | secondary | - |
| R-05: Bootstrap Circularity | - | - | - | **PRIMARY** | - | - |
| R-06: LLVM Backend | - | - | - | secondary | **PRIMARY** | - |
| R-07: WebAssembly Limits | - | - | - | - | **PRIMARY** | - |
| R-08: Developer Adoption | - | - | - | - | - | **PRIMARY** |
| R-09: Test Infrastructure | low | medium | high | high | medium | **PRIMARY** |
| R-10: Monomorphization Bloat | - | - | - | secondary | tertiary | **PRIMARY** |
| R-11: Sema Solver Breakage | - | **PRIMARY** | secondary | - | - | - |
| R-12: SIL Integrity | - | - | **PRIMARY** | secondary | - | - |
| R-13: C FFI Insufficiency | - | - | - | secondary | **PRIMARY** | - |
| R-14: Module Serialization | - | - | - | **PRIMARY** | - | - |

## Appendix B: Glossary

| Term | Definition |
|------|-----------|
| ARC | Automatic Reference Counting -- Swift's default memory management for classes |
| OSSA | Ownership SSA -- SIL form where every value has explicit ownership kind |
| SIL | Swift Intermediate Language -- high-level IR between AST and LLVM IR |
| SILGen | SIL Generation -- translates type-checked AST to SIL |
| IRGen | IR Generation -- translates SIL to LLVM IR |
| Sema | Semantic Analysis -- type checking, overload resolution, constraint solving |
| MoveOnlyChecker | SIL pass that enforces ~Copyable / move-only semantics |
| Monomorphization | Generic specialization -- creating concrete versions for each type argument |
| Witness table | Runtime data structure mapping protocol requirements to implementations |
| Existential | Type-erased protocol value (`any P`) requiring runtime type metadata |
| Drop flag | Boolean variable tracking whether a value has been consumed (for conditional moves) |
| QEMU | Open-source machine emulator for ARM64, RISC-V, etc. |
| WASI | WebAssembly System Interface -- standardized syscall layer for Wasm |
| `tinyswiftc` | The TinySwift compiler driver (user-facing command) |
| `tinyswift-frontend` | The TinySwift compiler frontend (invoked by the driver) |

## Appendix C: Document Cross-References

| This Plan Section | References |
|-------------------|-----------|
| Section 1 (Executive Summary) | TS-RES-01 (compiler architecture), TS-RES-02 (deletion scope) |
| Section 2 (v0.1 Scope) | TS-RES-05 (grammar subset), TS-RES-04 (builtins), TS-RES-07 (targets) |
| Phase 0 | TS-RES-02 (deletion order), TS-RES-07 (CMake, CI/CD) |
| Phase 1 | TS-RES-05 (grammar restrictions), TS-RES-02 (Sema modifications) |
| Phase 2 | TS-RES-03 (ARC removal 5-phase plan, ownership model), TS-RES-08 (R-01, R-03, R-12) |
| Phase 3 | TS-RES-04 (metadata elimination, builtins, runtime), TS-RES-08 (R-05, R-10) |
| Phase 4 | TS-RES-07 (tinyswiftc driver, targets, linker scripts), TS-RES-08 (R-06, R-07) |
| Phase 5 | TS-RES-06 (competitive positioning), TS-RES-08 (R-08, R-09) |
| Section 7 (Dependencies) | All prior documents (dependency relationships derived from plan structure) |
| Section 8 (Release Checklist) | TS-RES-07 (binary size budgets, forbidden symbols, toolchain layout) |

---

*End of Document*
*TinySwift Research Document 09: Implementation Plan & Roadmap*
*Version 1.0 -- 2026-03-09*
