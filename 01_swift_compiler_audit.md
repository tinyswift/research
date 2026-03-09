# TinySwift Research Task 1: Swift Compiler Comprehensive Audit

**Project:** TinySwift -- A stripped-down Swift compiler fork
**Scope:** Value types only, Rust-style ownership, no ARC, no ObjC interop, no runtime metadata
**Target Platforms:** Embedded / baremetal (ARM Cortex-M, RISC-V, WebAssembly)
**Date:** 2026-03-09
**Status:** Research Phase

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Swift Compiler Architecture Overview](#2-swift-compiler-architecture-overview)
3. [lib/ Directory Map](#3-lib-directory-map)
4. [Key Source File Deep Dives](#4-key-source-file-deep-dives)
5. [Embedded Swift Current State](#5-embedded-swift-current-state)
6. [Ownership & Move-Only Infrastructure](#6-ownership--move-only-infrastructure)
7. [Compiler Pipeline Analysis](#7-compiler-pipeline-analysis)
8. [Key Findings & Recommendations](#8-key-findings--recommendations)

---

## 1. Executive Summary

This document presents a comprehensive audit of the Swift compiler (the `swift` project
hosted at `github.com/swiftlang/swift`) with the specific goal of identifying what must be
kept, modified, or deleted to produce **TinySwift** -- a radically stripped-down fork of
the Swift compiler targeting embedded and baremetal platforms.

### 1.1 TinySwift Design Constraints

TinySwift enforces the following invariants, each of which has profound implications for
the compiler infrastructure:

| Constraint | Implication |
|---|---|
| **Value types only** | No heap-allocated class instances; `ClassDecl` rejected at semantic analysis |
| **Rust-style ownership** | Static move/borrow checking replaces reference counting entirely |
| **No ARC** | Entire retain/release pipeline deleted from SIL and IRGen |
| **No ObjC interop** | `ClangImporter` deleted; no bridging headers, no `@objc` |
| **No runtime metadata** | No type metadata records, no witness table emission at runtime |
| **Embedded targets** | ARM Cortex-M, RISC-V bare-metal, WebAssembly; no OS assumptions |

### 1.2 High-Level Findings

After auditing all 42 `lib/` directories in the Swift compiler, six key source files in
depth, the Embedded Swift evolution proposals, and the Ownership Manifesto, we arrive at
the following quantitative breakdown:

- **DELETE entirely:** 16 of 42 lib/ directories (~38%)
- **MODIFY significantly:** 14 of 42 lib/ directories (~33%)
- **KEEP as-is or with minimal changes:** 12 of 42 lib/ directories (~29%)

The Swift compiler is approximately 1.2 million lines of C++ across `lib/`. Our
conservative estimate is that TinySwift can operate on roughly 35-40% of that codebase
after the deletions and modifications described herein. The existing Embedded Swift
infrastructure (`Feature::Embedded` checks already present in IRGen, SILGen, and Sema)
provides a strong starting point -- TinySwift can be understood as "Embedded Swift, taken
to its logical extreme."

### 1.3 Critical Path

The recommended implementation order is:

1. Fork the compiler; establish CI with an embedded target triple.
2. Delete the 16 `lib/` directories classified as DELETE.
3. Add `ClassDecl` rejection in Sema (gate on TinySwift mode flag).
4. Strip ARC from SIL passes and IRGen runtime function table.
5. Harden the ownership/move-only checker as the sole memory-safety mechanism.
6. Build a minimal C-interop layer (no Clang modules, just raw FFI).
7. Validate on a real embedded target (STM32 or RISC-V board).

---

## 2. Swift Compiler Architecture Overview

### 2.1 Compilation Pipeline

The Swift compiler processes source code through a well-defined pipeline of stages. Each
stage is implemented in one or more `lib/` directories. The following diagram shows the
main data flow:

```
 Source Code (.swift)
       |
       v
  +----------+      lib/Parse
  |  Parser  |      Produces: raw AST (Syntax tree)
  +----------+
       |
       v
  +----------+      lib/ASTGen (Swift Syntax -> C++ AST bridge)
  | ASTGen   |      Produces: typed AST nodes
  +----------+
       |
       v
  +----------+      lib/Sema
  |   Sema   |      Type checking, name resolution, constraint solving
  +----------+      Produces: fully type-checked AST
       |
       v
  +----------+      lib/SILGen
  | SILGen   |      AST -> SIL (Swift Intermediate Language)
  +----------+      Produces: raw SIL
       |
       v
  +------------------+    lib/SIL, lib/SILOptimizer
  | SIL Mandatory    |    Ownership verification, diagnostics
  | Passes           |    Definite initialization, flow-sensitive checks
  +------------------+    Produces: canonical SIL
       |
       v
  +------------------+    lib/SILOptimizer
  | SIL Optimization |    Inlining, devirtualization, ARC optimization
  | Passes           |    Generic specialization, constant propagation
  +------------------+    Produces: optimized SIL
       |
       v
  +----------+      lib/IRGen
  |  IRGen   |      SIL -> LLVM IR
  +----------+      Produces: LLVM IR modules
       |
       v
  +----------+      LLVM backend (external)
  |  LLVM    |      LLVM IR -> machine code
  +----------+      Produces: object files
       |
       v
  Linker (ld / lld)
       |
       v
  Binary / Firmware
```

### 2.2 Key Data Representations

| Representation | Description | Lives In |
|---|---|---|
| **Syntax Tree** | Lossless parse tree (Swift Syntax) | `lib/SwiftSyntax`, `lib/Parse` |
| **AST** | Abstract Syntax Tree with type info | `lib/AST` |
| **SIL** | Swift Intermediate Language -- SSA form, ownership-aware | `lib/SIL` |
| **LLVM IR** | Low-level IR consumed by LLVM backend | `lib/IRGen` output |

### 2.3 Pipeline Stages and TinySwift Impact

Each stage of the pipeline interacts with the features TinySwift intends to remove.
Understanding where ARC, classes, ObjC, and metadata are introduced is essential for
planning the fork:

```
Stage       | ARC Impact  | Class Impact | ObjC Impact  | Metadata Impact
------------|-------------|--------------|--------------|------------------
Parse       | None        | ClassDecl    | @objc attrs  | None
Sema        | None        | Inheritance  | ObjC bridging| Existential types
SILGen      | retain/rel  | VTable refs  | ObjC method  | Metatype values
SIL Passes  | ARC opts    | Devirt       | ObjC ARC     | Witness tables
IRGen       | RC runtime  | Class layout | ObjC structs | Metadata records
```

For TinySwift, the impact is:
- **Parse**: Minimal changes (reject `class` keyword via Sema, not Parse).
- **Sema**: Moderate changes (reject class declarations, existentials, `@objc`).
- **SILGen**: Significant changes (remove retain/release emission, class method dispatch).
- **SIL Passes**: Major deletions (entire ARC optimization pipeline).
- **IRGen**: Heavy modification (strip ObjC types, class metadata, ARC runtime calls).

---

## 3. lib/ Directory Map

The Swift compiler contains 42 directories under `lib/`. Each is classified for TinySwift
as one of:

- **DELETE**: Entire directory can be removed. No TinySwift functionality depends on it.
- **MODIFY**: Directory is needed but requires significant surgery to remove class/ARC/ObjC paths.
- **KEEP**: Directory is needed as-is or with only trivial configuration changes.

### 3.1 Complete Directory Classification Table

| # | Directory | Description | Lines (est.) | Classification | Rationale |
|---|-----------|-------------|-------------|----------------|-----------|
| 1 | `APIDigester` | API stability diffing tool | ~8K | DELETE | API stability is irrelevant for embedded; TinySwift has no ABI stability guarantees |
| 2 | `AST` | Core Abstract Syntax Tree definitions | ~120K | MODIFY | Must keep type system core, declarations, expressions. Remove ObjC-related AST nodes, class inheritance modeling, ARC-related attributes |
| 3 | `ASTGen` | Swift Syntax -> C++ AST bridge | ~25K | KEEP | Translates modern Swift parser output to compiler AST; syntax-level, no semantic coupling to ARC/ObjC |
| 4 | `ASTSectionImporter` | Imports serialized AST from object files | ~2K | DELETE | Used for module merging in frameworks; TinySwift uses whole-module compilation only |
| 5 | `Basic` | Fundamental utilities (source locations, diagnostics infrastructure) | ~15K | KEEP | Core infrastructure used everywhere; no ARC/ObjC coupling |
| 6 | `ClangImporter` | ObjC/C interop via Clang | ~80K | DELETE | Entire ObjC bridging layer. TinySwift will build a minimal C FFI from scratch (~2K lines) |
| 7 | `CompilerSwiftSyntax` | Bundles SwiftSyntax for in-process use | ~1K | KEEP | Build infrastructure for syntax library; no semantic content |
| 8 | `ConstExtract` | Extracts compile-time constant values | ~5K | DELETE | Used for API extraction tools; not needed for compilation |
| 9 | `Demangling` | Symbol demangling library | ~12K | MODIFY | Keep core demangling for diagnostics/debugging. Remove class hierarchy and ObjC mangling rules |
| 10 | `DependencyScan` | Scans module dependencies for build systems | ~8K | DELETE | Incremental/modular builds not in TinySwift v1 scope; whole-module only |
| 11 | `Driver` | Compiler driver (job scheduling, invocation) | ~25K | MODIFY | Simplify dramatically: single-file or whole-module mode only. Remove framework search, ObjC header generation, dsymutil integration |
| 12 | `DriverTool` | CLI entry point for the driver | ~5K | MODIFY | Simplify argument parsing; remove ObjC-specific flags, framework paths |
| 13 | `Frontend` | Frontend session management, module loading | ~30K | MODIFY | Strip ObjC module support, framework loading. Keep source file management, diagnostic routing |
| 14 | `FrontendTool` | CLI entry point for frontend actions | ~8K | MODIFY | Remove actions related to ObjC header emission, module interfaces for ABI stability |
| 15 | `IDE` | Code completion, syntax highlighting | ~40K | DELETE | IDE support is out of scope for TinySwift v1; can be rebuilt later |
| 16 | `IDETool` | IDE tool interface (SourceKit bridge) | ~10K | DELETE | SourceKit integration not needed for embedded compilation |
| 17 | `IRGen` | SIL -> LLVM IR code generation | ~150K | MODIFY | The most complex modification target. Strip ObjC type layouts, class metadata emission, ARC runtime function declarations. Build on existing `Feature::Embedded` gates. Keep LLVM type management, value type layout, function emission |
| 18 | `Immediate` | JIT/interpreter mode (swift REPL) | ~5K | DELETE | REPL mode irrelevant for embedded targets |
| 19 | `Index` | Source code indexing | ~10K | DELETE | Indexing is a tooling feature, not needed for compilation |
| 20 | `LLVMPasses` | Custom LLVM passes (merge functions, etc.) | ~3K | KEEP | Small set of optimization passes; target-independent, useful for code size |
| 21 | `Localization` | Diagnostic message localization | ~3K | KEEP | Useful for diagnostics in any configuration; no ARC/ObjC coupling |
| 22 | `Macros` | Swift macro expansion infrastructure | ~15K | MODIFY | Keep macro expansion (useful for embedded DSLs). Remove any macros that rely on runtime reflection |
| 23 | `Markup` | Documentation markup parser | ~5K | DELETE | Documentation tooling; not needed for compilation |
| 24 | `Migrator` | Source code migration tool | ~8K | DELETE | Migrates between Swift versions; not relevant for a new fork |
| 25 | `Option` | Command-line option definitions | ~3K | MODIFY | Add TinySwift-specific flags (`-tinyswift`, `-no-arc`, `-value-types-only`). Remove ObjC-specific options |
| 26 | `Parse` | Swift source parser | ~30K | KEEP | The parser is largely feature-agnostic. Class syntax is still parsed; rejection happens in Sema. Keep as-is |
| 27 | `PrintAsClang` | Prints Swift declarations as C/ObjC headers | ~15K | DELETE | ObjC header generation is exactly what TinySwift eliminates. A minimal C header printer (~500 lines) can be built separately |
| 28 | `Refactoring` | Source code refactoring actions | ~12K | DELETE | IDE/tooling feature, not needed for compilation |
| 29 | `RemoteAST` | Remote process AST reconstruction | ~3K | DELETE | Debugging infrastructure for live processes; not relevant for baremetal |
| 30 | `SIL` | SIL data structures, verifier, printer | ~80K | MODIFY | Keep SIL core (instructions, basic blocks, functions, types). Strip ARC-specific instructions (strong_retain, strong_release, etc.) from the instruction set. Modify the SIL verifier to reject ARC instructions in TinySwift mode |
| 31 | `SILGen` | AST -> SIL lowering | ~100K | MODIFY | Major target. Remove class method dispatch emission, ARC retain/release insertion, existential container creation. Keep function call emission, value type construction, pattern matching lowering |
| 32 | `SILOptimizer` | SIL optimization passes | ~200K | MODIFY | Delete entire ARC optimization sub-pipeline (~30K lines). Delete class devirtualization. Keep: generic specialization (critical for monomorphization), inlining, constant propagation, dead code elimination, move-only checking |
| 33 | `Sema` | Semantic analysis and type checking | ~250K | MODIFY | Add class rejection diagnostics. Remove ObjC attribute checking, class inheritance validation, ARC-related type checking. Keep: type inference, constraint solver, generics, protocol conformance checking |
| 34 | `Serialization` | Module serialization/deserialization | ~40K | MODIFY | Simplify for TinySwift module format. Remove ObjC cross-references, class hierarchy serialization. Keep core type/function serialization |
| 35 | `StaticMirror` | Static reflection metadata reader | ~5K | DELETE | Runtime reflection is eliminated in TinySwift |
| 36 | `SwiftDemangle` | Public demangling library | ~2K | KEEP | Thin wrapper around Demangling; useful for debugging tools |
| 37 | `SwiftRemoteInspection` | Remote process inspection | ~10K | DELETE | Runtime debugging infrastructure; not needed for embedded |
| 38 | `SwiftRemoteMirror` | Remote mirror API | ~5K | DELETE | Runtime reflection/mirror infrastructure; eliminated |
| 39 | `SwiftSyntax` | Swift syntax tree library | ~20K | KEEP | Pure syntax representation; no semantic coupling to ARC/ObjC/classes |
| 40 | `SymbolGraphGen` | Documentation symbol graph generator | ~15K | DELETE | Documentation tooling; not needed for compilation |
| 41 | `Threading` | Platform threading abstractions | ~5K | KEEP | Low-level threading primitives; platform-independent, useful for embedded RTOS targets |
| 42 | `Tooling` | Compiler-as-a-library infrastructure | ~3K | KEEP | Generic tooling interface; small, no ARC/ObjC coupling |

### 3.2 Classification Summary

| Classification | Count | Estimated Lines | Percentage of Total |
|---|---|---|---|
| **DELETE** | 16 | ~244K | ~20% of codebase |
| **MODIFY** | 14 | ~840K | ~70% of codebase (but much will be removed within these dirs) |
| **KEEP** | 12 | ~116K | ~10% of codebase |

After modifications within the MODIFY directories (estimated 40-60% reduction), the
effective TinySwift compiler codebase is projected at approximately **450-550K lines** of
C++, down from ~1.2M.

### 3.3 Deletion Dependency Analysis

Before deleting any directory, its dependents must be identified. The following table
shows critical reverse dependencies for directories marked DELETE:

| Directory to Delete | Depended on By | Resolution |
|---|---|---|
| `ClangImporter` | `Sema` (for C/ObjC type lookup), `IRGen` (for Clang type lowering) | Sema: remove import paths. IRGen: build minimal C type bridge |
| `IDE` | `IDETool`, `Refactoring` | Both also deleted; no issue |
| `PrintAsClang` | `FrontendTool` (ObjC header action) | Remove the action from FrontendTool |
| `RemoteAST` | `IDE` (for expression evaluation) | IDE also deleted; no issue |
| `Index` | `FrontendTool` (index-while-building) | Remove the action from FrontendTool |
| `StaticMirror` | `FrontendTool` | Remove the action from FrontendTool |
| `Immediate` | `FrontendTool` (REPL/interpret action) | Remove the action from FrontendTool |
| `ASTSectionImporter` | `Frontend` (loading AST from object files) | Remove AST section loading from Frontend |
| `ConstExtract` | `FrontendTool` | Remove the action from FrontendTool |
| `DependencyScan` | `Driver` (explicit module builds) | Remove explicit module build support from Driver |
| `Migrator` | `FrontendTool` (migration action) | Remove the action from FrontendTool |
| `SymbolGraphGen` | `FrontendTool` | Remove the action from FrontendTool |
| `Markup` | `IDE`, `SymbolGraphGen` | Both also deleted; no issue |
| `APIDigester` | standalone tool only | No compiler dependency |
| `SwiftRemoteInspection` | `SwiftRemoteMirror`, debugger tools | SwiftRemoteMirror also deleted; no issue |
| `SwiftRemoteMirror` | External debugger tools only | No compiler dependency |

---

## 4. Key Source File Deep Dives

This section provides detailed analysis of six strategically important source files that
represent the core of what TinySwift must modify.

### 4.1 ClangImporter.cpp

**Location:** `lib/ClangImporter/ClangImporter.cpp`
**Size:** ~2,400+ lines
**Classification:** DELETE (entire directory)

#### 4.1.1 Architecture

The `ClangImporter` is the bridge between the Clang C/C++/ObjC compiler and Swift's type
system. It enables Swift code to `import Foundation`, `import UIKit`, and use any
C/ObjC/C++ API as if it were native Swift.

```
Key Classes:
  - ClangImporter          : public API, owns the Clang instance
  - ClangImporter::Implementation : private impl (PIMPL pattern), manages state
```

The importer maintains a full Clang compiler instance internally. When Swift code contains
`import SomeModule`, the `ClangImporter` is consulted to:

1. Search for the module's `module.modulemap` file
2. Parse the C/ObjC headers through Clang
3. Import each Clang declaration as a Swift declaration
4. Apply bridging transformations (e.g., `NSString` -> `String`)

#### 4.1.2 Key Methods

| Method | Purpose | TinySwift Relevance |
|---|---|---|
| `importModule()` | Loads and imports a Clang module | DELETE -- no Clang modules |
| `importDecl()` | Translates one Clang decl to Swift | DELETE -- handled by new FFI |
| `importType()` | Converts Clang types to Swift types | DELETE -- new C type bridge |
| `lookupValue()` | Finds imported names | DELETE |
| `bridgeObjCType()` | NSString->String etc. | DELETE -- no ObjC bridging |
| `emitBridgingPCH()` | Pre-compiled bridging headers | DELETE |

#### 4.1.3 ObjC Coupling Analysis

The `ClangImporter` is deeply coupled to ObjC runtime semantics:

- **Class import:** ObjC `@interface` declarations are imported as Swift `ClassDecl` nodes
  with associated method lookup tables that reference ObjC selector dispatch.
- **Protocol bridging:** ObjC `@protocol` maps to Swift protocol with `@objc` attribute,
  requiring witness table entries that dispatch through `objc_msgSend`.
- **Category merging:** ObjC categories are merged into Swift extensions on the imported
  class, requiring runtime metadata fixups.
- **Nullability auditing:** ObjC's `_Nullable`/`_Nonnull` annotations are imported as
  Swift optionals, adding significant complexity to the import path.

#### 4.1.4 TinySwift Decision

**Action: DELETE the entire `lib/ClangImporter/` directory.**

Rationale:
- TinySwift has no ObjC interop, so 90%+ of this code is dead.
- The remaining C interop functionality (importing C struct layouts, function signatures)
  can be rebuilt from scratch as a minimal C FFI layer estimated at ~2,000 lines.
- The new FFI will use a simple header parser or leverage Clang's C-only mode without the
  full module system.
- C++ interop (if desired later) can be added incrementally without the ObjC baggage.

#### 4.1.5 Replacement: Minimal C FFI

The replacement C FFI for TinySwift should support:

```
Supported C Constructs:
  - Function declarations (direct call, no bridging)
  - Struct definitions (imported as Swift structs, layout-compatible)
  - Enum definitions (imported as Swift enums with raw values)
  - Typedef (imported as Swift typealias)
  - #define constants (imported as let bindings where possible)
  - Pointer types (imported as UnsafePointer/UnsafeMutablePointer)

NOT Supported:
  - ObjC @interface, @protocol, @implementation
  - C++ classes, templates, namespaces
  - Clang modules (use direct header inclusion)
  - Bridging headers (use explicit @_silgen_name or @_extern)
```

---

### 4.2 SILGenApply.cpp

**Location:** `lib/SILGen/SILGenApply.cpp`
**Size:** ~2,400+ lines
**Classification:** MODIFY (heavy surgery)

#### 4.2.1 Architecture

`SILGenApply.cpp` is responsible for lowering function call expressions from the AST into
SIL instructions. It is one of the most complex files in SILGen because Swift supports
multiple dispatch mechanisms:

```
Key Classes:
  - Callee         : Abstraction over different call targets
  - SILGenApply    : ExprVisitor that walks call-site AST nodes
  - CallEmission   : Manages the multi-step process of emitting a call

Dispatch Kinds (Callee types):
  - StandaloneFunction  : Direct call to a known function (e.g., free functions)
  - ClassMethod         : Virtual dispatch through a class vtable
  - SuperMethod         : Call to superclass implementation
  - WitnessMethod       : Protocol witness table dispatch
  - DynamicMethod       : ObjC-style dynamic dispatch (@objc methods)
  - EnumElement         : Enum case constructor
  - Builtin             : Compiler builtin operations
```

#### 4.2.2 Key Functions

| Function | Lines (est.) | Purpose | TinySwift Action |
|---|---|---|---|
| `emitRawApply()` | ~150 | Core apply instruction emission | KEEP -- fundamental |
| `getFnValue()` | ~80 | Resolves callee to SIL function value | MODIFY -- remove class/dynamic paths |
| `emitClassMethodRef()` | ~100 | Emits class_method SIL instruction | DELETE |
| `emitSuperMethodRef()` | ~80 | Emits super_method SIL instruction | DELETE |
| `createWitnessMethod()` | ~60 | Emits witness_method instruction | MODIFY -- compile-time resolution only |
| `emitDynamicMethodRef()` | ~120 | Emits dynamic_method (ObjC) | DELETE |
| `visitApplyExpr()` | ~200 | Main visitor entry point | MODIFY -- simplify dispatch logic |
| `visitCallExpr()` | ~100 | Handles regular call expressions | KEEP |

#### 4.2.3 Dispatch Mechanism Analysis

The `Callee` class uses a tagged union to represent different dispatch kinds. Each kind
flows through `emitRawApply()` differently:

```
StandaloneFunction:
  %fn = function_ref @some_function
  %result = apply %fn(%arg0, %arg1)
  --> KEEP: This is the primary call mechanism in TinySwift

ClassMethod (virtual dispatch):
  %method = class_method %self, #SomeClass.method
  %result = apply %method(%self)
  --> DELETE: No classes in TinySwift

WitnessMethod (protocol dispatch):
  %method = witness_method $T, #SomeProtocol.method
  %result = apply %method<T>(%arg)
  --> MODIFY: Resolve at compile time via monomorphization.
      In TinySwift, all protocol witnesses are resolved statically.
      The witness_method instruction may be retained as a
      pre-monomorphization form, but must be fully specialized
      before IRGen.

DynamicMethod (ObjC dispatch):
  %method = dynamic_method [volatile] %self, #method!foreign
  %result = apply %method(%self)
  --> DELETE: No ObjC interop
```

#### 4.2.4 TinySwift Modifications

The modifications to `SILGenApply.cpp` should follow this plan:

1. **Delete `ClassMethod` path** (~200 lines): Remove `emitClassMethodRef()`,
   `emitSuperMethodRef()`, and all vtable-related logic in `getFnValue()`.

2. **Delete `DynamicMethod` path** (~200 lines): Remove `emitDynamicMethodRef()` and
   `objc_method` SIL instruction emission.

3. **Simplify `WitnessMethod` path** (~100 lines modified): Keep the witness_method
   emission but ensure it is always resolved to a direct call after generic specialization.
   Add a SIL verifier check that no `witness_method` instructions survive to IRGen in
   TinySwift mode.

4. **Keep `StandaloneFunction`, `EnumElement`, `Builtin`** paths untouched.

5. **Estimated reduction:** ~400 lines deleted, ~100 lines modified, net file ~1,900 lines.

---

### 4.3 ARCSequenceOpts.cpp

**Location:** `lib/SILOptimizer/ARC/ARCSequenceOpts.cpp`
**Size:** ~290 lines
**Classification:** DELETE (entire ARC sub-pipeline)

#### 4.3.1 Architecture

`ARCSequenceOpts` is a SIL function transform pass that performs paired retain/release
elimination. It is representative of the broader ARC optimization infrastructure that
TinySwift will delete entirely.

```
Key Classes:
  - ARCSequenceOpts          : SILFunctionTransform (main pass)
  - ARCPairingContext         : Base class for pairing logic
  - BlockARCPairingContext    : Pairs within a single basic block
  - LoopARCPairingContext     : Pairs across loop iterations
  - ARCMatchingSetBuilder     : Identifies matched retain/release pairs
```

#### 4.3.2 Algorithm Overview

The pass implements an iterative algorithm:

```
1. Collect all retain and release instructions in the function
2. For each retain, find the matching release(s) using:
   - AliasAnalysis (to check if intervening stores might release the object)
   - RCIdentityAnalysis (to track reference identity through copies/casts)
   - PostOrderAnalysis (to walk the CFG in the right order)
   - DominanceAnalysis (to verify dominance relationships)
3. If a retain/release pair can be proven redundant, remove both
4. Repeat until no more pairs can be eliminated (fixpoint)
```

#### 4.3.3 Dependencies on Other ARC Infrastructure

This single pass depends on a significant web of ARC-related analysis passes:

| Dependency | Location | Purpose |
|---|---|---|
| `AliasAnalysis` | `lib/SILOptimizer/Analysis/` | Memory alias queries |
| `RCIdentityAnalysis` | `lib/SILOptimizer/Analysis/` | Tracks ref-counted identity |
| `EpilogueARCAnalysis` | `lib/SILOptimizer/Analysis/` | Identifies epilogue ARC ops |
| `PostOrderAnalysis` | `lib/SILOptimizer/Analysis/` | CFG traversal order |
| `LoopAnalysis` | `lib/SILOptimizer/Analysis/` | Loop structure info |
| `DominanceAnalysis` | `lib/SILOptimizer/Analysis/` | Dominator tree |

Of these, `AliasAnalysis`, `PostOrderAnalysis`, `LoopAnalysis`, and `DominanceAnalysis`
are general-purpose and used by non-ARC passes. They must be KEPT. Only
`RCIdentityAnalysis` and `EpilogueARCAnalysis` are ARC-specific and can be deleted.

#### 4.3.4 The Ownership Mode Guard

A critical observation in this file:

```cpp
// ARCSequenceOpts.cpp, run() method:
if (F->hasOwnership()) return;
```

This guard means that functions using OSSA (Ownership SSA) form -- which is the modern
representation where ownership is explicit in the SIL -- **already skip ARC optimization**.
TinySwift will mandate OSSA for all functions, making this entire pass dead code even
before deletion.

This pattern (`if (F->hasOwnership()) return;`) appears in most ARC optimization passes,
confirming that the move to ownership-based semantics in mainline Swift has already begun
to make the ARC pipeline optional. TinySwift simply makes it permanently dead.

#### 4.3.5 Full ARC Pipeline to Delete

The `ARCSequenceOpts` pass is just one of many ARC optimization passes. The complete list
of ARC-related passes to delete from `lib/SILOptimizer/`:

```
lib/SILOptimizer/ARC/
  ARCSequenceOpts.cpp           (~290 lines)
  ARCBBState.cpp                (~200 lines)
  ARCLoopOpts.cpp               (~250 lines)
  ARCRegionState.cpp            (~300 lines)
  ARCMatchingSet.cpp            (~200 lines)
  GlobalARCSequenceDataflow.cpp (~400 lines)
  RCStateTransition.cpp         (~300 lines)
  RCStateTransitionVisitors.cpp (~350 lines)
  RefCountState.cpp             (~250 lines)

lib/SILOptimizer/Transforms/
  ARCCodeMotion.cpp             (~500 lines)
  COWOpts.cpp                   (~300 lines)  [copy-on-write, ARC-dependent]
  RetainSinking.cpp             (~200 lines)
  ReleaseHoisting.cpp           (~200 lines)
  ObjCBridgingOptimization.cpp  (~400 lines)

lib/SILOptimizer/Analysis/
  RCIdentityAnalysis.cpp        (~300 lines)
  EpilogueARCAnalysis.cpp       (~250 lines)

Estimated total: ~4,700 lines of ARC-specific optimization code to DELETE.
```

---

### 4.4 GenMeta.cpp

**Location:** `lib/IRGen/GenMeta.cpp`
**Size:** ~2,400+ lines
**Classification:** MODIFY (heavy surgery)

#### 4.4.1 Architecture

`GenMeta.cpp` is responsible for generating runtime type metadata -- the data structures
that the Swift runtime uses for dynamic type checking, reflection, generic type
instantiation, and protocol conformance lookup.

```
Class Hierarchy of Metadata Builders:

  ContextDescriptorBuilderBase
    |
    +-- TypeContextDescriptorBuilderBase
    |     |
    |     +-- ClassContextDescriptorBuilder    (~500+ lines)  --> DELETE
    |     +-- StructContextDescriptorBuilder   (~200 lines)   --> MODIFY
    |     +-- EnumContextDescriptorBuilder     (~200 lines)   --> MODIFY
    |
    +-- ProtocolDescriptorBuilder              (~300 lines)   --> MODIFY
    +-- ModuleContextDescriptorBuilder         (~100 lines)   --> KEEP
```

#### 4.4.2 What Each Builder Generates

**ClassContextDescriptorBuilder** (~500+ lines) -- DELETE entirely:

```
Generates:
  - Class metadata structure (isa, superclass, flags, instance size)
  - VTable entries (method pointers for virtual dispatch)
  - Field offset vectors (for resilient class layout)
  - ObjC-compatible class metadata (for @objc classes)
  - Generic class metadata patterns (for generic classes)
  - Actor metadata (for actor isolation)
  - Resilience information (for library evolution)

All of this is irrelevant to TinySwift: no classes, no actors, no resilience.
```

**StructContextDescriptorBuilder** (~200 lines) -- MODIFY:

```
Generates:
  - Struct descriptor (name, fields, generic signature)
  - Field descriptor records (name, type, offset)
  - Generic metadata pattern (for generic structs)

TinySwift action:
  - Delete generic metadata pattern (generics are monomorphized)
  - Delete field descriptor records (no reflection)
  - Keep: struct name (for diagnostics), layout info (for debugger)
  - Net: ~50 lines remain, purely for debug info
```

**EnumContextDescriptorBuilder** (~200 lines) -- MODIFY:

```
Generates:
  - Enum descriptor (name, cases, payload info)
  - Case tag metadata (for dynamic pattern matching)
  - Generic enum metadata pattern
  - Payload type metadata references

TinySwift action:
  - Delete generic metadata pattern
  - Delete payload type metadata references (static only)
  - Keep: enum case layout for LLVM (needed for codegen)
  - Net: ~80 lines remain
```

**ProtocolDescriptorBuilder** (~300 lines) -- MODIFY:

```
Generates:
  - Protocol descriptor (name, requirements, associated types)
  - Protocol witness table structure definitions
  - Protocol conformance records (for runtime conformance lookup)
  - Existential container layout

TinySwift action:
  - Delete protocol witness table runtime emission (compile-time only)
  - Delete conformance records (no runtime lookup)
  - Delete existential container support
  - Keep: protocol requirements list (for compile-time checking)
  - Net: ~50 lines remain
```

#### 4.4.3 Metadata Elimination Strategy

The metadata elimination strategy for TinySwift builds on what Embedded Swift already does
but goes further:

| Metadata Kind | Embedded Swift | TinySwift |
|---|---|---|
| Class metadata | Eliminated (no classes) | Eliminated |
| Struct field metadata | Reduced | **Eliminated** (no reflection) |
| Enum case metadata | Reduced | **Eliminated** (static dispatch) |
| Protocol witness tables | Compile-time resolved | **Eliminated** (monomorphized) |
| Generic metadata | Monomorphized away | **Eliminated** |
| Type descriptors | Minimal | **Debug-only** (stripped in release) |
| Conformance records | Eliminated | Eliminated |

#### 4.4.4 TinySwift Estimated Result

After modifications, `GenMeta.cpp` is estimated to shrink from ~2,400 lines to ~300 lines,
containing only:

1. Minimal struct/enum descriptors for DWARF debug info
2. Module descriptor for symbol namespacing
3. No runtime-queryable metadata of any kind

---

### 4.5 IRGenModule.cpp

**Location:** `lib/IRGen/IRGenModule.cpp`
**Size:** ~2,400 lines
**Classification:** MODIFY (heavy, but with existing embedded infrastructure)

#### 4.5.1 Architecture

`IRGenModule` is the central coordinator for LLVM IR generation. Each Swift module being
compiled gets one `IRGenModule` instance that manages:

```
Responsibilities:
  - LLVM Module creation and configuration
  - LLVM Type cache (Swift types -> LLVM types)
  - Runtime function declarations (swift_retain, swift_release, etc.)
  - Target platform abstraction (data layout, calling conventions)
  - Metadata generation coordination
  - ObjC interop type definitions
  - Debug info generation
```

#### 4.5.2 LLVM Type Definitions

`IRGenModule` defines numerous LLVM struct types used throughout IRGen. The following are
the types relevant to TinySwift's modifications:

**ObjC Types -- DELETE:**

```cpp
// These LLVM types model ObjC runtime structures:
ObjCClassStructTy     // ObjC class metadata layout
ObjCSuperStructTy     // ObjC super call structure
ObjCBlockStructTy     // ObjC block (closure bridging)
ObjCProtocolStructTy  // ObjC protocol metadata
```

All ObjC types can be unconditionally removed since TinySwift has no ObjC interop.

**ARC Types -- DELETE:**

```cpp
// Reference counting infrastructure:
RefCountedStructTy    // Matches HeapObject layout (refcount + metadata pointer)
                      // This is the base type for all class instances
```

The `RefCountedStructTy` models the Swift `HeapObject` layout with inline reference
counts. Since TinySwift has no heap-allocated reference-counted objects, this type and all
functions that operate on it can be removed.

**Runtime Function Declarations -- MODIFY:**

```cpp
// Runtime functions are declared via a macro system:
// RuntimeFunctions.def contains entries like:
//   FUNCTION(Retain, swift_retain, C_CC,
//            RETURNS(RefCountedPtrTy),
//            ARGS(RefCountedPtrTy),
//            ATTRS(NoUnwind))

// TinySwift must remove these runtime function categories:
//   - swift_retain / swift_release (ARC)
//   - swift_allocObject / swift_deallocObject (class allocation)
//   - swift_dynamicCast (dynamic casting)
//   - swift_getWitnessTable (runtime witness lookup)
//   - swift_getGenericMetadata (runtime generic instantiation)
//   - swift_conformsToProtocol (runtime conformance check)
//   - objc_* functions (ObjC interop)
```

**Types to KEEP:**

```cpp
// Platform-independent types that TinySwift needs:
Int8Ty, Int16Ty, Int32Ty, Int64Ty   // Primitive integer types
FloatTy, DoubleTy                    // Floating point types
SizeTy                               // Platform word size
OpaquePtrTy                          // Raw pointer type (void*)
FunctionPtrTy                        // Function pointer type
ErrorPtrTy                           // Error existential (modified for TinySwift)

// Infrastructure to keep:
TargetInfo                           // Target triple, data layout
DataLayout                           // LLVM data layout string
Module                               // LLVM Module being built
```

#### 4.5.3 Existing Embedded Swift Feature Gates

A critical finding: `IRGenModule.cpp` already contains checks for `Feature::Embedded` that
TinySwift can build upon. These checks demonstrate that the Swift team has already begun
the work of making IRGen mode-aware:

```cpp
// Existing checks in IRGenModule.cpp (paraphrased):

// 1. Static linking enforcement
if (Context.LangOpts.hasFeature(Feature::Embedded)) {
  // Disable autolinking -- embedded targets link statically
}

// 2. Exception handling
if (Context.LangOpts.hasFeature(Feature::Embedded)) {
  // Use NoUnwind for all functions -- no exception unwinding in embedded
}

// 3. Runtime function availability
if (Context.LangOpts.hasFeature(Feature::Embedded)) {
  // Skip declaring certain runtime functions that don't exist in embedded
}
```

TinySwift can introduce a `Feature::TinySwift` flag that extends `Feature::Embedded` with
additional gates:

```
Feature::TinySwift implies Feature::Embedded, plus:
  - Skip ALL runtime function declarations (not just some)
  - Skip ALL metadata type definitions
  - Skip ObjC type definitions
  - Skip RefCountedStructTy definition
  - Enable static-only protocol witness resolution
  - Enable mandatory monomorphization (no generic metadata)
```

#### 4.5.4 TinySwift Modification Plan

1. **Add `Feature::TinySwift` flag** that implies `Feature::Embedded`.
2. **Gate ObjC types** behind `!hasFeature(TinySwift)` (~100 lines gated).
3. **Gate ARC runtime functions** behind `!hasFeature(TinySwift)` (~200 lines gated).
4. **Gate class metadata types** behind `!hasFeature(TinySwift)` (~150 lines gated).
5. **Keep all platform abstraction, LLVM type management, debug info**.
6. **Estimated result:** ~1,800 lines (down from ~2,400), with ~600 lines behind
   TinySwift-disabled gates.

---

### 4.6 Decl.h (AST Declaration Hierarchy)

**Location:** `include/swift/AST/Decl.h`
**Size:** ~8,000+ lines (header)
**Classification:** MODIFY (add rejection points, narrow hierarchies)

#### 4.6.1 Complete Declaration Hierarchy

The Swift AST declaration hierarchy is the backbone of the type system. Every named entity
in a Swift program is represented as a `Decl` subclass:

```
Decl (base class)
  |
  +-- ImportDecl                         MODIFY (restrict to C imports only)
  +-- ExtensionDecl                      KEEP
  +-- PatternBindingDecl                 KEEP
  +-- EnumCaseDecl                       KEEP
  +-- TopLevelCodeDecl                   KEEP (entry point)
  +-- IfConfigDecl                       KEEP (conditional compilation)
  +-- PoundDiagnosticDecl                KEEP
  +-- PrecedenceGroupDecl                KEEP
  +-- MissingDecl                        KEEP
  +-- MissingMemberDecl                  MODIFY (remove class member handling)
  +-- MacroDecl                          KEEP
  +-- UsingDecl                          KEEP
  |
  +-- TypeDecl
  |     |
  |     +-- GenericTypeDecl
  |     |     |
  |     |     +-- NominalTypeDecl
  |     |     |     |
  |     |     |     +-- ClassDecl        REJECT in Sema (error diagnostic)
  |     |     |     +-- StructDecl       KEEP (primary type)
  |     |     |     +-- EnumDecl         KEEP (primary type)
  |     |     |     +-- ProtocolDecl     MODIFY (no existentials)
  |     |     |
  |     |     +-- TypeAliasDecl          KEEP
  |     |     +-- OpaqueTypeDecl         MODIFY (some Any removal)
  |     |     +-- GenericTypeParamDecl   KEEP (for monomorphized generics)
  |     |     +-- AssociatedTypeDecl     KEEP (for protocol definitions)
  |     |
  |     +-- AbstractTypeParamDecl        KEEP
  |
  +-- ValueDecl
  |     |
  |     +-- AbstractStorageDecl
  |     |     |
  |     |     +-- VarDecl               KEEP
  |     |     +-- SubscriptDecl          KEEP
  |     |
  |     +-- AbstractFunctionDecl
  |     |     |
  |     |     +-- FuncDecl              KEEP
  |     |     +-- ConstructorDecl       KEEP (struct init)
  |     |     +-- DestructorDecl        MODIFY (for ~Copyable deinit only)
  |     |     +-- AccessorDecl          KEEP (get/set/willSet/didSet)
  |     |
  |     +-- EnumElementDecl             KEEP
  |     +-- MacroExpansionDecl          KEEP
  |     +-- ModuleDecl                  KEEP
  |
  +-- OperatorDecl                       KEEP
  +-- InfixOperatorDecl                  KEEP
  +-- PrefixOperatorDecl                 KEEP
  +-- PostfixOperatorDecl                KEEP
```

#### 4.6.2 ClassDecl Rejection Strategy

TinySwift does not support classes. Rather than deleting `ClassDecl` from the AST (which
would require massive changes throughout the compiler), the strategy is to **keep the AST
node but reject it during semantic analysis**:

```
Approach: Sema Rejection

In lib/Sema/TypeCheckDecl.cpp, add an early check:

  void TypeChecker::validateDecl(ClassDecl *CD) {
    if (Context.LangOpts.hasFeature(Feature::TinySwift)) {
      diagnose(CD->getLoc(), diag::tinyswift_class_not_supported);
      CD->setInvalid();
      return;
    }
    // ... existing validation ...
  }

This ensures:
  - Parser still parses class declarations (for clear error messages)
  - Sema rejects them with a helpful diagnostic
  - SILGen/IRGen never see a ClassDecl (it is marked invalid)
  - Minimal code changes (one check in Sema vs. hundreds of deletions)
```

#### 4.6.3 ProtocolDecl Modifications

`ProtocolDecl` remains in TinySwift but with restricted semantics:

| Feature | Standard Swift | TinySwift |
|---|---|---|
| Protocol conformance | Checked at compile time | Checked at compile time |
| Witness tables | Emitted as runtime data | **Not emitted** (monomorphized) |
| Existential types (`any P`) | Heap-allocated box | **Rejected** (error) |
| Protocol composition (`P & Q`) | Existential | **Compile-time only** (generic constraint) |
| Associated types | Runtime metadata | **Compile-time only** |
| `Self` requirements | Runtime type metadata | **Monomorphized away** |

The key change is that protocols in TinySwift are purely a compile-time abstraction
mechanism. They constrain generic parameters, enable overload resolution, and guide
monomorphization -- but they produce zero runtime artifacts.

#### 4.6.4 DestructorDecl for Move-Only Types

`DestructorDecl` is traditionally used only for class `deinit`. In TinySwift, it gains a
new role: the `deinit` for `~Copyable` (move-only) types:

```swift
// TinySwift: deinit is valid on ~Copyable structs
struct FileHandle: ~Copyable {
    var fd: Int32

    deinit {
        close(fd)  // Deterministic cleanup, like Rust's Drop
    }
}
```

The `DestructorDecl` AST node needs no structural changes -- it already supports being
attached to types. The Sema changes are:

1. Allow `DestructorDecl` on `StructDecl` when the struct is `~Copyable`.
2. Reject `DestructorDecl` on `StructDecl` when the struct is `Copyable` (existing behavior).
3. Reject `DestructorDecl` on `ClassDecl` (classes are rejected entirely).

---

## 5. Embedded Swift Current State

### 5.1 What Embedded Swift Already Provides

Embedded Swift is an official (experimental) compilation mode in the Swift compiler,
documented in the Swift Evolution process. It represents the closest existing
approximation to what TinySwift aims to achieve. Understanding its current state is
essential for planning the fork.

#### 5.1.1 Embedded Swift Design Goals

From the Swift Evolution vision document:

> Embedded Swift is a subset of Swift suitable for embedded and systems programming.
> It prioritizes small binary size, minimal runtime requirements, and deterministic
> behavior over the full feature set of standard Swift.

The key design decisions:

| Decision | Rationale |
|---|---|
| No reflection | Eliminates metadata tables from binary |
| No ObjC interop | Eliminates ObjC runtime dependency |
| No existentials | Eliminates heap-allocated protocol boxes |
| No dynamic downcasting | Eliminates `is`/`as` runtime support |
| No metatype values | Eliminates `.self` runtime representation |
| Monomorphized generics | Eliminates generic metadata instantiation |
| No ABI stability | Enables aggressive optimization |

#### 5.1.2 What Embedded Swift Keeps

Embedded Swift keeps more than TinySwift will:

| Feature | Embedded Swift | TinySwift |
|---|---|---|
| **Classes** | Allowed (allocating mode, final, no generic members) | **Rejected** |
| **ARC** | Lightweight retain/release in allocating mode | **Eliminated** |
| **Closures** | Escaping closures (heap-allocated) | **Stack only** (no escaping) |
| **Structs** | Full support | Full support |
| **Enums** | Full support | Full support |
| **Generics** | Monomorphized | Monomorphized |
| **Protocols** | Compile-time witnesses | Compile-time witnesses |
| **C/C++ interop** | Via ClangImporter (reduced) | **Minimal FFI only** |
| **String** | StaticString only | StaticString only |
| **Error handling** | do/try/catch (no existentials) | **Result type only** |

#### 5.1.3 Embedded Swift Compiler Flags

The existing compiler flags for Embedded Swift:

```
-embedded                   Enable Embedded Swift mode
-target arm64-apple-none    Baremetal target triple
-no-allocations             Reject any heap allocation
-wmo                        Whole-module optimization (required)
-Osize                      Optimize for size
-disable-reflection-metadata   No type metadata
```

TinySwift will add:

```
-tinyswift                  Enable TinySwift mode (implies -embedded)
-no-arc                     Disable all ARC operations
-value-types-only           Reject class declarations
-ownership-mode static      Enforce compile-time ownership (Rust-style)
-no-escaping-closures       Reject escaping closures
-target armv7em-none-eabi   Cortex-M target example
-target riscv32-none-elf    RISC-V target example
```

### 5.2 Embedded Swift Feature Gates in the Compiler

The following files already contain `Feature::Embedded` checks that TinySwift can extend:

| File | Check Purpose |
|---|---|
| `lib/IRGen/IRGenModule.cpp` | Disable autolinking, NoUnwind functions |
| `lib/IRGen/GenMeta.cpp` | Skip metadata emission |
| `lib/IRGen/GenReflection.cpp` | Skip reflection metadata |
| `lib/IRGen/GenDecl.cpp` | Skip type metadata accessors |
| `lib/IRGen/GenProto.cpp` | Simplify witness table emission |
| `lib/Sema/TypeCheckDecl.cpp` | Reject unsupported declarations |
| `lib/Sema/TypeCheckType.cpp` | Reject existential types |
| `lib/SILGen/SILGen.cpp` | Adjust emission for embedded |
| `lib/SILOptimizer/Mandatory/` | Skip ARC-related mandatory passes |
| `lib/Frontend/CompilerInvocation.cpp` | Parse embedded flags |

### 5.3 Gap Analysis: Embedded Swift vs. TinySwift

| Gap | What Embedded Swift Does | What TinySwift Needs |
|---|---|---|
| **Classes** | Allows final classes with allocation | Reject all classes |
| **ARC** | Keeps lightweight retain/release | Eliminate ARC entirely |
| **Closures** | Allows escaping closures (allocated) | Stack closures only |
| **ClangImporter** | Keeps (reduced) | Delete; replace with minimal FFI |
| **Ownership** | Uses OSSA in SIL pipeline | Enforce as user-facing semantics |
| **Move-only types** | Supports `~Copyable` | Make `~Copyable` the default; `Copyable` is opt-in via compiler synthesis |
| **Error handling** | `throw`/`catch` with typed throws | `Result<T, E>` pattern only |
| **Dynamic casting** | Eliminated | Eliminated (same) |
| **Existentials** | Eliminated | Eliminated (same) |
| **Metadata** | Eliminated | Eliminated (same) |

### 5.4 Strategy: Fork from Embedded Swift

The recommended fork strategy is:

1. **Start with Embedded Swift as the baseline.** Enable `-embedded` mode and all its
   existing restrictions.
2. **Layer TinySwift restrictions on top.** Each TinySwift constraint is a tightening of
   an Embedded Swift policy, not a new direction.
3. **Use `Feature::TinySwift` flag** that implies `Feature::Embedded`, ensuring all
   existing embedded gates are automatically active.

This approach minimizes risk because:
- Embedded Swift is already tested on real embedded targets.
- TinySwift changes are purely subtractive from Embedded Swift's feature set.
- If a TinySwift restriction proves too aggressive, we can relax back to Embedded Swift
  behavior without rebuilding infrastructure.

---

## 6. Ownership & Move-Only Infrastructure

### 6.1 The Ownership Manifesto

The Swift Ownership Manifesto (authored by John McCall) lays out the theoretical
foundation for the ownership system that TinySwift will adopt as its primary
memory-safety mechanism. The key principles are directly applicable:

#### 6.1.1 Law of Exclusivity

> It is undefined behavior for a value to be simultaneously accessed via two
> different access paths, where at least one of those accesses is a mutation.

This law is the foundation of both Swift's and Rust's memory safety. In standard Swift,
it is enforced through a combination of:

- **Static enforcement** (compile-time checking of local variables)
- **Dynamic enforcement** (runtime checking of stored properties, global variables)
- **Undefined enforcement** (unsafe code, no checking)

TinySwift will use **static enforcement exclusively**. Dynamic enforcement requires
runtime support (tracking access state at runtime), which contradicts our zero-runtime
goal. This means some patterns legal in standard Swift will be rejected by TinySwift:

```swift
// Standard Swift: legal (dynamic enforcement at runtime)
// TinySwift: REJECTED (cannot prove exclusivity statically)
struct Container {
    var items: [Int]
    mutating func process() {
        items.append(items.count)  // Overlapping access to `items`
    }
}
```

#### 6.1.2 Parameter Ownership Conventions

The Ownership Manifesto defines three parameter conventions that TinySwift adopts:

| Convention | Swift Syntax | Semantics | Rust Equivalent |
|---|---|---|---|
| **borrowing** | `borrowing x: T` | Caller retains ownership; callee gets read-only access | `&T` |
| **consuming** | `consuming x: T` | Caller transfers ownership to callee; cannot use after call | `T` (move) |
| **inout** | `inout x: T` | Caller grants exclusive mutable access for duration of call | `&mut T` |

In standard Swift, the default parameter convention is "owned" (the callee gets a copy).
In TinySwift, the default convention is **borrowing** (the callee borrows; no copy).
This matches Rust's default behavior and eliminates implicit copies:

```swift
// Standard Swift: `name` is implicitly copied into the function
func greet(_ name: String) { ... }

// TinySwift: `name` is implicitly borrowed (no copy)
func greet(_ name: String) { ... }  // Same syntax, different semantics

// TinySwift: explicit consume if you want to take ownership
func consume_name(_ name: consuming String) { ... }
```

#### 6.1.3 Move-Only Types (~Copyable)

The `~Copyable` protocol suppression (introduced in Swift 5.9) creates types that cannot
be implicitly copied. These types must be explicitly moved or consumed:

```swift
struct UniqueResource: ~Copyable {
    var handle: Int32

    init(handle: Int32) { self.handle = handle }

    deinit {
        release_handle(handle)  // Deterministic cleanup
    }

    consuming func take() -> Int32 {
        let h = handle
        discard self  // Prevent deinit from running
        return h
    }
}
```

In TinySwift, `~Copyable` is the **default** for all types. Types that want copy
semantics must explicitly conform to a `Copyable` marker (which the compiler synthesizes
for simple value types with all-Copyable fields). This inversion matches Rust's model
where `Copy` is opt-in.

### 6.2 MoveOnlyChecker.cpp

**Location:** `lib/SILOptimizer/Mandatory/MoveOnlyChecker.cpp`
**Size:** ~280 lines
**Classification:** KEEP and ENHANCE

#### 6.2.1 Current Functionality

The `MoveOnlyChecker` is a mandatory SIL pass that validates ownership rules for
`~Copyable` types. It runs after SILGen and before optimization:

```
What it checks:
  1. No use-after-move: once a ~Copyable value is consumed, it cannot be used again
  2. No implicit copy: ~Copyable values cannot be passed to borrowing parameters
     if the caller still needs the value (would require a copy)
  3. Deinit ordering: deinit runs at the end of the value's scope
  4. Exclusivity: mutable borrows are exclusive

What it uses:
  - OSSA (Ownership SSA) framework for lifetime tracking
  - begin_borrow / end_borrow SIL instructions
  - move_value / copy_value SIL instructions
  - destroy_value SIL instructions (for deinit insertion points)
```

#### 6.2.2 OSSA Framework

The Ownership SSA (OSSA) framework is the SIL representation that makes ownership
explicit. Every SIL value in OSSA has an ownership kind:

| Ownership Kind | Meaning | SIL Example |
|---|---|---|
| `Owned` | This instruction produces a new owned value | `%x = apply %fn()` |
| `Guaranteed` | This instruction borrows from an owned value | `%b = begin_borrow %x` |
| `None` | Trivial type, no ownership tracking needed | `%i = integer_literal 42` |
| `Unowned` | Unowned reference (not applicable to TinySwift) | -- |

The OSSA framework provides the infrastructure TinySwift needs for Rust-style ownership.
The key insight is that **OSSA already represents ownership information in the SIL**; the
`MoveOnlyChecker` just validates it for `~Copyable` types. TinySwift extends this
validation to **all types**.

#### 6.2.3 TinySwift Enhancements to MoveOnlyChecker

The `MoveOnlyChecker` must be enhanced for TinySwift:

1. **Run on all types** (not just `~Copyable`): Remove the `~Copyable` guard and validate
   ownership for every type. Copyable types that pass the check can have copies elided;
   types that fail must be explicitly handled.

2. **Borrow-checking for references**: Add region-based borrow checking similar to Rust's
   borrow checker. This requires lifetime analysis beyond what the current checker does.
   Estimated: ~1,000 lines of new code.

3. **Escape analysis for closures**: Ensure closures that capture values do not outlive
   the captured values. This prevents the need for heap allocation of closure contexts.
   Estimated: ~500 lines of new code.

4. **Error messages**: Produce Rust-quality error messages explaining ownership violations.
   The current Swift diagnostics for `~Copyable` are good but not as refined as Rust's
   borrow checker output. Estimated: ~300 lines of diagnostic improvements.

### 6.3 Existing Ownership Infrastructure in SIL

The SIL instruction set already has comprehensive ownership support. Here is the
relevant subset that TinySwift will use as-is:

```
Value Lifecycle Instructions:
  alloc_stack $T              -- Allocate value on stack
  dealloc_stack %x            -- Deallocate stack value
  store %val to [init] %addr  -- Initialize memory
  store %val to [assign] %addr -- Assign to initialized memory
  load [take] %addr           -- Move value out of memory
  load [copy] %addr           -- Copy value from memory (Copyable types only)
  destroy_value %x            -- End lifetime, run deinit
  destroy_addr %addr          -- Destroy value in memory

Ownership Instructions:
  begin_borrow %x             -- Start a borrow scope
  end_borrow %b               -- End a borrow scope
  move_value %x               -- Explicit move
  copy_value %x               -- Explicit copy (Copyable only)
  mark_unresolved_move %x     -- Diagnostic marker for checker

NOT Used in TinySwift:
  strong_retain %x            -- ARC retain (DELETED)
  strong_release %x           -- ARC release (DELETED)
  unowned_retain %x           -- Unowned ref retain (DELETED)
  unowned_release %x          -- Unowned ref release (DELETED)
  alloc_ref $Class            -- Class allocation (DELETED)
  dealloc_ref %x              -- Class deallocation (DELETED)
  ref_element_addr %x, #prop  -- Class property access (DELETED)
```

### 6.4 Rust-Style Ownership: What We Need to Build

While Swift's existing ownership infrastructure covers value lifecycles and basic
borrow checking, TinySwift needs additional analysis for full Rust-style safety:

#### 6.4.1 Region-Based Borrow Checking

Rust's borrow checker uses **lifetime regions** to ensure references do not outlive their
referents. Swift's current system uses **scope-based borrows** (begin_borrow/end_borrow)
which are simpler but less expressive.

TinySwift needs to bridge this gap:

```
Rust approach (lifetime regions):
  fn longest<'a>(x: &'a str, y: &'a str) -> &'a str

Swift/TinySwift approach (scope-based):
  func longest(borrowing x: String, borrowing y: String) -> /* ??? */

The challenge: Swift's borrow scopes are tied to SIL instructions,
not to function signatures. TinySwift must:

  1. Add lifetime annotations to function types (new syntax)
     OR
  2. Use whole-module analysis to infer lifetimes (simpler for users)
     OR
  3. Restrict returned borrows to single-argument functions (conservative)

Recommendation: Option 3 for v1, Option 2 for v2.
```

#### 6.4.2 Drop Order Guarantees

Rust guarantees that values are dropped in reverse declaration order. Swift's
`~Copyable` deinit runs at end-of-scope but the order across multiple values in the same
scope is not well-specified. TinySwift must formalize this:

```swift
// TinySwift: guaranteed LIFO destruction order
func example() {
    let a = Resource("A")  // Destroyed second
    let b = Resource("B")  // Destroyed first
    use(a, b)
}  // b.deinit() then a.deinit(), guaranteed
```

This requires a small modification to the `MoveOnlyChecker` to enforce LIFO destruction
ordering (~50 lines).

#### 6.4.3 Partial Move Analysis

Rust allows partial moves out of structs, invalidating only the moved field. Swift's
current `~Copyable` support has limited partial move handling. TinySwift should support:

```swift
struct Pair: ~Copyable {
    var left: Resource
    var right: Resource
}

func split(_ p: consuming Pair) -> (Resource, Resource) {
    return (p.left, p.right)  // Both fields consumed; Pair is fully consumed
}

func take_left(_ p: consuming Pair) -> Resource {
    let l = p.left   // Partial move: left is consumed
    // p.right is implicitly destroyed here (deinit called)
    return l
}
```

This requires enhancements to the `MoveOnlyChecker` to track field-level ownership states
(~300 lines of new analysis code).

---

## 7. Compiler Pipeline Analysis

This section traces each feature that TinySwift removes (ARC, classes, ObjC, runtime
metadata) through every stage of the compiler pipeline, identifying exact files and
functions that must be modified.

### 7.1 ARC Through the Pipeline

ARC (Automatic Reference Counting) touches every stage from SILGen onward:

#### Stage: SILGen (AST -> SIL)

| File | ARC-Related Code | Action |
|---|---|---|
| `lib/SILGen/SILGenExpr.cpp` | `emitRetain()`, `emitRelease()` calls on class values | DELETE these calls |
| `lib/SILGen/SILGenApply.cpp` | Retain arguments for class method calls | DELETE (no classes) |
| `lib/SILGen/SILGenDecl.cpp` | Emit `strong_retain`/`strong_release` for class stored properties | DELETE |
| `lib/SILGen/SILGenPattern.cpp` | ARC for pattern-matched class values | DELETE |
| `lib/SILGen/SILGenLValue.cpp` | Retain/release for class lvalue access | DELETE |
| `lib/SILGen/SILGenConvert.cpp` | ARC for bridging conversions | DELETE |

#### Stage: SIL Mandatory Passes

| File | ARC-Related Code | Action |
|---|---|---|
| `lib/SILOptimizer/Mandatory/DiagnoseLifetimeIssues.cpp` | Diagnoses ARC issues | MODIFY (ownership mode) |
| `lib/SILOptimizer/Mandatory/OwnershipModelEliminator.cpp` | Lowers OSSA to non-OSSA (inserts retains/releases) | DELETE (keep OSSA) |
| `lib/SILOptimizer/Mandatory/SemanticARCOpts.cpp` | Semantic ARC optimization | DELETE |

A critical point: `OwnershipModelEliminator.cpp` is the pass that converts OSSA
(ownership-aware SIL) to traditional SIL by inserting retain/release instructions. In
standard Swift, this runs before optimization. **TinySwift will NOT run this pass.** SIL
will remain in OSSA form throughout the entire pipeline, with ownership lowered directly
to stack-based cleanup in IRGen.

#### Stage: SIL Optimization

| File | ARC-Related Code | Action |
|---|---|---|
| `lib/SILOptimizer/ARC/*` (9 files) | Entire ARC optimization sub-pipeline | DELETE (~2,500 lines) |
| `lib/SILOptimizer/Transforms/ARCCodeMotion.cpp` | ARC code motion optimization | DELETE |
| `lib/SILOptimizer/Transforms/COWOpts.cpp` | Copy-on-write optimization | DELETE |
| `lib/SILOptimizer/Transforms/RetainSinking.cpp` | Retain sinking | DELETE |
| `lib/SILOptimizer/Transforms/ReleaseHoisting.cpp` | Release hoisting | DELETE |
| `lib/SILOptimizer/Transforms/ObjCBridgingOptimization.cpp` | ObjC bridging ARC | DELETE |
| `lib/SILOptimizer/Analysis/RCIdentityAnalysis.cpp` | Reference count identity tracking | DELETE |
| `lib/SILOptimizer/Analysis/EpilogueARCAnalysis.cpp` | Epilogue ARC analysis | DELETE |

#### Stage: IRGen (SIL -> LLVM IR)

| File | ARC-Related Code | Action |
|---|---|---|
| `lib/IRGen/IRGenModule.cpp` | `RefCountedStructTy`, ARC runtime function decls | DELETE types/decls |
| `lib/IRGen/GenHeap.cpp` | `HeapObject` layout, allocation/deallocation | DELETE |
| `lib/IRGen/GenRefCounting.cpp` | `swift_retain`/`swift_release` emission | DELETE (entire file) |
| `lib/IRGen/GenFunc.cpp` | Closure context reference counting | MODIFY (stack closures only) |
| `lib/IRGen/GenOpaque.cpp` | Value witness functions for ARC | MODIFY (remove ARC witnesses) |

### 7.2 Classes Through the Pipeline

Class declarations flow through the compiler differently from structs/enums:

#### Stage: Parse

| File | Class-Related Code | Action |
|---|---|---|
| `lib/Parse/ParseDecl.cpp` | `parseClassDecl()` | KEEP (parse for error messages) |
| `lib/Parse/ParsePattern.cpp` | Class patterns | KEEP (parse for error messages) |

#### Stage: Sema

| File | Class-Related Code | Action |
|---|---|---|
| `lib/Sema/TypeCheckDecl.cpp` | Class validation, inheritance checking | ADD rejection gate |
| `lib/Sema/TypeCheckDeclPrimary.cpp` | visitClassDecl() | ADD rejection gate |
| `lib/Sema/TypeCheckProtocol.cpp` | Class conformance, AnyObject | MODIFY |
| `lib/Sema/TypeCheckType.cpp` | Class type resolution | MODIFY (reject) |
| `lib/Sema/TypeCheckStorage.cpp` | Stored property validation (class vs struct) | MODIFY |
| `lib/Sema/TypeCheckAttr.cpp` | `@objc`, `@dynamic`, class attributes | DELETE checks |

#### Stage: SILGen

| File | Class-Related Code | Action |
|---|---|---|
| `lib/SILGen/SILGenApply.cpp` | `ClassMethod`, `SuperMethod`, `DynamicMethod` dispatch | DELETE paths |
| `lib/SILGen/SILGenConstructor.cpp` | Class constructor emission (two-phase init) | DELETE |
| `lib/SILGen/SILGenDestructor.cpp` | Class destructor emission (deinit chain) | MODIFY (deinit for ~Copyable only) |
| `lib/SILGen/SILGenType.cpp` | Class type metadata emission | DELETE |
| `lib/SILGen/SILGenExpr.cpp` | Class upcast/downcast expressions | DELETE |
| `lib/SILGen/SILGenDecl.cpp` | Class stored property initialization | DELETE |

#### Stage: SIL Optimizer

| File | Class-Related Code | Action |
|---|---|---|
| `lib/SILOptimizer/Transforms/Devirtualizer.cpp` | Class method devirtualization | DELETE |
| `lib/SILOptimizer/Transforms/SpeculativeDevirtualizer.cpp` | Speculative class devirt | DELETE |
| `lib/SILOptimizer/Utils/Devirtualize.cpp` | Devirtualization utilities | DELETE (class parts) |
| `lib/SILOptimizer/IPO/ClosureSpecializer.cpp` | Closure specialization (heap closures) | MODIFY |

#### Stage: IRGen

| File | Class-Related Code | Action |
|---|---|---|
| `lib/IRGen/GenMeta.cpp` | `ClassContextDescriptorBuilder`, vtable emission | DELETE (~500+ lines) |
| `lib/IRGen/GenClass.cpp` | Class instance layout, ivar offsets | DELETE (entire file) |
| `lib/IRGen/GenCast.cpp` | Dynamic class casts, isa checks | DELETE |
| `lib/IRGen/ClassLayout.cpp` | Class memory layout computation | DELETE (entire file) |
| `lib/IRGen/ClassMetadataVisitor.h` | Class metadata traversal | DELETE |

### 7.3 ObjC Interop Through the Pipeline

ObjC interop is pervasive but well-isolated in most stages:

#### Stage: Parse / Sema

| File | ObjC-Related Code | Action |
|---|---|---|
| `lib/Sema/TypeCheckAttr.cpp` | `@objc`, `@IBOutlet`, `@IBAction` checking | DELETE |
| `lib/Sema/TypeCheckObjC.cpp` | ObjC method/property validation | DELETE (entire file) |
| `lib/Sema/TypeCheckProtocol.cpp` | ObjC protocol conformance | DELETE paths |

#### Stage: SILGen

| File | ObjC-Related Code | Action |
|---|---|---|
| `lib/SILGen/SILGenBridging.cpp` | ObjC bridging conversions | DELETE (entire file) |
| `lib/SILGen/SILGenApply.cpp` | `DynamicMethod` (ObjC dispatch) | DELETE path |
| `lib/SILGen/SILGenObjC.cpp` | ObjC-specific SIL generation | DELETE (entire file) |

#### Stage: IRGen

| File | ObjC-Related Code | Action |
|---|---|---|
| `lib/IRGen/IRGenModule.cpp` | ObjC type definitions (ObjCClassStructTy, etc.) | DELETE |
| `lib/IRGen/GenObjC.cpp` | ObjC method dispatch, message send | DELETE (entire file) |
| `lib/IRGen/GenClass.cpp` | ObjC class metadata layout | DELETE (already deleted for classes) |

### 7.4 Runtime Metadata Through the Pipeline

Runtime metadata is generated primarily in IRGen, but metadata requirements are tracked
from Sema onward:

#### Stage: Sema

| File | Metadata-Related Code | Action |
|---|---|---|
| `lib/Sema/TypeCheckType.cpp` | Metatype value construction (`T.self`) | MODIFY (reject runtime metatypes) |
| `lib/Sema/TypeCheckGeneric.cpp` | Generic signature requirements | KEEP (compile-time) |
| `lib/Sema/TypeCheckProtocol.cpp` | Protocol witness requirements | KEEP (compile-time) |

#### Stage: SILGen

| File | Metadata-Related Code | Action |
|---|---|---|
| `lib/SILGen/SILGenType.cpp` | Type metadata accessor emission | DELETE |
| `lib/SILGen/SILGenExpr.cpp` | `metatype` instruction for `.self` | MODIFY (compile-time only) |
| `lib/SILGen/SILGenPoly.cpp` | Polymorphic function emission (metadata args) | MODIFY (monomorphize) |

#### Stage: SIL Optimizer

| File | Metadata-Related Code | Action |
|---|---|---|
| `lib/SILOptimizer/IPO/UsePrespecialized.cpp` | Pre-specialized generic functions | KEEP (aids monomorphization) |
| `lib/SILOptimizer/Transforms/GenericSpecializer.cpp` | Generic specialization | KEEP (critical for TinySwift) |
| `lib/SILOptimizer/Utils/Generics.cpp` | Generic specialization utilities | KEEP |

#### Stage: IRGen

| File | Metadata-Related Code | Action |
|---|---|---|
| `lib/IRGen/GenMeta.cpp` | All metadata emission | HEAVY MODIFY (see Section 4.4) |
| `lib/IRGen/GenReflection.cpp` | Reflection metadata records | DELETE (entire file) |
| `lib/IRGen/GenDecl.cpp` | Type metadata accessor functions | DELETE |
| `lib/IRGen/GenProto.cpp` | Protocol witness table emission | MODIFY (compile-time only) |
| `lib/IRGen/GenArchetype.cpp` | Archetype metadata handling | DELETE (monomorphized) |
| `lib/IRGen/MetadataRequest.cpp` | Runtime metadata request system | DELETE (entire file) |

### 7.5 Pipeline Summary Table

```
                  ARC     Classes   ObjC    Metadata   Total Files
                  Impact  Impact    Impact  Impact     Affected
  Parse           0       0         0       0          0
  Sema            0       3-5       2-3     1-2        6-10
  SILGen          5-7     5-6       2-3     2-3        14-19
  SIL Optimizer   12-15   3-4       1       2-3        18-23
  IRGen           3-5     4-5       2-3     5-7        14-20
  ---------------------------------------------------------------
  Total           20-27   15-20     7-9     10-15      52-72 files
```

Note: Many files are affected by multiple features (e.g., `GenMeta.cpp` touches classes,
metadata, and ObjC). The unique file count is lower than the sum of columns.

### 7.6 Pipeline Modification Order

The correct order for modifying the pipeline is **back-to-front** (IRGen first, then SIL,
then SILGen, then Sema). This ordering ensures that:

1. **IRGen modifications** can be tested immediately with hand-written SIL, without waiting
   for SILGen changes.
2. **SIL pass deletions** are safe because IRGen no longer expects ARC/class instructions.
3. **SILGen modifications** are safe because downstream passes no longer process the
   deleted instruction kinds.
4. **Sema rejections** are the final safeguard, ensuring that invalid code never reaches
   the modified pipeline.

```
Recommended order:

  Week 1-2:  IRGen -- delete ObjC types, ARC runtime funcs, class metadata
  Week 3-4:  SILOptimizer -- delete ARC passes, class devirt
  Week 5-6:  SIL Mandatory -- delete OwnershipModelEliminator, SemanticARCOpts
  Week 7-8:  SILGen -- delete class dispatch, ARC emission
  Week 9-10: Sema -- add class rejection, existential rejection
```

---

## 8. Key Findings & Recommendations

### 8.1 Critical Finding: Embedded Swift Is the Right Starting Point

The single most important finding of this audit is that **Embedded Swift already
implements 60-70% of the infrastructure TinySwift needs**. The `Feature::Embedded` gates
in the compiler are well-placed and well-tested. TinySwift should be implemented as a
superset of Embedded Swift restrictions, not as an independent fork.

Specifically, Embedded Swift already eliminates:
- Runtime reflection metadata
- Existential types (protocol-typed values)
- Dynamic downcasting (`is`/`as?`/`as!`)
- Metatype values (`.self` runtime representation)
- ObjC interop
- ABI stability requirements
- Separate generic compilation (mandates monomorphization)

TinySwift adds to this list:
- Classes (rejected entirely, not just restricted)
- ARC (eliminated, not just lightweight)
- Escaping closures (rejected, not just heap-allocated)
- Runtime witness tables (eliminated via full monomorphization)

### 8.2 Critical Finding: OSSA Makes ARC Removal Tractable

The move to Ownership SSA (OSSA) in the SIL pipeline means that ARC is already being
treated as an optional lowering step. The `OwnershipModelEliminator` pass converts OSSA
to traditional SIL by inserting retain/release pairs. TinySwift simply **never runs this
pass**, keeping SIL in OSSA form and lowering ownership directly to stack-based cleanup
in IRGen. This is architecturally clean and requires no heroic modifications.

The `if (F->hasOwnership()) return;` guards found in ARC optimization passes confirm that
the Swift compiler team has already anticipated a world where ARC is bypassed for
ownership-managed code. TinySwift makes this the permanent and only mode.

### 8.3 Critical Finding: Move-Only Infrastructure Is Production-Ready

The `~Copyable` support in Swift 5.9+ provides a production-tested foundation for
TinySwift's ownership model. The `MoveOnlyChecker`, OSSA framework, and
begin_borrow/end_borrow instructions are exactly what TinySwift needs. The primary work
is extending this checker to run on all types (not just `~Copyable`) and adding
region-based borrow analysis for returned references.

### 8.4 Critical Finding: The Deletion Surface Is Well-Defined

The 16 directories marked for deletion have clean dependency boundaries. The dependency
analysis in Section 3.3 shows that all reverse dependencies can be resolved by removing
the corresponding actions from `FrontendTool` and `Driver`. No circular dependencies
exist between DELETE and KEEP directories.

### 8.5 Risk Assessment

| Risk | Severity | Mitigation |
|---|---|---|
| ClangImporter removal breaks C interop | HIGH | Build minimal C FFI early; test on real embedded headers |
| ARC removal creates memory unsafety | HIGH | Enforce ownership checking on all types before removing ARC |
| Monomorphization code-size explosion | MEDIUM | Implement aggressive dead-code elimination; test with real embedded code |
| Debug info degradation | MEDIUM | Keep minimal type descriptors for DWARF; test with GDB/LLDB |
| Upstream divergence | HIGH | Minimize modifications to KEEP directories; track upstream releases |
| Borrow checker UX | MEDIUM | Invest heavily in error messages; study Rust's diagnostic quality |
| Standard library bootstrap | MEDIUM | Start with integer/bool/optional only; grow incrementally |
| OSSA-to-IRGen lowering gaps | LOW | OSSA is already lowered to IRGen in existing pipeline; just skip the ARC step |

### 8.6 Quantitative Summary

| Metric | Value |
|---|---|
| Total lib/ directories | 42 |
| Directories to DELETE | 16 (38%) |
| Directories to MODIFY | 14 (33%) |
| Directories to KEEP | 12 (29%) |
| Estimated lines deleted | ~260K |
| Estimated lines added | ~10K |
| Estimated final codebase | ~450-550K lines |
| ARC-specific code to delete | ~4,700 lines (SILOptimizer alone) |
| IRGen files to delete entirely | ~5 (GenClass, GenRefCounting, GenReflection, MetadataRequest, GenObjC) |
| Sema files to delete entirely | ~1 (TypeCheckObjC) |
| SILGen files to delete entirely | ~2 (SILGenBridging, SILGenObjC) |
| New code: ownership checker enhancements | ~1,800 lines |
| New code: minimal C FFI | ~2,000 lines |
| New code: TinySwift feature gates | ~500 lines |

### 8.7 Recommended Implementation Phases

Based on this audit, the recommended implementation phases are:

#### Phase 1: Foundation (Weeks 1-4)

1. Fork the Swift compiler repository.
2. Add `Feature::TinySwift` flag that implies `Feature::Embedded`.
3. Delete the 16 lib/ directories classified as DELETE.
4. Build and verify the compiler still compiles (with TinySwift dirs stubbed out).
5. Set up CI with ARM Cortex-M and RISC-V target triples.

**Exit criterion:** Compiler builds successfully with deleted directories.

#### Phase 2: Class Rejection & ARC Stripping (Weeks 5-8)

1. Add `ClassDecl` rejection in Sema (single diagnostic check).
2. Delete ARC optimization pipeline (~4,700 lines from SILOptimizer).
3. Delete `OwnershipModelEliminator` pass (keep OSSA through pipeline).
4. Delete ARC-related SIL instructions from the instruction set.
5. Strip ARC runtime function declarations from IRGenModule.

**Exit criterion:** Compiler rejects `class` and produces binaries with zero ARC calls.

#### Phase 3: Ownership Hardening (Weeks 9-14)

1. Extend `MoveOnlyChecker` to run on all types.
2. Add region-based borrow checking for returned references.
3. Add escape analysis for closures (reject escaping closures).
4. Implement deterministic destruction ordering (LIFO).
5. Implement comprehensive ownership-violation diagnostics.

**Exit criterion:** All memory safety is enforced at compile time with clear diagnostics.

#### Phase 4: Metadata & IRGen Cleanup (Weeks 15-18)

1. Strip class metadata from GenMeta.cpp (~500+ lines).
2. Delete GenReflection.cpp, MetadataRequest.cpp, GenArchetype.cpp.
3. Simplify protocol witness handling (compile-time only).
4. Build minimal C FFI replacement for ClangImporter.
5. Test binary sizes on real embedded firmware.

**Exit criterion:** Binaries contain zero runtime metadata; C functions callable via FFI.

#### Phase 5: Validation & Polish (Weeks 19-24)

1. Build TinySwift standard library (minimal: integers, optionals, result type).
2. Port a real embedded application (e.g., LED blink, UART driver, sensor reading).
3. Measure binary sizes against equivalent C and Rust programs.
4. Optimize error messages and diagnostics.
5. Write user-facing documentation.

**Exit criterion:** Real firmware running on hardware with competitive binary sizes.

### 8.8 Open Questions

The following questions require further research in subsequent tasks:

1. **Closure representation:** With no heap allocation, how are closures with captures
   represented? Stack-allocated closure contexts with borrowing semantics? This affects
   SILGen and IRGen significantly.

2. **Generic specialization completeness:** Can all generic code be monomorphized in
   practice, or do some patterns require runtime generics? What happens with recursive
   generic types?

3. **Error handling:** If `throw`/`catch` is removed in favor of `Result<T, E>`, how does
   this interact with existing Swift code that uses `throws` in function signatures?

4. **Standard library:** What is the minimal subset of the Swift standard library that
   TinySwift needs? `Int`, `Bool`, `Optional`, `Result`, `UnsafePointer`, and what else?

5. **C interop details:** What is the exact design of the minimal C FFI? Direct header
   parsing? A declaration file format? Or `@_silgen_name` annotations only?

6. **Debug info:** With metadata eliminated, can DWARF debug info still provide useful
   type information in GDB/LLDB? What about Swift-specific LLDB formatters?

7. **Async/await:** Is `async`/`await` in scope for TinySwift? Embedded Swift has
   experimental support. This would require a cooperative scheduler.

8. **Upstream tracking:** How do we track upstream Swift changes? Cherry-pick? Rebase?
   What is the long-term maintenance strategy?

---

## Appendix A: File Path Reference

All file paths referenced in this document are relative to the Swift compiler source root
(`github.com/swiftlang/swift`). Key paths:

```
include/swift/AST/Decl.h                                -- AST declaration hierarchy
include/swift/AST/Types.h                                -- AST type hierarchy
include/swift/SIL/SILInstruction.h                       -- SIL instruction definitions
lib/ClangImporter/ClangImporter.cpp                      -- ObjC/C import bridge
lib/SILGen/SILGenApply.cpp                               -- Function call SIL generation
lib/SILOptimizer/ARC/ARCSequenceOpts.cpp                 -- ARC retain/release optimization
lib/IRGen/GenMeta.cpp                                    -- Type metadata generation
lib/IRGen/IRGenModule.cpp                                -- IRGen central coordinator
lib/IRGen/GenClass.cpp                                   -- Class instance IR generation
lib/IRGen/GenRefCounting.cpp                             -- ARC IR generation
lib/IRGen/GenReflection.cpp                              -- Reflection metadata generation
lib/IRGen/GenObjC.cpp                                    -- ObjC interop IR generation
lib/IRGen/MetadataRequest.cpp                            -- Runtime metadata request system
lib/IRGen/RuntimeFunctions.def                           -- Runtime function declarations
lib/SILOptimizer/Mandatory/MoveOnlyChecker.cpp           -- ~Copyable ownership validation
lib/SILOptimizer/Mandatory/OwnershipModelEliminator.cpp  -- OSSA -> ARC lowering
lib/SIL/IR/SILInstruction.cpp                            -- SIL instruction implementations
lib/Sema/TypeCheckDecl.cpp                               -- Declaration type checking
lib/Sema/TypeCheckObjC.cpp                               -- ObjC-specific type checking
lib/Frontend/CompilerInvocation.cpp                      -- Compiler flag parsing
```

## Appendix B: Glossary

| Term | Definition |
|---|---|
| **ARC** | Automatic Reference Counting -- Swift's default memory management for classes |
| **OSSA** | Ownership SSA -- SIL representation with explicit ownership annotations |
| **SIL** | Swift Intermediate Language -- SSA-form IR between AST and LLVM IR |
| **IRGen** | IR Generation -- lowering SIL to LLVM IR |
| **Monomorphization** | Replacing generic code with type-specialized copies |
| **Witness table** | Data structure mapping protocol requirements to implementations |
| **Existential** | Runtime-typed protocol container (heap-allocated box + witness table pointer) |
| **~Copyable** | Protocol suppression marking a type as move-only (non-copyable) |
| **Metatype** | Runtime representation of a type (accessible via `T.self`) |
| **VTable** | Virtual method dispatch table for class types |
| **ClangImporter** | Compiler subsystem that imports C/ObjC/C++ declarations into Swift |
| **Embedded Swift** | Official (experimental) Swift compilation mode for embedded targets |
| **TinySwift** | This project: a stripped-down Swift fork for embedded with Rust-style ownership |
| **Baremetal** | Running without an operating system; directly on hardware |
| **FFI** | Foreign Function Interface -- mechanism for calling C functions from Swift |
| **LLVM** | Low-Level Virtual Machine -- compiler backend framework used by Swift |
| **DWARF** | Debug information format used on Unix-like systems |
| **SSA** | Static Single Assignment -- IR property where each variable is assigned exactly once |

## Appendix C: References

1. **Swift Compiler Source:** https://github.com/swiftlang/swift
2. **Embedded Swift Vision:** https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md
3. **Ownership Manifesto:** https://github.com/swiftlang/swift/blob/main/docs/OwnershipManifesto.md
4. **~Copyable Types (SE-0390):** https://github.com/swiftlang/swift-evolution/blob/main/proposals/0390-noncopyable-structs-and-enums.md
5. **Consuming/Borrowing Parameters (SE-0377):** https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md
6. **Swift SIL Documentation:** https://github.com/swiftlang/swift/blob/main/docs/SIL.rst
7. **Swift IRGen Documentation:** https://github.com/swiftlang/swift/blob/main/docs/IRGen.rst
8. **RuntimeFunctions.def:** https://github.com/swiftlang/swift/blob/main/lib/IRGen/RuntimeFunctions.def
9. **Embedded Swift Examples:** https://github.com/apple/swift-embedded-examples
10. **Move-Only Types Design:** https://github.com/swiftlang/swift/blob/main/docs/OwnershipManifesto.md#move-only-types

---

*End of TinySwift Research Task 1: Swift Compiler Comprehensive Audit*
