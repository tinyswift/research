# TinySwift Research Task 3: ARC Removal & Ownership Model Design

**Project:** TinySwift — A stripped-down Swift compiler fork
**Scope:** Complete ARC removal, Rust-style ownership model, static lifetime enforcement
**Fork Base:** `swift-6.1-RELEASE` tag from `swiftlang/swift`
**Date:** 2026-03-09
**Status:** Research Phase
**Difficulty:** HIGHEST — This is the most architecturally invasive change in TinySwift

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [ARC Pipeline Deep Trace](#2-arc-pipeline-deep-trace)
3. [SIL Instruction Classification](#3-sil-instruction-classification)
4. [TinySwift Ownership Model Formal Specification](#4-tinyswift-ownership-model-formal-specification)
5. [Ownership Checker Design](#5-ownership-checker-design)
6. [ARC Removal Implementation Strategy](#6-arc-removal-implementation-strategy)
7. [Interaction with Other Subsystems](#7-interaction-with-other-subsystems)
8. [Testing Strategy](#8-testing-strategy)
9. [Appendix: SIL Ownership Quick Reference](#9-appendix-sil-ownership-quick-reference)

---

## 1. Executive Summary

### 1.1 What ARC Is in Swift

Automatic Reference Counting (ARC) is Swift's primary memory management mechanism for
heap-allocated objects (class instances). Every `class` instance carries an inline reference
count (stored in the `HeapObject` header). The compiler inserts `retain` and `release`
operations at SIL level, optimizes redundant pairs away, lowers them to runtime calls
(`swift_retain`/`swift_release`), and the runtime atomically increments/decrements the
refcount, deallocating when it reaches zero.

ARC pervades the compiler:
- **SILGen** (`lib/SILGen/`) emits `strong_retain`, `strong_release`, `copy_value`,
  `destroy_value` for reference-typed values
- **SIL Optimizer** (`lib/SILOptimizer/ARC/`) runs multiple passes to eliminate redundant
  retain/release pairs (ARCSequenceOpts, GlobalARCPairingAnalysis)
- **Mandatory passes** (`lib/SILOptimizer/Mandatory/`) include SemanticARCOpts and
  OwnershipModelEliminator which lower OSSA to non-OSSA SIL
- **IRGen** (`lib/IRGen/`) lowers SIL retain/release to LLVM calls to runtime functions
- **Runtime** (`stdlib/public/runtime/`) implements `swift_retain`, `swift_release`,
  `swift_allocObject`, `swift_deallocObject`, the `HeapObject` struct, and `RefCount` logic

### 1.2 Why We Remove ARC

TinySwift eliminates classes entirely — there are no heap-allocated reference-counted objects.
With no classes:
- There is nothing to retain or release
- The entire ARC optimization pipeline is dead code
- The runtime refcounting infrastructure is unnecessary weight
- Atomic refcount operations are inappropriate for single-threaded embedded targets

### 1.3 What Replaces ARC

TinySwift replaces ARC with a **static ownership model** inspired by Rust:
- All non-trivial types are implicitly `~Copyable` (move-only by default)
- Ownership is transferred via moves, not reference counting
- Borrowing provides temporary read access without ownership transfer
- Lifetimes are enforced entirely at compile time — zero runtime cost
- Deterministic destruction via `deinit` on structs replaces ARC deallocation

This leverages Swift's existing Ownership SSA (OSSA) infrastructure and the
`MoveOnlyChecker` pass, extending them from opt-in (`~Copyable` annotation) to
default behavior for all non-trivial types.

### 1.4 Scope of Changes

| Component | Estimated Files | Estimated LOC Changed |
|-----------|----------------|----------------------|
| `lib/SILGen/` | 15-20 | 3,000-5,000 |
| `lib/SILOptimizer/ARC/` | 8-12 | DELETE entirely (~8,000) |
| `lib/SILOptimizer/Mandatory/` | 10-15 | 2,000-4,000 |
| `lib/IRGen/` | 5-8 | 1,500-2,500 |
| `include/swift/SIL/` | 5-8 | 1,000-2,000 |
| `stdlib/public/runtime/` | ALL | DELETE entirely (~15,000) |
| **Total** | **~50-70** | **~30,000-36,000** |

---

## 2. ARC Pipeline Deep Trace

This section traces the complete lifecycle of ARC operations through the Swift compiler,
from source code to machine code. Every claim cites a real file path in the
`swiftlang/swift` repository.

### 2.1 Stage 1: SILGen — ARC Emission

**Directory:** `lib/SILGen/`
**Key Files:** `SILGenApply.cpp`, `SILGenExpr.cpp`, `SILGenFunction.cpp`, `SILGenLValue.cpp`

SILGen is the phase that translates the type-checked AST into SIL (Swift Intermediate
Language). For reference types, SILGen emits ownership operations:

#### 2.1.1 Argument Passing (`SILGenApply.cpp`)

When calling a function with a class-typed argument, SILGen must manage ownership:

```
// Conceptual flow in SILGenApply.cpp
// For @owned parameters: emit copy_value if not consuming
// For @guaranteed parameters: emit begin_borrow + end_borrow scope
// For @unowned parameters: emit copy_value + begin_borrow
```

Key functions:
- `SILGenFunction::emitApply()` — Main function application; manages argument ownership
  based on parameter conventions (@owned, @guaranteed, @in, @inout)
- `ArgumentSource::getKnownRValueType()` — Determines if value needs retain
- `emitBorrowedLValue()` — Creates borrow scopes for guaranteed parameters

The calling conventions in SILGen are:
- **@owned**: Caller transfers ownership; callee must consume (destroy or forward)
- **@guaranteed**: Caller retains ownership; callee gets a borrow
- **@in**: Like @owned but for address-only types (passed by address)
- **@inout**: Exclusive mutable access; caller retains ownership

#### 2.1.2 Expression Evaluation (`SILGenExpr.cpp`)

When evaluating expressions that produce class-typed values:

- `RValue` temporaries of class type get `copy_value` to produce @owned values
- Assignment to stored properties emits `copy_value` (for retain) then `destroy_value`
  (for release of the old value)
- Return values emit `copy_value` to ensure the caller receives an @owned value

#### 2.1.3 LValue Access (`SILGenLValue.cpp`)

Loading from and storing to class-typed lvalues:

- `load [copy]` — Loads and retains (produces @owned)
- `load [take]` — Loads without retaining (consumes the source)
- `load_borrow` — Loads with a borrow scope (produces @guaranteed)
- `store [assign]` — Stores new value, releases old value
- `store [init]` — Stores without releasing (destination was uninitialized)

#### 2.1.4 SILGen Output for Class Types

For a simple class assignment in standard Swift:
```swift
class Foo { var x: Int = 0 }
func bar(a: Foo) -> Foo {
    return a  // copy semantics
}
```

SILGen produces (simplified):
```
sil @bar : $@convention(thin) (@guaranteed Foo) -> @owned Foo {
bb0(%0 : @guaranteed $Foo):
  %1 = copy_value %0 : $Foo        // retain
  return %1 : $Foo                  // return @owned
}
```

**TinySwift Impact:** Since TinySwift has no classes, the class-specific paths in SILGen
are never triggered. However, the general ownership emission infrastructure (copy_value,
destroy_value, begin_borrow, end_borrow) is SHARED with value types and must be kept
but reinterpreted.

### 2.2 Stage 2: Ownership SSA (OSSA)

**Key File:** `include/swift/SIL/SILValue.h`, `docs/SIL.rst`

After SILGen, SIL is in **Ownership SSA (OSSA) form**. Every SIL value has a statically
assigned ownership kind:

| Ownership Kind | Meaning | Lifetime Rule |
|---------------|---------|---------------|
| `@owned` | Move-only value; must be consumed exactly once | Single consuming use along all paths |
| `@guaranteed` | Borrowed reference; scoped lifetime | Within begin_borrow/end_borrow scope |
| `@unowned` | Instantaneously valid; copy before use | Must be copied for owned/guaranteed use |
| `@none` | Trivial type or address; no ownership tracking | Freely usable |

The OSSA verifier (`SILVerifier`) enforces:
1. Every `@owned` value has exactly one consuming use per path
2. Every `begin_borrow` has a matching `end_borrow` that jointly post-dominates
3. No use-after-consume violations
4. No leaks (unconsumed @owned values)

**TinySwift Impact:** OSSA is the FOUNDATION of TinySwift's ownership model. We keep
the entire OSSA infrastructure intact and make it the permanent representation — we
never lower to non-OSSA form (i.e., we remove or bypass OwnershipModelEliminator).

### 2.3 Stage 3: Mandatory SIL Passes

**Directory:** `lib/SILOptimizer/Mandatory/`

These passes run before optimization and handle ownership-related transformations:

#### 2.3.1 MoveOnlyChecker (`MoveOnlyChecker.cpp`)

The existing `~Copyable` enforcement pass. Architecture:

```
MoveOnlyCheckerPass : SILFunctionTransform
    └── MoveOnlyChecker
        ├── checkObjects()
        │   └── MoveOnlyObjectChecker
        │       └── Searches for MarkUnresolvedNonCopyableValueInst
        │       └── Uses OSSALifetimeCompletion
        │       └── Validates consuming/borrowing use patterns
        └── checkAddresses()
            └── MoveOnlyAddressChecker
                └── MoveOnlyAddressCheckerPImpl
                    ├── GatherUsesVisitor (TransitiveAddressWalker)
                    ├── UseState (classifies: init/destroy/take/copy/borrow/liveness)
                    ├── FieldSensitiveMultiDefPrunedLiveRange
                    └── ConsumeInfo (final consuming instructions)
```

**Dependencies:**
- `DominanceAnalysis` — Provides dominance tree for SSA validation
- `PostOrderAnalysis` — Post-order block traversal
- `DeadEndBlocksAnalysis` — Identifies unreachable paths (no ownership error for dead code)
- `OSSALifetimeCompletion` — Resolves incomplete lifetime boundaries

**Current behavior:** Only checks types explicitly marked `~Copyable`.
**TinySwift behavior:** Check ALL non-trivial types (every struct with non-trivial fields).

#### 2.3.2 SemanticARCOpts

Canonicalizes ownership operations:
- Eliminates redundant `copy_value`/`destroy_value` pairs
- Converts `copy_value` + single use + `destroy_value` into a borrow
- Simplifies ownership forwarding chains

**TinySwift Impact:** KEEP but modify — instead of optimizing ARC pairs, this becomes
the primary canonicalization pass for ownership operations.

#### 2.3.3 OwnershipModelEliminator (`OwnershipModelEliminator.cpp`)

Strips OSSA information from SIL, lowering it to "non-OSSA" form:
- `copy_value` → `strong_retain` (for classes) or becomes a copy (for values)
- `destroy_value` → `strong_release` (for classes) or becomes destruction
- `begin_borrow`/`end_borrow` → removed (borrow scopes dissolved)
- `move_value` → removed (forwarding only)

**TinySwift Impact:** REMOVE or BYPASS entirely. TinySwift keeps OSSA form through
to IRGen. The ownership information is needed all the way to code generation to
determine when to call destructors.

### 2.4 Stage 4: ARC Optimization Passes

**Directory:** `lib/SILOptimizer/ARC/`
**Key Files:** `ARCSequenceOpts.cpp`, `GlobalARCPairingAnalysis.cpp`, `ARCRegionState.cpp`

This is the ARC-specific optimization pipeline. Key components:

#### 2.4.1 ARCSequenceOpts Pass

The main ARC optimization pass, implemented as `ARCSequenceOpts : SILFunctionTransform`.

**Algorithm:**
1. Build `IncToDecStateMap` and `DecToIncStateMap` mapping retains to releases
2. Use `ARCMatchingSetBuilder` to construct matching sets of paired retain/release
3. Iterate: process each matching set via `optimizeMatchingSet()`
4. Add matched pairs to `DeadInsts` vector
5. Erase dead instructions from parent blocks
6. Repeat until no more pairs found or no changes occur

**Two modes:**
- `processFunctionWithoutLoopSupport()` — Basic retain/release pair elimination
- `processFunctionWithLoopSupport()` — Loop-aware optimization using `LoopRegionAnalysis`
  to identify retain/release pairs across loop boundaries

#### 2.4.2 Global ARC Pairing Analysis

Cross-function analysis that identifies retain/release pairs across basic block boundaries:
- Uses dataflow analysis to propagate retain/release state
- Matches retains in predecessors with releases in successors
- Handles exception edges and early returns

#### 2.4.3 Other ARC Files

| File | Purpose |
|------|---------|
| `ARCRegionState.cpp` | Per-region ARC state tracking |
| `ARCMatchingSet.h` | Matched retain/release pair data structure |
| `ARCLoopOpts.cpp` | Loop-specific ARC optimizations |
| `GlobalLoopARCSequenceDataflow.cpp` | Cross-loop dataflow for ARC |
| `RCStateTransitionVisitors.cpp` | State machine for refcount transitions |

**TinySwift Impact:** DELETE THE ENTIRE `lib/SILOptimizer/ARC/` DIRECTORY. With no
reference counting, these passes have no work to do. Estimated deletion: ~8,000 lines.

### 2.5 Stage 5: IRGen — ARC Lowering

**Directory:** `lib/IRGen/`
**Key Files:** `IRGenSIL.cpp`, `IRGenModule.cpp`, `GenHeap.cpp`

#### 2.5.1 SIL-to-LLVM Translation (`IRGenSIL.cpp`)

This massive file (~8,000+ lines) translates SIL instructions to LLVM IR. ARC-related
lowering includes:

```
// In standard Swift:
strong_retain %x  →  call void @swift_retain(%swift.refcounted* %x)
strong_release %x →  call void @swift_release(%swift.refcounted* %x)
alloc_ref $Foo    →  call %Foo* @swift_allocObject(...)
dealloc_ref %x    →  call void @swift_deallocObject(...)
```

Key visitor methods to remove:
- `visitStrongRetainInst()` → emits `swift_retain` call
- `visitStrongReleaseInst()` → emits `swift_release` call
- `visitAllocRefInst()` → emits `swift_allocObject` call
- `visitDeallocRefInst()` → emits `swift_deallocObject` call
- `visitClassMethodInst()` → emits vtable lookup
- `visitSuperMethodInst()` → emits super vtable lookup

#### 2.5.2 Runtime Function Declarations (`IRGenModule.cpp`)

`IRGenModule` declares the runtime functions that ARC lowering calls:

```cpp
// From include/swift/IRGen/RuntimeFunctions.def (conceptual):
FUNCTION(Retain,         swift_retain,          SwiftCC, ...)
FUNCTION(Release,        swift_release,         SwiftCC, ...)
FUNCTION(AllocObject,    swift_allocObject,     SwiftCC, ...)
FUNCTION(DeallocObject,  swift_deallocObject,   SwiftCC, ...)
FUNCTION(InitClassMeta,  swift_initClassMetadata, SwiftCC, ...)
```

**TinySwift Impact:** Remove all ARC and class-related runtime function declarations
from `RuntimeFunctions.def` and corresponding emission code in `IRGenModule.cpp`.

#### 2.5.3 Heap Object Generation (`GenHeap.cpp`)

Generates code for heap allocation and deallocation of class instances.

**TinySwift Impact:** DELETE entirely — no heap objects in TinySwift.

### 2.6 Stage 6: Runtime

**Directory:** `stdlib/public/runtime/`
**Key Files:** `HeapObject.cpp`, `Metadata.cpp`, `RefCount.h`

The Swift runtime implements:
- `HeapObject` struct: object header with refcount fields (strong + unowned counts)
- `swift_retain()` / `swift_release()`: atomic refcount manipulation
- `swift_allocObject()`: malloc + HeapObject header initialization
- `swift_deallocObject()`: destructor call + free
- `RefCount` / `InlineRefCounts`: refcount storage and manipulation logic

**TinySwift Impact:** DELETE the entire runtime. Replace with the minimal `Runtime.c`
defined in `research/tinyswift-builtins/Sources/TinySwiftBuiltins/Runtime.c` (298 lines)
which provides only `_tinyswift_trap()`, `memcpy`/`memset` stubs, allocator stubs for
`UnsafeMutablePointer`, and stack canary for embedded targets.

---

## 3. SIL Instruction Classification

Every SIL instruction related to ARC, ownership, or reference types must be classified
as REMOVE, KEEP, or REPURPOSE for TinySwift.

### 3.1 REMOVE — ARC Reference Counting Instructions

These instructions exist solely for reference counting of class instances:

| Instruction | Purpose | Rationale for Removal |
|-------------|---------|----------------------|
| `strong_retain` | Increment strong refcount | No refcounting in TinySwift |
| `strong_release` | Decrement strong refcount, dealloc at zero | No refcounting |
| `unowned_retain` | Increment unowned refcount | No unowned references |
| `unowned_release` | Decrement unowned refcount | No unowned references |
| `strong_retain_unowned` | Retain from unowned reference | No unowned references |
| `unmanaged_retain_value` | Retain unmanaged reference | No unmanaged references |
| `unmanaged_release_value` | Release unmanaged reference | No unmanaged references |
| `unmanaged_autorelease_value` | Autorelease unmanaged | No autorelease |
| `autorelease_value` | Add to autorelease pool | No autorelease pools |
| `set_deallocating` | Mark object as being deallocated | No class deallocation |
| `is_unique` | Check refcount == 1 (COW) | No COW in TinySwift |

### 3.2 REMOVE — Class-Specific Instructions

| Instruction | Purpose | Rationale |
|-------------|---------|-----------|
| `alloc_ref` | Allocate class instance on heap | No classes |
| `alloc_ref_dynamic` | Dynamic class allocation | No classes |
| `dealloc_ref` | Deallocate class instance | No classes |
| `dealloc_partial_ref` | Dealloc partially-initialized class | No classes |
| `class_method` | Virtual method dispatch via vtable | No vtables |
| `super_method` | Super class method dispatch | No inheritance |
| `objc_method` | ObjC method dispatch | No ObjC |
| `objc_super_method` | ObjC super method dispatch | No ObjC |
| `objc_metatype_to_object` | ObjC metatype conversion | No ObjC |
| `objc_existential_metatype_to_object` | ObjC existential conversion | No ObjC |
| `ref_to_raw_pointer` | Class reference to raw pointer | No classes |
| `raw_pointer_to_ref` | Raw pointer to class reference | No classes |
| `ref_to_unowned` | Create unowned reference | No unowned |
| `unowned_to_ref` | Convert unowned to strong | No unowned |
| `ref_to_unmanaged` | Create unmanaged reference | No unmanaged |
| `unmanaged_to_ref` | Convert unmanaged to strong | No unmanaged |
| `strong_copy_unowned_value` | Copy from unowned ref | No unowned |
| `strong_copy_unmanaged_value` | Copy from unmanaged ref | No unmanaged |

### 3.3 KEEP — Ownership & Lifetime Instructions

These instructions are the core of TinySwift's ownership model:

| Instruction | Purpose | TinySwift Role |
|-------------|---------|---------------|
| `copy_value` | Copy a value (retain for classes, memberwise for values) | **Compile error for non-trivial types**; allowed for trivial types |
| `explicit_copy_value` | Explicit user-requested copy | Allowed only if type has `copy()` method or is trivial |
| `destroy_value` | Destroy a value (release for classes, deinit for values) | Deterministic destructor call at end of lifetime |
| `move_value` | Forward ownership without copy | Core ownership transfer instruction |
| `begin_borrow` | Start a borrow scope | Core borrow checking instruction |
| `end_borrow` | End a borrow scope | Core borrow checking instruction |
| `load_borrow` | Load from memory with borrow | Efficient read access |
| `begin_access` | Start an access scope (read/modify) | Exclusivity enforcement |
| `end_access` | End an access scope | Exclusivity enforcement |
| `mark_unresolved_non_copyable_value` | Mark value for move-only checking | Extended to ALL non-trivial types |
| `copyable_to_moveonlyvalue` | Convert copyable to move-only | May be removed (all are move-only) |
| `moveonlyvalue_to_copyable` | Convert move-only to copyable | REMOVE (no implicit copyable) |

### 3.4 KEEP — Memory Instructions (Value Type)

| Instruction | Purpose | TinySwift Role |
|-------------|---------|---------------|
| `alloc_stack` | Allocate on stack | Primary allocation for values |
| `dealloc_stack` | Deallocate stack allocation | Paired with alloc_stack |
| `alloc_box` | Allocate on heap for captures | **REPURPOSE** — stack-promote or reject |
| `dealloc_box` | Deallocate box | Paired with alloc_box |
| `project_box` | Get address inside box | Used with alloc_box |
| `load` | Load from address | Core memory access |
| `store` | Store to address | Core memory access |
| `assign` | Assign to initialized address | Implies destroy of old + store of new |
| `struct` | Create struct value | Core value type construction |
| `struct_extract` | Extract struct field (value) | Core field access |
| `struct_element_addr` | Get address of struct field | Core field address access |
| `tuple` | Create tuple value | Core tuple construction |
| `tuple_extract` | Extract tuple element | Core tuple access |
| `tuple_element_addr` | Get address of tuple element | Core tuple address access |
| `enum` | Create enum value | Core enum construction |
| `unchecked_enum_data` | Extract enum payload (unchecked) | Enum payload access |
| `select_enum` | Select value based on enum case | Enum dispatch |
| `switch_enum` | Branch based on enum case | Core enum pattern matching |

### 3.5 KEEP — Function & Control Flow Instructions

| Instruction | Purpose |
|-------------|---------|
| `function_ref` | Reference to a function |
| `apply` | Call a function |
| `try_apply` | Call a throwing function |
| `partial_apply` | Create closure |
| `thin_to_thick_function` | Convert thin function to thick |
| `return` | Return from function |
| `throw` | Throw an error |
| `br` | Unconditional branch |
| `cond_br` | Conditional branch |
| `switch_value` | Switch on value |
| `unreachable` | Unreachable code marker |

### 3.6 REPURPOSE — Instructions with Changed Semantics

| Instruction | Standard Swift Semantics | TinySwift Semantics |
|-------------|-------------------------|---------------------|
| `copy_value` | Always succeeds (retain for classes, copy for values) | **Compile error** for `~Copyable` types; trivial copy for trivial types |
| `alloc_box` | Heap allocation for closure captures | Stack-promoted where possible; error if escaping capture of move-only |
| `destroy_value` | Release for classes, deinit for value types | Always deterministic deinit; never refcount-based |
| `mark_unresolved_non_copyable_value` | Only for explicit `~Copyable` types | Inserted for ALL non-trivial struct/enum types |

---

## 4. TinySwift Ownership Model Formal Specification

### 4.1 Design Philosophy

TinySwift inverts Swift's default ownership model:

| Aspect | Standard Swift | TinySwift |
|--------|---------------|-----------|
| Default for types | Copyable (implicit copy) | Move-only (`~Copyable` implicit) |
| Copy behavior | Always available via ARC | Must be explicit via `copy x` |
| Memory management | ARC (runtime refcounting) | Static ownership (compile-time) |
| Borrowing | Implicit (ARC handles lifetime) | Explicit (`borrowing`, `consuming`, `inout`) |
| Destruction | Non-deterministic (when refcount → 0) | Deterministic (at scope exit / last use) |

### 4.2 Type Categories

#### 4.2.1 Trivial Types

**Definition:** A type is *trivial* if it contains no resources requiring destruction
and can be freely bitwise-copied.

**Examples:**
- All integer types: `Int`, `Int8`, `Int16`, `Int32`, `Int64`, `UInt`, etc.
- All floating-point types: `Float`, `Double`
- `Bool`
- `UnsafeRawPointer`, `UnsafeMutableRawPointer` (raw pointers, not owning)
- Structs composed entirely of trivial fields
- Enums with only trivial payloads (or no payloads)
- `Optional<T>` where `T` is trivial
- Tuples of trivial types

**Ownership behavior:** Freely copyable. `copy_value` is a no-op (bitwise copy).
`destroy_value` is a no-op. No ownership tracking needed.

**SIL ownership kind:** `@none` (trivial values are outside ownership SSA).

#### 4.2.2 Non-Trivial Types (Move-Only)

**Definition:** A type is *non-trivial* if it contains resources requiring deterministic
destruction (has a `deinit`, contains `UnsafeMutablePointer` fields that own memory,
or contains other non-trivial fields).

**Examples:**
- Any struct with a `deinit`
- Structs containing `UnsafeMutablePointer<T>` (owning pointer)
- Structs containing other non-trivial structs
- Enums with non-trivial payloads

**Ownership behavior:** Move-only by default. Cannot be implicitly copied.
Must be explicitly moved, borrowed, or consumed.

**SIL ownership kind:** `@owned` (when holding ownership), `@guaranteed` (when borrowed).

### 4.3 Ownership Transfer Rules

#### 4.3.1 Move Semantics (Default)

When a non-trivial value is assigned, passed to a function, or returned, ownership
is **transferred** (moved). The source becomes invalid after the move.

```swift
struct FileHandle: ~Copyable {
    var fd: Int32
    deinit { close(fd) }
}

func process(_ handle: consuming FileHandle) { ... }

var h = FileHandle(fd: open("test.txt"))
process(h)      // ownership transferred to process()
// h is now invalid — use-after-move is a compile error
```

**SIL representation:**
```
%1 = move_value %0 : $FileHandle  // ownership transfer
apply %process(%1) : ...          // consuming parameter
// %0 is no longer valid
```

#### 4.3.2 Borrowing (Read-Only Access)

Borrowing provides temporary read-only access without taking ownership.
The borrowed value must not outlive the borrow scope.

```swift
func inspect(_ handle: borrowing FileHandle) {
    print(handle.fd)
    // cannot consume or mutate handle
}

var h = FileHandle(fd: 42)
inspect(h)      // borrows h — h remains valid
process(h)      // can still use h after borrow ends
```

**SIL representation:**
```
%1 = begin_borrow %0 : $FileHandle  // start borrow scope
apply %inspect(%1) : ...            // @guaranteed parameter
end_borrow %1 : $FileHandle         // end borrow scope
// %0 is still valid
```

#### 4.3.3 Consuming (Ownership Transfer via Parameter)

`consuming` parameters take ownership from the caller. The caller loses access.

```swift
func close(_ handle: consuming FileHandle) {
    // handle is destroyed at end of function
}

var h = FileHandle(fd: 42)
close(h)    // ownership transferred
// h is invalid
```

**SIL representation:**
```
%1 = move_value %0 : $FileHandle
apply %close(%1) : $@convention(thin) (@owned FileHandle) -> ()
// %0 invalid after move
```

#### 4.3.4 Inout (Exclusive Mutable Access)

`inout` provides exclusive mutable access. The caller retains ownership but the value
may be mutated.

```swift
func reset(_ handle: inout FileHandle) {
    handle = FileHandle(fd: -1)  // OK: replaces value
}

var h = FileHandle(fd: 42)
reset(&h)    // exclusive mutable access
// h is still valid, but now has fd == -1
```

**SIL representation:**
```
%addr = alloc_stack $FileHandle
store %0 to [init] %addr : $*FileHandle
%access = begin_access [modify] %addr : $*FileHandle
apply %reset(%access) : $@convention(thin) (@inout FileHandle) -> ()
end_access %access : $*FileHandle
%result = load [take] %addr : $*FileHandle
```

#### 4.3.5 Explicit Copy

When a copy is truly needed, the programmer must use `copy`:

```swift
struct Point: ~Copyable {
    var x: Float
    var y: Float

    consuming func copy() -> Point {
        return Point(x: x, y: y)
    }
}

var p = Point(x: 1.0, y: 2.0)
var q = copy p        // explicit copy via copy syntax
process(p)            // still valid
process(q)            // also valid
```

**Note:** For a struct of only trivial fields (like `Point` above), TinySwift may
automatically synthesize copyability. The `copy` syntax is primarily needed for types
with non-trivial resources.

**Rule refinement:** A struct is automatically `Copyable` in TinySwift if and only if:
1. All stored properties are of trivial types, AND
2. The struct has no `deinit`

This matches the existing Swift behavior for `~Copyable` inference but inverts the
default: in TinySwift, you must prove a type is copyable (trivial), rather than
proving it is non-copyable.

### 4.4 Lifetime Rules

#### 4.4.1 Lexical Lifetimes

Every non-trivial value has a well-defined lifetime from its initialization to its
last use (or explicit destruction). The compiler tracks lifetimes using OSSA:

```
var x = FileHandle(fd: 42)     // lifetime begins
inspect(x)                      // borrow — does not end lifetime
process(x)                      // consuming — lifetime ends here
// x is dead — deinit NOT called (ownership was transferred)
```

#### 4.4.2 Scope-Based Destruction

If a non-trivial value is not consumed, it is destroyed at the end of its lexical scope:

```
func example() {
    var x = FileHandle(fd: 42)  // lifetime begins
    inspect(x)                   // borrow
    // x not consumed → deinit called here (scope exit)
}
```

**SIL representation:**
```
sil @example : $@convention(thin) () -> () {
bb0:
  %0 = ... construct FileHandle ...
  %1 = begin_borrow %0 : $FileHandle
  apply %inspect(%1) : ...
  end_borrow %1 : $FileHandle
  destroy_value %0 : $FileHandle   // deterministic deinit
  ...
}
```

#### 4.4.3 No Use After Move

The fundamental safety invariant: once a value has been moved (consumed), any
subsequent use is a compile-time error.

```swift
var h = FileHandle(fd: 42)
process(h)     // consumes h
inspect(h)     // ERROR: use of consumed value 'h'
```

The ownership checker enforces this by verifying that no non-lifetime-ending use
of a value appears after a lifetime-ending use on any execution path.

#### 4.4.4 No Use During Borrow

While a borrow is active, the source value cannot be consumed or mutated:

```swift
var h = FileHandle(fd: 42)
let ref = borrow h            // hypothetical syntax
process(h)                     // ERROR: cannot consume 'h' while borrowed
_ = ref
```

This is enforced by the borrow checker component of the ownership checker.

### 4.5 Struct deinit

TinySwift supports `deinit` on structs for deterministic resource cleanup:

```swift
struct FileHandle: ~Copyable {
    var fd: Int32

    deinit {
        if fd >= 0 { close(fd) }
    }
}
```

**Rules:**
- A struct with `deinit` is always non-trivial (and therefore move-only)
- `deinit` is called exactly once: when the value is destroyed (not consumed)
- If the value is consumed (moved to another owner), `deinit` is NOT called
  on the original — the new owner is responsible
- Partial moves of a struct with `deinit` are not allowed (the struct must be
  consumed as a whole)

### 4.6 Partial Moves and Field Access

TinySwift allows field-by-field consumption of structs WITHOUT a `deinit`:

```swift
struct Pair: ~Copyable {
    var first: FileHandle
    var second: FileHandle
    // No deinit — partial moves allowed
}

var pair = Pair(first: FileHandle(fd: 1), second: FileHandle(fd: 2))
process(pair.first)    // consumes first field
process(pair.second)   // consumes second field
// pair is now fully consumed — no destructor needed
```

**Restriction:** If a struct has a `deinit`, partial moves are prohibited because
the `deinit` needs the complete value:

```swift
struct OwnedPair: ~Copyable {
    var first: FileHandle
    var second: FileHandle
    deinit { /* needs both fields */ }
}

var op = OwnedPair(first: ..., second: ...)
process(op.first)    // ERROR: cannot partially consume struct with deinit
```

This matches the existing `MoveOnlyAddressCheckerUtils.cpp` behavior in
`checkForPartialMutation()`, which checks for intermediate types with deinit.

### 4.7 Formal Ownership Rules Summary

**R1 (Move Default):** Assignment of non-trivial values is a move, not a copy.

**R2 (Single Owner):** Every non-trivial value has exactly one owner at any point.

**R3 (Use After Move):** Using a value after it has been moved is a compile error.

**R4 (Borrow Exclusivity):** While a value is borrowed, it cannot be consumed or
mutated through the original binding.

**R5 (Inout Exclusivity):** While a value is accessed via `inout`, no other access
(read or write) is permitted on the same value.

**R6 (Deterministic Destruction):** Non-consumed values are destroyed at the end of
their lexical scope. Destruction is deterministic and ordered (reverse order of
construction for aggregates).

**R7 (Trivial Copy):** Trivial types are freely copyable without explicit `copy`.

**R8 (Explicit Copy):** Non-trivial types require `copy x` syntax. The type must
either be trivial (automatic) or provide a `consuming func copy() -> Self` method.

**R9 (No Partial Move with Deinit):** Structs with `deinit` cannot have individual
fields consumed; the struct must be consumed as a whole.

**R10 (Closure Capture):** Non-trivial values captured by closures are moved into
the closure. The original binding becomes invalid. Borrowing captures use
`borrowing` closure syntax.

---

## 5. Ownership Checker Design

### 5.1 Current MoveOnlyChecker Architecture

The existing `MoveOnlyChecker` in `lib/SILOptimizer/Mandatory/MoveOnlyChecker.cpp`
is a `SILFunctionTransform` that operates on Raw SIL (before optimization).

**Entry point:** `MoveOnlyCheckerPass::run()`

**Flow:**
1. Skip deserialized functions (already checked)
2. Search for `MarkUnresolvedNonCopyableValueInst` markers in the function
3. If found, create `MoveOnlyChecker` instance with analysis dependencies
4. Run `checkObjects()` for SSA value markers
5. Run `checkAddresses()` for address-type markers
6. If diagnostics emitted, set `hadError = true`

**Object checking** (`MoveOnlyObjectChecker`):
- Collects `MarkUnresolvedNonCopyableValueInst` markers on SSA values
- Completes OSSA lifetimes using `OSSALifetimeCompletion`
- Validates that each `@owned` value has exactly one consuming use per path
- Reports "use after consume" errors via `DiagnosticEmitter`

**Address checking** (`MoveOnlyAddressChecker` → `MoveOnlyAddressCheckerPImpl`):
- Uses `GatherUsesVisitor` (a `TransitiveAddressWalker`) to classify all uses
- Classifies uses into: init, destroy, pureTake, copyTransformableToTake, reinit,
  borrow, livenessOnly
- Builds `FieldSensitiveMultiDefPrunedLiveRange` for field-granular liveness
- Four-stage pipeline:
  1. Use classification (AccessPath traversal)
  2. Dataflow (field-sensitive pruned liveness)
  3. Success transformation (convert `load [copy]` → `load_borrow` / `load [take]`)
  4. Failure transformation (expand implicit copies for diagnostic accuracy)

**CheckKind variants** (from `MoveOnlyAddressCheckerUtils.cpp`):
- `NoConsumeOrAssign` — guaranteed parameter semantics
- `ConsumableAndAssignable` — local variable (can consume and reassign)
- `AssignableButNotConsumable` — stored property (can assign but not take)
- `InitableButNotConsumable` — single initialization only

### 5.2 TinySwift Extensions to MoveOnlyChecker

#### 5.2.1 Universal Application

**Current:** Only checks types explicitly annotated with `~Copyable`.
The SILGen inserts `MarkUnresolvedNonCopyableValueInst` only for `~Copyable` types.

**TinySwift change:** Insert `MarkUnresolvedNonCopyableValueInst` for ALL non-trivial
types during SILGen.

**Implementation in `lib/SILGen/`:**

```cpp
// In SILGenFunction::emitPatternBinding() and similar:
// BEFORE (standard Swift):
if (type->isNonCopyable()) {
    B.createMarkUnresolvedNonCopyableValue(loc, value, checkKind);
}

// AFTER (TinySwift):
if (!type->isTrivial(F)) {
    B.createMarkUnresolvedNonCopyableValue(loc, value, checkKind);
}
```

This single change makes the entire MoveOnlyChecker apply to all non-trivial values.

#### 5.2.2 Trivial Type Detection

TinySwift needs a robust `isTrivial()` check. The existing SIL infrastructure already
provides `SILType::isTrivial(SILFunction &)`, which returns true for:
- Builtin integer/float types
- Structs where all stored properties are trivial (recursive)
- Enums where all payloads are trivial
- Tuples of trivial types
- Metatypes (but TinySwift removes most metatypes)
- Raw pointers (`Builtin.RawPointer`)

This existing implementation is sufficient for TinySwift.

#### 5.2.3 Modified Diagnostics

New diagnostic messages for TinySwift (in `include/swift/AST/DiagnosticsSema.def`):

```
// Existing diagnostics (keep):
ERROR(noncopyable_use_after_consume, none,
      "use of consumed value '%0'", (StringRef))
ERROR(noncopyable_consume_of_borrow, none,
      "cannot consume borrowed value '%0'", (StringRef))

// New TinySwift-specific diagnostics:
ERROR(tinyswift_implicit_copy_of_nontrivial, none,
      "implicit copy of non-trivial value '%0'; "
      "use 'copy %0' for explicit copy or restructure to avoid copy",
      (StringRef))
ERROR(tinyswift_copy_of_noncopyable, none,
      "cannot copy value of type '%0' which has a deinit; "
      "provide a 'consuming func copy() -> Self' method",
      (Type))
ERROR(tinyswift_escaping_capture_of_movonly, none,
      "cannot capture non-trivial value '%0' in escaping closure; "
      "use 'consuming' closure or borrow explicitly",
      (StringRef))
ERROR(tinyswift_partial_consume_with_deinit, none,
      "cannot partially consume struct '%0' which has a deinit",
      (Type))
```

#### 5.2.4 Copy Expression Handling

TinySwift supports `copy x` syntax (already in Swift for `~Copyable`):

```swift
let y = copy x   // explicit copy
```

In SIL, this produces `explicit_copy_value` (vs `copy_value` for implicit copies).

**TinySwift checker behavior:**
- `copy_value` (implicit) on non-trivial type → ERROR
- `explicit_copy_value` on non-trivial type → OK if type is trivial-recursively OR
  has a user-defined `consuming func copy() -> Self`
- `copy_value` on trivial type → OK (no-op copy)
- `explicit_copy_value` on trivial type → OK (no-op copy)

### 5.3 Extended Borrow Checker

The ownership checker includes borrow checking, which enforces that:
1. Borrows do not outlive the borrowed value
2. Exclusive borrows (mutating access) prevent concurrent access
3. Immutable borrows allow concurrent read access

**Implementation:** The existing `begin_access`/`end_access` enforcement in
`lib/SILOptimizer/Mandatory/DiagnoseStaticExclusivity.cpp` provides this.
TinySwift keeps this pass unchanged — it already enforces the Law of Exclusivity
for `inout` access.

For borrow scopes (`begin_borrow`/`end_borrow`), the OSSA verifier enforces:
- `end_borrow` must jointly post-dominate `begin_borrow`
- No consuming use of the source value within the borrow scope
- Nested borrows are allowed (inner borrow scope ⊆ outer)

### 5.4 Drop Flag Elimination

In some cases, the compiler cannot statically determine whether a value needs
destruction (e.g., after a conditional move in one branch of an `if`):

```swift
var h = FileHandle(fd: 42)
if condition {
    process(h)    // consumes h in this branch
}
// Does h need destruction here? Only if !condition
```

**Standard Swift:** Uses runtime drop flags (boolean stored on stack) to track whether
a value has been consumed.

**TinySwift approach:** Prefer compile-time analysis to eliminate drop flags:

1. **Definite Assignment Analysis:** If all paths either consume or don't consume,
   insert `destroy_value` only on the non-consuming paths.
2. **Split-edge destruction:** Insert `destroy_value` on specific control-flow edges.
3. **Fallback: Stack drop flags.** If analysis cannot resolve, emit a boolean flag:

```
// SIL for conditional move with drop flag:
%flag = alloc_stack $Builtin.Int1
store %true to %flag               // initially alive
cond_br %condition, bb1, bb2

bb1:
  apply %process(%h)                // consumes h
  store %false to %flag             // mark as consumed
  br bb3

bb2:
  br bb3

bb3:
  %need_destroy = load %flag
  cond_br %need_destroy, bb4, bb5

bb4:
  destroy_value %h                  // conditional destruction
  br bb5

bb5:
  dealloc_stack %flag
```

**Goal:** Minimize stack drop flags. The existing OSSA infrastructure handles most
cases via SSA phi-node analysis. Drop flags are a last resort.

### 5.5 Checker Pipeline Integration

The TinySwift ownership checker runs in this position within the SIL pass pipeline:

```
SILGen (Raw SIL with OSSA)
    │
    ├── 1. DefiniteInitialization (existing — checks init before use)
    ├── 2. MoveOnlyChecker (EXTENDED — checks all non-trivial types)
    │       ├── Object checker (SSA values)
    │       └── Address checker (stored values)
    ├── 3. DiagnoseStaticExclusivity (existing — Law of Exclusivity)
    ├── 4. ClosureLifetimeFixup (existing — closure capture lifetimes)
    ├── 5. SemanticARCOpts (MODIFIED — canonicalize ownership ops)
    │
    │   [OwnershipModelEliminator REMOVED — OSSA preserved]
    │
    ├── 6. Generic Specialization / Monomorphization
    ├── 7. Standard optimization passes (inlining, DCE, CSE, etc.)
    ├── 8. TinySwift Ownership Lowering (NEW — lower OSSA to explicit drops)
    │
    └── IRGen (generates LLVM IR from OSSA SIL)
```

**New pass: TinySwift Ownership Lowering** (`lib/SILOptimizer/Mandatory/TinySwiftOwnershipLowering.cpp`)

This pass replaces `OwnershipModelEliminator` for TinySwift. Instead of converting
OSSA to traditional retain/release, it:
1. Resolves `destroy_value` to direct destructor calls (`deinit`)
2. Resolves `copy_value` for trivial types to bitwise copies
3. Lowers `begin_borrow`/`end_borrow` to no-ops (verification already done)
4. Inserts stack drop flags where needed (see §5.4)
5. Converts `move_value` to no-ops (pure ownership transfer, no runtime action)

---

## 6. ARC Removal Implementation Strategy

### 6.1 Overview

ARC removal is executed in 5 phases, each building on the previous. The phases are
designed so that the compiler remains functional (able to compile TinySwift programs)
after each phase.

```
Phase 1: Disable ARC Emission ──> Phase 2: Universal Ownership Checking
    ──> Phase 3: Remove ARC Optimizer ──> Phase 4: Remove ARC Runtime
    ──> Phase 5: Strip ARC Instructions from SIL Definitions
```

### 6.2 Phase 1: Disable ARC Emission in SILGen

**Goal:** Stop emitting retain/release for TinySwift code paths.

**Duration:** 2-3 weeks
**Risk:** Medium (SILGen is complex, but changes are mostly guards)

#### 6.2.1 Files to Modify

| File | Change |
|------|--------|
| `lib/SILGen/SILGenApply.cpp` | Guard class-specific argument handling with `!isTinySwift()` |
| `lib/SILGen/SILGenExpr.cpp` | Replace implicit `copy_value` with `move_value` for non-trivial |
| `lib/SILGen/SILGenFunction.cpp` | Insert `MarkUnresolvedNonCopyableValueInst` for all non-trivial |
| `lib/SILGen/SILGenLValue.cpp` | Use `load [take]` instead of `load [copy]` for non-trivial |
| `lib/SILGen/SILGenPattern.cpp` | Move semantics for pattern bindings |
| `lib/SILGen/SILGenDecl.cpp` | Move semantics for variable bindings |
| `lib/SILGen/SILGenBuilder.cpp` | Add helpers for TinySwift ownership emission |

#### 6.2.2 Key Function Changes

**`SILGenFunction::emitRValueForDecl()`** — Currently emits `copy_value` to produce
@owned from a stored value. TinySwift change: emit `move_value` + mark original invalid.

**`SILGenApply::emitArgumentsForNormalApply()`** — Currently handles @owned by copying.
TinySwift change: move instead of copy for non-trivial parameters.

**`SILGenFunction::emitClosureBody()`** — Currently captures by copying.
TinySwift change: capture by moving (for `consuming` closures) or borrowing.

#### 6.2.3 Expected Test Failures

- All tests using `class` types (already expected to fail — classes rejected earlier)
- Tests relying on implicit copy of non-trivial values
- Closure capture tests that assume copy semantics
- Tests using `weak` / `unowned` references

#### 6.2.4 Rollback Strategy

All SILGen changes are guarded by `LangOpts.isTinySwift()`. Reverting to standard
Swift mode restores original behavior. No destructive changes.

### 6.3 Phase 2: Make Ownership Checker Universal

**Goal:** Every non-trivial value is checked for ownership violations.

**Duration:** 2-3 weeks
**Risk:** Medium-High (must ensure no false positives)

#### 6.3.1 Files to Modify

| File | Change |
|------|--------|
| `lib/SILOptimizer/Mandatory/MoveOnlyChecker.cpp` | Remove `isNonCopyable()` guard → check all non-trivial |
| `lib/SILOptimizer/Mandatory/MoveOnlyObjectCheckerUtils.cpp` | Handle new diagnostic cases |
| `lib/SILOptimizer/Mandatory/MoveOnlyAddressCheckerUtils.cpp` | Handle non-trivial address uses |
| `lib/SILOptimizer/Mandatory/MoveOnlyDiagnostics.cpp` | New TinySwift diagnostic messages |
| `lib/SILOptimizer/Mandatory/MoveOnlyBorrowToDestructureUtils.cpp` | Extended borrow handling |
| `include/swift/AST/DiagnosticsSIL.def` | New diagnostic definitions |
| `include/swift/AST/DiagnosticsSema.def` | New diagnostic definitions |

#### 6.3.2 Critical Change

In `MoveOnlyChecker.cpp`, the pass currently filters for `~Copyable` types:

```cpp
// CURRENT: only processes MarkUnresolvedNonCopyableValueInst
for (auto &inst : block) {
    if (auto *marker = dyn_cast<MarkUnresolvedNonCopyableValueInst>(&inst)) {
        markers.push_back(marker);
    }
}
```

The change is upstream in SILGen (Phase 1): by inserting markers for ALL non-trivial
types, the existing checker automatically processes them. The checker itself needs
minimal changes — primarily new diagnostic messages.

#### 6.3.3 Handling Existing Swift Patterns

Some standard Swift patterns that are valid today will become errors:

```swift
// This is valid in standard Swift but an error in TinySwift:
struct Pair {
    var a: SomeNonTrivialType
    var b: SomeNonTrivialType
}
var p = Pair(a: ..., b: ...)
var q = p    // ERROR in TinySwift: implicit copy of non-trivial value
```

The diagnostic must be clear and suggest alternatives:
```
error: implicit copy of non-trivial value 'p'
note: use 'copy p' for explicit copy, or 'consume p' to transfer ownership
```

#### 6.3.4 Expected Test Failures

- All stdlib tests (the standard stdlib assumes copyability)
- Most SIL test suite tests that use non-trivial values without explicit ownership
- Tests in `test/SILOptimizer/` that test ARC optimization

#### 6.3.5 Rollback Strategy

Controlled by the same `LangOpts.isTinySwift()` flag as Phase 1. In standard Swift
mode, only explicit `~Copyable` types are checked (existing behavior).

### 6.4 Phase 3: Remove ARC Optimization Passes

**Goal:** Delete the ARC-specific optimization infrastructure.

**Duration:** 1-2 weeks
**Risk:** Low (clean deletion of isolated subsystem)

#### 6.4.1 Files to Delete

Delete the entire `lib/SILOptimizer/ARC/` directory:

| File | Lines (approx) |
|------|---------------|
| `ARCSequenceOpts.cpp` | ~600 |
| `GlobalARCPairingAnalysis.cpp` | ~400 |
| `ARCRegionState.cpp` | ~300 |
| `ARCLoopOpts.cpp` | ~200 |
| `GlobalLoopARCSequenceDataflow.cpp` | ~500 |
| `RCStateTransitionVisitors.cpp` | ~400 |
| `ARCMatchingSet.cpp` | ~200 |
| `RefCountState.cpp` | ~300 |
| Headers in `include/swift/SILOptimizer/ARC/` | ~500 |
| **Total** | **~3,400** |

#### 6.4.2 Files to Modify

| File | Change |
|------|--------|
| `lib/SILOptimizer/PassManager/PassPipeline.cpp` | Remove ARC passes from pipeline |
| `lib/SILOptimizer/PassManager/Passes.cpp` | Remove ARC pass registration |
| `include/swift/SILOptimizer/PassManager/Passes.def` | Remove ARC pass entries |
| `CMakeLists.txt` in `lib/SILOptimizer/` | Remove ARC subdirectory |

#### 6.4.3 Pass Pipeline Changes

In `PassPipeline.cpp`, remove these pass invocations:

```cpp
// REMOVE these lines:
PM.addARCSequenceOpts();
PM.addARCGlobalOpts();          // if exists
PM.addCopyPropagation();        // keep for non-ARC copy prop
PM.addSemanticARCOpts();        // KEEP — repurposed for ownership
PM.addOwnershipModelEliminator(); // REMOVE — OSSA preserved in TinySwift
```

#### 6.4.4 Expected Test Failures

- Tests in `test/SILOptimizer/arc_*` — DELETE these test files
- Tests that verify ARC optimization behavior — DELETE
- No other tests should be affected (ARC passes are self-contained)

#### 6.4.5 Rollback Strategy

The ARC passes can be re-added from git history if needed. This is a clean deletion
with no modification of shared infrastructure.

### 6.5 Phase 4: Remove ARC Runtime Functions

**Goal:** Strip ARC-related runtime function declarations and implementations.

**Duration:** 1-2 weeks
**Risk:** Medium (must ensure no lingering references)

#### 6.5.1 Files to Modify

| File | Change |
|------|--------|
| `include/swift/IRGen/RuntimeFunctions.def` | Remove `swift_retain`, `swift_release`, `swift_allocObject`, etc. |
| `lib/IRGen/IRGenModule.cpp` | Remove runtime function getter methods for ARC |
| `lib/IRGen/IRGenSIL.cpp` | Remove `visitStrongRetainInst`, `visitStrongReleaseInst`, etc. |
| `lib/IRGen/GenHeap.cpp` | DELETE (heap object generation) |
| `lib/IRGen/GenRefCount.cpp` | DELETE (refcount generation) |
| `lib/IRGen/GenObjC.cpp` | DELETE (ObjC bridge code generation) |

#### 6.5.2 Runtime Functions to Remove from RuntimeFunctions.def

```
// All of these are REMOVED:
swift_retain
swift_release
swift_retain_n
swift_release_n
swift_nonatomic_retain
swift_nonatomic_release
swift_setDeallocating
swift_isUniquelyReferenced
swift_isUniquelyReferencedNonObjC
swift_allocObject
swift_deallocObject
swift_deallocUninitializedObject
swift_deallocClassInstance
swift_rootObjCDealloc
swift_allocBox
swift_deallocBox
swift_projectBox
swift_makeBoxUnique
swift_initClassMetadata
swift_updateClassMetadata
swift_getObjectType
objc_retain
objc_release
objc_autorelease
objc_autoreleaseReturnValue
objc_retainAutoreleasedReturnValue
```

#### 6.5.3 Expected Test Failures

- IRGen tests that verify runtime function calls — DELETE or update
- Tests that check for `swift_retain`/`swift_release` in generated IR — DELETE

#### 6.5.4 Rollback Strategy

Runtime function declarations are just entries in a `.def` file. Re-adding them is
trivial.

### 6.6 Phase 5: Strip ARC Instructions from SIL

**Goal:** Remove ARC-related SIL instruction definitions from the SIL type system.

**Duration:** 2-3 weeks
**Risk:** High (touches the SIL core — many files reference instruction types)

#### 6.6.1 Files to Modify

| File | Change |
|------|--------|
| `include/swift/SIL/SILNodes.def` | Remove ARC instruction node entries |
| `include/swift/SIL/SILInstruction.h` | Remove ARC instruction class definitions |
| `lib/SIL/SILInstruction.cpp` | Remove ARC instruction implementations |
| `lib/SIL/SILPrinter.cpp` | Remove ARC instruction printing |
| `lib/SIL/Parser/ParseSIL.cpp` | Remove ARC instruction parsing |
| `lib/SIL/IR/SILInstructions.cpp` | Remove ARC instruction constructors |
| `lib/SIL/Verifier/SILVerifier.cpp` | Remove ARC verification rules |
| `lib/Serialization/SerializeSIL.cpp` | Remove ARC instruction serialization |
| `lib/Serialization/DeserializeSIL.cpp` | Remove ARC instruction deserialization |

#### 6.6.2 Instructions to Remove from SILNodes.def

```
// All of these SIL node entries REMOVED:
FULL_INST(StrongRetainInst, strong_retain, ...)
FULL_INST(StrongReleaseInst, strong_release, ...)
FULL_INST(UnownedRetainInst, unowned_retain, ...)
FULL_INST(UnownedReleaseInst, unowned_release, ...)
FULL_INST(StrongRetainUnownedInst, strong_retain_unowned, ...)
FULL_INST(AutoreleaseValueInst, autorelease_value, ...)
FULL_INST(SetDeallocatingInst, set_deallocating, ...)
FULL_INST(IsUniqueInst, is_unique, ...)
FULL_INST(AllocRefInst, alloc_ref, ...)
FULL_INST(AllocRefDynamicInst, alloc_ref_dynamic, ...)
FULL_INST(DeallocRefInst, dealloc_ref, ...)
FULL_INST(DeallocPartialRefInst, dealloc_partial_ref, ...)
FULL_INST(ClassMethodInst, class_method, ...)
FULL_INST(SuperMethodInst, super_method, ...)
FULL_INST(ObjCMethodInst, objc_method, ...)
FULL_INST(ObjCSuperMethodInst, objc_super_method, ...)
```

#### 6.6.3 Expected Test Failures

- SIL parser tests that use ARC instructions — DELETE or update
- SIL printer tests — DELETE ARC-related tests
- Verifier tests for ARC instructions — DELETE

#### 6.6.4 Rollback Strategy

This is the hardest phase to roll back because it touches the SIL core. However,
since we're working from a tagged release (`swift-6.1-RELEASE`), the original
definitions are always available in git history.

**Recommendation:** Complete this phase LAST, only after all other phases are stable
and tested. Consider keeping the instruction definitions but making their constructors
`= delete` or `llvm_unreachable()` as an intermediate step.

---

## 7. Interaction with Other Subsystems

### 7.1 SIL Serialization

**Impact:** Medium

SIL serialization (`lib/Serialization/SerializeSIL.cpp`) encodes SIL instructions into
`.swiftmodule` files. Changes needed:

- Remove serialization/deserialization for deleted ARC instructions
- Keep serialization for ownership instructions (copy_value, destroy_value, etc.)
- Update the module format version to prevent loading TinySwift modules in standard Swift
  (and vice versa)

**Phase dependency:** Must be updated alongside Phase 5 (SIL instruction removal).

### 7.2 Generic Specialization / Monomorphization

**Impact:** Low-Medium

Generic specialization (`lib/SILOptimizer/IPO/EagerSpecializer.cpp`,
`lib/SILOptimizer/Utils/GenericCloner.cpp`) creates concrete versions of generic
functions. In TinySwift, all generics are monomorphized (no runtime generics).

**Interaction with ownership:**
- Monomorphized functions inherit the ownership conventions of the generic function
- Trivial specializations (e.g., `Array<Int>`) may have ownership operations
  simplified away since `Int` is trivial
- The generic specializer already handles `copy_value`/`destroy_value` correctly
  for both trivial and non-trivial specializations

**No changes needed:** The generic specializer respects OSSA ownership already.

### 7.3 Debug Info Generation

**Impact:** Low

Debug info generation (`lib/IRGen/IRGenDebugInfo.cpp`) creates DWARF debug information.

**Changes needed:**
- Remove class-type debug info entries
- Keep struct/enum debug info entries
- Add TinySwift ownership annotations to debug info (optional, for debugging the
  ownership checker itself)
- Update language identifier from "Swift" to "TinySwift" in DWARF `DW_AT_language`

### 7.4 SIL Verification

**Impact:** Medium

The SIL verifier (`lib/SIL/Verifier/SILVerifier.cpp`) validates SIL invariants.

**Changes needed:**
- Remove verification rules for deleted ARC instructions
- Add verification rule: no `strong_retain`/`strong_release` in TinySwift mode
- Add verification rule: `copy_value` on non-trivial types must be
  `explicit_copy_value` (or produce a verification failure)
- Keep all OSSA verification rules (they become MORE important, not less)
- Add verification rule: no `alloc_ref` in TinySwift mode

### 7.5 Optimization Passes

**Impact:** Low-Medium

Many optimization passes operate on SIL instructions and may reference ARC instructions:

| Pass | Action |
|------|--------|
| Dead Code Elimination | KEEP — works on all instructions |
| Constant Propagation | KEEP — independent of ARC |
| Inlining | KEEP — handles ownership correctly already |
| Copy Propagation | MODIFY — remove ARC-specific paths |
| Memory Promotion (Mem2Reg) | KEEP — promotes alloc_stack to SSA |
| Definite Initialization | KEEP — independent of ARC |
| Generic Specialization | KEEP — see §7.2 |
| Function Signature Optimization | MODIFY — remove @owned→@guaranteed for classes |
| Capture Promotion | MODIFY — handle move captures |
| Stack Promotion | KEEP — valuable for embedded targets |
| Devirtualization | REMOVE — no virtual dispatch |

### 7.6 Closure Capture

**Impact:** Medium-High

Closure captures interact heavily with ownership:

**Standard Swift:** Closures capture by copying (retaining class references).

**TinySwift:** Closures capture by moving (non-escaping) or borrowing:

```swift
// Non-escaping closure: borrows captured values
func withValue(_ body: (borrowing FileHandle) -> Void) { ... }

// Escaping closure: must consume captured values
func defer(_ body: @escaping consuming () -> Void) { ... }
var h = FileHandle(fd: 42)
defer { h.close() }    // h is moved into the closure
// h is invalid after this point
```

**Files to modify:**
- `lib/SILGen/SILGenFunction.cpp` — Closure capture emission
- `lib/SILOptimizer/Mandatory/ClosureLifetimeFixup.cpp` — Lifetime fixup for captures
- `lib/SILOptimizer/IPO/CapturePromotion.cpp` — Promote heap captures to stack

### 7.7 Error Handling (throw/catch)

**Impact:** Low

Swift's error handling uses `throw`/`catch`. In standard Swift, errors are existential
types (`any Error`), which TinySwift removes.

**TinySwift approach:** Error types must be concrete (no existentials):

```swift
enum MyError: ~Copyable {
    case fileNotFound
    case permissionDenied
}

func open(_ path: UnsafePointer<CChar>) throws(MyError) -> FileHandle { ... }
```

Typed throws (`throws(E)`) are already supported in Swift 6.0+. TinySwift simply
mandates typed throws and removes untyped `throws` (which would require existentials).

**Ownership interaction:** Thrown error values follow normal move semantics. The error
is moved to the catch site. The `try_apply` instruction already handles this correctly.

---

## 8. Testing Strategy

### 8.1 Test Categories

#### 8.1.1 Ownership Checker Positive Tests (Valid Programs)

These tests verify that valid TinySwift programs compile without errors:

```swift
// test/TinySwift/ownership_basic_move.swift
// RUN: %tinyswiftc -emit-sil %s | %FileCheck %s

struct Resource: ~Copyable {
    var id: Int
    deinit { }
}

// CHECK-NOT: error:
func validMove() {
    var r = Resource(id: 1)
    consume(r)
    // r is consumed — no use after this
}

func consume(_ r: consuming Resource) { }
```

```swift
// test/TinySwift/ownership_borrow.swift
// RUN: %tinyswiftc -emit-sil %s | %FileCheck %s

struct Sensor: ~Copyable {
    var value: Int32
}

// CHECK-NOT: error:
func validBorrow() {
    let s = Sensor(value: 42)
    inspect(s)    // borrows
    inspect(s)    // borrows again — OK
    consume(s)    // consumes at end
}

func inspect(_ s: borrowing Sensor) { }
func consume(_ s: consuming Sensor) { }
```

```swift
// test/TinySwift/ownership_trivial_copy.swift
// RUN: %tinyswiftc -emit-sil %s | %FileCheck %s

struct Point {
    var x: Float
    var y: Float
}

// CHECK-NOT: error:
func trivialCopy() {
    let p = Point(x: 1.0, y: 2.0)
    var q = p    // OK — Point is trivial (all fields are Float)
    q.x = 3.0
    _ = p        // p is still valid
    _ = q
}
```

#### 8.1.2 Ownership Checker Negative Tests (Invalid Programs)

These tests verify that invalid programs produce the expected diagnostics:

```swift
// test/TinySwift/ownership_use_after_move.swift
// RUN: not %tinyswiftc -emit-sil %s 2>&1 | %FileCheck %s

struct Handle: ~Copyable {
    var fd: Int32
}

func test() {
    var h = Handle(fd: 42)
    consume(h)
    // CHECK: error: use of consumed value 'h'
    inspect(h)
}

func consume(_ h: consuming Handle) { }
func inspect(_ h: borrowing Handle) { }
```

```swift
// test/TinySwift/ownership_implicit_copy.swift
// RUN: not %tinyswiftc -emit-sil %s 2>&1 | %FileCheck %s

struct Buffer: ~Copyable {
    var ptr: UnsafeMutableRawPointer
    var size: Int
    deinit { }
}

func test() {
    let b = Buffer(ptr: .init(bitPattern: 0x1000)!, size: 256)
    // CHECK: error: implicit copy of non-trivial value 'b'
    var b2 = b     // implicit copy — ERROR
    _ = b
    _ = b2
}
```

```swift
// test/TinySwift/ownership_consume_during_borrow.swift
// RUN: not %tinyswiftc -emit-sil %s 2>&1 | %FileCheck %s

struct Lock: ~Copyable {
    var id: Int32
}

func test() {
    var lock = Lock(id: 1)
    withBorrow(lock) {
        // CHECK: error: cannot consume 'lock' while borrowed
        consume(lock)
    }
}

func withBorrow(_ l: borrowing Lock, body: () -> Void) { body() }
func consume(_ l: consuming Lock) { }
```

#### 8.1.3 SIL FileCheck Tests

Verify that SIL output has correct ownership annotations:

```
// test/SILGen/tinyswift_ownership_sil.swift
// RUN: %tinyswiftc -emit-silgen %s | %FileCheck %s

struct Wrapper: ~Copyable {
    var value: Int
}

// CHECK-LABEL: sil hidden @$s{{.*}}testMove
// CHECK: [[V:%.*]] = mark_unresolved_non_copyable_value [consumable_and_assignable]
// CHECK: [[M:%.*]] = move_value [[V]]
// CHECK: apply {{.*}}([[M]])
// CHECK-NOT: copy_value
func testMove() {
    var w = Wrapper(value: 42)
    take(w)
}

func take(_ w: consuming Wrapper) { }
```

#### 8.1.4 End-to-End Compile Tests

Verify that TinySwift programs compile to object files successfully:

```
// test/TinySwift/e2e_compile.swift
// RUN: %tinyswiftc -c -target arm64-none-none-elf %s -o %t.o
// RUN: llvm-objdump -t %t.o | %FileCheck %s

// CHECK-NOT: swift_retain
// CHECK-NOT: swift_release
// CHECK-NOT: swift_allocObject

struct Counter: ~Copyable {
    var count: Int32 = 0
    mutating func increment() { count += 1 }
}

func main() {
    var c = Counter()
    c.increment()
    c.increment()
}
```

#### 8.1.5 Deterministic Destruction Order Tests

Verify that destruction happens in the expected order:

```swift
// test/TinySwift/destruction_order.swift
// RUN: %tinyswiftc -emit-sil %s | %FileCheck %s

struct A: ~Copyable {
    deinit { }
}
struct B: ~Copyable {
    deinit { }
}

// CHECK-LABEL: sil hidden @$s{{.*}}testOrder
// CHECK: [[A:%.*]] = ... // construct A
// CHECK: [[B:%.*]] = ... // construct B
// Destruction in reverse order:
// CHECK: destroy_value [[B]]
// CHECK: destroy_value [[A]]
func testOrder() {
    let a = A()
    let b = B()
    // b destroyed first (reverse order), then a
}
```

### 8.2 Test Infrastructure

#### 8.2.1 New lit Configuration

Add TinySwift-specific lit test configuration:

```python
# test/TinySwift/lit.local.cfg
config.suffixes = ['.swift']
config.substitutions.append(
    ('%tinyswiftc', config.swift_frontend + ' -tinyswift')
)
```

#### 8.2.2 Test File Organization

```
test/TinySwift/
├── ownership/
│   ├── basic_move.swift
│   ├── borrow.swift
│   ├── consume.swift
│   ├── inout.swift
│   ├── explicit_copy.swift
│   ├── trivial_copy.swift
│   ├── partial_move.swift
│   ├── closure_capture.swift
│   ├── conditional_destroy.swift
│   └── deinit_struct.swift
├── diagnostics/
│   ├── use_after_move.swift
│   ├── implicit_copy.swift
│   ├── consume_during_borrow.swift
│   ├── double_consume.swift
│   ├── partial_consume_with_deinit.swift
│   ├── escaping_capture.swift
│   └── class_rejected.swift
├── silgen/
│   ├── ownership_sil.swift
│   ├── trivial_sil.swift
│   └── deinit_sil.swift
├── irgen/
│   ├── no_arc_calls.swift
│   ├── deinit_lowering.swift
│   └── trivial_lowering.swift
└── e2e/
    ├── compile_arm64.swift
    ├── compile_riscv.swift
    ├── compile_wasm.swift
    └── compile_x86_64.swift
```

#### 8.2.3 Test Migration from Swift Test Suite

Many existing Swift tests can be adapted:

| Original Test Area | Action | Estimated Count |
|-------------------|--------|----------------|
| `test/SILOptimizer/moveonly_*` | KEEP and extend | ~50 tests |
| `test/SILOptimizer/noncopyable_*` | KEEP and extend | ~30 tests |
| `test/SILOptimizer/arc_*` | DELETE | ~40 tests |
| `test/SILOptimizer/ownership_*` | KEEP | ~20 tests |
| `test/SILGen/moveonly_*` | KEEP and extend | ~30 tests |
| `test/IRGen/class_*` | DELETE | ~30 tests |
| `test/IRGen/objc_*` | DELETE | ~50 tests |

### 8.3 Continuous Integration

The TinySwift CI pipeline (defined in `07_build_system_plan.md`) runs these test
suites on every commit:

1. **Ownership tests** — All tests in `test/TinySwift/ownership/`
2. **Diagnostic tests** — All tests in `test/TinySwift/diagnostics/`
3. **SIL tests** — All tests in `test/TinySwift/silgen/` and `test/TinySwift/irgen/`
4. **E2E tests** — Cross-compilation to all 4 targets
5. **Binary size regression** — Verify no unexpected size growth

---

## 9. Appendix: SIL Ownership Quick Reference

### 9.1 Value Ownership Kinds

```
@owned      — The value must be consumed exactly once on every path
@guaranteed — The value is borrowed; must not be consumed
@unowned    — Instantaneously valid; must be copied before use
@none       — Trivial value; no ownership tracking
```

### 9.2 Ownership Lattice

```
        @none (top)
       /  |   \
@owned @guaranteed @unowned
       \  |   /
        Any (bottom — constraint only)
```

### 9.3 Parameter Conventions

| Convention | Ownership | Caller Responsibility | Callee Responsibility |
|-----------|-----------|----------------------|----------------------|
| `@owned` | Transfer | Give up ownership | Consume or destroy |
| `@guaranteed` | Borrow | Keep value alive | Do not consume |
| `@in` | Transfer (address) | Give up ownership | Consume or destroy |
| `@inout` | Exclusive access | Retain ownership | May mutate |
| `@in_guaranteed` | Borrow (address) | Keep value alive | Do not consume |

### 9.4 Key SIL Instruction Semantics

```
copy_value %x       — Produces @owned copy; increments refcount (classes) or copies (values)
destroy_value %x    — Consumes @owned value; decrements refcount or calls deinit
move_value %x       — Forwards ownership; source becomes invalid
begin_borrow %x     — Starts @guaranteed scope from @owned value
end_borrow %x       — Ends @guaranteed scope
load [copy] %addr   — Loads and copies (produces @owned)
load [take] %addr   — Loads and takes ownership (address becomes invalid)
load_borrow %addr   — Loads with borrow scope (produces @guaranteed)
store %x to [init]  — Stores to uninitialized address
store %x to [assign]— Stores to initialized address (old value destroyed)
```

### 9.5 TinySwift Ownership Decision Matrix

```
╔══════════════════════════╦═══════════╦════════════════╦═══════════════╗
║ Operation                ║ Trivial   ║ Non-Trivial    ║ Has deinit    ║
╠══════════════════════════╬═══════════╬════════════════╬═══════════════╣
║ Assignment (let x = y)   ║ Copy      ║ Move           ║ Move          ║
║ Parameter (default)      ║ Copy      ║ Borrow         ║ Borrow        ║
║ Parameter (consuming)    ║ Copy      ║ Move           ║ Move          ║
║ Parameter (borrowing)    ║ Copy      ║ Borrow         ║ Borrow        ║
║ Parameter (inout)        ║ Exclusive ║ Exclusive      ║ Exclusive     ║
║ Return value             ║ Copy      ║ Move           ║ Move          ║
║ Closure capture          ║ Copy      ║ Move           ║ Move          ║
║ Scope exit (unused)      ║ No-op     ║ destroy_value  ║ deinit called ║
║ Partial field access     ║ Copy      ║ Move field     ║ ERROR         ║
║ Explicit `copy x`        ║ Copy      ║ Requires impl  ║ Requires impl ║
╚══════════════════════════╩═══════════╩════════════════╩═══════════════╝
```

---

## 10. Cross-Document Consistency

### 10.1 Alignment with Deletion Plan (02)

The deletion plan (`02_deletion_modification_plan.md`) identifies these ARC-related items:
- `lib/SILOptimizer/ARC/` — classified as DELETE → **consistent** with Phase 3
- `stdlib/public/runtime/` — classified as DELETE → **consistent** with Phase 4
- `lib/IRGen/GenHeap.cpp` — classified as DELETE → **consistent** with Phase 4
- `lib/SILGen/` — classified as MODIFY → **consistent** with Phase 1

### 10.2 Alignment with Builtins Design (04)

The builtins design (`04_existentials_metadata_builtins_design.md`) specifies:
- Minimal runtime with no ARC functions → **consistent** with Phase 4
- `Builtins.swift` uses no retain/release intrinsics → **consistent**
- Static dispatch only (monomorphization) → **consistent** with §7.2

### 10.3 Alignment with Build System (07)

The build system plan (`07_build_system_plan.md`) specifies:
- CMake removes `lib/SILOptimizer/ARC/` from build → **consistent** with Phase 3
- No runtime library linked → **consistent** with Phase 4
- Cross-compilation for embedded targets → **consistent** with ownership model
  (no runtime dependencies for ownership checking)

### 10.4 Alignment with Risk Register (08)

The risk register (`08_risk_register.md`) identifies:
- R-01 (ClassDecl Coupling) → ARC removal depends on class removal being complete first
- R-02 (ARC Pipeline) → Direct subject of this document
- R-03 (Ownership Checker Soundness) → Addressed in §5 (checker design)
- R-09 (Test Infrastructure Gap) → Addressed in §8 (testing strategy)

---

*End of Document*

**Total estimated implementation effort:** 10-14 weeks for all 5 phases
**Critical path:** Phase 1 (SILGen) → Phase 2 (Checker) → Phase 5 (SIL cleanup)
**Parallel work:** Phase 3 (ARC optimizer deletion) and Phase 4 (runtime removal) can
proceed in parallel with Phase 2 once SILGen changes are stable.
