# TinySwift: Master Technical Design Report

**Document ID**: TS-RES-00
**Version**: 1.0
**Date**: 2026-03-09
**Status**: Final Synthesis
**Classification**: Technical Design Document -- Self-Contained
**Audience**: Technical review board, engineering leads, potential contributors
**Synthesized From**: TS-RES-01 through TS-RES-09, Builtins.swift, Runtime.c

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Project Vision & Goals](#2-project-vision--goals)
3. [Technical Architecture Overview](#3-technical-architecture-overview)
4. [Language Design Summary](#4-language-design-summary)
5. [Ownership Model](#5-ownership-model)
6. [Compiler Modifications Summary](#6-compiler-modifications-summary)
7. [Standard Library & Runtime](#7-standard-library--runtime)
8. [Build System & Toolchain](#8-build-system--toolchain)
9. [Competitive Positioning](#9-competitive-positioning)
10. [Risk Summary](#10-risk-summary)
11. [Implementation Roadmap](#11-implementation-roadmap)
12. [Conclusion](#12-conclusion)
- [Appendix A: Document Index](#appendix-a-document-index)
- [Appendix B: Key File Paths](#appendix-b-key-file-paths)
- [Appendix C: Glossary](#appendix-c-glossary)

---

## 1. Executive Summary

### 1.1 What TinySwift Is

TinySwift is a fork of the Swift compiler (`swiftlang/swift`, pinned to the
`swift-6.1-RELEASE` tag) that produces a radically stripped-down compiler
targeting embedded and bare-metal platforms. It enforces four invariants that
distinguish it from both standard Swift and Apple's Embedded Swift:

1. **Value types only.** Structs and enums are the sole nominal types. Classes,
   actors, and reference types are rejected at compile time.
2. **Rust-style ownership.** Automatic Reference Counting (ARC) is replaced by a
   static ownership model: move-by-default for non-trivial types, explicit
   borrowing, consuming, and inout annotations, all enforced at compile time with
   zero runtime cost.
3. **No runtime infrastructure.** No Objective-C interoperability, no runtime
   type metadata, no reflection, no dynamic dispatch. The entire Swift runtime
   library (~10 MB in full Swift, ~50 KB in Embedded Swift) is replaced by a
   ~300-line C file providing `memcpy`, `memset`, a trap handler, and optional
   allocator stubs.
4. **Embedded-first targeting.** ARM64, RISC-V (32/64-bit), x86_64 (for host
   testing), and WebAssembly are the supported compilation targets, all producing
   freestanding binaries with no OS dependency.

### 1.2 Why TinySwift Exists

The embedded systems market demands programming languages that offer both safety
and predictability. C provides predictability but no safety. Rust provides both
but requires learning an entirely new language with complex lifetime annotations.
Embedded Swift provides Swift's familiar syntax but retains ARC and a minimal
runtime, introducing hidden costs and non-deterministic resource management.

TinySwift occupies the intersection of three properties that no existing project
combines: (a) Swift-compatible syntax familiar to millions of developers, (b)
Rust-style affine ownership with compile-time enforcement and no ARC, and (c)
zero-runtime targeting of embedded platforms. Its value proposition is
straightforward: the safety of Rust's ownership model, expressed in the syntax
Swift developers already know, compiled to bare-metal binaries with no runtime.

### 1.3 Key Design Decisions

| Decision | Rationale | Source |
|----------|-----------|--------|
| Value types only (no classes) | Eliminates heap allocation, ARC, vtables, and class metadata. All data lives on the stack or is explicitly allocated. | TS-RES-01, TS-RES-05 |
| Rust-style ownership (move-by-default) | Provides compile-time memory safety without runtime reference counting. Leverages Swift's existing OSSA infrastructure. | TS-RES-03 |
| No ARC | Removes retain/release traffic, atomic operations, and refcount storage. Deterministic destruction replaces non-deterministic deallocation. | TS-RES-03 |
| No runtime metadata | Eliminates type context descriptors, witness tables, reflection metadata, and protocol conformance records. Saves code size critical for 32 KB flash targets. | TS-RES-04 |
| Full monomorphization | All generic code is specialized at compile time. No witness tables or type metadata at runtime. Follows Embedded Swift's proven approach. | TS-RES-04 |
| Typed throws only | Bare `throws` requires the existential `Error` protocol. `throws(ConcreteType)` eliminates existential boxing. | TS-RES-05 |
| Protocols as constraints only | Protocols exist at compile time for type checking and generic constraints. No existential containers (`any P`). | TS-RES-04, TS-RES-05 |
| Minimal C runtime | A ~300-line C file replaces the entire Swift runtime. Only `memcpy`, `memset`, `trap`, and optional allocator stubs. | TS-RES-04 |
| `#ifdef TINYSWIFT` guards preferred | Minimizes upstream divergence, making future cherry-picks from upstream Swift feasible. | TS-RES-02, TS-RES-07 |
| Four target architectures | ARM64 (primary), RISC-V, x86_64 (host), WebAssembly cover the breadth of the embedded/edge market. | TS-RES-07 |

### 1.4 Quantitative Summary

| Metric | Value | Source |
|--------|-------|--------|
| Lines of code deleted | ~515,000 | TS-RES-02 |
| Lines of code modified | ~80,000 (net change) | TS-RES-02 |
| Lines of new code | ~5,000-8,000 | TS-RES-09 |
| `lib/` directories deleted | 21 | TS-RES-02 |
| `lib/` directories modified | 12 | TS-RES-02 |
| `lib/` directories kept | 8 | TS-RES-02 |
| SIL instructions removed | ~30 (ARC + class-specific) | TS-RES-03 |
| SIL instructions kept/repurposed | ~50+ (ownership + memory + control) | TS-RES-03 |
| IRGen metadata code removed | ~25,000 lines | TS-RES-04 |
| Standard library replacement | ~1,200 lines (Builtins.swift) | TS-RES-04 |
| Runtime replacement | ~298 lines (Runtime.c) | TS-RES-04 |
| Total estimated effort | 100-150 person-weeks | TS-RES-09 |
| Total estimated duration | 40 weeks (10 months) | TS-RES-09 |
| Team size assumption | 3-5 engineers | TS-RES-09 |
| Critical path length | 32 weeks | TS-RES-09 |
| Number of identified risks | 14 (3 Critical, 5 High, 5 Medium, 1 Low) | TS-RES-08 |

### 1.5 Timeline Overview

| Phase | Duration | Focus |
|-------|----------|-------|
| Phase 0: Fork & Foundation | Weeks 1-4 | Fork setup, directory deletion, CI/CD pipeline |
| Phase 1: Language Subsetting | Weeks 5-10 | Parser/Sema restrictions, diagnostic messages |
| Phase 2: ARC Removal & Ownership | Weeks 11-20 | SIL pipeline modifications, ownership checker extension |
| Phase 3: Metadata & Runtime Stripping | Weeks 21-26 | IRGen modifications, builtins bootstrap, Runtime.c |
| Phase 4: Embedded Target Bringup | Weeks 27-32 | ARM64 primary target, RISC-V/Wasm secondary targets |
| Phase 5: Polish & Release | Weeks 33-40 | Testing, documentation, developer preview, v0.1 release |

---

## 2. Project Vision & Goals

### 2.1 Vision Statement

TinySwift aims to be the language of choice for embedded systems developers who
want memory safety without sacrificing predictability, expressed in a syntax they
already know. It brings Rust's proven ownership model to Swift's accessible
syntax, targeting the millions of Swift developers who want to program embedded
hardware and the embedded engineers who want better safety than C without the
complexity of Rust's lifetime annotations.

### 2.2 Target Audience

**Primary: Swift/iOS Developers Moving to Embedded.** The estimated 4-5 million
Swift developers (as of 2025) who want to program embedded systems but find C
too low-level and Rust too different. Use cases include iOS engineers building
companion firmware, Swift developers building IoT prototypes, and educators
teaching embedded systems to students who already know Swift.

**Secondary: Embedded Engineers Seeking Better Safety.** Developers currently
using C who want memory safety without the complexity of Rust's borrow checker.
TinySwift offers a simpler ownership model (no lifetime annotations), better type
safety (optionals, enums, generics), and comparable binary size and performance.

**Tertiary: WebAssembly Developers.** Developers building WebAssembly modules who
want a high-level language with zero runtime overhead. TinySwift's WebAssembly
target produces minimal `.wasm` files without a garbage collector or runtime.

### 2.3 Goals

1. **Compile meaningful embedded programs.** A UART "Hello World" on ARM64
   bare-metal (QEMU virt machine) must work in v0.1.
2. **Zero hidden costs.** No implicit heap allocation, no hidden reference
   counting, no runtime metadata. Every allocation and copy is visible in the
   source code.
3. **Deterministic resource management.** Struct `deinit` runs at precisely
   defined points (scope exit / last use). No non-deterministic deallocation.
4. **Competitive binary size.** Trivial programs under 4 KB. Typical embedded
   applications in the 1-50 KB range. Comparable to Zig and bare-metal Rust.
5. **Clear error messages.** When the compiler rejects unsupported constructs
   (classes, existentials, async, etc.), it names the construct, says "in
   TinySwift," suggests an alternative, and references the restriction category.
6. **Cross-compilation simplicity.** A single flag (`--target`) switches between
   ARM64, RISC-V, and WebAssembly. No complex toolchain configuration required.

### 2.4 Non-Goals

TinySwift is explicitly NOT:

- **A general-purpose Swift.** It does not and will never compile arbitrary Swift
  programs. Approximately 40% of Swift's syntactic surface is removed.
- **Backward compatible with standard Swift libraries.** Foundation, UIKit,
  SwiftUI, and the standard library (`Array`, `String`, `Dictionary`) are not
  available in v0.1.
- **An IDE-focused development environment.** No code completion, no
  refactoring, no SourceKit integration in v0.1.
- **A research language.** Unlike Hylo (formerly Val), TinySwift is built on
  production compiler infrastructure and targets production embedded use cases.
- **A replacement for full Swift.** It is a specialized tool for a specific
  domain (embedded/bare-metal) where full Swift is too heavy.

### 2.5 Success Criteria

| Criterion | Metric | Target |
|-----------|--------|--------|
| Compilation | UART demo on ARM64 QEMU | Pass |
| Binary size | Empty program (infinite loop) | < 1 KB |
| Binary size | Trivial arithmetic program | < 2 KB |
| Binary size | Structs + enums + generics | < 4 KB |
| No runtime symbols | `nm` output of any object file | Zero `swift_retain`, `swift_release`, `swift_allocObject` |
| Rejection diagnostics | Class declaration | Clear "not supported" error with struct suggestion |
| Rejection diagnostics | `any Protocol` usage | Error with generic constraint fix-it |
| Ownership enforcement | Use-after-move | Compile error at the use site |
| Ownership enforcement | Implicit copy of non-trivial type | Compile error with `.copy()` suggestion |
| Cross-compilation | ARM64, RISC-V, Wasm | Object files produced for all three |
| Build time | Clean debug build (8-core) | < 30 minutes |

---

## 3. Technical Architecture Overview

### 3.1 Swift Compiler Pipeline

The standard Swift compiler processes source code through a multi-stage pipeline.
TinySwift modifies specific stages while leveraging the overall architecture.
For deeper analysis of each stage, see TS-RES-01 (Compiler Audit).

```
Source Code (.swift)
       |
       v
  +----------+     TinySwift: Reject class, actor, macro declarations.
  |  Parser   |     Remove async, indirect enum, ObjC attributes.
  | lib/Parse |     Add `tinyswift` compilation condition.
  +----------+
       |
       v
  +----------+     TinySwift: Reject existential types, dynamic casts,
  |   Sema    |     untyped throws, weak/unowned. Enforce typed throws.
  | lib/Sema  |     Protocols as constraints only. Heavy modification
  +----------+     (~15,000-20,000 LOC changed).
       |
       v
  +----------+     TinySwift: No virtual dispatch emission. No ObjC
  |  SILGen   |     bridging. All non-trivial types get
  |lib/SILGen |     mark_unresolved_non_copyable_value. Move-by-default.
  +----------+
       |
       v
  +-----------+    TinySwift: DELETE lib/SILOptimizer/ARC/ entirely
  |SIL Passes |    (~8,000 lines). Keep OSSA form permanently (no
  |lib/SILOpt |    OwnershipModelEliminator). Extend MoveOnlyChecker
  +-----------+    to all non-trivial types. Mandatory monomorphization.
       |
       v
  +----------+     TinySwift: No metadata emission (GenMeta, GenReflection,
  |  IRGen    |     GenProto witness tables removed). No ARC lowering.
  |lib/IRGen  |     No class/ObjC/heap code generation. ~25,000 lines removed.
  +----------+
       |
       v
  +----------+
  |   LLVM    |     Standard LLVM backend. AArch64, RISC-V, X86,
  | Backend   |     WebAssembly targets. No TinySwift modifications.
  +----------+
       |
       v
  Bare-Metal Binary (.elf, .wasm, .o)
```

### 3.2 Key Subsystem Changes

**Parser (`lib/Parse/`).** The parser is modified to reject class and actor
declarations, the `indirect` keyword on enums, `async`/`await` syntax, and the
`macro` declaration keyword. The `class` keyword as a declaration modifier is
replaced with `static`. The `any` keyword in type position always produces an
error. The parser recognizes these constructs and emits targeted diagnostics
rather than generic "unexpected token" errors. The `tinyswift` compilation
condition is added for `#if tinyswift` blocks. Approximately 500-1,000 lines of
modification. (See TS-RES-05, Sections 3 and 10.)

**Semantic Analysis (`lib/Sema/`).** This is the single most heavily modified
subsystem. The constraint solver (`ConstraintSystem.cpp`, `CSSolver.cpp`,
`CSSimplify.cpp`, `CSApply.cpp`) must have class-specific type inference rules
made unreachable without breaking value-type inference. Existential type
construction is rejected. Protocol-typed variables are rejected; protocols are
permitted only as generic constraints. Bare `throws` is rejected in favor of
`throws(ConcreteType)`. `@objc`, `@IBAction`, `@IBOutlet`, `weak`, and `unowned`
modifiers are rejected with diagnostics. Estimated: ~15,000-20,000 lines of
modification across ~60+ files. (See TS-RES-02, Section 3.3.3.)

**SIL Generation (`lib/SILGen/`).** Virtual dispatch emission (class methods,
super methods, ObjC dispatch) is removed. The `Callee` class in
`SILGenApply.cpp` has ClassMethod, SuperMethod, and DynamicMethod kinds removed.
ObjC bridging code in `SILGenBridging.cpp` and `SILGenForeignError.cpp` is
deleted. All non-trivial types receive `mark_unresolved_non_copyable_value`
markers, extending move-only checking from opt-in to universal. Estimated:
3,000-5,000 lines changed across 15-20 files. (See TS-RES-03, Section 2.1.)

**SIL Optimizer (`lib/SILOptimizer/`).** The entire `lib/SILOptimizer/ARC/`
directory is deleted (~8,000 lines). `OwnershipModelEliminator` is removed or
bypassed -- TinySwift keeps OSSA form permanently through to IRGen. The
`MoveOnlyChecker`, `MoveOnlyAddressChecker`, and `MoveOnlyObjectChecker` are
extended from checking only explicitly `~Copyable` types to checking all
non-trivial types. `SemanticARCOpts` is kept but repurposed as the primary
ownership canonicalization pass. The `GenericSpecializer` pass becomes mandatory
for all generic code. Estimated: ~10,000 lines deleted, ~4,000 lines modified.
(See TS-RES-03, Sections 2.3-2.4.)

**IR Generation (`lib/IRGen/`).** All metadata emission is removed: `GenMeta.cpp`
(~6,000 lines), `GenReflection.cpp` (~2,200 lines, removed entirely),
`GenExistential.cpp` (~1,800 lines, removed entirely), and metadata-related
functions in `GenDecl.cpp`, `GenProto.cpp`, and `MetadataLayout.cpp`. ARC
lowering in `IRGenSIL.cpp` (`visitStrongRetainInst`, `visitStrongReleaseInst`,
`visitAllocRefInst`, `visitDeallocRefInst`, etc.) is removed. `GenHeap.cpp`
(heap object generation) is deleted. `RuntimeFunctions.def` has ARC and
class-related entries removed. Total estimated removal: ~25,000 lines. (See
TS-RES-04, Section 2.)

**Runtime.** The entire Swift runtime (`stdlib/public/runtime/`, ~15,000+ lines)
is deleted and replaced with `Runtime.c` (~298 lines). This provides only
`_tinyswift_trap`, `_tinyswift_memcpy`, `_tinyswift_memset`, allocator stubs
(trap by default), stack canary support, and a `swift_deletedMethodError` linker
safety net. (See TS-RES-04, Section 6.)

### 3.3 What Remains Unchanged

The following subsystems require no or trivial modifications:

| Directory | Function | Why Unchanged |
|-----------|----------|---------------|
| `lib/Basic/` | Source buffers, diagnostics infrastructure, utilities | General-purpose utility code |
| `lib/Demangling/` | Name demangling | No class/ARC-specific code |
| `lib/SIL/` | SIL data structures | Used by all SIL consumers |
| `lib/SwiftDemangle/` | Demangling library | Standalone utility |
| `lib/LLVMPasses/` | Custom LLVM passes | May need ARC pass removal |
| `lib/Threading/` | Threading abstractions | Utility code |
| `lib/DependencyScan/` | Module dependency scanning | General infrastructure |
| `lib/Option/` | Command-line option definitions | Configuration only |

---

## 4. Language Design Summary

For the complete formal grammar specification, see TS-RES-05 (Grammar Subset
Specification). This section provides a high-level overview of what TinySwift
keeps, removes, and modifies from the Swift language.

### 4.1 What TinySwift Keeps

TinySwift retains approximately 60% of Swift's syntactic surface, covering the
vast majority of value-type, generic, and systems-programming patterns:

**Type declarations:** Structs (including generic structs), enums (with
associated values and raw values), protocols (as generic constraints),
extensions, typealias declarations, subscript declarations, operator and
precedence-group declarations.

**Functions:** Free functions, methods on structs and enums (including
`mutating`), static methods, generic functions with `where` clauses, parameter
conventions (`borrowing`, `consuming`, `inout`), typed throws (`throws(E)`).

**Control flow:** All loop forms (`for-in`, `while`, `repeat-while`), all branch
forms (`if`/`else`, `guard`, `switch` with exhaustive pattern matching), `defer`
statements, labeled statements, compiler control (`#if`/`#else`/`#endif`).

**Expressions:** All literal forms (integers, floats, booleans, nil, arrays,
dictionaries), prefix/infix/postfix operators, ternary conditional, closures
(non-escaping by default), optional chaining, forced unwrapping, key paths
(compile-time only), `self` expressions.

**Types:** Named types, tuples, function types (no async), arrays, dictionaries,
optionals, opaque types (`some`), `Self` type.

**Attributes:** `@available`, `@discardableResult`, `@frozen`, `@inlinable`,
`@main`, `@propertyWrapper`, `@resultBuilder`, `@testable`,
`@usableFromInline`, `@escaping`, `@autoclosure`, `@convention(c)`,
`@convention(swift)`.

**TinySwift-specific attributes:** `@noCopy` (marks struct as non-copyable),
`@moveOnly` (alias for `@noCopy`), `@packed` (packed memory layout), `@aligned(N)`
(alignment), `@extern` (C FFI).

### 4.2 What TinySwift Removes

The following constructs are rejected with targeted diagnostics:

| Removed Construct | Diagnostic | Reason |
|-------------------|-----------|--------|
| `class` declarations | "classes are not supported in TinySwift; use 'struct'" | No heap-allocated reference types |
| `actor` declarations | "actors are not supported in TinySwift" | No concurrency runtime |
| `any Protocol` | "existential types are not supported; use generic constraints" | No existential containers |
| Protocol-typed variables | "use 'some Protocol' or generic constraint" | Requires existential |
| `async`/`await` | "concurrency is not supported in TinySwift v0.1" | No concurrency runtime |
| `indirect enum` | "use explicit Box\<T\> for recursive types" | Requires heap allocation |
| `weak`/`unowned` | "weak/unowned references are not supported" | Requires ARC |
| `@objc`, `#selector` | "Objective-C interop is not supported" | No ObjC runtime |
| `as?`, `as!` | "dynamic casting is not supported" | Requires runtime metadata |
| Bare `throws` | "use 'throws(ConcreteErrorType)'" | Requires existential Error |
| `try?`, `try!` | "use plain 'try' with typed throws" | Tied to existential error |
| `rethrows` | "use typed throws propagation" | Requires existential reasoning |
| `super` expressions | "super requires class inheritance" | No inheritance |
| `open` access level | "open requires class inheritance" | No subclassing |
| `override`, `required`, `convenience` | "class-only modifier" | No classes |
| `Mirror` / reflection | "reflection is not supported" | No runtime metadata |
| Macros | "macros are not supported in v0.1" | Deferred to v0.3+ |
| Implicitly unwrapped optionals (`T!`) | "use Optional\<T\> with explicit unwrapping" | Legacy ObjC pattern |
| `Any`, `AnyObject` | "existential types are not available" | Universal existentials |
| Metatype expressions (`.Type`, `.Protocol`) | "require runtime type metadata" | No metadata |

### 4.3 Ownership Annotations in the Grammar

TinySwift retains and enforces Swift's ownership keywords:

- **`consuming`**: Transfers ownership from caller to callee. The caller's
  binding becomes invalid after the call.
- **`borrowing`**: Provides read-only access without ownership transfer.
  The callee cannot store, return, or move the parameter.
- **`inout`**: Provides exclusive mutable access. Caller retains ownership.
  Callee can mutate but not consume the value.

Closure capture specifiers are changed: `weak` and `unowned` (ARC concepts) are
replaced with `consuming` and `borrowing`. Closures are non-escaping by default;
`@escaping` requires explicit annotation and restricts captures.

### 4.4 Key Grammar Examples

**Valid: Protocol as generic constraint with monomorphization.**

```swift
protocol Measurable {
    var length: Int { get }
}

struct Segment: Measurable {
    var start: Int
    var end: Int
    var length: Int { end - start }
}

func longest<T: Measurable, U: Measurable>(_ a: T, _ b: U) -> Int {
    return a.length > b.length ? a.length : b.length
}

let result = longest(Segment(start: 0, end: 10), Segment(start: 5, end: 8))
// Compiled via monomorphization: longest is specialized for (Segment, Segment).
// No witness tables, no existential containers.
```

**Valid: Consuming parameter with move semantics.**

```swift
struct UniqueHandle {
    var descriptor: Int32

    consuming func close() {
        // descriptor is consumed; cleanup happens here
        _ = descriptor
    }
}

func example() {
    var handle = UniqueHandle(descriptor: 42)
    handle.close()  // 'handle' consumed
    // handle.close()  // ERROR: use after consume
}
```

**Valid: Typed throws with exhaustive error handling.**

```swift
enum SensorError {
    case disconnected
    case outOfRange(value: Int)
}

struct Sensor {
    func read() throws(SensorError) -> Int {
        // ... hardware access
        return 42
    }
}

func sample() {
    let sensor = Sensor()
    do {
        let value = try sensor.read()
        _ = value
    } catch .disconnected {
        // handle disconnection
    } catch .outOfRange(let value) {
        _ = value
    }
}
```

**Invalid: Class declaration.**

```swift
class Animal {  // ERROR: classes are not supported in TinySwift; use 'struct'
    var name: StaticString
}
```

**Invalid: Existential type usage.**

```swift
func render(shape: any Drawable) {  // ERROR: existential types not supported;
    shape.draw()                    //   use generic constraint instead
}
// Fix: func render<T: Drawable>(shape: T) { shape.draw() }
```

---

## 5. Ownership Model

For the complete formal specification of the ownership model, including all SIL
instruction classifications, see TS-RES-03 (ARC Removal & Ownership Model
Design). This section provides the essential overview.

### 5.1 Design Philosophy

TinySwift inverts Swift's default ownership model:

| Aspect | Standard Swift | TinySwift |
|--------|---------------|-----------|
| Default for types | Copyable (implicit copy) | Move-only (`~Copyable` implicit for non-trivial) |
| Copy behavior | Always available via ARC | Must be explicit via `copy x` |
| Memory management | ARC (runtime refcounting) | Static ownership (compile-time) |
| Borrowing | Implicit (ARC handles lifetime) | Explicit (`borrowing`, `consuming`, `inout`) |
| Destruction | Non-deterministic (when refcount reaches 0) | Deterministic (at scope exit / last use) |

The key insight is that with no reference types, all values have clear ownership
at every point in the program. Lifetimes follow program structure without
explicit annotation -- unlike Rust, where complex reference relationships require
lifetime parameters. TinySwift's value-type-only restriction makes this possible.

### 5.2 Type Categories

**Trivial types** contain no resources requiring destruction and can be freely
bitwise-copied. Examples: all integer types (`Int`, `Int8`-`Int64`, `UInt`,
`UInt8`-`UInt64`), all floating-point types (`Float`, `Double`), `Bool`,
`UnsafeRawPointer`, `UnsafeMutableRawPointer` (raw pointers, not owning), structs
composed entirely of trivial fields, enums with only trivial or no payloads, and
`Optional<T>` where `T` is trivial. Trivial types have SIL ownership kind
`@none` and are freely copyable with no ownership tracking.

**Non-trivial types** contain resources requiring deterministic destruction. They
have a `deinit`, contain `UnsafeMutablePointer<T>` fields that own memory, or
contain other non-trivial fields. Non-trivial types are implicitly `~Copyable`
(move-only by default). They cannot be implicitly copied; they must be
explicitly moved, borrowed, or consumed. Their SIL ownership kind is `@owned`
(when holding ownership) or `@guaranteed` (when borrowed).

### 5.3 The 10 Formal Ownership Rules

These rules are enforced at compile time by the extended `MoveOnlyChecker` in
`lib/SILOptimizer/Mandatory/`. (See TS-RES-03, Section 4.3 for detailed
specification with SIL representation of each rule.)

**Rule 1: Single Ownership.** Every non-trivial value has exactly one owner at
any point in the program.

**Rule 2: Move on Assignment.** Assigning a non-trivial value transfers ownership
to the destination. The source becomes invalid.

```swift
var a = FileHandle(fd: 3)
var b = a  // ownership transferred; 'a' is now invalid
// _ = a   // ERROR: use after move
```

**Rule 3: Consuming Parameters.** A function parameter marked `consuming` takes
ownership from the caller. The caller's binding becomes invalid.

```swift
func process(_ handle: consuming FileHandle) { ... }
var h = FileHandle(fd: open("test.txt"))
process(h)      // ownership transferred to process()
// h is now invalid
```

**Rule 4: Borrowing Parameters.** A function parameter marked `borrowing`
provides read-only access without ownership transfer. The callee cannot store,
return, or move the borrowed value.

```swift
func inspect(_ buffer: borrowing LargeBuffer) -> Int {
    return buffer.count  // read-only access
}
let buf = LargeBuffer(count: 42)
let n = inspect(buf)  // buf is borrowed, not moved
_ = buf  // buf is still valid
```

**Rule 5: Inout Parameters.** A function parameter marked `inout` provides
exclusive mutable access. Caller retains ownership. No aliasing is permitted
during the inout access.

**Rule 6: Explicit Copy.** To duplicate a non-trivial value, use `copy x`. This
is a compile error if the type does not support copying.

```swift
let original = MyStruct(data: someData)
let duplicate = copy original  // explicit copy
```

**Rule 7: Deterministic Destruction.** Non-trivial values are destroyed (their
`deinit` runs) at precisely defined points: when the variable goes out of scope,
at the point of last use (with move optimization), or when explicitly consumed.

**Rule 8: No Implicit Copy on Return.** Returning a non-trivial value from a
function transfers ownership to the caller. No implicit copy occurs.

**Rule 9: Closure Captures.** Closures that capture non-trivial values must
annotate the capture with `consuming` or `borrowing`. An `@escaping` closure
cannot borrow non-trivial values (the borrow would outlive the scope).

**Rule 10: Struct Fields.** Accessing a field of a non-trivial struct borrows the
struct. Consuming a field consumes the entire struct (partial consumption is not
supported in v0.1).

### 5.4 Implementation Strategy

TinySwift's ownership model is implemented by extending Swift's existing OSSA
(Ownership SSA) infrastructure, which already provides the `@owned`,
`@guaranteed`, and `@none` ownership kinds, along with the `copy_value`,
`destroy_value`, `move_value`, `begin_borrow`, `end_borrow`, and
`begin_access`/`end_access` SIL instructions.

The critical change is making `MoveOnlyChecker` universal. In standard Swift,
only types explicitly marked `~Copyable` are checked. In TinySwift, all
non-trivial types are checked. This is implemented by having SILGen insert
`mark_unresolved_non_copyable_value` markers for all non-trivial types, not just
those explicitly annotated.

The second critical change is keeping OSSA form permanently. Standard Swift
lowers OSSA to non-OSSA form via `OwnershipModelEliminator` before optimization
and IRGen. TinySwift removes or bypasses this pass, keeping ownership information
through to code generation so that destructors are called at the correct points.

### 5.5 SIL Instruction Changes

**Removed instructions (ARC + class-specific, ~30 instructions):**
`strong_retain`, `strong_release`, `unowned_retain`, `unowned_release`,
`autorelease_value`, `set_deallocating`, `is_unique`, `alloc_ref`,
`alloc_ref_dynamic`, `dealloc_ref`, `class_method`, `super_method`,
`objc_method`, `ref_to_raw_pointer`, `raw_pointer_to_ref`, `ref_to_unowned`,
and others. (See TS-RES-03, Sections 3.1-3.2 for the complete list.)

**Kept instructions (ownership + memory + control, ~50+ instructions):**
`copy_value` (compile error for non-trivial; no-op for trivial),
`explicit_copy_value` (for explicit `copy x`), `destroy_value` (deterministic
destructor call), `move_value` (core ownership transfer), `begin_borrow` /
`end_borrow`, `begin_access` / `end_access`, `alloc_stack` / `dealloc_stack`,
all struct/enum/tuple instructions, all function/control flow instructions.

**Repurposed instructions:**
`copy_value` changes from "always succeeds" to "compile error for ~Copyable
types." `alloc_box` (heap allocation for closure captures) is either
stack-promoted or rejected. `mark_unresolved_non_copyable_value` is extended
from explicit `~Copyable` types to all non-trivial types.

---

## 6. Compiler Modifications Summary

For the complete file-by-file classification, see TS-RES-02 (Deletion &
Modification Plan). For ARC removal strategy, see TS-RES-03. For metadata
elimination, see TS-RES-04.

### 6.1 Deletion Summary: 21 `lib/` Directories

The following directories are removed entirely, representing ~250,000+ lines of
code under `lib/` alone:

| Directory | Approx. Lines | Reason |
|-----------|--------------|--------|
| `lib/ClangImporter/` | ~40,000 | ObjC/C++ interop |
| `lib/IDE/` | ~35,000 | IDE support (code completion) |
| `lib/SwiftSyntax/` | ~15,000 | In-compiler SwiftSyntax copy |
| `lib/Refactoring/` | ~12,000 | IDE refactoring |
| `lib/SwiftRemoteInspection/` | ~10,000 | Remote debugging |
| `lib/APIDigester/` | ~8,000 | API evolution diffing |
| `lib/Index/` | ~8,000 | Source indexing |
| `lib/SymbolGraphGen/` | ~8,000 | Documentation generation |
| `lib/PrintAsClang/` | ~8,000 | C/ObjC header generation |
| `lib/SILOptimizer/ARC/` | ~8,000 | ARC optimization passes |
| `lib/Migrator/` | ~6,000 | Swift version migration |
| `lib/Macros/` | ~5,000 | Macro expansion |
| `lib/Immediate/` | ~4,000 | REPL / JIT execution |
| `lib/Markup/` | ~4,000 | Documentation markup parsing |
| `lib/RemoteAST/` | ~3,000 | Remote AST inspection |
| `lib/IDETool/` | ~3,000 | IDE tool support |
| `lib/ConstExtract/` | ~2,500 | Constant extraction |
| `lib/StaticMirror/` | ~2,500 | Static reflection |
| `lib/Localization/` | ~2,000 | Diagnostic localization |
| `lib/SwiftRemoteMirror/` | ~2,000 | Remote mirror protocol |
| `lib/CompilerSwiftSyntax/` | ~2,000 | SwiftSyntax integration |
| `lib/Tooling/` | ~2,000 | LibTooling integration |

**Deletion order** follows a dependency-safe sequence specified in TS-RES-02,
Section 9 and implemented in TS-RES-09, Phase 0, Week 2:

- **Batch 1 (no internal dependents):** APIDigester, ConstExtract, Localization,
  Markup, Migrator, Refactoring, StaticMirror, SwiftRemoteMirror, SymbolGraphGen,
  Tooling.
- **Batch 2 (dependents also deleted):** IDE, IDETool, Index, RemoteAST,
  SwiftRemoteInspection.
- **Batch 3 (requires `#include`/CMake fixup):** ClangImporter, Immediate,
  PrintAsClang, Macros, CompilerSwiftSyntax, SwiftSyntax.

Additionally, ~40+ `include/swift/` headers, ~500+ test files (~50,000 lines),
and ~150+ stdlib files (~120,000 lines) are deleted. Total across all source
trees: ~515,000+ lines removed.

### 6.2 Modification Summary: 12 `lib/` Directories

| Directory | Key Changes | Est. LOC Changed |
|-----------|-------------|-----------------|
| `lib/AST/` | ClassDecl always-rejected guard, remove ObjC attribute handling, stub ClassType/ExistentialType | 5,000-8,000 |
| `lib/ASTGen/` | Reject class syntax from SwiftSyntax, remove macro expansion paths | 1,000-2,000 |
| `lib/Driver/` | New TinySwift compilation mode, embedded-first defaults | 1,000-2,000 |
| `lib/DriverTool/` | tinyswiftc entry point | 500-1,000 |
| `lib/Frontend/` | Add `-tinyswift` flag, remove REPL/IDE modes, gate ClangImporter | 1,500-2,500 |
| `lib/FrontendTool/` | Strip unnecessary compilation modes | 500-1,000 |
| `lib/IRGen/` | Remove metadata emission, ARC lowering, class codegen | 15,000-20,000 |
| `lib/Parse/` | Reject class/actor/macro declarations, add diagnostics | 500-1,000 |
| `lib/Sema/` | Reject existentials, enforce typed throws, constrain solver | 15,000-20,000 |
| `lib/Serialization/` | Change module magic number, strip class metadata records | 4,000-6,000 |
| `lib/SILGen/` | Remove virtual dispatch, ObjC bridging; extend ownership markers | 3,000-5,000 |
| `lib/SILOptimizer/` | Delete ARC passes, remove OwnershipModelEliminator, extend MoveOnlyChecker | 10,000-15,000 |

### 6.3 ARC Removal: 5-Phase Strategy

The ARC removal strategy from TS-RES-03 follows these phases:

**Phase A: Prevention.** Ensure SILGen never emits ARC instructions
(`strong_retain`, `strong_release`, etc.) in TinySwift mode. This is the primary
defense: if no ARC instructions exist in SIL, ARC passes are no-ops even before
removal.

**Phase B: Verification.** Add a TinySwift-specific SIL verifier pass that
asserts zero ARC instructions survive after SILGen. Run on every compilation.

**Phase C: Pass Pipeline Modification.** Remove ARC passes from the pass pipeline
in `PassPipeline.cpp`. Leverage existing OSSA guard (`if (F->hasOwnership())
return;`) present in most ARC passes. TinySwift mandates OSSA for all functions.

**Phase D: Instruction Removal.** Do NOT remove instruction kinds from the
`SILInstructionKind` enum initially. Make constructors unreachable in TinySwift
mode. Keep serialization IDs stable. Remove handling code later behind `#ifdef`
guards.

**Phase E: Runtime Elimination.** Delete the entire `stdlib/public/runtime/` and
replace with `Runtime.c`. Remove `RuntimeFunctions.def` entries for ARC and class
operations.

### 6.4 Metadata Elimination Overview

TinySwift eliminates all runtime metadata. The following are never emitted into
the binary (see TS-RES-04, Section 2 for details):

- No `StructContextDescriptor` for any struct
- No `EnumContextDescriptor` for any enum
- No `ProtocolDescriptor` for any protocol
- No witness tables for any protocol conformance
- No metadata access functions
- No protocol conformance records
- No reflection metadata (field descriptors, mangled type names)
- No Swift-specific metadata sections (`__swift5_types`, `__swift5_proto`,
  `__swift5_fieldmd`, `__swift5_reflstr`, etc.)

What replaces metadata:
- **Type layout** (size, stride, alignment): Computed at compile time via
  `Builtin.sizeof`, `Builtin.strideof`, `Builtin.alignof`.
- **Generic dispatch**: Monomorphization replaces witness table dispatch.
- **Dynamic casting**: Not supported. All type relationships resolved at compile
  time.
- **Protocol conformance**: Checked at compile time only.
- **Reflection**: Not available. Debugging uses DWARF debug info.

---

## 7. Standard Library & Runtime

For complete specifications, see TS-RES-04 (Existentials, Metadata, and Builtins
Design) and the source files `Builtins.swift` and `Runtime.c`.

### 7.1 TinySwift Builtins Overview

TinySwift replaces the entire Swift standard library (~500,000+ lines) with
`Builtins.swift` (~1,200 lines). This file is compiled with stock `swiftc` using
`-parse-stdlib` to access `Builtin.*` intrinsics, producing a `.swiftmodule`
that TinySwift loads as its implicit standard library.

**Marker protocols provided:**
- `Copyable` -- A type whose values can be implicitly copied.
- `BitwiseCopyable: Copyable` -- A type that can be copied with memcpy.
- `Sendable` -- Forward compatibility; TinySwift has no concurrency.

**Core protocols provided:**
- `Equatable` (with default `!=` implementation)
- `Comparable: Equatable` (with default `>`, `<=`, `>=` implementations)
- `Hashable: Equatable` (with `hash(into:)` requirement)
- `Hasher` struct for hash combination
- `CustomStringConvertible` (returns `StaticString`)
- `CustomDebugStringConvertible`
- `RawRepresentable` (for raw-value enums)
- `CaseIterable` (placeholder for enum iteration)

**Numeric types provided (all as `@frozen` structs built on `Builtin.*`):**
- Signed integers: `Int`, `Int8`, `Int16`, `Int32`, `Int64`
- Unsigned integers: `UInt`, `UInt8`, `UInt16`, `UInt32`, `UInt64`
- Floating point: `Float` (32-bit), `Double` (64-bit)

Each numeric type provides:
- Arithmetic operators (`+`, `-`, `*`, `/`, `%`) with overflow trapping
- Overflow operators (`&+`, `&-`, `&*`) without trapping
- Comparison operators (`==`, `<`, `>`, `<=`, `>=`)
- Bitwise operators (`&`, `|`, `^`, `~`, `<<`, `>>`)
- `min`, `max` static properties
- `Equatable`, `Comparable`, `Hashable` conformances

**Bool provided as:**
```swift
@frozen public struct Bool {
    @usableFromInline internal var _value: Builtin.Int1
    // ... init, logical operators (&&, ||, !), Equatable, Hashable
}
```

**Optional provided as:**
```swift
@frozen public enum Optional<Wrapped> {
    case none
    case some(Wrapped)
    // ... map, flatMap, unsafelyUnwrapped, force unwrap (!)
}
```

**Pointer types provided:**
- `UnsafePointer<Pointee>` -- Immutable typed pointer
- `UnsafeMutablePointer<Pointee>` -- Mutable typed pointer (with `allocate`,
  `deallocate`, `initialize`, `deinitialize`, `move`, `pointee`, subscript)
- `UnsafeRawPointer` / `UnsafeMutableRawPointer` -- Untyped pointers
- `UnsafeBufferPointer<Element>` / `UnsafeMutableBufferPointer<Element>` --
  Pointer + count pairs

**Other types:**
- `MemoryLayout<T>` -- Compile-time type layout queries (`size`, `stride`,
  `alignment`)
- `Never` -- Bottom type for functions that do not return
- `StaticString` -- Compile-time string literal (pointer + length, no heap)

### 7.2 Runtime.c Overview

`Runtime.c` (~298 lines) is the complete TinySwift runtime for all targets.
It provides:

**1. Trap handler (`_tinyswift_trap`).** Called on fatal errors (precondition
failure, nil force-unwrap, integer overflow, `fatalError()`). Default: enters
`__builtin_trap()` on Wasm/ARM64/RISC-V or an infinite loop with a memory
barrier on other targets. Declared `__attribute__((weak))` so targets can
override with platform-specific behavior (ARM BKPT, RISC-V EBREAK, etc.).

**2. Memory operations.** `_tinyswift_memcpy`, `_tinyswift_memset`,
`_tinyswift_bzero` -- simple byte-by-byte implementations declared `weak` so
targets can override with optimized versions. Standard C `memcpy`/`memset`
aliases are provided for compiler-generated code.

**3. Allocator stubs.** `_tinyswift_alloc` and `_tinyswift_dealloc` -- trap by
default. Heap allocation is not available unless the target provides an override.
These are called from `Builtin.allocRaw` / `Builtin.deallocRaw` via
`UnsafeMutablePointer.allocate` / `.deallocate`.

**4. Stack canary support.** `__stack_chk_guard` (fixed placeholder value) and
`__stack_chk_fail` (calls trap). For `-fstack-protector` compiler mode.

**5. Swift runtime stubs.** `swift_deletedMethodError` -- linker safety net
that traps if any code path somehow reaches a deleted method dispatch. In a
correctly compiled TinySwift program, this is never called.

**6. Overflow trap.** `_tinyswift_overflow_trap` -- called when checked
arithmetic overflows. Separate from the main trap for diagnostic specificity.

All functions use platform detection macros (`TINYSWIFT_WASM`,
`TINYSWIFT_ARM64`, `TINYSWIFT_RISCV`) and are declared with
`__attribute__((visibility("default")))` and `__attribute__((weak))`.

### 7.3 Bootstrap Strategy

The bootstrap challenge is that `Builtins.swift` must be compiled before
`tinyswiftc` exists, but it contains `Builtin.*` intrinsics that require
`-parse-stdlib`. The strategy (from TS-RES-04, Section 7):

1. Compile `Builtins.swift` with stock `swiftc` using `-enable-embedded-swift`,
   `-no-allocations`, `-parse-stdlib`, `-parse-as-library`,
   `-disable-objc-interop`, and `-disable-reflection-metadata`.
2. Verify with `nm` that the resulting object file contains zero references to
   `swift_retain`, `swift_release`, `swift_allocObject`, or any type metadata
   accessor symbols.
3. Compile `Runtime.c` with `clang -ffreestanding -nostdlib` for each target.
4. Link the bootstrap builtins and runtime into the TinySwift toolchain.
5. Once `tinyswiftc` is functional, re-bootstrap: compile `Builtins.swift` with
   `tinyswiftc` itself, eliminating the stock `swiftc` dependency.

If stock `swiftc` cannot produce ARC-free builtins even with embedded flags,
the contingency is to write builtins directly in SIL or LLVM IR, bypassing
the Swift frontend entirely for the bootstrap phase.

---

## 8. Build System & Toolchain

For complete specifications, see TS-RES-07 (Build System Plan).

### 8.1 `tinyswiftc` Driver Overview

`tinyswiftc` is the user-facing compiler driver. Implemented in C++ (in
`tools/driver/`) to avoid bootstrapping issues. Every invocation implicitly
applies:

```
-embedded -no-allocations -static -parse-as-library
-Xfrontend -disable-objc-interop
-Xfrontend -enable-experimental-move-only
-Xfrontend -disable-reflection-metadata
-Xfrontend -disable-generic-metadata
```

Key features:
- **Target specification via `--target <triple>`**: `aarch64-none-elf`,
  `armv7em-none-eabi`, `riscv32-none-elf`, `riscv64-none-elf`,
  `wasm32-unknown-wasi`, `wasm32-unknown-unknown`, `x86_64-unknown-linux-gnu`.
- **Output modes**: `-emit-executable` (default), `-emit-object`, `-emit-ir`,
  `-emit-bc`, `-emit-sil`, `-emit-assembly`, `-emit-library`.
- **Optimization**: `-O`, `-Osize` (default for embedded), `-Onone`,
  `-whole-module-optimization`.
- **Linker integration**: LLVM `lld` for all embedded targets.
  `--linker-script <path>` for custom memory layouts.
- **Embedded controls**: `--stack-size <bytes>`, `--heap-size <bytes>`,
  `--entry-point <sym>`, `--no-start-files`.

Example commands:

```bash
# ARM64: compile to ELF with custom linker script
tinyswiftc --target aarch64-none-elf --cpu cortex-a53 -Osize \
    --linker-script stm32mp1.ld main.swift hal/gpio.swift -o firmware.elf

# RISC-V: compile for SiFive FE310
tinyswiftc --target riscv32-none-elf --cpu sifive-e31 -Osize \
    --linker-script fe310.ld main.swift -o firmware.elf

# WebAssembly: WASI target
tinyswiftc --target wasm32-unknown-wasi -Osize main.swift -o main.wasm

# Emit LLVM IR for inspection
tinyswiftc --target riscv32-none-elf -emit-ir main.swift -o main.ll
```

### 8.2 CMake Configuration

The build system uses CMake with Ninja, adding conditional compilation:

```cmake
option(TINYSWIFT_BUILD "Build TinySwift (stripped-down embedded compiler)" OFF)

if(TINYSWIFT_BUILD)
  set(TINYSWIFT_ENABLE_CLASSES OFF)
  set(TINYSWIFT_ENABLE_OBJC OFF)
  set(TINYSWIFT_ENABLE_ARC OFF)
  set(TINYSWIFT_ENABLE_RUNTIME_METADATA OFF)
  add_definitions(-DTINYSWIFT=1 -DTINYSWIFT_NO_CLASSES=1
                  -DTINYSWIFT_NO_OBJC=1 -DTINYSWIFT_NO_ARC=1
                  -DTINYSWIFT_NO_RUNTIME_METADATA=1)
endif()
```

Five CMake presets are defined in `CMakePresets.json`:
- `tinyswift-debug`: Development build with assertions
- `tinyswift-release`: Optimized release with thin LTO
- `tinyswift-embedded-arm64`: MinSizeRel for `aarch64-none-elf`
- `tinyswift-embedded-riscv`: MinSizeRel for `riscv32-none-elf`
- `tinyswift-embedded-wasm`: MinSizeRel for `wasm32-unknown-wasi`

All presets set `LLVM_TARGETS_TO_BUILD` to `AArch64;RISCV;X86;WebAssembly` and
disable SourceKit, SwiftSyntax, Dispatch, and dynamic stdlib.

Build time estimates:

| Configuration | 8-core | 16-core |
|--------------|--------|---------|
| Debug (clean) | 25 min | 15 min |
| Debug (incremental) | 2-5 min | 1-3 min |
| Release (clean) | 35 min | 20 min |
| Embedded stdlib (any target) | 5 min | 3 min |
| Stock Swift (comparison) | 90+ min | 50+ min |

### 8.3 Cross-Compilation Targets

| Target Triple | Architecture | Description |
|--------------|-------------|-------------|
| `aarch64-none-elf` | ARM64 | Bare-metal ARM64 (Cortex-A/R) -- **Tier 1** |
| `armv7em-none-eabi` | ARMv7E-M | Cortex-M4/M7 MCUs |
| `riscv32-none-elf` | RISC-V 32 | RV32IMAC MCUs -- **Tier 1** |
| `riscv64-none-elf` | RISC-V 64 | RV64GC processors |
| `wasm32-unknown-wasi` | Wasm 32 | WASI-compatible WebAssembly -- **Tier 1** |
| `wasm32-unknown-unknown` | Wasm 32 | Freestanding WebAssembly |
| `x86_64-unknown-linux-gnu` | x86_64 | Linux (host testing only) |
| `aarch64-apple-macosx` | ARM64 | macOS (host only) |

Core dependencies: CMake 3.24+, Ninja 1.10+, Python 3.8+, LLVM/Clang 17.0.x.
Cross-compilation requires ARM GNU Toolchain, xPack RISC-V Toolchain, and WASI
SDK, all with pinned versions in CI.

### 8.4 CI/CD Pipeline Summary

Three GitHub Actions workflows:

**`ci.yml` (Main CI).** Runs on push to `main` and PRs. Builds on macOS 14 and
Ubuntu 22.04. Runs lit tests. Cross-compiles smoke tests for ARM64, RISC-V, and
WebAssembly. Verifies no ARC symbols in output. Tracks binary size.

**`nightly.yml` (Nightly).** Full test suite including QEMU-based ARM64 runtime
tests and `wasmtime`-based WebAssembly execution tests.

**`release.yml` (Release).** Triggered by version tags. Builds release packages
for macOS arm64 and Linux x86_64. Publishes to GitHub Releases.

Build verification tests enforce:
- No forbidden runtime symbols (`swift_retain`, `swift_release`,
  `swift_allocObject`, `swift_deallocObject`, `objc_retain`, `objc_release`, etc.)
- Binary size budgets: empty < 1 KB, arithmetic < 2 KB, generics < 4 KB

### 8.5 Distribution

Toolchain layout:

```
tinyswift-v0.1.0-<platform>/
  bin/tinyswiftc, tinyswift-frontend, ld.lld, wasm-ld, llvm-objcopy
  lib/swift/tinyswift/{aarch64-none-elf,riscv32-none-elf,wasm32-unknown-wasi}/
  share/tinyswift/{linker-scripts/,examples/}
  LICENSE, VERSION
```

Distributed as `.tar.gz` archives. Installation is a single untar + PATH
addition.

---

## 9. Competitive Positioning

For the complete competitive analysis, see TS-RES-06 (Competitive Analysis &
Prior Art).

### 9.1 Comparison to Key Competitors

**Embedded Swift (Apple).** The closest competitor. Embedded Swift retains ARC,
classes, and a minimal runtime (~50 KB). TinySwift removes all three. Embedded
Swift is a strict subset of full Swift; TinySwift is a strict subset with
additional ownership requirements. Embedded Swift has Apple's backing and
production use (Secure Enclave). TinySwift's advantages: no ARC (deterministic
resource management), no runtime (smaller binaries), first-class WebAssembly
support, explicit ownership model (no hidden costs).

**Hylo (formerly Val).** Shares TinySwift's value-type-only philosophy. Designed
from scratch by Dave Abrahams around mutable value semantics. Clean-slate design
with no legacy compromises. However, Hylo requires learning a new language (not
Swift-compatible), has an immature implementation, a small community (~10
contributors), and no embedded platform focus. TinySwift brings Hylo's
philosophy to Swift syntax and production compiler infrastructure.

**Rust `no_std` / Embedded Rust.** The most mature embedded ownership-based
language. Proven in production (automotive, aerospace via Ferrocene). Extensive
ecosystem (embedded-hal, probe-rs, defmt, Embassy). TinySwift's advantages over
Rust: Swift syntax (lower learning curve for Swift developers), no lifetime
annotations (value-type-only restriction makes them unnecessary), more accessible
error messages. Rust's advantages: multi-year head start, larger ecosystem,
production-proven.

**Carbon (Google).** Experimental C++ successor. Still in design phase (0.1
expected late 2026+). Memory safety design not finalized. Targets desktop/server
C++ codebases, not embedded. Relevant primarily as validation: Google's
investment confirms the need for safe languages beyond C++.

**Zig.** Excellent embedded support with extremely small binaries (~4 KB hello
world), first-class C interop, and `comptime` compile-time execution. However,
Zig deliberately omits type-level ownership enforcement -- it trusts the
programmer rather than the compiler. TinySwift provides what Zig does not:
compile-time ownership checking, RAII via struct `deinit`, and protocol-based
generic programming.

### 9.2 Strategic Positioning Matrix

| Dimension | TinySwift | Embedded Swift | Hylo | Embedded Rust | Zig |
|-----------|-----------|---------------|------|--------------|-----|
| Ownership model | Affine, move-default | ARC (classes) | Mutable value semantics | Affine, move-default | Manual |
| Implicit copies | Compile error | Allowed | Allowed | Compile error (non-Copy) | N/A |
| Lifetime annotations | Not needed | Not needed (ARC) | Not needed | Required (complex cases) | N/A |
| Runtime library | Optional (trap only) | Minimal (ARC, alloc) | Minimal | core (zero overhead) | None |
| Heap allocator | Optional | Required | Impl-dependent | Optional | Explicit |
| Generics | Monomorphized | Monomorphized | Monomorphized | Monomorphized | Comptime |
| Binary size (minimal) | ~200B - 1 KB | Few KB | N/A | ~200-500 B | ~400B - 4 KB |
| WebAssembly | Yes | No | No | Yes | Yes |
| C interop | @c + limited ClangImporter | Full (improving) | Planned | extern "C" | First-class |
| Maturity | Design phase | Production | Research | Production | Pre-1.0 |
| Learning curve (Swift devs) | Low | Low | Medium | High | Medium |

### 9.3 Unique Value Proposition

TinySwift occupies the intersection of three properties that no other project
combines:

1. **Swift syntax compatibility** -- Access to millions of Swift developers and
   existing IDE support. No other embedded-targeting project offers this without
   retaining ARC.
2. **Rust-style ownership without lifetime annotations** -- Value-type-only
   restriction means lifetimes follow program structure. Significant learning
   curve advantage over Rust.
3. **Zero-runtime embedded targeting** -- Freestanding binaries requiring only
   `_tinyswift_trap`. Same category as Zig and bare-metal Rust, but with type
   safety and ownership enforcement.

### 9.4 Key Lessons from Competitors

From Embedded Swift: Monomorphization works at scale (Apple Secure Enclave uses
it). C interop is essential from day one. Binary size must be actively managed.

From Hylo: Value semantics replace ownership annotations. If all types are
values, lifetimes are structural. Parameter conventions are the key abstraction.

From Embedded Rust: Ownership works in practice for real embedded systems. The
core/alloc/std layering is essential. HAL traits create ecosystems. Tooling
matters as much as the language.

From Carbon: Scope creep delays shipping (memory safety added to 0.1 cost a
year). Ship early, iterate fast.

From Zig: Explicitness wins in embedded. First-class cross-compilation is
essential. Binary size is a feature, not an afterthought.

---

## 10. Risk Summary

For the complete risk register with detailed mitigation strategies, trigger
conditions, contingency plans, and monitoring schedules, see TS-RES-08 (Risk
Register). This section provides the top-level summary.

### 10.1 Top 5 Risks

| Rank | ID | Title | Score | One-Line Mitigation |
|------|-----|-------|-------|---------------------|
| 1 | R-01 | ARC Removal Cascade Failures | 9/9 (Critical) | Ensure SILGen never emits ARC instructions; add SIL verifier; leverage OSSA guards in existing passes |
| 2 | R-03 | Ownership Checker Soundness Gaps | 9/9 (Critical) | Phased rollout (opt-in first, then types with deinit, then universal); invest in adversarial test cases and ASan/MSan runtime verification |
| 3 | R-11 | Sema Constraint Solver Breakage | 9/9 (Critical) | Reject ClassDecl early before constraint solver runs; keep class rules as dead code rather than deleting; modify solver incrementally |
| 4 | R-09 | Test Infrastructure Gap | 6/9 (High) | Prioritize tests for highest-risk modifications; port applicable Swift tests; use QEMU/wasmtime for runtime verification |
| 5 | R-04 | Build System Complexity | 6/9 (High) | Pin all toolchain versions; use CMakePresets.json; add build verification tests; test with unpinned versions for early warning |

### 10.2 Overall Risk Assessment

TinySwift is a high-risk, high-reward project. Three risks score at Critical
level (9/9), each individually threatening project viability. Five additional
risks score at High level (6/9). The risks compound significantly:

- **ARC-SIL-IRGen Cascade (R-01 + R-12 + R-06):** ARC removal corrupts SIL
  stream, causing cascading failures through optimization and code generation.
  Mitigation: SIL verifier as the critical break point.
- **Soundness-Testing Gap (R-03 + R-09):** Ownership checker soundness holes go
  undetected due to inadequate test infrastructure. Mitigation: Prioritize
  ownership checker testing above all other test development.
- **Bootstrap-Serialization Circularity (R-05 + R-14):** Bootstrap builtins
  compiled with stock `swiftc` cannot be loaded by modified TinySwift
  deserializer. Mitigation: Stabilize serialization format before modifying
  bootstrap path.

The overall risk level is manageable with disciplined incremental engineering,
comprehensive testing, and the subtractive approach (start from working compiler,
remove incrementally, verify at each step). The key risk mitigation philosophy
is: keep things as dead code rather than deleting them, verify before each
change, and have contingency plans for every critical risk.

### 10.3 Risk Heat Map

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

---

## 11. Implementation Roadmap

For the complete implementation plan with week-by-week task breakdowns, GitHub
issue titles, and done criteria, see TS-RES-09 (Implementation Plan & Roadmap).

### 11.1 Six-Phase Timeline

#### Phase 0: Fork & Foundation (Weeks 1-4)

**Objective:** Establish the TinySwift fork, CI/CD pipeline, and build system.
Delete all 21 directories classified as DELETE. Verify remaining code compiles.

**Key milestones:**
- Week 1: Fork `swiftlang/swift` at `swift-6.1-RELEASE`. Create CMakePresets.
  Verify baseline build.
- Week 2: Delete 21 `lib/` directories in dependency-safe order. Fix ~50-100
  broken `#include` references. Clean compile with `--preset tinyswift-debug`.
- Week 3: Set up GitHub Actions CI (macOS + Linux builds, cross-compilation
  smoke tests, binary size tracking).
- Week 4: Verify full pipeline. Debug build < 30 minutes. All cross-compilation
  presets produce object files.

**Engineers:** 2 (Compiler Lead + Embedded/Platform Engineer)
**Risk level:** Low-Medium (R-04: Build System Complexity)

#### Phase 1: Language Subsetting (Weeks 5-10)

**Objective:** Implement TinySwift grammar restrictions from TS-RES-05. Reject
unsupported constructs with clear diagnostics while compiling all valid TinySwift
programs.

**Key milestones:**
- Weeks 5-6: Add TinySwift diagnostic IDs. Reject class, actor, async, indirect
  enum, weak/unowned, @objc in Parser/Sema.
- Weeks 7-8: Reject existential types (`any P`), protocol-typed variables, bare
  `throws`, dynamic casts (`as?`, `as!`). Enforce typed throws.
- Weeks 9-10: End-to-end validation. All 10 valid example programs from TS-RES-05
  compile. All 10 invalid programs produce correct diagnostics.

**Engineers:** 2-3 (Sema Engineer + Compiler Lead + partial SIL/IRGen)
**Risk level:** High (R-11: Sema Constraint Solver Breakage)

#### Phase 2: ARC Removal & Ownership (Weeks 11-20)

**Objective:** Remove ARC from the SIL pipeline. Extend ownership checking to all
non-trivial types. This is the longest and highest-risk phase.

**Key milestones:**
- Weeks 11-14: SILGen modifications. Remove virtual dispatch emission. Ensure
  no ARC instructions emitted. Add SIL verifier for zero ARC instructions.
- Weeks 15-17: SILOptimizer modifications. Remove ARC passes from pipeline.
  Remove OwnershipModelEliminator. Keep OSSA form permanently.
- Weeks 18-20: Extend MoveOnlyChecker. Phase 1: types with explicit `deinit`.
  Phase 2: all non-trivial types. Comprehensive ownership test suite.

**Engineers:** 2-3 (SIL/IRGen Engineer + Compiler Lead + Sema Engineer)
**Risk level:** Critical (R-01, R-03, R-12)

#### Phase 3: Metadata & Runtime Stripping (Weeks 21-26)

**Objective:** Eliminate all runtime metadata from IRGen. Bootstrap Builtins.swift
and Runtime.c. Produce first TinySwift-compiled binary.

**Key milestones:**
- Weeks 21-23: IRGen modifications. Remove metadata emission from GenMeta,
  GenDecl, GenProto, GenReflection. Remove ARC lowering from IRGenSIL.
- Weeks 24-25: Bootstrap builtins with stock `swiftc -enable-embedded-swift`.
  Compile Runtime.c for all targets. Verify zero runtime symbols.
- Week 26: First end-to-end compilation. A trivial TinySwift program compiles
  from source to object file with zero forbidden symbols.

**Engineers:** 2 (SIL/IRGen Engineer + Embedded/Platform Engineer)
**Risk level:** High (R-05, R-06, R-14)

#### Phase 4: Embedded Target Bringup (Weeks 27-32)

**Objective:** Bring up ARM64 as Tier 1 target with QEMU-verified execution.
RISC-V and WebAssembly as compile-only secondary targets.

**Key milestones:**
- Weeks 27-29: ARM64 bringup. UART demo on QEMU virt machine. Linker scripts.
  QEMU execution tests in CI.
- Weeks 30-31: RISC-V and WebAssembly bringup. Cross-compilation verified.
  wasmtime execution tests for Wasm.
- Week 32: Multi-target CI validation. Binary size budgets enforced for all
  targets.

**Engineers:** 1-2 (Embedded/Platform Engineer + QA)
**Risk level:** Medium (R-07: WebAssembly limitations)

#### Phase 5: Polish & Release (Weeks 33-40)

**Objective:** Testing, documentation, developer preview, v0.1 release.

**Key milestones:**
- Weeks 33-35: Comprehensive test suite development. Property-based ownership
  testing. Port applicable Swift tests. Code coverage analysis.
- Weeks 36-37: Documentation. "TinySwift for Embedded C Developers" guide.
  Example projects. Installation instructions.
- Weeks 38-39: Developer preview release. Collect feedback. Fix critical issues.
- Week 40: v0.1 release. Release notes. GitHub Release with toolchain packages.

**Engineers:** All (3-5)
**Risk level:** Medium (R-08: Developer adoption)

### 11.2 v0.1 MVP Scope Definition

TinySwift v0.1 is the Minimum Viable Product. The target demonstration program
is a UART "Hello World" on ARM64 bare-metal (QEMU virt):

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

Build and validation:

```bash
tinyswiftc --target aarch64-none-elf --cpu cortex-a53 -Osize \
    --linker-script qemu-virt.ld hello_uart.swift -o hello.elf
qemu-system-aarch64 -M virt -cpu cortex-a53 -nographic -kernel hello.elf
# Expected output: "Hello, TinySwift!"
```

**What compiles in v0.1:** Structs (generic), enums (associated values, raw
values), protocols (as constraints), extensions, typed throws, `for-in`/`while`/
`repeat-while` loops, `if`/`guard`/`switch`, `defer`, generics with `where`
clauses, ownership (`borrowing`/`consuming`/`inout`), `deinit` on non-trivial
structs, builtins (all numeric types, `Bool`, `Optional`, unsafe pointers,
`MemoryLayout`, `StaticString`, `Never`), C interop via `@_silgen_name`/`@_cdecl`.

**What does NOT compile in v0.1:** Classes, actors, existentials (`any P`),
async/await, indirect enums, `String`/`Array`/`Dictionary`, closures capturing
non-trivial values, macros, `weak`/`unowned`, `@objc`, dynamic casting, Mirror,
Foundation.

### 11.3 Critical Path

The critical path runs through Phases 0-4 (32 weeks):

```
Fork Setup (4w) --> Language Subsetting (6w) --> ARC Removal (10w)
    --> Metadata Stripping (6w) --> Target Bringup (6w)
```

Phase 5 (Polish, 8 weeks) runs partially in parallel with Phase 4 (testing and
documentation can begin while target bringup proceeds).

The longest single phase is Phase 2 (ARC Removal & Ownership, 10 weeks), which
is also the highest-risk phase with three Critical-level risks. This phase is
the most likely to slip.

### 11.4 Effort Estimate Summary

| Metric | Value |
|--------|-------|
| Total duration | 40 weeks (10 months) |
| Team size | 3-5 engineers |
| Total effort | 100-150 person-weeks |
| Critical path | 32 weeks |
| Lines removed | ~515,000 |
| Lines modified | ~80,000 |
| Lines added | ~5,000-8,000 |
| Test files to create | ~100+ |
| Test files to delete | ~500+ |

### 11.5 Features Deferred to Future Versions

| Feature | Target Version | Prerequisite |
|---------|---------------|-------------|
| `indirect enum` | v0.2 | Compiler-managed Box\<T\> with ownership |
| `String` type | v0.2 | Small-string-optimized, no bridging |
| `Array`, `Dictionary` | v0.2 | Manual buffer management with ownership |
| `try?` / `try!` | v0.2 | Clear semantics with typed throws |
| Closures with non-trivial captures | v0.2 | Stack-promotion or explicit boxing |
| RISC-V Tier 1 | v0.2 | Full QEMU testing |
| WebAssembly Tier 1 | v0.2 | wasmtime + browser testing |
| `async`/`await` | v0.3+ | Stackless coroutine runtime |
| Macros | v0.3+ | Compile-time-only expansion |
| `any Protocol` (limited) | v0.4+ | Inline existential containers (no heap) |
| `Codable` | v0.4+ | Static reflection / code generation |

---

## 12. Conclusion

### 12.1 Feasibility Assessment

TinySwift is technically feasible. The key factors supporting this assessment:

1. **The compiler infrastructure exists.** The Swift compiler's parser, type
   checker, SIL pipeline, and LLVM integration represent millions of person-hours
   of engineering. TinySwift reuses this infrastructure, modifying it
   incrementally rather than building from scratch.

2. **The ownership infrastructure exists.** Swift 6's `~Copyable` types,
   `borrowing`/`consuming`/`inout` keywords, OSSA SIL representation, and
   `MoveOnlyChecker` pass provide the foundation for TinySwift's ownership model.
   The change from opt-in to default is significant but builds on proven code.

3. **Embedded Swift validates the approach.** Apple's Embedded Swift demonstrates
   that monomorphization, metadata elimination, and restricted Swift can produce
   small binaries for embedded targets. TinySwift goes further (no ARC, no
   classes) but follows the same direction.

4. **The subtractive approach reduces risk.** Starting from a working compiler
   and removing functionality incrementally allows validation at each step. If
   any change proves too disruptive, it can be reverted or deferred.

5. **The scope is well-defined.** The research phase has produced 9 detailed
   documents covering every aspect of the project: compiler audit, deletion
   plan, ownership model, metadata elimination, grammar specification,
   competitive analysis, build system, risk register, and implementation plan.

The primary risks are technical (ARC removal cascades, ownership checker
soundness, constraint solver fragility) but each has concrete mitigation
strategies and contingency plans.

### 12.2 Recommended Next Steps

1. **Staff the team.** The plan requires 3-5 engineers with Swift compiler
   experience, particularly in Sema, SIL, and IRGen.
2. **Execute Phase 0.** Fork the compiler, delete 21 directories, establish CI.
   This is the lowest-risk phase and establishes the development infrastructure.
3. **Build the test suite early.** The test infrastructure gap (R-09) compounds
   every other risk. Invest in testing from Week 1.
4. **Prototype the highest-risk change first.** Before committing to the full
   plan, prototype extending `MoveOnlyChecker` to a non-`~Copyable` type in a
   branch. This validates the ownership model approach with minimal investment.
5. **Engage the Swift community.** TinySwift's viability depends on Swift
   developers being willing to adopt it. Early community feedback on the language
   subset and ownership model is essential.
6. **Monitor Embedded Swift's evolution.** If Apple adds a no-ARC mode to
   Embedded Swift, TinySwift's differentiation narrows. Stay informed about
   upstream developments.

### 12.3 Open Questions

1. **Stdlib scope for v0.1:** Should `Array` and `Dictionary` be available in
   v0.1 (with manual buffer management), or deferred to v0.2? The builtins
   currently provide only unsafe pointers.
2. **Closure captures:** The ownership rules for closures capturing non-trivial
   values are the most complex part of the model. Should v0.1 restrict closures
   to capturing only trivial types, deferring full closure support to v0.2?
3. **C interop depth:** Should TinySwift include a minimal C header parser
   (subset of ClangImporter) in v0.1, or rely entirely on `@_silgen_name`
   manual declarations?
4. **Upstream relationship:** Should TinySwift attempt to upstream any of its
   changes (e.g., improved ownership checking) back to `swiftlang/swift`, or
   maintain a fully independent fork?
5. **Async model:** If async support is added in v0.3, should it follow
   Embedded Swift's cooperative executor, Embassy's (Rust) stackless coroutines,
   or Zig's redesigned async I/O approach?
6. **Safety-critical certification:** Should TinySwift pursue ISO 26262 or
   similar safety certification as a long-term goal? Ferrocene (certified Rust)
   demonstrates commercial value.

---

## Appendix A: Document Index

| ID | Title | Description |
|----|-------|-------------|
| TS-RES-01 | Swift Compiler Comprehensive Audit | Complete audit of `swiftlang/swift` compiler structure. Maps all `lib/` directories, identifies key source files, traces the compilation pipeline, and documents the existing ownership and move-only infrastructure. |
| TS-RES-02 | File-by-File Deletion & Modification Plan | Classifies every directory and significant file as DELETE, MODIFY, or KEEP. Provides estimated line counts, dependency analysis, risk assessment, and recommended deletion order. |
| TS-RES-03 | ARC Removal & Ownership Model Design | Traces ARC through the entire compiler pipeline (SILGen, SIL Optimizer, IRGen, Runtime). Classifies every SIL instruction. Defines the formal ownership model with 10 rules. Specifies the 5-phase ARC removal strategy. |
| TS-RES-04 | Existentials, Metadata, and Builtins Design | Defines metadata elimination strategy, existential type removal, static-dispatch generics, the `Builtins.swift` standard library replacement, the `Runtime.c` minimal runtime, and the bootstrap strategy. |
| TS-RES-05 | Grammar Subset Specification | Classifies every Swift grammar production as KEEP, REMOVE, or MODIFY. Provides BNF delta, 10 valid example programs, 10 invalid example programs with expected diagnostics, grammar ambiguity resolutions, and compatibility notes. |
| TS-RES-06 | Competitive Analysis & Prior Art | Detailed analysis of Embedded Swift, Hylo, Embedded Rust, Carbon, and Zig. Comparison matrices across 9 dimensions. Strategic positioning. Lessons learned from each competitor. |
| TS-RES-07 | Build System Plan | CMake restructuring, `tinyswiftc` driver CLI design, CI/CD pipeline (GitHub Actions), dependency management, build verification tests, distribution strategy, and platform support matrix. |
| TS-RES-08 | Risk Register | 14 identified risks across 4 categories. Risk scoring methodology, individual risk entries with mitigation strategies and contingency plans, risk heat map, top 5 summary, monitoring schedule, risk dependency chains, and cross-reference matrix. |
| TS-RES-09 | Implementation Plan & Roadmap | 6-phase timeline with week-by-week tasks, v0.1 MVP scope definition, GitHub issue titles, done criteria per phase, effort estimates, dependencies, critical path analysis, and release checklist. |
| -- | Builtins.swift | ~1,200-line Swift source file defining all types, protocols, and functions available to TinySwift programs. Compiled with `-parse-stdlib` to access `Builtin.*` intrinsics. |
| -- | Runtime.c | ~298-line C source file providing the complete TinySwift runtime: trap handler, memory operations, allocator stubs, stack canary support, and Swift runtime symbol stubs. |

---

## Appendix B: Key File Paths

The 20 most important files in the Swift compiler for TinySwift modifications,
ranked by modification impact and risk:

| # | File Path | Modification | Risk |
|---|-----------|-------------|------|
| 1 | `lib/Sema/ConstraintSystem.cpp` | Remove class type inference rules | R-11 (Critical) |
| 2 | `lib/Sema/CSSimplify.cpp` | Remove class subtype matching | R-11 (Critical) |
| 3 | `lib/SILOptimizer/Mandatory/MoveOnlyChecker.cpp` | Extend to all non-trivial types | R-03 (Critical) |
| 4 | `lib/SILOptimizer/Mandatory/MoveOnlyAddressChecker.cpp` | Extend address checking universally | R-03 (Critical) |
| 5 | `lib/SILGen/SILGenApply.cpp` | Remove virtual dispatch (ClassMethod, SuperMethod) | R-01, R-12 |
| 6 | `lib/IRGen/GenMeta.cpp` | Remove all metadata builders (~6,000 lines) | R-06 |
| 7 | `lib/IRGen/IRGenSIL.cpp` | Remove ARC lowering visitors (~8,000+ lines total) | R-01, R-06 |
| 8 | `lib/IRGen/GenDecl.cpp` | Remove metadata/conformance record emission | R-05, R-06 |
| 9 | `lib/IRGen/GenProto.cpp` | Remove witness table emission | R-06 |
| 10 | `lib/IRGen/GenReflection.cpp` | DELETE entirely (~2,200 lines) | R-06 |
| 11 | `lib/SILOptimizer/PassManager/PassPipeline.cpp` | Remove ARC passes, keep OSSA | R-01, R-12 |
| 12 | `lib/Sema/TypeCheckDecl.cpp` | Reject ClassDecl, ActorDecl, indirect enum | R-11 |
| 13 | `lib/Sema/TypeCheckType.cpp` | Reject existential types | R-11 |
| 14 | `lib/Serialization/Serialization.cpp` | Change magic number, strip class records | R-14 |
| 15 | `lib/Serialization/Deserialization.cpp` | Handle TinySwift module format | R-14 |
| 16 | `include/swift/AST/Decl.h` | ClassDecl poisoning (100+ references) | R-11, R-12 |
| 17 | `lib/SILGen/SILGenType.cpp` | Remove vtable/witness table generation | R-01, R-12 |
| 18 | `lib/Frontend/Frontend.cpp` | Gate ClangImporter, add -tinyswift flag | R-02, R-04 |
| 19 | `include/swift/IRGen/RuntimeFunctions.def` | Remove ARC/class entries | R-01, R-06 |
| 20 | `lib/SILOptimizer/Mandatory/OwnershipModelEliminator.cpp` | REMOVE or BYPASS entirely | R-01 |

---

## Appendix C: Glossary

**ARC (Automatic Reference Counting).** Swift's primary memory management
mechanism for class instances. The compiler inserts `retain` and `release`
operations that atomically increment/decrement a reference count stored in the
object header. TinySwift eliminates ARC entirely.

**Affine type system.** A type system where values can be used at most once.
TinySwift's non-trivial types are affine: they must be consumed exactly once
(moved, destroyed, or returned), not zero times (leak) or more than once
(duplication without explicit copy).

**`~Copyable`.** Swift's annotation for noncopyable (move-only) types,
introduced in Swift 5.9 (SE-0390). In standard Swift, types are `Copyable` by
default and must opt out with `~Copyable`. In TinySwift, all non-trivial types
are implicitly `~Copyable`.

**IRGen.** The compiler phase that lowers SIL (Swift Intermediate Language) to
LLVM IR (Intermediate Representation). Located in `lib/IRGen/`. TinySwift
heavily modifies IRGen to remove metadata emission, ARC lowering, and class code
generation.

**Monomorphization.** The process of specializing generic code for each concrete
type used at a call site. A generic function `func foo<T>(_ x: T)` called with
`Int` and `String` produces two specialized copies: `foo_Int` and `foo_String`.
TinySwift mandates full monomorphization for all generics.

**`MoveOnlyChecker`.** The SIL mandatory pass (in `lib/SILOptimizer/Mandatory/`)
that enforces ownership rules for `~Copyable` types. It verifies that each
non-copyable value has exactly one consuming use per path, no use-after-move, and
no leaks. TinySwift extends this to all non-trivial types.

**OSSA (Ownership SSA).** A form of SIL (Swift Intermediate Language) where every
value has a statically assigned ownership kind (`@owned`, `@guaranteed`,
`@unowned`, `@none`). Standard Swift lowers OSSA to non-OSSA before optimization.
TinySwift keeps OSSA form permanently.

**SIL (Swift Intermediate Language).** The high-level intermediate representation
used by the Swift compiler between AST type-checking and LLVM IR generation. SIL
enables ownership verification, mandatory optimizations, and diagnostic passes.

**SILGen.** The compiler phase that translates the type-checked AST into SIL.
Located in `lib/SILGen/`. TinySwift modifies SILGen to remove virtual dispatch
emission and extend ownership markers.

**Sema (Semantic Analysis).** The compiler phase that performs type checking, type
inference, overload resolution, and constraint solving on the AST produced by the
parser. Located in `lib/Sema/`. The most heavily modified subsystem in TinySwift.

**Trivial type.** A type that contains no resources requiring destruction and can
be freely bitwise-copied. All integer types, floating-point types, `Bool`, raw
pointers, and structs/enums composed entirely of trivial fields are trivial.
Trivial types are freely copyable in TinySwift (no ownership tracking).

**Non-trivial type.** A type that requires deterministic destruction (has a
`deinit`, contains owning pointers, or contains non-trivial fields). Non-trivial
types are implicitly `~Copyable` (move-only) in TinySwift.

**Witness table.** A data structure emitted by the Swift compiler for each
protocol conformance, containing function pointers to the conforming type's
implementations of protocol requirements. Used for runtime generic dispatch.
TinySwift eliminates all witness tables; dispatch is resolved at compile time
via monomorphization.

**Existential container.** A runtime data structure that wraps a value of
protocol type (`any P`). Contains inline storage (24 bytes), a type metadata
pointer, and witness table pointer(s). Minimum 40 bytes per existential value.
TinySwift eliminates existential containers entirely.

**`Builtin.*` intrinsics.** Compiler-level operations exposed as the `Builtin`
module in Swift. Examples: `Builtin.Int64` (raw 64-bit integer),
`Builtin.sadd_with_overflow_Int64` (addition with overflow check),
`Builtin.sizeof` (compile-time type size). TinySwift's `Builtins.swift` wraps
these intrinsics into user-facing types.

**Freestanding binary.** An executable that requires no operating system, no
runtime library, and no dynamic linker. TinySwift produces freestanding binaries
for all embedded targets.

**QEMU.** An open-source machine emulator used for testing embedded binaries
without physical hardware. TinySwift's CI uses QEMU to execute ARM64 and RISC-V
programs.

**WASI (WebAssembly System Interface).** A standardized set of system calls for
WebAssembly modules running outside the browser. TinySwift supports both
`wasm32-unknown-wasi` (WASI-compatible) and `wasm32-unknown-unknown`
(freestanding) targets.

**`lld` (LLVM Linker).** The LLVM project's linker, used by TinySwift for all
embedded targets. Supports ELF (ARM64, RISC-V) and WebAssembly output formats.
Consistent cross-platform linking behavior.

**Linker script.** A file that tells the linker how to map program sections
(`.text`, `.data`, `.bss`) to memory regions on the target device. Essential for
embedded development where flash and RAM are at specific addresses.

---

*End of TinySwift Master Technical Design Report -- TS-RES-00 v1.0*

*This document synthesizes 9 research documents, 2 source files, and represents
the complete technical design for the TinySwift project. For detailed
specifications of any topic, refer to the corresponding research document listed
in Appendix A.*
