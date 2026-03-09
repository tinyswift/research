# Task 6 -- Competitive Analysis & Prior Art

> **TinySwift Research Document 06**
> Date: 2026-03-09
> Scope: Detailed competitive analysis of language/compiler projects relevant to TinySwift's
> design space -- embedded systems programming with ownership semantics and no runtime overhead.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Embedded Swift (Apple)](#2-embedded-swift-apple)
3. [Hylo (formerly Val)](#3-hylo-formerly-val)
4. [Rust no_std / Embedded Rust](#4-rust-nostd--embedded-rust)
5. [Carbon Language (Google)](#5-carbon-language-google)
6. [Zig](#6-zig)
7. [Comparison Matrix](#7-comparison-matrix)
8. [Strategic Positioning](#8-strategic-positioning)
9. [Lessons Learned](#9-lessons-learned)
10. [Sources & References](#10-sources--references)

---

## 1. Executive Summary

TinySwift occupies a unique position in the programming language landscape: it brings Swift
syntax and value-type semantics to bare-metal embedded platforms while enforcing Rust-style
ownership without ARC, runtime metadata, or Objective-C interop. This document analyzes five
competing or adjacent projects -- Embedded Swift, Hylo, Embedded Rust, Carbon, and Zig -- to
identify what TinySwift can learn from each, where it differentiates, and what strategic gaps
it fills.

The key finding is that **no existing project combines all three of the following properties**:

1. Swift-compatible syntax (familiar to millions of iOS/macOS developers)
2. Rust-style affine ownership with compile-time enforcement (no ARC, no GC)
3. Zero-runtime targeting of embedded platforms (ARM64, RISC-V, x86_64, WebAssembly)

Embedded Swift comes closest but retains ARC and requires a minimal runtime. Hylo shares the
value-semantics philosophy but is a new language without Swift compatibility. Rust achieves
the ownership model but requires learning an entirely different language. Carbon is years from
production. Zig offers excellent embedded support but lacks type-level ownership enforcement.

TinySwift's value proposition is: **the safety of Rust's ownership model, expressed in the
syntax Swift developers already know, compiled to bare-metal binaries with no runtime.**

---

## 2. Embedded Swift (Apple)

### 2.1 Overview

Embedded Swift is a compilation mode introduced in Swift 6 (2024) that produces small,
dependency-free binaries suitable for resource-constrained platforms such as microcontrollers
and bare-metal environments. It is not a separate language or dialect; it is a strict subset
of Swift, meaning any valid Embedded Swift program also compiles under full Swift with
identical semantics.

Apple itself uses Embedded Swift in production: the Apple Secure Enclave Processor runs
firmware written in Embedded Swift, demonstrating that Apple considers it mature enough for
security-critical hardware components.

Sources:
- [Embedded Swift Vision Document](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md)
- [Embedded Swift Improvements in Swift 6.3](https://www.swift.org/blog/embedded-swift-improvements-coming-in-swift-6.3/)
- [Go Small with Embedded Swift -- WWDC24](https://developer.apple.com/videos/play/wwdc2024/10197/)

### 2.2 Features Kept

Embedded Swift retains a remarkably large subset of the Swift language:

| Feature                        | Status in Embedded Swift          |
|-------------------------------|-----------------------------------|
| Value types (structs, enums)  | Fully supported                   |
| Reference types (classes)     | Supported (with ARC)              |
| Closures                      | Supported                         |
| Optionals                     | Fully supported                   |
| Generics                      | Supported (monomorphized)         |
| Error handling (try/throw)    | Supported (typed throws)          |
| Pattern matching              | Fully supported                   |
| Protocol conformance          | Supported (statically dispatched) |
| Property wrappers             | Supported                         |
| Result builders               | Supported                         |
| Concurrency (async/await)     | Supported (cooperative executor)  |
| C interop                     | Supported and improving           |
| Noncopyable types (~Copyable) | Supported                         |

### 2.3 Features Removed or Restricted

The following features are disabled or restricted in Embedded Swift compilation mode:

**Fully Removed:**
- **Runtime reflection and Mirror API**: No ability to inspect types at runtime. The Mirror
  API is unavailable. Stringification of arbitrary types via reflection is not supported.
- **Existential types (value existentials)**: `any Protocol` for non-class-bound protocols is
  disallowed. This prevents the heap allocation and type-erasure overhead that existential
  containers impose.
- **`Any` and `AnyObject` as general existentials**: Cannot be used as types for local
  variables or function parameters in the general case.
- **Dynamic casting**: `as?`, `as!` downcasts on existentials are not available.
- **ABI stability**: There is no stable ABI. All code is compiled and linked together.
- **Library evolution mode**: `-enable-library-evolution` is incompatible with Embedded Swift.
- **Objective-C interop**: No `@objc`, `@objcMembers`, or bridging to Objective-C types.
- **String interpolation** (partially): Works for basic cases but limited without full
  `core::fmt` equivalent.

**Restricted:**
- **Metatypes**: Metatype values that require runtime metadata are disallowed. Static
  metatype usage (e.g., `MemoryLayout<T>.size`) remains available because it resolves at
  compile time after monomorphization.
- **Class-bound existentials**: Protocols constrained to `AnyObject` can be used as
  existentials, because class references have a uniform representation. However, calling
  unbounded generic methods through such existentials is not permitted.
- **Protocol witness tables**: Not emitted as runtime data structures. Instead, all generic
  code is fully specialized (monomorphized) at compile time.

### 2.4 Generics: Full Monomorphization

Embedded Swift's approach to generics is central to its design. The compiler performs
**required specialization** (monomorphization), meaning:

1. Every generic function call must have its type parameters fully known at compile time.
2. The compiler generates a separate copy of the function body for each unique set of type
   arguments.
3. No type metadata, value witness tables, or protocol witness tables are emitted into the
   binary.
4. The result is that generic code compiles down to the same machine code as if the developer
   had written specialized versions by hand.

This is the same strategy Rust uses for its generics, and it is the strategy TinySwift will
adopt. The critical difference is that Embedded Swift still supports classes and ARC alongside
monomorphized generics, while TinySwift eliminates both.

**Implication for TinySwift:** The monomorphization infrastructure already exists in the Swift
compiler (`-enable-mandatory-specialization` and related passes). TinySwift can reuse this
infrastructure directly, adding only the enforcement that *all* generics must be
monomorphizable (which Embedded Swift already does).

### 2.5 ARC in Embedded Swift

This is the most significant difference between Embedded Swift and TinySwift. **Embedded
Swift retains ARC.** Classes are fully supported, and the compiler emits `swift_retain` and
`swift_release` calls that require a minimal runtime library.

The Embedded Swift runtime is much smaller than the full Swift runtime (no metadata tables, no
reflection, no ObjC bridging), but it still exists. It provides:

- `swift_retain` / `swift_release` for reference counting
- `swift_allocObject` / `swift_deallocObject` for heap allocation
- Basic memory management primitives

Apple has shown that Embedded Swift binaries can be as small as a few kilobytes for simple
programs, but the ARC runtime adds a baseline cost. More importantly, ARC imposes a semantic
model where:

- Reference cycles are possible and must be broken manually with `weak` or `unowned`.
- Retain/release traffic is a runtime cost, even if optimized by the SILOptimizer.
- The developer cannot reason locally about when memory is freed without understanding the
  full reference graph.

**TinySwift's divergence:** TinySwift removes ARC entirely. There are no classes, no
reference types, and no retain/release pairs. Memory management is handled through:
- Stack allocation for value types (the common case)
- Explicit ownership transfer (`consuming` / `borrowing` / `inout`)
- Optional bump allocator for programs that opt into heap usage

This is a fundamental philosophical difference, not merely an optimization. TinySwift
guarantees that no hidden reference counting occurs, which makes the cost model fully
transparent -- critical for embedded systems where every cycle and byte matters.

### 2.6 Supported Platforms

Embedded Swift currently supports:

| Platform                       | Architecture    | Status        |
|-------------------------------|-----------------|---------------|
| STMicro STM32F746             | ARM Cortex-M7   | Supported     |
| Raspberry Pi RP2040 (Pico)    | ARM Cortex-M0+  | Supported     |
| Nordic nRF52840               | ARM Cortex-M4   | Supported     |
| Espressif ESP32-C6            | RISC-V          | Supported     |
| Apple Secure Enclave          | ARM (custom)    | Internal use  |
| Playdate console              | ARM Cortex-M7   | Demonstrated  |
| Linux (embedded)              | ARM64           | GSoC 2025     |
| macOS / iOS                   | ARM64 / x86_64  | Supported     |

Notably absent from Embedded Swift's target list is **WebAssembly**, which TinySwift
explicitly supports. While SwiftWasm exists as a separate project, it uses the full Swift
runtime, not Embedded Swift.

### 2.7 Recent Developments (Swift 6.3, 2025-2026)

Embedded Swift has been evolving rapidly. The Swift 6.3 release (expected 2025-2026) includes
several significant improvements:

**Libraries and Diagnostics:**
- All-Swift floating-point printing implementation, enabling `description` and
  `debugDescription` for floating-point types.
- New opt-in warning group for diagnosing Embedded Swift incompatible constructs.
- Swift MMIO 0.1.x package with `svd2swift` tool for generating memory-mapped I/O interfaces
  from CMSIS SVD files.

**C Interoperability:**
- `@c` attribute (SE-0495) for defining C-compatible functions and enums, replacing the
  informal `@_cdecl`.
- `@implementation` attribute for replacing C library functions with Swift implementations.
- Improved tolerance for signature mismatches (nullability, sendability annotations).

**Debugging:**
- Enhanced LLDB value printing for Embedded Swift types.
- `memory read` command accepts Swift type names.
- Core dump inspection without live process for standard library types.
- Exception frame unwinding on armv7m for complete backtraces.

**Linking:**
- `@section` and `@used` attributes (SE-0492) for linker section placement.
- Weak symbol definitions to resolve diamond dependency issues.
- `@export` attribute (SE-0497) for visibility control.

### 2.8 Limitations and Gaps TinySwift Addresses

| Limitation of Embedded Swift                                | How TinySwift Addresses It                              |
|------------------------------------------------------------|---------------------------------------------------------|
| Retains ARC and classes -- hidden runtime cost             | No ARC, no classes, no runtime memory management        |
| Requires minimal Swift runtime in binary                   | Zero runtime dependency (optional bump allocator)       |
| No explicit ownership model -- copies are implicit         | Rust-style move-by-default, compile-error on copies     |
| Reference cycles possible with classes                     | Impossible -- no reference types exist                  |
| No WebAssembly target                                      | First-class WebAssembly support via LLVM                |
| Still emits some type metadata for classes                 | Zero type metadata in any binary                        |
| Existential workarounds needed for polymorphism            | Generics-only polymorphism, fully monomorphized         |
| Swift runtime symbols required at link time                | Only `__tinyswift_trap` and optional allocator          |

### 2.9 What to Borrow from Embedded Swift

1. **Monomorphization infrastructure**: Reuse the `-enable-mandatory-specialization` pass
   and related compiler flags. This is battle-tested by Apple.
2. **C interop improvements**: The `@c` attribute and `@implementation` pattern from Swift
   6.3 are directly useful for TinySwift's embedded C FFI story.
3. **MMIO patterns**: The Swift MMIO package demonstrates how to model hardware registers
   in Swift's type system -- applicable to TinySwift's target domain.
4. **Linker attributes**: `@section`, `@used`, and `@export` solve real embedded problems
   (placing variables in specific memory regions, preventing dead-code stripping of ISR
   handlers) that TinySwift will also need.
5. **Diagnostic approach**: Embedded Swift's strategy of diagnosing incompatible constructs
   via a warning group is a good model for TinySwift's error reporting when developers
   accidentally use unsupported features.

---

## 3. Hylo (formerly Val)

### 3.1 Overview

Hylo is a programming language designed from scratch around the principle of **mutable value
semantics** (MVS). Previously known as Val, it was renamed to Hylo and is developed primarily
by Dave Abrahams (a former Apple engineer and key contributor to Swift's value semantics
design) and Dimitri Racordon at the University of Geneva. The project was presented at PLSS
2025 (Programming Language Standardization and Specification, part of ECOOP 2025).

Hylo's central thesis is that mutable value semantics -- where all types behave like integers
(copied on assignment, no shared mutable state) -- can serve as a foundation for both safety
and performance, without requiring the complexity of Rust's borrow checker or Swift's ARC.

Sources:
- [Hylo Language Website](https://hylo-lang.org/)
- [Hylo GitHub Repository](https://github.com/hylo-lang/hylo)
- [PLSS 2025 Presentation](https://2025.ecoop.org/details/plss-2025-papers/12/Designing-Hylo-a-programming-language-for-safe-systems-programming)
- [DeepWiki: Hylo](https://deepwiki.com/hylo-lang/hylo)

### 3.2 Mutable Value Semantics Model

The core of Hylo's design is that **all types are value types**. There are no reference types,
no classes, no pointers in safe code. Every variable owns its value, and assignment always
creates an independent copy (logically; the compiler optimizes away unnecessary copies).

This means:

- No shared mutable state by construction.
- No data races possible in safe code.
- No reference cycles.
- No garbage collection or reference counting needed.
- Local reasoning about program behavior is always possible.

The key insight is that if all values are independent, the compiler can reason about their
lifetimes purely through the structure of the program, without needing the complex lifetime
annotations that Rust requires.

### 3.3 Ownership via Parameter Passing Conventions

Rather than using Rust-style lifetime annotations, Hylo encodes ownership through **parameter
passing conventions**. Every function parameter has an explicit convention:

**`let` (immutable borrow):**
```
fun print_value(_ x: let Int) {
  // x is read-only, caller retains ownership
  // Equivalent to Rust's &T
}
```
The `let` convention does not transfer ownership. The callee cannot store, return, or move the
parameter -- it can only read it. This provides the same guarantees as Rust's immutable borrow
(`&T`).

**`inout` (mutable borrow):**
```
fun increment(_ x: inout Int) {
  // x is mutable, caller retains ownership
  // Equivalent to Rust's &mut T
  x += 1
}
```
Arguments must be marked with `&` at the call site, and inout parameters must be unique: a
value cannot be passed as `inout` to two parameters simultaneously. This enforces the same
exclusivity rule as Rust's `&mut T`.

**`sink` (ownership transfer / consuming):**
```
fun take_ownership(_ x: sink String) {
  // x is moved into this function, caller loses access
  // Equivalent to Rust's T (move)
}
```
The `sink` convention transfers ownership. The caller's binding becomes invalid after the
call. Sink subscripts can destructure values and extract parts.

**`set` (initialization):**
```
fun initialize(_ x: set Int) {
  // x is uninitialized, function must initialize it
  // Similar to Swift's init or Rust's MaybeUninit
  x = 42
}
```
The `set` convention handles the case where a parameter is uninitialized and must be written
before use.

### 3.4 Closures and Capture Conventions

Hylo's closures use the same convention system for captures:

- **`let` capture**: The closure borrows the captured value immutably.
- **`inout` capture**: The closure borrows the captured value mutably.
- **`sink` capture**: The closure takes ownership of the captured value.

This is more explicit than both Swift (where capture semantics are implicit and reference-
counted for classes) and Rust (where the compiler infers `Fn`, `FnMut`, or `FnOnce` based on
usage).

### 3.5 Generics and Traits

Hylo uses **traits** (similar to Rust's traits or Swift's protocols) as the basis for generic
programming. All generics are resolved at compile time through monomorphization:

- No runtime type erasure.
- No witness tables or vtables for trait-based dispatch.
- Every generic instantiation produces specialized code.

This aligns closely with both Embedded Swift's and TinySwift's approach.

### 3.6 Compiler Architecture

The Hylo compiler is implemented in Swift and follows a multi-stage pipeline:

1. **Front end**: Parsing source code into an AST, scoping, and type checking.
2. **Middle end**: Emission of Hylo IR, analysis, and transformations.
3. **Back end**: Transpilation to LLVM IR, optimization, and code generation.

The use of LLVM as the backend means Hylo can theoretically target the same platforms as
TinySwift (ARM64, RISC-V, x86_64, WebAssembly), though the current implementation focuses
primarily on x86_64.

### 3.7 Comparison to Swift's ~Copyable / Move-Only Types

Swift introduced noncopyable types (`~Copyable`) in Swift 5.9, with significant enhancements
in Swift 6.0. Here is how Hylo's model compares:

| Aspect                         | Hylo                              | Swift ~Copyable                   |
|-------------------------------|-----------------------------------|-----------------------------------|
| Default behavior              | All types are value types         | Types are Copyable by default     |
| Opting out of copying         | Use `sink` convention             | Suppress with `~Copyable`         |
| Borrowing                     | `let` parameter convention        | `borrowing` keyword               |
| Consuming                     | `sink` parameter convention       | `consuming` keyword               |
| Mutable borrow                | `inout` parameter convention      | `inout` keyword                   |
| Lifetime annotations          | Not needed (structural)           | Not needed (structural)           |
| Integration with generics     | Full (traits are generic)         | Partial (added in Swift 6.0)      |
| Runtime enforcement            | Compile-time only                 | Compile-time only                 |
| Ecosystem maturity             | Research language                 | Production (iOS/macOS)            |

The key difference is philosophical: in Hylo, all types are inherently value types and the
ownership model flows naturally from value semantics. In Swift, noncopyable types are an
opt-in addition to a language that defaults to implicit copying.

**TinySwift's position:** TinySwift takes Hylo's philosophy (all types are value types,
ownership is explicit) but expresses it in Swift syntax. Where Hylo is a new language that
developers must learn from scratch, TinySwift lets existing Swift developers use familiar
syntax with ownership rules that are stricter but not alien.

### 3.8 Strengths and Weaknesses vs TinySwift

**Hylo Strengths:**
- Clean-slate design with no legacy compromises.
- Mutable value semantics is a principled, well-researched foundation.
- No ARC, no GC, no reference counting -- aligns with TinySwift's goals.
- Parameter passing conventions are elegant and easy to understand.
- Academic rigor: Dave Abrahams' deep knowledge of Swift internals and generic programming
  informs the design.

**Hylo Weaknesses:**
- **Not Swift-compatible**: Developers must learn a new language. The existing Swift ecosystem
  (tools, libraries, IDE support) is not available.
- **Immature implementation**: The compiler is in active development. Many language features
  are not yet implemented. The project has no production users.
- **Small community**: Limited documentation, few examples, no third-party libraries.
- **Single-target focus**: Current implementation primarily targets x86_64; embedded platform
  support is not a priority.
- **No C interop story yet**: For embedded systems, C interop is essential and Hylo does not
  yet have a mature FFI.

**TinySwift's advantages over Hylo:**
1. Swift syntax compatibility -- zero learning curve for Swift developers.
2. Built on the mature Swift compiler infrastructure (parser, SILGen, LLVM integration).
3. Explicit embedded platform targeting (ARM64, RISC-V, x86_64, WebAssembly).
4. C interop inherited from Swift's ClangImporter and `@c` attribute.
5. Larger potential community due to Swift familiarity.

### 3.9 Ideas to Borrow from Hylo

1. **Parameter convention naming**: Hylo's `let`/`inout`/`sink`/`set` conventions are clear
   and intuitive. TinySwift uses Swift's `borrowing`/`consuming`/`inout` keywords, which are
   less intuitive but maintain Swift compatibility.
2. **Structural lifetime reasoning**: Hylo demonstrates that a value-semantics-only language
   can avoid lifetime annotations entirely. TinySwift should aim for the same: if all types
   are value types, lifetimes follow structure without explicit annotation.
3. **Capture convention explicitness**: Hylo's explicit `let`/`inout`/`sink` captures for
   closures are cleaner than Swift's implicit capture behavior. TinySwift should consider
   requiring explicit capture conventions.
4. **The "independence" principle**: Hylo's guarantee that "the possible accesses to a
   function parameter are always visible in the body of that function" is a design principle
   TinySwift should adopt and enforce.

---

## 4. Rust no_std / Embedded Rust

### 4.1 Overview

Rust's ownership model is the most direct influence on TinySwift's design. The `no_std`
ecosystem demonstrates that a systems language with compile-time ownership enforcement can
succeed in embedded environments. The Rust Embedded Working Group has built a mature ecosystem
of crates, HAL traits, and board support packages that enable production embedded development.

Sources:
- [The Embedded Rust Book](https://docs.rust-embedded.org/book/intro/no-std.html)
- [Rust Embedded Working Group](https://github.com/rust-embedded/wg)
- [Awesome Embedded Rust](https://github.com/rust-embedded/awesome-embedded-rust)
- [Embedded Rust in 2025](https://markaicode.com/embedded-rust-iot-guide-2025/)

### 4.2 The Ownership Model in Embedded Contexts

Rust's ownership model operates identically in `no_std` and `std` environments. The core
rules are:

1. **Each value has exactly one owner.**
2. **When the owner goes out of scope, the value is dropped.**
3. **Values can be borrowed immutably (`&T`) or mutably (`&mut T`), but not both
   simultaneously.**
4. **Ownership can be transferred (moved).**

In embedded contexts, this model provides critical guarantees:

- **No use-after-free**: The compiler statically prevents accessing freed memory.
- **No double-free**: Each value is dropped exactly once.
- **No data races**: The borrow checker prevents concurrent mutable access.
- **Deterministic cleanup**: `Drop` implementations run at precisely defined points, which is
  essential for releasing hardware resources (GPIO pins, DMA channels, etc.).

### 4.3 The no_std Ecosystem: core vs std vs alloc

Rust's standard library is divided into three tiers:

**`core` (always available, no OS required):**
- Primitive types (`bool`, integers, floats)
- Slices, arrays, iterators
- `Option<T>`, `Result<T, E>`
- Basic traits (`Copy`, `Clone`, `Debug`, `Default`, `Drop`)
- Marker traits (`Send`, `Sync`, `Sized`)
- Atomic operations
- `core::fmt` (formatting -- but contributes to binary size)
- Mathematical operations
- No heap allocation, no I/O, no threads

**`alloc` (requires a global allocator, no OS required):**
- `Box<T>`, `Vec<T>`, `String`
- `Rc<T>`, `Arc<T>` (reference counting -- optional, not forced)
- `BTreeMap`, `BTreeSet`
- Requires the developer to provide a `#[global_allocator]`

**`std` (requires an OS):**
- Everything in `core` and `alloc`
- File I/O, networking, threading
- `HashMap` (requires random number generation)
- Process management

This three-tier split is a design that TinySwift should study carefully. TinySwift's
`tinyswift-builtins` module is analogous to Rust's `core` -- it provides fundamental types
without requiring heap allocation or an OS.

### 4.4 HAL Traits and the embedded-hal Ecosystem

The **embedded-hal** crate defines common traits for hardware abstraction (GPIO, I2C, SPI,
UART, etc.). These traits enable driver portability (a sensor driver works with any MCU
implementing the trait), ecosystem composition (BSPs implement traits; drivers consume them),
and compile-time dispatch (generics are monomorphized, no vtable cost). The result is hundreds
of portable driver crates across dozens of MCU families.

**Lesson for TinySwift:** TinySwift should define a similar protocol-based HAL pattern.
Since protocols are monomorphized, the same zero-cost abstraction is achievable.

### 4.5 Target Platform Support

Rust's embedded target support is extensive:

| Target Family       | Architectures                           | Tier   |
|---------------------|----------------------------------------|--------|
| ARM Cortex-M        | thumbv6m, thumbv7m, thumbv7em, thumbv8m | Tier 2 |
| ARM Cortex-A/R      | aarch64, armv7                          | Tier 2 |
| RISC-V              | riscv32i, riscv32imc, riscv32imac, riscv64gc | Tier 2 |
| x86_64              | x86_64-unknown-none                     | Tier 2 |
| WebAssembly         | wasm32-unknown-unknown, wasm32-wasi     | Tier 2 |
| AVR (Arduino)       | avr-unknown-gnu-atmega328              | Tier 3 |
| Xtensa (ESP32)      | xtensa-esp32-none-elf                   | Tier 3 |
| MSP430              | msp430-none-elf                         | Tier 3 |

All of TinySwift's target architectures (ARM64, RISC-V, x86_64, WebAssembly) are well-
supported by Rust. This means Rust is a direct competitor for the same embedded developer
audience.

### 4.6 Binary Size

Rust's binary size story for embedded is well-understood:

- **Minimal no_std binary** (LED blink on Cortex-M): ~200-500 bytes of flash.
- **With `core::fmt`**: Binary size jumps significantly (10-50 KB) because `core::fmt` uses
  trait objects internally and cannot be fully inlined.
- **Typical embedded application**: 10-100 KB depending on complexity.
- **Hello world (x86_64, stripped, opt-level=z)**: ~51 KB with aggressive optimization.

Optimization techniques include:
- `opt-level = "z"` for size optimization
- `lto = true` for link-time optimization
- `codegen-units = 1` for better whole-program optimization
- `panic = "abort"` to eliminate unwinding tables
- `strip = true` to remove debug symbols

**TinySwift comparison:** TinySwift should achieve comparable or better binary sizes because:
1. No runtime library linked by default (Rust's `core` is always present).
2. No formatting infrastructure unless explicitly used.
3. Full monomorphization with dead-code elimination.

### 4.7 Embedded Rust Working Group Achievements

The Embedded Rust Working Group has accomplished significant milestones:

- **Organizational structure**: Dedicated teams for ARM, RISC-V, HAL traits, tools, and
  documentation.
- **embedded-hal 1.0**: Stable release of the hardware abstraction layer traits, enabling
  ecosystem-wide compatibility.
- **probe-rs**: Unified debugging and flashing tool supporting multiple probe types.
- **defmt**: Highly efficient logging framework for embedded that minimizes binary size by
  deferring formatting to the host.
- **Embassy**: Async runtime for embedded Rust, demonstrating that async/await works in
  no_std environments.
- **Ferrocene**: Qualified Rust toolchain for safety-critical systems (automotive, aerospace).

### 4.8 What TinySwift Can Learn from Rust

**Core Lessons:**

1. **Ownership works in practice.** Rust has proven compile-time ownership is viable for real
   embedded systems, validating TinySwift's model.
2. **The core/alloc/std split is essential.** `tinyswift-builtins` must follow a layered
   philosophy: core types (no alloc) + optional allocator module.
3. **HAL traits enable ecosystem growth.** Standard hardware abstraction protocols are
   critical; without them, every board support package is an island.
4. **Binary size requires constant attention.** Rust's `core::fmt` bloat shows that even
   small stdlib decisions have outsized binary size impact.
5. **Async without an OS is valuable.** Embassy proves cooperative async works in embedded.
   TinySwift v2 should study its design.
6. **Ecosystem tooling matters as much as the language.** probe-rs, defmt, cargo-flash drive
   Embedded Rust adoption. TinySwift needs equivalent tooling.

**Specific Technical Ideas:**
- **`#[panic_handler]` pattern**: TinySwift's `__tinyswift_trap` serves the same purpose.
- **Linker script integration**: cortex-m-rt provides linker scripts and startup code.
  TinySwift should provide equivalent support.
- **Entry point attribute**: TinySwift could use `@_silgen_name("main")` or `@entry`.
- **Cargo-like build system**: SwiftPM may need embedded-specific enhancements.

### 4.9 Where TinySwift Differentiates from Embedded Rust

| Aspect                     | Embedded Rust                         | TinySwift                            |
|---------------------------|---------------------------------------|--------------------------------------|
| Syntax                    | Rust syntax (unique, steep curve)     | Swift syntax (familiar to millions)  |
| Learning curve            | High (lifetimes, borrow checker)      | Medium (ownership without lifetimes) |
| Lifetime annotations      | Required for complex cases            | Not needed (value types only)        |
| Error messages             | Improving but still complex           | Can leverage Swift's error quality   |
| IDE support               | rust-analyzer (excellent)             | SourceKit-LSP (good)                 |
| Ecosystem size            | Large and growing                     | Nonexistent (new project)            |
| Target audience           | Systems programmers                   | Swift/iOS developers going embedded  |
| Async story               | Embassy (mature)                      | Not in v1                            |

---

## 5. Carbon Language (Google)

### 5.1 Overview

Carbon is an experimental programming language being developed by Google as a potential
successor to C++. Announced in July 2022 at CppNorth, Carbon aims to provide a modern,
memory-safe language that maintains seamless interoperability with existing C++ codebases.

As of early 2026, Carbon remains firmly experimental. The planned MVP (version 0.1) has been
pushed to late 2026 at the earliest, partly due to the addition of a memory safety design to
the milestone. A production-ready 1.0 release is not expected before 2028.

Sources:
- [Carbon Language GitHub](https://github.com/carbon-language/carbon-lang)
- [Carbon Language Documentation](https://docs.carbon-lang.dev/)
- [Carbon Roadmap](https://github.com/carbon-language/carbon-lang/blob/trunk/docs/project/roadmap.md)
- [Carbon is not a programming language (sort of)](https://herecomesthemoon.net/2025/02/carbon-is-not-a-language/)

### 5.2 Design Goals

Carbon's primary design goals are:

1. **C++ interoperability**: Zero-overhead bidirectional interop with existing C++ code. This
   is Carbon's primary differentiator and raison d'etre.
2. **Modern generics**: A checked generics system that avoids C++ template pitfalls while
   remaining compatible with C++ template migration.
3. **Memory safety**: Compile-time guarantees following Rust's approach (type-system-based,
   no GC or RC overhead).
4. **Performance matching C++**: No runtime overhead compared to equivalent C++ code.
5. **Toolability**: Designed for excellent IDE and tool support from the start.

### 5.3 Generics: Checked Generics and Templates

Carbon's approach to generics is one of its most interesting design decisions. It supports
**two** generic programming paradigms:

**Checked Generics (preferred):**
- Type parameters are constrained by interfaces (similar to Rust traits or Swift protocols).
- The generic definition is fully type-checked without instantiation.
- Error messages point to the definition or the call site, never to the instantiation.
- Compilation is faster because each definition is checked once, not per-instantiation.
- Code generation can be monomorphized or use dynamic dispatch as an optimization choice.

```carbon
fn PrintIt[T:! Printable](x: T) {
  x.Print();
}
```

**Templates (for C++ migration):**
- Type parameters are not constrained at definition time.
- Type checking happens during instantiation (like C++ templates).
- Required for interop with C++ template-heavy code.
- Can be incrementally migrated to checked generics.

```carbon
fn LegacyCppInterop[template T:! type](x: T) {
  x.SomeCppMethod();  // Only checked when instantiated
}
```

**Relevance to TinySwift:** Carbon's checked generics model validates the approach TinySwift
takes (protocols as constraints, monomorphized at compile time). However, Carbon's dual
checked/template system is more complex than what TinySwift needs. TinySwift only needs the
checked generics path since it has no C++ interop requirement.

### 5.4 Memory Management

Carbon's memory management strategy is still under active design (as of 2025-2026). The
planned approach:

1. **No garbage collection**: Carbon will match C++'s memory model for zero-overhead interop.
2. **No mandatory reference counting**: Unlike Swift, Carbon will not use ARC.
3. **Type-system-based safety**: The plan is to follow Rust's direction -- use the type system
   to enforce memory safety at compile time.
4. **Unsafe escape hatch**: Like Rust, Carbon will allow `unsafe` blocks for cases where the
   type system is too restrictive.

The memory safety design is still being developed, which is one reason the 0.1 milestone was
delayed. The Carbon team has acknowledged that this is one of the hardest problems in language
design and that they need to get it right.

**Relevance to TinySwift:** Carbon's memory safety challenges validate TinySwift's decision
to adopt Rust's proven ownership model rather than designing a novel system. TinySwift
benefits from years of Rust's experience with ownership and borrowing semantics.

### 5.5 Current Status and Maturity

As of early 2026: design documents in progress but incomplete, explorer tool (interpreter)
only, no production compiler, no self-hosting, no standard library, no production users.
Memory safety design is in progress. C++ interop is demo-quality. Google-led with a small
open-source contributor base. Only targets x86_64 via the explorer tool.

### 5.6 Relevance to TinySwift

Carbon's relevance is primarily as a **cautionary tale and validation**. Google's investment
validates the need for safe languages beyond C++, and Carbon's checked generics design
validates monomorphization. However, Carbon has been in development since 2022 and is still
not usable -- TinySwift must ship early. Carbon's scope creep (adding memory safety to 0.1)
delayed the project by a year. Carbon targets desktop/server C++ codebases, not embedded, and
its dual generics model is unnecessary for TinySwift.

---

## 6. Zig

### 6.1 Overview

Zig is a systems programming language designed as a practical alternative to C. It emphasizes
**simplicity, explicitness, and no hidden control flow or memory allocations**. Zig has gained
significant traction in the embedded and systems programming community, with version 1.0
expected in 2026.

Zig is particularly notable for its `comptime` feature (compile-time code execution), its
first-class C interop, and its ability to produce extremely small binaries. It is the closest
competitor to TinySwift in the embedded space in terms of philosophy (though not syntax).

Sources:
- [Zig Programming Language](https://ziglang.org/)
- [Zig Documentation](https://ziglang.org/documentation/master/)
- [Zig Devlog 2025](https://ziglang.org/devlog/2025/)
- [Zig Build System](https://ziglang.org/learn/build-system/)

### 6.2 Design Philosophy for Embedded

Zig's embedded philosophy: **make the simple thing simple, with no hidden costs**.

- **No hidden allocations**: Functions that allocate take an `Allocator` parameter explicitly.
  No global allocator, no implicit heap usage, no secret allocations in the stdlib.
- **No hidden control flow**: No operator overloads, no implicit conversions, no hidden
  function calls. What you see is what executes.
- **No runtime**: `freestanding` target mode requires only hardware -- no OS, no libc.
- **Explicit error handling**: Error unions (`!T`) with `try` for propagation. Errors are
  values, not exceptions. No hidden unwinding.

### 6.3 Comptime: Compile-Time Code Execution

Zig's `comptime` keyword allows arbitrary code to execute during compilation, replacing C
macros, C++ templates/constexpr, and Rust's procedural macros. Benefits for embedded:
register layouts and memory maps computed at compile time, lookup tables generated and
embedded in the binary, generic code monomorphized through comptime parameters, and minimal
binary size (computed values embedded directly, no runtime computation code).

Swift has some compile-time evaluation, and Embedded Swift's monomorphization achieves
similar code-generation benefits. However, Zig's `comptime` is more general. TinySwift could
benefit from enhanced compile-time evaluation as a post-v1 consideration.

### 6.4 C Interop Without Runtime Overhead

Zig has first-class C interoperability: direct C header import (no binding generator needed),
ABI-compatible function calls in both directions, built-in C compilation (via Clang), and
cross-compilation of C code for any LLVM target. A Zig project can import C driver libraries
directly, call C functions with zero overhead, and gradually migrate C to Zig one function at
a time.

**Lesson for TinySwift:** TinySwift's C interop (via `@c` and limited ClangImporter) should
aim for similar seamlessness. Embedded adoption requires using existing C BSPs and drivers.

### 6.5 Binary Size

Zig produces extremely small binaries: ~5-10 KB for hello world (ReleaseSmall, stripped,
x86_64), ~4 KB on Windows, ~425 bytes for a minimal echo utility. Freestanding embedded
binaries are comparable to C. This is achieved through no default runtime, no exception
tables, no RTTI/metadata, and effective dead code elimination.

**TinySwift comparison:** TinySwift should be competitive since both produce freestanding
binaries with no runtime. The risk is that Swift's compilation model (SIL, IRGen) may
introduce overhead that Zig's simpler pipeline avoids.

### 6.6 Build System

Zig uses `build.zig` files (written in Zig) as its build system. Advantages: single language
for build scripts, cross-compilation by default (target is a parameter), reproducible builds
with no ambient dependencies, and built-in C/C++ compilation. TinySwift will likely use
SwiftPM, which is less mature for embedded. SwiftPM plugins or custom tooling for linker
scripts and flash programming will be needed.

### 6.7 Async Support

Zig removed its original async/await and redesigned it from scratch. Async returns in Zig
0.16.0 with cooperative coroutines integrated with I/O, no hidden heap allocation, and
freestanding compatibility. TinySwift v1 excludes async, but v2 should study Zig's approach
alongside Embassy (Rust) and Embedded Swift's cooperative executor.

### 6.8 What Zig Lacks That TinySwift Provides

While Zig is excellent for embedded systems, it has deliberate design choices that TinySwift
addresses differently:

| Zig Design Choice                          | TinySwift Alternative                         |
|-------------------------------------------|-----------------------------------------------|
| No type-level ownership enforcement       | Compile-time ownership checking               |
| Manual memory management (explicit free)  | Automatic via ownership (drop at scope end)   |
| No RAII pattern                           | Struct `deinit` provides RAII                 |
| Minimal type system (no traits/protocols) | Protocol-based generic programming            |
| No sum types (tagged unions only)         | Full enum with associated values              |
| Error handling via error unions            | Typed throws with `do`/`try`/`catch`          |
| Loose type safety for embedded C interop  | Strict typing with explicit unsafe boundaries |

The fundamental difference is that **Zig trusts the programmer** (providing tools for
correctness but not enforcing it at the type level), while **TinySwift trusts the compiler**
(enforcing correctness through the type system and ownership model).

### 6.9 Ideas to Borrow from Zig

1. **Explicit allocator passing**: Zig's pattern of passing allocators as parameters is
   cleaner than global allocators. TinySwift's optional bump allocator could follow this
   pattern.
2. **Freestanding standard library**: Zig's ability to use standard library functionality
   even in freestanding mode (by providing minimal OS abstractions) is a model for
   `tinyswift-builtins`.
3. **Cross-compilation simplicity**: Zig makes cross-compilation a first-class, trivial
   operation. TinySwift should aim for the same developer experience.
4. **Build-system-as-language**: While TinySwift will use SwiftPM, the principle of writing
   build scripts in the same language as the project is worth pursuing.
5. **Compile-time computation**: Zig's `comptime` demonstrates the value of pushing
   computation to compile time. TinySwift should explore expanding Swift's compile-time
   evaluation capabilities.

---

## 7. Comparison Matrix

### 7.1 Ownership Model

| Dimension          | TinySwift           | Embedded Swift       | Hylo                | Embedded Rust       | Carbon             | Zig                |
|--------------------|---------------------|----------------------|---------------------|---------------------|--------------------|--------------------|
| Ownership model    | Affine, move-default| ARC (classes), copy (values) | Mutable value semantics | Affine, move-default | TBD (Rust-like)  | Manual alloc/free  |
| Implicit copies    | Compile error       | Allowed              | Allowed (value copy)| Compile error (non-Copy) | TBD           | N/A                |
| Lifetime annot.    | Not needed          | Not needed (ARC)     | Not needed          | Required (complex)  | TBD                | N/A (manual)       |

### 7.2 Generics Approach

| Dimension          | TinySwift           | Embedded Swift       | Hylo                | Embedded Rust       | Carbon             | Zig                |
|--------------------|---------------------|----------------------|---------------------|---------------------|--------------------|--------------------|
| Mechanism          | Protocols, monomorphized | Protocols, monomorphized | Traits, monomorphized | Traits, monomorphized | Checked + templates | Comptime params |
| Runtime metadata   | None                | None (embedded mode) | None                | None (no_std)       | None (planned)     | None               |
| Witness/vtables    | None                | None (embedded mode) | None                | Optional (dyn Trait)| Both (planned)     | None               |
| Type erasure       | Not supported       | Class-bound only     | Not supported       | dyn Trait (opt-in)  | TBD                | anytype/comptime   |

### 7.3 Runtime Requirements

| Dimension          | TinySwift           | Embedded Swift       | Hylo                | Embedded Rust       | Carbon             | Zig                |
|--------------------|---------------------|----------------------|---------------------|---------------------|--------------------|--------------------|
| Runtime library    | Optional (trap only)| Minimal (ARC, alloc) | Minimal (LLVM)      | core (zero overhead)| TBD                | None (freestanding) |
| Heap allocator     | Optional bump alloc | Required (classes)   | Impl-dependent      | Optional (#[global_allocator]) | TBD   | Explicit (param)   |
| OS required        | No                  | No                   | No (planned)        | No                  | TBD                | No                 |
| GC or RC           | Neither             | ARC                  | Neither             | Neither (opt-in Rc) | Neither (planned)  | Neither            |

### 7.4 Binary Size

| Metric              | TinySwift (target) | Embedded Swift      | Hylo   | Embedded Rust        | Carbon | Zig                |
|---------------------|---------------------|---------------------|--------|----------------------|--------|--------------------|
| Minimal binary      | ~200 B - 1 KB      | Few KB              | N/A    | ~200-500 B (Cortex-M)| N/A   | ~400 B - 4 KB      |
| Typical embedded    | 1-50 KB             | 5-100 KB            | N/A    | 10-100 KB            | N/A    | Comparable to C     |
| Hello world (x86)   | ~1-5 KB             | ~5-20 KB            | N/A    | ~51 KB (min-sized)   | N/A    | ~5-10 KB            |
| Formatting impact   | Not included default| Included (6.3 fix)  | N/A    | core::fmt ~10-50 KB  | N/A    | Minimal (comptime)  |

### 7.5 Target Platforms

| Platform           | TinySwift     | Embedded Swift        | Hylo          | Embedded Rust    | Carbon        | Zig           |
|--------------------|---------------|-----------------------|---------------|------------------|---------------|---------------|
| ARM Cortex-M       | Planned       | Supported (STM32, RP2040, nRF) | Not targeted | Tier 2    | Not targeted  | Supported     |
| ARM64              | Yes (primary) | Supported             | Not targeted  | Tier 2           | Not targeted  | Supported     |
| RISC-V             | Yes (32/64)   | Supported (ESP32-C6)  | Not targeted  | Tier 2           | Not targeted  | Supported     |
| x86_64             | Yes           | Supported             | Primary       | Tier 1           | Primary       | Supported     |
| WebAssembly        | Yes           | No (SwiftWasm separate)| Not targeted | Tier 2           | Not targeted  | Supported     |

### 7.6 Maturity and Ecosystem

| Metric             | TinySwift     | Embedded Swift        | Hylo          | Embedded Rust    | Carbon        | Zig           |
|--------------------|---------------|-----------------------|---------------|------------------|---------------|---------------|
| Status             | Design phase  | Production (Apple)    | Research      | Production       | Experimental  | Pre-1.0 (2026)|
| First release      | TBD           | 2024 (Swift 6)        | N/A           | ~2018 (stable)   | TBD (~2026)   | 2020 (0.1)    |
| Package manager    | SwiftPM       | SwiftPM               | None          | Cargo            | Bazel         | build.zig     |
| Production users   | None          | Apple (Secure Enclave) | None         | Many (auto, aero)| None          | Some (Uber, Bun) |
| Community size     | 0             | Medium                | Small (~10)   | Large (thousands)| Small (~100)  | Medium (growing)|

### 7.7 Learning Curve

| Audience            | TinySwift           | Embedded Swift      | Hylo               | Embedded Rust      | Carbon             | Zig                |
|---------------------|---------------------|---------------------|--------------------|--------------------|--------------------|---------------------|
| Swift developers    | Low                 | Low                 | Medium (new lang)  | High (new lang)    | Medium             | Medium              |
| Rust developers     | Medium              | Medium              | Medium             | Low                | Medium             | Medium              |
| C/C++ developers    | Medium-High         | Medium-High         | High               | Medium-High        | Low-Medium         | Low                 |
| Embedded engineers  | Medium              | Medium              | High               | Medium             | N/A (not ready)    | Low-Medium          |

### 7.8 Interop and Build

| Dimension          | TinySwift           | Embedded Swift       | Hylo                | Embedded Rust       | Carbon             | Zig                |
|--------------------|---------------------|----------------------|---------------------|---------------------|--------------------|--------------------|
| C interop          | Yes (@c, ClangImporter) | Yes (improving 6.3) | Planned          | Yes (extern "C")    | Yes (+ C++)        | Yes (first-class)  |
| C++ interop        | No                  | No (embedded mode)   | No                  | Limited (cxx crate) | Yes (primary goal) | Yes (via C ABI)    |
| Inline assembly    | Via LLVM            | Via LLVM             | Not yet             | asm! macro          | Not yet            | Built-in           |
| Build system       | SwiftPM (adapted)   | SwiftPM / CMake      | CMake               | Cargo               | Bazel              | build.zig          |
| Cross-compilation  | LLVM target triple  | LLVM target triple   | N/A                 | --target flag       | Bazel platforms    | Built-in (1st class)|

### 7.9 Async Support

| Dimension          | TinySwift           | Embedded Swift       | Hylo                | Embedded Rust       | Carbon             | Zig                |
|--------------------|---------------------|----------------------|---------------------|---------------------|--------------------|--------------------|
| Async/await        | Not in v1           | Cooperative executor | Not yet             | Embassy (mature)    | Not yet            | Returning in 0.16  |
| Hidden heap alloc  | N/A                 | Possible (task alloc)| N/A                 | No (Embassy no_alloc)| N/A               | No (by design)     |

---

## 8. Strategic Positioning

### 8.1 Unique Value Proposition

TinySwift's unique value proposition sits at the intersection of three properties that no
other project currently combines:

```
                    Swift Syntax Compatibility
                           /    \
                          /      \
                         /        \
                        /  TinySwift\
                       /    occupies  \
                      /   this space   \
                     /                  \
    Rust-Style      /____________________\     Zero-Runtime
    Ownership                                  Embedded Target
```

**1. Swift Syntax Compatibility**: Access to millions of Swift developers, existing IDE
support (Xcode, VS Code + SourceKit-LSP), and documentation. No other embedded project offers
this. Embedded Swift requires ARC/runtime. Hylo has different syntax. Rust, Carbon, Zig
require learning new languages.

**2. Rust-Style Ownership Without Lifetime Annotations**: Value-type-only restriction means
lifetimes follow program structure without annotation. Significant learning curve advantage
over Rust, especially for developers from Swift, Python, or other high-level languages.

**3. Zero-Runtime Embedded Targeting**: Freestanding binaries requiring only
`__tinyswift_trap`. Same category as Zig and bare-metal Rust. Embedded Swift requires a
runtime for ARC; Carbon has no embedded story; Hylo does not target embedded.

### 8.2 Target Audience

TinySwift targets three primary audiences:

**Primary: Swift/iOS Developers Moving to Embedded**

The largest audience is the millions of Swift developers (estimated 4-5 million as of 2025)
who want to program embedded systems but find C too low-level and Rust too different.
TinySwift lets them use the language they know, with additional ownership rules that are
strict but expressed in familiar syntax (`borrowing`, `consuming`, `inout`).

Use cases:
- iOS engineers building companion firmware for Apple hardware products.
- Swift developers building IoT prototypes.
- Educators teaching embedded systems to students who already know Swift.

**Secondary: Embedded Engineers Seeking Better Safety**

Embedded engineers currently using C who want memory safety without the complexity of Rust's
borrow checker. TinySwift offers:
- A simpler ownership model than Rust (no lifetime annotations).
- Better type safety than C (optionals, enums, generics).
- Comparable binary size and performance to C.

**Tertiary: WebAssembly Developers**

Developers building WebAssembly modules who want a high-level language with zero runtime
overhead. TinySwift's WebAssembly target produces minimal `.wasm` files without a garbage
collector or runtime, suitable for edge computing, serverless functions, and browser plugins.

### 8.3 Gaps in the Market

TinySwift fills several identifiable gaps:

**Gap 1: Swift for Embedded Without ARC**

Embedded Swift proves there is demand for Swift on embedded platforms. But many embedded
developers are uncomfortable with ARC's unpredictable timing and hidden costs. TinySwift
removes ARC entirely, providing deterministic resource management.

**Gap 2: Rust Ownership in Familiar Syntax**

Rust's ownership model is excellent but attached to a language with a steep learning curve.
Many developers who would benefit from ownership-based safety are deterred by Rust's syntax,
lifetime annotations, and macro system. TinySwift offers the safety benefits in more
accessible syntax.

**Gap 3: Value-Type-Only Systems Language**

Hylo demonstrates the theoretical value of a value-type-only language, but it is an academic
project. TinySwift brings this idea to a production-oriented context with embedded platform
support and a mature compiler backend.

**Gap 4: WebAssembly with Ownership**

Most WASM languages require a GC (Go, Dart), a runtime (SwiftWasm), or manual memory
management (C, Zig). TinySwift offers ownership-based memory management with no runtime.

### 8.4 Competitive Threats

1. **Embedded Swift improves enough**: If Apple adds a no-ARC mode, WebAssembly support, and
   better binary size optimization, TinySwift's differentiation narrows. However, Apple is
   unlikely to remove ARC/classes (breaking full Swift compatibility).
2. **Rust's ecosystem moat**: Embedded Rust has a multi-year head start with mature tooling
   (probe-rs, defmt, Embassy) and extensive crate ecosystem. TinySwift must build equivalent
   tooling to compete.
3. **Zig 1.0 release** (expected 2026): Zig's C interop, minimal runtime, and cross-
   compilation make it strong in TinySwift's target market. TinySwift's advantage is type-
   level ownership enforcement, which Zig deliberately omits.
4. **Carbon catches up**: Distant threat -- Carbon's 1.0 is after 2028 and targets
   desktop/server, not embedded.
5. **Swift itself evolves**: `~Copyable`, `borrowing`, `consuming` may eventually make full
   Swift viable for embedded without ARC. A "strict ownership" mode would threaten TinySwift.

### 8.5 Defensibility

1. **Purity of model**: No compromise between ARC and ownership -- simpler reasoning.
2. **Binary size**: No runtime means smaller binaries than any competitor requiring one.
3. **Speed of adoption**: Swift developers start immediately; only ownership rules are new.
4. **Narrow focus**: Targeting only embedded + WebAssembly avoids generality constraints.

---

## 9. Lessons Learned

### 9.1 Lessons from Embedded Swift

1. **Subset, not dialect**: Embedded Swift ensures any valid embedded code also compiles under
   full Swift. TinySwift should maintain this property for portability.
2. **Monomorphization works at scale**: Apple uses it in the Secure Enclave. TinySwift can
   confidently adopt full monomorphization as its generics strategy.
3. **C interop is essential**: Swift 6.3's `@c` attribute and MMIO package demonstrate that
   embedded adoption requires clean C FFI from day one.
4. **Linker integration matters**: `@section`, `@used`, `@export` solve real problems (ISR
   tables, memory regions). TinySwift should adopt these attributes.
5. **Binary size must be actively managed**: Apple wrote custom float printing to avoid bloat.
   TinySwift must audit every builtin for size impact; formatting must be opt-in.
6. **Diagnostics drive adoption**: Embedded Swift's warning group for incompatible constructs
   is a good model. TinySwift should provide clear errors for unsupported features.
7. **ARC is the biggest minimalism blocker**: The Embedded Swift runtime exists primarily for
   ARC. Removing it (as TinySwift does) eliminates the largest runtime dependency.
8. **WebAssembly is a gap**: Embedded Swift does not target WASM. TinySwift should prioritize
   it as a first-class target.

### 9.2 Lessons from Hylo

1. **Value semantics replace ownership annotations**: If all types are values, lifetimes are
   structural. TinySwift's value-type-only design avoids lifetime annotations entirely.
2. **Parameter conventions are the key abstraction**: Hylo's let/inout/sink/set cleanly
   encode ownership. TinySwift leverages Swift's `borrowing`/`consuming`/`inout` equivalently.
3. **Academic rigor matters**: Hylo's research-backed design builds confidence. TinySwift
   should formally specify its ownership rules.
4. **New syntax is a barrier**: Hylo's biggest weakness is requiring developers to learn a new
   language. TinySwift's use of Swift syntax is validated.
5. **Capture conventions should be explicit**: Hylo requires explicit capture annotations for
   closures. TinySwift should consider the same to prevent surprise ownership transfers.

### 9.3 Lessons from Embedded Rust

1. **Ownership works in production**: Rust has proven compile-time ownership is practical for
   real embedded systems, validating TinySwift's model.
2. **core/alloc/std layering is essential**: `tinyswift-builtins` should follow a similar
   layered approach: core types (no alloc) + optional allocator module.
3. **HAL traits create ecosystems**: embedded-hal enabled hundreds of interoperable drivers.
   TinySwift should define standard hardware abstraction protocols early.
4. **Tooling matters as much as the language**: probe-rs, defmt, and cargo-flash drive
   adoption. TinySwift needs equivalent tooling investment.
5. **core::fmt is a binary size trap**: Formatting uses trait objects internally, causing
   bloat. TinySwift's formatting should be a separate, optional module.
6. **Lifetime annotations are the biggest learning barrier**: TinySwift's elimination of
   lifetimes (via value-type-only restriction) is a key differentiator.
7. **Async for embedded is valuable**: Embassy demonstrates cooperative async without OS or
   heap. TinySwift v2 should study this design.
8. **Safety-critical certification is a market**: Ferrocene (ISO 26262) shows commercial
   value. TinySwift should consider this as a long-term goal.
9. **Cross-compilation must be trivial**: `cargo build --target` just works. TinySwift should
   make cross-compilation a single-flag operation.

### 9.4 Lessons from Carbon

1. **Scope creep delays shipping**: Adding memory safety pushed Carbon's 0.1 by a year.
   TinySwift must resist feature additions beyond the core scope.
2. **Checked generics are the right model**: Carbon validates that checked generics provide
   better diagnostics and faster compilation than templates.
3. **C++ interop makes everything harder**: TinySwift's decision to drop ObjC interop and
   limit to clean C FFI is wise.
4. **You need users early**: Carbon has been in development 4 years without production users.
   TinySwift should get a minimal working subset to developers quickly.
5. **Memory safety design is hard**: Carbon's struggle validates adopting Rust's proven model
   rather than designing a novel system from scratch.

### 9.5 Lessons from Zig

1. **Explicitness wins in embedded**: No hidden allocations or control flow. TinySwift should
   make every allocation visible; the bump allocator should require explicit opt-in.
2. **First-class cross-compilation is essential**: Zig's single-binary cross-compiler is a
   killer feature. TinySwift must support trivial cross-compilation.
3. **Compile-time computation is powerful**: `comptime` enables zero-cost abstractions.
   TinySwift should explore enhanced compile-time evaluation post-v1.
4. **C interop must be seamless**: Zig imports C headers directly. TinySwift's `@c` +
   limited ClangImporter should aim for similar frictionlessness.
5. **Binary size is a feature**: Zig's 4-10 KB hello worlds set expectations. TinySwift must
   benchmark against Zig; significantly larger binaries would deter adoption.
6. **Allocator-as-parameter pattern**: Passing allocators explicitly is more embedded-friendly
   than a global allocator. TinySwift's bump allocator could follow this pattern.
7. **Async removal and redesign is acceptable**: Zig removed async, redesigned it, and
   brought it back better. Excluding async from TinySwift v1 is the right call.

### 9.6 Cross-Cutting Themes

1. **Ship early, iterate fast**: Carbon and Hylo show the risk of extended design without
   users. Embedded Swift and Rust gained traction by shipping usable tools early.
2. **Binary size is non-negotiable**: Every successful embedded language achieves small
   binaries. TinySwift's zero-runtime design must be validated and continuously monitored.
3. **Ecosystem matters more than the language**: Rust won embedded via cargo, embedded-hal,
   probe-rs, defmt, and Embassy -- not syntax. TinySwift must invest in tooling.
4. **C interop is table stakes**: Every successful embedded language has excellent C interop.
   TinySwift's FFI must be clean, documented, and low-friction.
5. **Ownership without lifetimes is the sweet spot**: Restricting to value types enables
   ownership safety without lifetime annotations -- easier than Rust, safer than C/Zig, more
   predictable than ARC. This should be TinySwift's primary marketing message.

---

## 10. Sources & References

### Embedded Swift
- [Embedded Swift Vision Document (swift-evolution)](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md)
- [Embedded Swift Improvements Coming in Swift 6.3 (Swift.org Blog)](https://www.swift.org/blog/embedded-swift-improvements-coming-in-swift-6.3/)
- [Go Small with Embedded Swift -- WWDC24 (Apple Developer)](https://developer.apple.com/videos/play/wwdc2024/10197/)
- [Swift 6 Introduces Embedded Swift (InfoQ)](https://www.infoq.com/news/2024/07/embedded-swift/)
- [Embedded Swift: A Modern Approach to Low-Level Programming (freeCodeCamp)](https://www.freecodecamp.org/news/embedded-swift-a-modern-approach-to-low-level-programming/)
- [Get Started with Embedded Swift on ARM and RISC-V (Swift.org)](https://www.swift.org/blog/embedded-swift-examples/)
- [Embedded Swift Getting Started (Swift.org)](https://www.swift.org/get-started/embedded/)
- [GSoC 2025: Swift for Embedded Linux (Swift Forums)](https://forums.swift.org/t/gsoc-2025-swift-for-embedded-linux/79031)
- [Existentials in Embedded Swift (Swift Documentation)](https://docs.swift.org/embedded/documentation/embedded/existentials/)

### Hylo (formerly Val)
- [Hylo Language Website](https://hylo-lang.org/)
- [Hylo GitHub Repository](https://github.com/hylo-lang/hylo)
- [DeepWiki: Hylo Language](https://deepwiki.com/hylo-lang/hylo)
- [Designing Hylo -- PLSS 2025 (ECOOP 2025)](https://2025.ecoop.org/details/plss-2025-papers/12/Designing-Hylo-a-programming-language-for-safe-systems-programming)
- [Hylo Object Model for Swift Designers (GitHub Documentation)](https://github.com/hylo-lang/Documentation/blob/main/object-model-for-swift-designers.md)
- [Hylo Functions and Methods (Language Tour)](https://docs.hylo-lang.org/language-tour/functions-and-methods)
- [Ruminating about Mutable Value Semantics](https://www.scattered-thoughts.net/writing/ruminating-about-mutable-value-semantics/)

### Embedded Rust
- [The Embedded Rust Book](https://docs.rust-embedded.org/book/intro/no-std.html)
- [Rust Embedded Working Group (GitHub)](https://github.com/rust-embedded/wg)
- [Awesome Embedded Rust](https://github.com/rust-embedded/awesome-embedded-rust)
- [Embedded Rust in 2025 IoT Guide](https://markaicode.com/embedded-rust-iot-guide-2025/)
- [The Embedonomicon](https://docs.rust-embedded.org/embedonomicon/)
- [Nine Rules for Running Rust on Embedded Systems](https://medium.com/data-science/nine-rules-for-running-rust-on-embedded-systems-b0c247ee877e)
- [Rust no_std Deep Dive (Leapcell)](https://leapcell.io/blog/rust-without-the-standard-library-a-deep-dive-into-no-std-development)
- [Making Library Code no_std Compatible (Effective Rust)](https://www.lurklurk.org/effective-rust/no-std.html)
- [Minimizing Rust Binary Size (GitHub)](https://github.com/johnthagen/min-sized-rust)
- [1160 PRs to Improve Rust in 2025 (Kobzol's Blog)](https://kobzol.github.io/rust/rustc/2026/01/05/my-rust-contributions-in-2025.html)

### Carbon Language
- [Carbon Language GitHub Repository](https://github.com/carbon-language/carbon-lang)
- [Carbon Language Documentation](https://docs.carbon-lang.dev/)
- [Carbon Roadmap (GitHub)](https://github.com/carbon-language/carbon-lang/blob/trunk/docs/project/roadmap.md)
- [Carbon Generics Goals (Carbon Docs)](https://docs.carbon-lang.dev/docs/design/generics/goals.html)
- [Carbon is Not a Programming Language (Sort Of)](https://herecomesthemoon.net/2025/02/carbon-is-not-a-language/)
- [Carbon Aims to Fix C++ Memory Safety](https://develop.secure.software/carbon-aims-to-fix-c-memory-safety-and-other-big-flaws)
- [Carbon FAQ (GitHub)](https://github.com/carbon-language/carbon-lang/blob/trunk/docs/project/faq.md)
- [Carbon Safety Milestones PR #4880](https://github.com/carbon-language/carbon-lang/pull/4880/files)

### Zig
- [Zig Programming Language](https://ziglang.org/)
- [Zig Documentation (Master)](https://ziglang.org/documentation/master/)
- [Zig Devlog 2025](https://ziglang.org/devlog/2025/)
- [Zig Build System](https://ziglang.org/learn/build-system/)
- [Zig Overview](https://ziglang.org/learn/overview/)
- [Zig Cross-Compilation Guide](https://zig.guide/build-system/cross-compilation/)
- [Async/Await Returns to Zig](https://dev.to/barddoo/asyncawait-is-finally-back-in-zig-23hi)
- [Zig New Async I/O (Loris Cro's Blog)](https://kristoff.it/blog/zig-new-async-io/)
- [Zig Comptime Changes Systems Programming](https://medium.com/beyond-localhost/zigs-comptime-changes-systems-programming-i-ported-c-code-to-prove-it-a7b2ef56521d)
- [Smallest Zig Binaries (GitHub)](https://github.com/pts/pts-hello-zig)
- [Zig, the Small Language (zserge)](https://zserge.com/posts/zig-the-small-language/)

### Swift Ownership Features
- [Noncopyable Structs and Enums (SE-0390)](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0390-noncopyable-structs-and-enums.md)
- [Parameter Ownership Modifiers (SE-0377)](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md)
- [Consume Noncopyable Types -- WWDC24](https://developer.apple.com/videos/play/wwdc2024/10170/)
- [Noncopyable Types Upgrades in Swift 6.0](https://www.hackingwithswift.com/swift/6.0/noncopyable-upgrades)

---

*This document was prepared as part of the TinySwift research project, Task 6.
All information was gathered from publicly available sources as cited above.
Last updated: 2026-03-09.*
