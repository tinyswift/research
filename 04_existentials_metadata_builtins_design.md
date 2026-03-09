# TinySwift Research Task 4: Existentials, Metadata, and Builtins Design

> **Project**: TinySwift -- A stripped-down Swift compiler fork supporting only value types,
> Rust-style ownership, no ARC, no ObjC interop, no runtime metadata, targeting embedded platforms.
>
> **Date**: 2026-03-09
> **Depends on**: Task 1 (Compiler Audit), Task 2 (Ownership Model), Task 3 (SIL Pipeline)
> **Deliverables**: This design document, `Builtins.swift`, `Runtime.c`

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Metadata Elimination Strategy](#2-metadata-elimination-strategy)
3. [Existential Type Removal](#3-existential-type-removal)
4. [Static-Dispatch Generics Design](#4-static-dispatch-generics-design)
5. [TinySwift Builtins Design](#5-tinyswift-builtins-design)
6. [Runtime.c Design](#6-runtimec-design)
7. [Bootstrap Strategy](#7-bootstrap-strategy)
8. [Cross-Platform Considerations](#8-cross-platform-considerations)
9. [Implementation Roadmap](#9-implementation-roadmap)
10. [Appendix A: Full Builtin Intrinsics Catalog](#appendix-a-full-builtin-intrinsics-catalog)
11. [Appendix B: Metadata Structures Reference](#appendix-b-metadata-structures-reference)
12. [Appendix C: Error Messages Catalog](#appendix-c-error-messages-catalog)

---

## 1. Executive Summary

### 1.1 Purpose

This document defines TinySwift's approach to three deeply interconnected systems: runtime
metadata, existential types, and the minimal builtin standard library. In full Swift, these
three areas are tightly coupled -- existential containers reference type metadata at runtime,
the standard library emits metadata for all types, and Builtin intrinsics are the foundation
upon which the standard library types are constructed.

TinySwift eliminates runtime metadata entirely and removes existential types. This is not a
degradation -- it is a deliberate architectural choice for embedded systems where every byte
matters and dynamic dispatch through existential containers is an unacceptable cost.

### 1.2 Core Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Zero runtime metadata** | Embedded targets have no use for type reflection. Eliminating metadata saves code size and removes an entire class of runtime dependencies. |
| **No existential types (`any P`)** | Existential containers require heap allocation or inline storage with runtime metadata lookups. Both are unacceptable for embedded targets. |
| **Full monomorphization** | All generic code is specialized at compile time. No witness tables at runtime. Follows the Embedded Swift model. |
| **Minimal builtins** | Only primitive numeric types, Bool, Optional, unsafe pointers, and MemoryLayout. No String, no Array, no Dictionary. |
| **C-only runtime** | The TinySwift "runtime" is a handful of C functions: memcpy, memset, trap. No Swift runtime library. |

### 1.3 Relationship to Embedded Swift

TinySwift's approach is directly informed by Embedded Swift (SE-0421 and the ongoing
`-enable-embedded-swift` flag in the compiler). Embedded Swift already eliminates most
runtime metadata and restricts existential types. TinySwift goes further:

| Feature | Full Swift | Embedded Swift | TinySwift |
|---------|-----------|---------------|-----------|
| Runtime metadata | Full type metadata, protocol conformances, generic witness tables | Reduced: no class metadata for non-ObjC, some protocol metadata | **None**: zero metadata emission |
| Existential types | Full support with inline/outline storage | Restricted: no allocating existentials | **Removed entirely** |
| Generics | Witness-table dispatch + specialization | Mandatory specialization | **Mandatory monomorphization** |
| ARC | Full reference counting | Reduced (no ObjC bridging) | **No ARC at all** |
| Standard library | Full stdlib | Subset of stdlib | **Custom builtins only** |
| Class types | Full class hierarchy | Restricted | **No classes** |
| Runtime library | libswiftCore.dylib (~10MB) | Embedded runtime (~50KB) | **~2KB C functions** |

### 1.4 Scope of This Document

This document covers:

1. **What metadata exists** in the full Swift compiler and how it is generated (Section 2)
2. **How we eliminate it** and what compiler changes are needed (Section 2)
3. **Why existential types are removed** and the alternative dispatch model (Section 3)
4. **Static-dispatch generics** via monomorphization (Section 4)
5. **The Builtins.swift file** -- TinySwift's entire "standard library" (Section 5)
6. **The Runtime.c file** -- the minimal C runtime (Section 6)
7. **How to bootstrap** the compiler with these primitives (Section 7)

---

## 2. Metadata Elimination Strategy

### 2.1 What Metadata Exists in Full Swift

The Swift compiler generates extensive runtime metadata for every type in a compiled module.
This metadata lives in dedicated sections of the binary (e.g., `__swift5_types` on Mach-O,
`.swift5_types` on ELF) and is consumed by the Swift runtime for:

- Dynamic casting (`as?`, `as!`)
- Protocol conformance checking at runtime
- Generic type instantiation
- Reflection (`Mirror`)
- Existential container management
- Class hierarchy walking

#### 2.1.1 Metadata Generation: GenMeta.cpp

The primary metadata generation code lives in `lib/IRGen/GenMeta.cpp`. This is one of the
largest files in the compiler (approximately 6,000+ lines). It contains several key builder
classes that emit LLVM IR for type metadata:

**ClassContextDescriptorBuilder**

Generates type context descriptors for class types. This includes:

```
struct ClassContextDescriptor {
    ContextDescriptorFlags flags;           // 4 bytes
    RelativePointer<const char> name;       // 4 bytes (relative)
    RelativePointer<MetadataAccessFunction> accessFunction;  // 4 bytes
    RelativePointer<FieldDescriptor> fields; // 4 bytes
    uint32_t superclassType;                // 4 bytes
    uint32_t negativeSizeOrResilientBounds;  // 4 bytes
    uint32_t positiveSizeOrResilientBounds;  // 4 bytes
    uint32_t numImmediateMembers;           // 4 bytes
    uint32_t numFields;                     // 4 bytes
    uint32_t fieldOffsetVectorOffset;       // 4 bytes
    // ... generic signature, vtable, override table
};
```

A single class with 5 methods and 3 properties generates approximately 200-400 bytes of
metadata. For embedded targets with 32KB of flash, this is catastrophic.

**TinySwift action: Entire ClassContextDescriptorBuilder is dead code. We emit no classes.**

**StructContextDescriptorBuilder**

Generates type context descriptors for struct types:

```
struct StructContextDescriptor {
    ContextDescriptorFlags flags;           // 4 bytes
    RelativePointer<const char> name;       // 4 bytes
    RelativePointer<MetadataAccessFunction> accessFunction;  // 4 bytes
    RelativePointer<FieldDescriptor> fields; // 4 bytes
    uint32_t numFields;                     // 4 bytes
    uint32_t fieldOffsetVectorOffset;       // 4 bytes
    // ... generic signature if generic
};
```

Even a simple `struct Point { var x: Int; var y: Int }` generates a StructContextDescriptor
(~24 bytes minimum), a field descriptor (~16 bytes per field), and a metadata access
function (~20 bytes of code). Total: ~76 bytes for a struct that occupies 16 bytes of actual
data.

**TinySwift action: Eliminate entirely. Struct layout is computed at compile time.**

**EnumContextDescriptorBuilder**

Generates type context descriptors for enum types:

```
struct EnumContextDescriptor {
    ContextDescriptorFlags flags;           // 4 bytes
    RelativePointer<const char> name;       // 4 bytes
    RelativePointer<MetadataAccessFunction> accessFunction;  // 4 bytes
    RelativePointer<FieldDescriptor> fields; // 4 bytes
    uint32_t numPayloadCasesAndPayloadSizeOffset; // 4 bytes
    uint32_t numEmptyCases;                 // 4 bytes
    // ... generic signature if generic
};
```

**TinySwift action: Eliminate. Enum discriminants are determined statically.**

**ProtocolDescriptorBuilder**

Generates protocol descriptors and protocol requirement lists:

```
struct ProtocolDescriptor {
    ContextDescriptorFlags flags;           // 4 bytes
    RelativePointer<const char> name;       // 4 bytes
    uint32_t numRequirementsInSignature;    // 4 bytes
    uint32_t numRequirements;               // 4 bytes
    RelativePointer<ProtocolRequirement> requirements; // 4 bytes
    // ... associated type names
};

struct ProtocolRequirement {
    ProtocolRequirementFlags flags;         // 4 bytes
    RelativePointer<void> defaultImpl;      // 4 bytes
};
```

Each protocol conformance also requires a witness table descriptor and potentially a witness
table itself (containing function pointers for each requirement).

**TinySwift action: Eliminate. Protocols exist only at compile time for type checking.**

#### 2.1.2 Metadata Generation: GenDecl.cpp

`lib/IRGen/GenDecl.cpp` handles declaration-level IR generation. Key metadata-related
functions include:

| Function | Purpose | TinySwift |
|----------|---------|-----------|
| `emitTypeMetadataRecords()` | Emits metadata records for all types in the module | **Remove** |
| `emitProtocolConformances()` | Emits protocol conformance records | **Remove** |
| `emitFieldDescriptors()` | Emits field name and type info for reflection | **Remove** |
| `emitReflectionMetadata()` | Emits Mirror-compatible reflection data | **Remove** |
| `emitBuiltinReflectionMetadata()` | Emits reflection data for builtin types | **Remove** |
| `emitProtocolConformanceRecord()` | Single conformance record | **Remove** |
| `emitAssociatedTypeMetadataRecord()` | Associated type witness | **Remove** |

#### 2.1.3 Metadata Generation: GenProto.cpp

`lib/IRGen/GenProto.cpp` generates protocol witness tables and existential container code:

**Witness Tables**

```
// A witness table for protocol conformance MyStruct: MyProtocol
struct WitnessTable {
    RelativePointer<ProtocolConformanceDescriptor> descriptor;
    FunctionPointer witnesses[];  // one per protocol requirement
};
```

For a protocol with 5 requirements, each witness table is at least 44 bytes (descriptor
pointer + 5 function pointers on 64-bit). If 10 types conform, that is 440 bytes of witness
tables alone, plus the protocol descriptor, plus the conformance descriptors.

**TinySwift action: No witness tables. Protocol conformance is checked at compile time only.
All dispatch is static, resolved by the monomorphization pass.**

**Existential Containers**

When a value is stored as `any P` (an existential type), Swift allocates an existential
container:

```
// Opaque existential container layout
struct OpaqueExistentialContainer {
    void *fixedSizeBuffer[3];  // 24 bytes inline storage
    Metadata *type;            // 8 bytes
    WitnessTable *wtable;      // 8 bytes per protocol
};  // Total: 40 bytes minimum for single protocol
```

If the value is larger than 24 bytes, the inline buffer stores a pointer to heap-allocated
storage instead. This means existential types have:

1. **Space overhead**: 40 bytes minimum per existential value
2. **Time overhead**: Indirect dispatch through witness table function pointers
3. **Heap allocation risk**: Values > 24 bytes require heap allocation
4. **Metadata dependency**: Requires runtime type metadata

**TinySwift action: Existential containers are never created. See Section 3.**

#### 2.1.4 Metadata Generation: GenReflection.cpp

`lib/IRGen/GenReflection.cpp` generates reflection metadata that allows `Mirror` to
introspect values at runtime:

```
// Field descriptor (one per struct/class/enum)
struct FieldDescriptor {
    uint32_t mangledTypeName;   // relative pointer
    uint32_t superclass;        // relative pointer
    FieldDescriptorKind kind;   // 2 bytes
    uint16_t fieldRecordSize;   // 2 bytes
    uint32_t numFields;         // 4 bytes
    FieldRecord fields[];       // variable
};

struct FieldRecord {
    FieldRecordFlags flags;     // 4 bytes
    uint32_t mangledTypeName;   // relative pointer
    uint32_t fieldName;         // relative pointer
};
```

Each field record is 12 bytes. A struct with 5 fields generates 60 bytes of field records
plus the descriptor header (~16 bytes), plus the mangled type name strings. For embedded
targets, this is pure waste -- reflection is never used.

**TinySwift action: Eliminate completely. No reflection metadata emission.**

#### 2.1.5 Metadata Generation: MetadataLayout.cpp

`lib/IRGen/MetadataLayout.cpp` computes the in-memory layout of type metadata objects.
This is used to:

- Determine offsets within metadata records
- Compute metadata sizes for allocation
- Handle resilient metadata layout

**TinySwift action: Remove metadata layout computation. Type layout (size, stride, alignment)
is computed at compile time and baked into the generated code as constants.**

#### 2.1.6 Summary of Metadata Code to Remove

| File | Lines (approx) | TinySwift Action |
|------|-------|-----------------|
| `GenMeta.cpp` | ~6,000 | **Remove** all metadata builders; keep only type layout computation |
| `GenDecl.cpp` | ~4,500 | **Remove** metadata emission functions; keep declaration codegen |
| `GenProto.cpp` | ~4,200 | **Remove** witness table emission; keep static protocol checking |
| `GenReflection.cpp` | ~2,200 | **Remove entirely** |
| `MetadataLayout.cpp` | ~1,800 | **Remove** metadata layout; keep type layout |
| `GenValueWitness.cpp` | ~2,000 | **Replace** with compile-time value operations |
| `GenCast.cpp` | ~2,500 | **Simplify** dramatically -- no dynamic casts |
| `GenExistential.cpp` | ~1,800 | **Remove entirely** |
| **Total removed** | **~25,000** | Approximately 25,000 lines of IRGen code eliminated |

### 2.2 What TinySwift Eliminates

TinySwift eliminates **all** runtime metadata. This is a clean, total elimination:

#### 2.2.1 No Type Context Descriptors

Every type in full Swift has a context descriptor -- a data structure embedded in the binary
that describes the type to the runtime. TinySwift emits none:

- No `StructContextDescriptor` for any struct
- No `EnumContextDescriptor` for any enum
- No `ClassContextDescriptor` (no classes at all)
- No `ProtocolDescriptor` for any protocol
- No `ModuleContextDescriptor`

**Implementation**: The IRGen pass that calls `emitTypeMetadataRecords()` in `GenDecl.cpp`
will have this call removed. The function will become a no-op.

#### 2.2.2 No Witness Tables

Full Swift emits witness tables for every protocol conformance:

```swift
// In full Swift, this conformance:
struct Point: Equatable {
    var x: Int, y: Int
    static func == (lhs: Point, rhs: Point) -> Bool {
        lhs.x == rhs.x && lhs.y == rhs.y
    }
}

// Generates a witness table in the binary:
// witness_table Point: Equatable {
//     method #Equatable."==": @Point_Equatable_eq
// }
```

In TinySwift, when you write `func foo<T: Equatable>(_ a: T, _ b: T) -> Bool`, the compiler
monomorphizes it for each concrete type used. The call `foo(p1, p2)` where `p1` and `p2` are
`Point` values becomes a direct call to a specialized `foo_Point(Point, Point) -> Bool` that
directly calls `Point.==`. No witness table indirection.

**Implementation**: `GenProto.cpp`'s witness table emission is skipped. The SILOptimizer's
`GenericSpecializer` pass is made mandatory (it already exists in `lib/SILOptimizer/IPO/`).

#### 2.2.3 No Metadata Access Functions

Full Swift generates "metadata access functions" -- runtime functions that return a pointer
to a type's metadata. These are called when:

- Instantiating generic types at runtime
- Performing dynamic casts
- Creating existential containers
- Accessing protocol conformances dynamically

```c
// Generated metadata access function for a generic type:
Metadata *MyGenericType_metadata_accessor(Metadata *T) {
    return swift_getGenericMetadata(
        &MyGenericType_descriptor,
        T,
        &MyGenericType_pattern
    );
}
```

**TinySwift action: None of these are generated. All generic types are monomorphized, so
there is no runtime generic instantiation.**

#### 2.2.4 No Protocol Conformance Records

Full Swift embits protocol conformance records in `__swift5_proto` / `.swift5_proto`
sections. These are scanned at runtime to find conformances. TinySwift emits nothing into
these sections.

**Implementation**: The section emission in `GenDecl.cpp` that writes to
`SWIFT_PROTOCOL_CONFORMANCES_SECTION` is removed.

#### 2.2.5 No Reflection Metadata

Full Swift emits reflection metadata in several sections:

| Section | Purpose | TinySwift |
|---------|---------|-----------|
| `__swift5_reflstr` | Mangled type name strings | **Not emitted** |
| `__swift5_fieldmd` | Field descriptors | **Not emitted** |
| `__swift5_assocty` | Associated type records | **Not emitted** |
| `__swift5_builtin` | Builtin type descriptors | **Not emitted** |
| `__swift5_capture` | Capture descriptors | **Not emitted** |
| `__swift5_typeref` | Type reference strings | **Not emitted** |
| `__swift5_types` | Type context descriptors | **Not emitted** |
| `__swift5_proto` | Protocol conformance records | **Not emitted** |
| `__swift5_protos` | Protocol descriptors | **Not emitted** |
| `__swift5_mpenum` | Multi-payload enum descriptors | **Not emitted** |

**Implementation**: All section registration in `GenDecl.cpp` and `GenReflection.cpp` is
removed. The linker will see no Swift-specific metadata sections.

### 2.3 What Replaces Metadata

Metadata exists because full Swift needs runtime flexibility. TinySwift trades flexibility
for predictability and small code size. Here is what replaces each use case:

#### 2.3.1 Type Layout Information

**Full Swift**: Stored in metadata, queried at runtime via `swift_getTypeLayout()`.

**TinySwift**: Computed at compile time. `MemoryLayout<T>.size`, `.stride`, and `.alignment`
are resolved to compile-time constants via the `Builtin.sizeof`, `Builtin.strideof`, and
`Builtin.alignof` intrinsics. These are already handled by the compiler during SILGen.

```swift
// TinySwift: this becomes a compile-time constant
let size = MemoryLayout<Int32>.size  // Resolved to 4 at compile time

// SIL:
// %0 = builtin "sizeof"<Int32>() : $Builtin.Word
// This is lowered to a constant in IRGen
```

#### 2.3.2 Generic Dispatch

**Full Swift**: Witness table dispatch. A generic function receives a witness table pointer
and calls through it:

```
// SIL for generic dispatch:
%wtable = witness_method $T, #Equatable."==" : ...
%result = apply %wtable(%arg1, %arg2)
```

**TinySwift**: Monomorphization. The generic function is specialized for each concrete type:

```
// SIL after monomorphization:
// No witness table. Direct call:
%result = function_ref @specialized_equals_Int32
apply %result(%arg1, %arg2)
```

#### 2.3.3 Dynamic Casting

**Full Swift**: `as?` and `as!` operators query runtime metadata to check type relationships.

**TinySwift**: Dynamic casting is not supported. All type relationships are known at compile
time. `as?` and `as!` are compile errors in TinySwift except when the compiler can statically
determine the cast succeeds or fails:

```swift
let x: Int = 42
let y = x as Int  // OK: trivially true, no-op
let z = x as? String  // ERROR: dynamic casting not supported in TinySwift
```

#### 2.3.4 Protocol Conformance

**Full Swift**: Conformance records are scanned at runtime to resolve protocol conformances,
especially for cross-module generic specialization.

**TinySwift**: Conformance is checked at compile time only. The type checker verifies that
all required protocol methods are implemented. The SIL optimizer then monomorphizes all
generic code, replacing protocol-based dispatch with direct calls. No runtime conformance
checking is needed because no runtime generic instantiation occurs.

#### 2.3.5 Reflection

**Full Swift**: `Mirror` uses reflection metadata to enumerate properties.

**TinySwift**: `Mirror` does not exist. No reflection is available. Debugging on embedded
targets uses JTAG/SWD with debug info (DWARF), not runtime reflection.

### 2.4 Compiler Changes for Metadata Elimination

#### 2.4.1 IRGen Changes

The following changes are needed in `lib/IRGen/`:

**GenMeta.cpp** -- Guard all metadata emission behind a check:

```cpp
// Before:
void IRGenModule::emitStructDecl(StructDecl *sd) {
    emitStructMetadata(*this, sd);
    emitFieldDescriptor(sd);
    // ... emit code
}

// After (TinySwift):
void IRGenModule::emitStructDecl(StructDecl *sd) {
    if (!getOptions().TinySwift) {
        emitStructMetadata(*this, sd);
        emitFieldDescriptor(sd);
    }
    // ... emit code (always)
}
```

This pattern applies to every `emitXxxMetadata` call in IRGen. The `TinySwift` flag is
propagated from the frontend via `IRGenOptions`.

**GenDecl.cpp** -- Skip section emission:

```cpp
void IRGenModule::emitGlobalLists() {
    if (getOptions().TinySwift) {
        // Emit nothing into Swift metadata sections
        return;
    }
    emitAutolinkInfo();
    emitProtocolConformances();
    emitTypeMetadataRecords();
    // ...
}
```

**GenReflection.cpp** -- Skip entirely:

```cpp
void IRGenModule::emitReflectionMetadata() {
    if (getOptions().TinySwift) return;
    // ... existing reflection emission
}
```

#### 2.4.2 SILGen Changes

SILGen must avoid generating SIL instructions that reference metadata:

| SIL Instruction | Full Swift Purpose | TinySwift |
|----------------|-------------------|-----------|
| `metatype $T.Type` | Get metatype value | **Keep only for MemoryLayout** (static) |
| `init_existential_addr` | Create existential container | **Error** |
| `open_existential_addr` | Open existential container | **Error** |
| `alloc_existential_buffer` | Allocate existential inline buffer | **Error** |
| `witness_method` | Look up witness table method | **Error** (must be monomorphized) |
| `checked_cast_br` | Dynamic cast with branch | **Error** in most cases |
| `unconditional_checked_cast` | Dynamic cast, trap on failure | **Error** |
| `metatype_value` | Runtime metatype value | **Error** |

The SILGen changes ensure that if any code path would generate these instructions (except
where statically resolvable), a diagnostic is emitted instead.

#### 2.4.3 Diagnostic Messages

When TinySwift encounters code that would require runtime metadata, it must produce clear
error messages. The full catalog is in Appendix C, but here are the key ones:

```
error: existential type 'any P' is not available in TinySwift
note: use a generic parameter 'T: P' instead, which will be monomorphized

error: dynamic cast ('as?', 'as!') is not available in TinySwift
note: all type relationships must be known at compile time

error: 'Mirror' and runtime reflection are not available in TinySwift
note: use DWARF debug info with a debugger for type inspection

error: protocol 'P' cannot be used as a type in TinySwift
note: protocols in TinySwift are compile-time-only constraints for generics

error: class types are not available in TinySwift
note: use structs with manual resource management instead
```

### 2.5 Binary Size Impact

To quantify the impact of metadata elimination, consider a moderate Swift module with:
- 20 struct types, 5 enum types
- 10 protocol definitions
- 30 protocol conformances
- Average 4 fields per struct
- Average 3 requirements per protocol

**Metadata size in full Swift** (estimated):

| Category | Per-item Size | Count | Total |
|----------|--------------|-------|-------|
| Struct context descriptors | ~40 bytes | 20 | 800 bytes |
| Enum context descriptors | ~36 bytes | 5 | 180 bytes |
| Protocol descriptors | ~32 bytes | 10 | 320 bytes |
| Protocol requirements | ~8 bytes each | 30 total | 240 bytes |
| Protocol conformance records | ~16 bytes | 30 | 480 bytes |
| Witness tables | ~32 bytes avg | 30 | 960 bytes |
| Field descriptors | ~12 bytes/field | 80 fields | 960 bytes |
| Field descriptor headers | ~16 bytes | 25 | 400 bytes |
| Metadata access functions | ~40 bytes code | 25 | 1,000 bytes |
| Mangled type name strings | ~30 bytes avg | 25 | 750 bytes |
| Reflection strings | ~20 bytes avg | 80 | 1,600 bytes |
| **Total** | | | **~7,690 bytes** |

For an embedded target with 32KB flash, this represents approximately **24%** of available
flash consumed by metadata alone. On a 16KB target (common for sensor nodes), it is **48%**.

TinySwift eliminates 100% of this overhead. The savings scale with program complexity --
larger programs save even more.

### 2.6 Value Witness Tables

Value witness tables (VWTs) deserve special discussion because they straddle the line between
"metadata" and "operational code."

#### 2.6.1 What Value Witness Tables Contain

In full Swift, every type has a value witness table containing function pointers for
fundamental value operations:

```c
struct ValueWitnessTable {
    void (*initializeBufferWithCopyOfBuffer)(OpaqueValue *dest, OpaqueValue *src, Metadata *self);
    void (*destroy)(OpaqueValue *value, Metadata *self);
    void (*initializeWithCopy)(OpaqueValue *dest, OpaqueValue *src, Metadata *self);
    void (*assignWithCopy)(OpaqueValue *dest, OpaqueValue *src, Metadata *self);
    void (*initializeWithTake)(OpaqueValue *dest, OpaqueValue *src, Metadata *self);
    void (*assignWithTake)(OpaqueValue *dest, OpaqueValue *src, Metadata *self);
    unsigned (*getEnumTagSinglePayload)(const OpaqueValue *enumValue, unsigned numEmptyCases, Metadata *self);
    void (*storeEnumTagSinglePayload)(OpaqueValue *enumValue, unsigned tag, unsigned numEmptyCases, Metadata *self);
    size_t size;
    size_t stride;
    uint32_t flags;        // alignment, POD-ness, bitwiseTakable, etc.
    uint32_t extraInhabitantCount;
};
```

Each VWT is 96 bytes on 64-bit platforms (12 entries x 8 bytes). For 25 types, that is 2,400
bytes of VWT data.

#### 2.6.2 TinySwift VWT Replacement

TinySwift does not emit VWTs. Instead, value operations are resolved at compile time:

- **size/stride/alignment**: Become compile-time constants via `Builtin.sizeof`, etc.
- **initializeWithCopy**: For POD types (all TinySwift types are POD or have ownership
  semantics), this is a `memcpy` of known size. The compiler inlines it.
- **destroy**: For owned values, the compiler inserts explicit destruction calls based on
  the ownership model (Task 2). For POD types, destroy is a no-op.
- **initializeWithTake**: Same as `memcpy` for POD types. For owned values, it is a move
  (memcpy + source invalidation).
- **assignWithCopy/Take**: Same pattern -- resolved to concrete operations at compile time.

The `GenValueWitness.cpp` file (~2,000 lines) is replaced by a much smaller set of helpers
that emit concrete `memcpy`/`memset` calls of known sizes.

### 2.7 Metadata Elimination: Compile-Time Guarantees

To ensure that metadata elimination is complete and correct, TinySwift adds a verification
pass after IRGen:

**NoMetadataVerifier** -- A pass that scans the generated LLVM IR module and asserts that:

1. No global variables are in Swift metadata sections
2. No calls to `swift_getGenericMetadata` or related runtime functions exist
3. No `swift_allocObject` / `swift_deallocObject` calls exist
4. No witness table global variables exist
5. No type context descriptor globals exist

If any of these conditions are violated, the compiler emits an internal error, indicating
that the metadata elimination was incomplete. This is a safety net during development.

```cpp
// lib/IRGen/NoMetadataVerifier.cpp (new file)
void verifyNoMetadata(llvm::Module &M) {
    for (auto &GV : M.globals()) {
        StringRef section = GV.getSection();
        if (section.starts_with("__swift5_") || section.starts_with(".swift5_")) {
            llvm::report_fatal_error(
                "TinySwift: metadata found in section " + section +
                " for symbol " + GV.getName());
        }
    }
    for (auto &F : M) {
        if (F.getName().starts_with("swift_get") ||
            F.getName().starts_with("swift_alloc") ||
            F.getName().starts_with("swift_dealloc")) {
            llvm::report_fatal_error(
                "TinySwift: runtime function reference " + F.getName());
        }
    }
}
```

---

## 3. Existential Type Removal

### 3.1 What Are Existential Types?

In Swift, an existential type is a type that represents "any value conforming to protocol P."
Written as `any P` (or just `P` in pre-Swift 5.7 code), existential types provide runtime
polymorphism over protocols.

```swift
// Full Swift: existential type usage
protocol Drawable {
    func draw()
}

struct Circle: Drawable {
    func draw() { /* ... */ }
}

struct Square: Drawable {
    func draw() { /* ... */ }
}

// 'shape' is an existential: it can hold any Drawable value
let shape: any Drawable = Circle()
shape.draw()  // Dispatched through witness table at runtime
```

### 3.2 Why TinySwift Removes Existential Types

Existential types are removed from TinySwift for five interconnected reasons:

#### 3.2.1 Reason 1: Runtime Metadata Dependency

Existential containers store a pointer to the contained value's type metadata. Since
TinySwift emits no type metadata, existential containers cannot be constructed.

The existential container layout requires:
```
[value storage (24 bytes)] [Metadata* (8 bytes)] [WitnessTable* (8 bytes)]
```

Without metadata and witness tables, the container is meaningless.

#### 3.2.2 Reason 2: Heap Allocation Risk

Values larger than 24 bytes (3 machine words) cannot fit in the existential container's
inline buffer. Full Swift heap-allocates these values:

```swift
struct LargePoint: Drawable {
    var x, y, z, w: Double  // 32 bytes -- exceeds inline buffer
    func draw() { /* ... */ }
}

// This triggers a heap allocation:
let shape: any Drawable = LargePoint(x: 1, y: 2, z: 3, w: 4)
//  ^^^^^^^^^^^^^^^^^^^^^^
//  Compiler calls swift_allocObject to heap-allocate the LargePoint
//  and stores a pointer in the existential's inline buffer
```

TinySwift targets freestanding environments without a heap. Even with an optional allocator,
hidden heap allocations from existential boxing are unacceptable for deterministic embedded
systems.

#### 3.2.3 Reason 3: Code Size

Existential management code is substantial. The compiler generates:

- `init_existential_addr` lowering (~50-100 bytes of code per use)
- `open_existential_addr` lowering
- Value witness table dispatch for copy/move/destroy of the boxed value
- Protocol witness dispatch for each method call

For a program that uses existentials of 3 protocols with 5 types each, the existential
support code can easily reach 2-5KB.

#### 3.2.4 Reason 4: Performance Unpredictability

Existential dispatch is inherently indirect: every protocol method call goes through a
witness table function pointer. This means:

- **No inlining**: The compiler cannot inline through existential dispatch
- **Branch prediction**: Indirect calls are harder for CPU branch predictors
- **Cache misses**: Witness tables and boxed values may be in different cache lines

For real-time embedded systems, this unpredictability is disqualifying.

#### 3.2.5 Reason 5: Simplicity

Removing existential types simplifies the compiler significantly:

| Component | Lines Removed (estimated) |
|-----------|--------------------------|
| `GenExistential.cpp` | ~1,800 |
| Existential-related code in `GenProto.cpp` | ~800 |
| SILGen existential lowering | ~600 |
| SIL existential instructions | ~400 |
| Type checker existential handling | ~500 |
| **Total** | **~4,100 lines** |

### 3.3 How Protocols Still Work

Removing existential types does **not** remove protocols. Protocols remain a core part of
TinySwift's type system -- they just work differently.

#### 3.3.1 Protocols as Compile-Time Constraints

In TinySwift, protocols are **compile-time-only** constructs. They serve as constraints on
generic type parameters, enforcing that concrete types provide required functionality:

```swift
// TinySwift: protocols as constraints
protocol Equatable {
    static func == (lhs: Self, rhs: Self) -> Bool
}

struct Point: Equatable {
    var x: Int32
    var y: Int32

    static func == (lhs: Point, rhs: Point) -> Bool {
        return lhs.x == rhs.x && lhs.y == rhs.y
    }
}

// This is valid TinySwift:
func areEqual<T: Equatable>(_ a: T, _ b: T) -> Bool {
    return a == b
}

// When called:
let result = areEqual(Point(x: 1, y: 2), Point(x: 1, y: 2))

// The compiler monomorphizes to:
// func areEqual_Point(_ a: Point, _ b: Point) -> Bool {
//     return Point.==(a, b)
// }
```

#### 3.3.2 Protocol Conformance Checking

The type checker (Sema) verifies protocol conformances at compile time, exactly as full Swift
does. The only difference is that conformance information is not emitted into the binary.

```swift
struct BadPoint: Equatable {
    var x: Int32
    // ERROR: Type 'BadPoint' does not conform to protocol 'Equatable'
    // Missing: static func == (lhs: BadPoint, rhs: BadPoint) -> Bool
}
```

This error is identical in full Swift and TinySwift. The type checker catches it before
any code generation occurs.

#### 3.3.3 Protocol Extensions and Default Implementations

Protocol extensions work in TinySwift because they are resolved at compile time:

```swift
protocol Printable {
    var description: Int32 { get }
}

extension Printable {
    func printValue() {
        // Default implementation
        let _ = self.description
    }
}

struct Sensor: Printable {
    var description: Int32 { return 42 }
    // Gets printValue() from the extension
}
```

When `sensor.printValue()` is called, the compiler resolves it to the extension method
specialized for `Sensor`. No witness table dispatch.

#### 3.3.4 Associated Types

Associated types work because they are resolved at compile time during type checking:

```swift
protocol Container {
    associatedtype Element
    var count: Int32 { get }
    func element(at index: Int32) -> Element
}

struct IntBuffer: Container {
    typealias Element = Int32
    var count: Int32
    func element(at index: Int32) -> Int32 {
        // ...
    }
}

func firstElement<C: Container>(_ c: C) -> C.Element {
    return c.element(at: 0)
}

// Monomorphized:
// func firstElement_IntBuffer(_ c: IntBuffer) -> Int32 {
//     return c.element(at: 0)
// }
```

The associated type `C.Element` is resolved to `Int32` during monomorphization. No runtime
associated type witness needed.

### 3.4 What Is Not Allowed

The following patterns are compile errors in TinySwift:

#### 3.4.1 Existential Values

```swift
// ERROR: existential type 'any Equatable' is not available in TinySwift
let x: any Equatable = 42

// ERROR: existential type 'any Equatable' is not available in TinySwift
func compare(_ a: any Equatable, _ b: any Equatable) -> Bool { ... }

// ERROR: existential type 'any Drawable' is not available in TinySwift
var shapes: [any Drawable] = []  // Also: Array is not available
```

#### 3.4.2 Protocol-Typed Properties

```swift
struct Canvas {
    // ERROR: protocol 'Drawable' cannot be used as a type in TinySwift
    var background: Drawable

    // OK: use a concrete type or generic parameter
    var background: SolidColor  // concrete type
}

// Or use generics:
struct Canvas<B: Drawable> {
    var background: B  // monomorphized for each concrete B
}
```

#### 3.4.3 Protocol Composition as Type

```swift
// ERROR: protocol composition 'Drawable & Equatable' cannot be used as a type
func process(_ item: Drawable & Equatable) { ... }

// OK: use a generic constraint
func process<T: Drawable & Equatable>(_ item: T) { ... }
```

#### 3.4.4 Dynamic Self in Protocol

```swift
protocol Factory {
    // This is fine -- Self is resolved at compile time
    static func create() -> Self
}

// But this would require existential boxing:
// ERROR in TinySwift
func makeFactory() -> any Factory { ... }
```

### 3.5 Error Messages

When users attempt to use existential types, TinySwift provides clear, helpful error
messages with suggested fixes:

```
error: existential type 'any Drawable' is not available in TinySwift
  --> main.swift:10:12
   |
10 |   let shape: any Drawable = Circle()
   |              ~~~~~~~~~~~~
   |
   = note: TinySwift eliminates runtime metadata required for existential types
   = help: use a concrete type directly:
   |
10 |   let shape: Circle = Circle()
   |              ~~~~~~

error: existential type 'any Drawable' is not available in TinySwift
  --> main.swift:15:20
   |
15 |   func draw(shape: any Drawable) {
   |                    ~~~~~~~~~~~~
   |
   = help: use a generic parameter with a protocol constraint:
   |
15 |   func draw<S: Drawable>(shape: S) {
   |            ~~~~~~~~~~~~~        ~
```

### 3.6 Implementation in the Compiler

#### 3.6.1 Sema (Type Checker) Changes

The type checker needs a relatively simple gate. In `lib/Sema/TypeCheckType.cpp`, when
resolving a type that is an existential (detected via `ExistentialType` or
`ProtocolCompositionType` used as a value type rather than a constraint), emit the diagnostic:

```cpp
// In TypeCheckType.cpp, resolveType():
if (getASTContext().LangOpts.TinySwift) {
    if (auto *existential = type->getAs<ExistentialType>()) {
        diagnose(loc, diag::tinyswift_no_existential,
                 existential->getConstraintType());
        return ErrorType::get(getASTContext());
    }
}
```

#### 3.6.2 SILGen Changes

As a safety net, SILGen will assert if asked to emit existential instructions in TinySwift
mode:

```cpp
// In SILGenExpr.cpp:
void SILGenFunction::emitInitExistential(...) {
    assert(!SGM.getASTContext().LangOpts.TinySwift &&
           "existential emission in TinySwift mode");
    // ... existing code
}
```

This should never trigger if the type checker does its job, but it catches any edge cases.

#### 3.6.3 SILOptimizer Changes

The mandatory SIL pipeline in TinySwift includes a verification pass that scans for any
remaining existential SIL instructions:

```
init_existential_addr
init_existential_ref
init_existential_metatype
open_existential_addr
open_existential_ref
open_existential_metatype
open_existential_box
open_existential_box_value
alloc_existential_box
project_existential_box
dealloc_existential_box
```

If any of these survive into the TinySwift SIL pipeline, it is an internal compiler error.

---

## 4. Static-Dispatch Generics Design

### 4.1 Overview

TinySwift uses **full monomorphization** for all generic code. Every generic function, type,
and protocol requirement is specialized for each concrete type used. This is the same model
used by:

- **Rust**: All generics are monomorphized (except `dyn Trait`)
- **C++ templates**: All templates are instantiated for each type
- **Embedded Swift**: Mandatory specialization with `-enable-embedded-swift`

The key advantage is **zero runtime overhead**: all dispatch is static, all type layouts are
known, and the optimizer can inline and optimize each specialization independently.

### 4.2 The Monomorphization Pass

#### 4.2.1 Existing Infrastructure: GenericSpecializer

The Swift compiler already has a generic specialization pass in
`lib/SILOptimizer/IPO/EagerSpecializer.cpp` and related files. In full Swift, this is an
**optimization** -- the compiler may or may not specialize a generic function depending on
heuristics.

In TinySwift, specialization is **mandatory**. Every generic function must be fully
specialized before IRGen. If a generic function cannot be specialized (because its concrete
type is not known), the compiler emits an error.

#### 4.2.2 How Monomorphization Works

Consider this generic function:

```swift
func max<T: Comparable>(_ a: T, _ b: T) -> T {
    return a > b ? a : b
}

// Usage sites:
let m1 = max(Int32(10), Int32(20))
let m2 = max(Float(1.5), Float(2.5))
```

**Step 1: SILGen** produces generic SIL:

```
sil @max : $@convention(thin) <T: Comparable> (@in_guaranteed T, @in_guaranteed T) -> @out T {
bb0(%0 : $*T, %1 : $*T, %2 : $*T):
    %3 = witness_method $T, #Comparable.">" : $@convention(witness_method: Comparable) <Self: Comparable> (@in_guaranteed Self, @in_guaranteed Self) -> Bool
    %4 = apply %3<T>(%1, %2) : ...
    cond_br %4, bb1, bb2
bb1:
    copy_addr %1 to [init] %0 : $*T
    br bb3
bb2:
    copy_addr %2 to [init] %0 : $*T
    br bb3
bb3:
    return
}
```

**Step 2: Monomorphization** creates specialized versions:

```
// Specialized for Int32:
sil @max_Int32 : $@convention(thin) (Int32, Int32) -> Int32 {
bb0(%0 : $Int32, %1 : $Int32):
    %2 = function_ref @Int32_greater_than  // Direct call, no witness
    %3 = apply %2(%0, %1) : $(Int32, Int32) -> Bool
    cond_br %3, bb1, bb2
bb1:
    return %0 : $Int32
bb2:
    return %1 : $Int32
}

// Specialized for Float:
sil @max_Float : $@convention(thin) (Float, Float) -> Float {
bb0(%0 : $Float, %1 : $Float):
    %2 = function_ref @Float_greater_than  // Direct call
    %3 = apply %2(%0, %1) : $(Float, Float) -> Bool
    cond_br %3, bb1, bb2
bb1:
    return %0 : $Float
bb2:
    return %1 : $Float
}
```

**Step 3: Call site replacement**:

```
// Before:
%result = apply @max<Int32>(%a, %b)

// After:
%result = apply @max_Int32(%a, %b)
```

The generic `@max` function is then dead-code-eliminated since no callers remain.

#### 4.2.3 Mandatory Specialization Pass

TinySwift adds a mandatory SIL pass that runs after type checking and before optimization:

```
Pipeline:
  1. SILGen (produces raw SIL with generic functions)
  2. Mandatory passes (ownership checking, etc.)
  3. >>> TinySwift Mandatory Specialization <<<
  4. Dead function elimination (removes unspecialized generics)
  5. Standard optimization passes
  6. IRGen
```

The mandatory specialization pass:

1. Scans all `apply` instructions in the module
2. For each `apply` of a generic function with concrete type arguments, creates a
   specialized copy
3. Replaces the `apply` with a call to the specialized copy
4. After processing all functions, verifies no unspecialized generic functions remain
   (except those that are never called, which are dead-code-eliminated)

#### 4.2.4 Error: Unable to Specialize

If a generic function is called with a type argument that is itself generic and not yet
known, the pass reports an error:

```swift
func process<T: Equatable>(_ value: T) {
    // If this function is exported and T is not known at this module's compile time:
    // ERROR: cannot specialize generic function 'process' --
    //        type parameter 'T' has no concrete binding
    // NOTE: all generic functions must be fully specializable in TinySwift
}
```

This situation arises primarily with cross-module generics (see Section 4.4).

### 4.3 No Witness Tables at Runtime

In full Swift, witness tables enable generic code to call protocol methods without
specialization:

```
// Full Swift runtime witness table dispatch:
//
// generic func foo<T: P>(_ x: T) calls P.method() via:
// 1. Load witness table pointer from generic parameter metadata
// 2. Load function pointer from witness table at method's offset
// 3. Call through function pointer
//
// This is 2 loads + 1 indirect call = ~10-15 cycles on ARM64
```

TinySwift eliminates this entirely. After monomorphization, all calls are direct:

```
// TinySwift after monomorphization:
//
// foo_ConcreteType(_ x: ConcreteType) calls ConcreteType.method() via:
// 1. Direct call (bl ConcreteType_method)
//
// This is 1 direct call = ~1 cycle on ARM64
```

The performance improvement is significant:
- **10-15x faster** per protocol method call
- **Fully inlinable**: The optimizer can inline the direct call
- **Branch-predictor friendly**: No indirect branches
- **No cache misses**: No witness table data to load

### 4.4 Cross-Module Specialization

Cross-module generics are the hardest problem for monomorphization. When module A defines
a generic function and module B calls it with a concrete type, the specialization must
happen at module B's compile time.

#### 4.4.1 SIL Serialization

TinySwift requires that all generic functions have their SIL serialized into the
`.swiftmodule` file. This is controlled by the `@_alwaysEmitIntoClient` attribute in full
Swift, but in TinySwift, **all generic functions are implicitly `@_alwaysEmitIntoClient`**.

The serialization pipeline:

```
Module A compilation:
  1. Parse + type check
  2. SILGen (produces generic SIL)
  3. Serialize SIL for all generic functions into A.swiftmodule
  4. Also serialize specialized SIL for internally-used specializations
  5. IRGen for non-generic functions

Module B compilation (imports A):
  1. Parse + type check (loads A.swiftmodule)
  2. SILGen (produces SIL referencing A's generic functions)
  3. Deserialize A's generic SIL
  4. Monomorphize: specialize A's generic functions for B's concrete types
  5. IRGen for all functions (including specializations of A's generics)
```

#### 4.4.2 Module Stability Implications

Since TinySwift serializes SIL for all generic functions, the `.swiftmodule` files are
larger than in full Swift. However, for embedded targets, module files are developer-side
artifacts (not deployed), so the size increase is acceptable.

The SIL serialization format already supports this -- the Swift compiler uses it for
`@inlinable` functions and for Embedded Swift's mandatory specialization.

#### 4.4.3 Prespecialization Hints

Module authors can provide prespecialization hints to reduce compile times for common cases:

```swift
// In module A:
@_specialize(where T == Int32)
@_specialize(where T == Float)
func max<T: Comparable>(_ a: T, _ b: T) -> T { ... }
```

The `@_specialize` attribute causes the compiler to emit pre-specialized versions in module
A's object file. Module B can link against these instead of re-specializing. This is the
same mechanism full Swift uses; TinySwift inherits it.

### 4.5 Code Size Considerations

Monomorphization trades runtime overhead for code size: each specialization is a separate
copy of the function. This can cause code bloat.

#### 4.5.1 Mitigation: Function Merging

The LLVM backend includes a function merging pass (`MergeFunctions`) that detects identical
functions and merges them. After monomorphization, many specializations may have identical
machine code (e.g., all integer types of the same size). The merge pass catches these.

TinySwift enables `MergeFunctions` by default (it is off by default in full Swift).

#### 4.5.2 Mitigation: Dead Code Elimination

After monomorphization and inlining, many specialized functions become dead (their only
caller was inlined). Standard dead function elimination removes these.

#### 4.5.3 Mitigation: Outline Common Sequences

The LLVM machine outliner (`MachineOutliner`) identifies repeated instruction sequences and
outlines them into shared functions. This is particularly effective after monomorphization.

TinySwift enables `MachineOutliner` by default.

#### 4.5.4 Expected Code Size Impact

For a typical embedded program:
- 50 generic function instantiations
- Average function size: 100 bytes of machine code
- Monomorphization produces ~50 specialized functions = 5,000 bytes
- After merging + outlining: ~3,000 bytes (40% reduction)
- Savings from eliminated metadata: ~7,000 bytes (from Section 2.5)
- **Net savings: ~4,000 bytes** -- monomorphization actually reduces total binary size
  compared to full Swift because the metadata elimination outweighs the code duplication.

### 4.6 Recursive Generics

Recursive generic instantiation (where a generic function calls itself with a different
type parameter) requires special handling:

```swift
// This would cause infinite monomorphization:
func recurse<T>(_ value: T) {
    recurse(WrappedValue(inner: value))
    //      ^^^^^^^^^^^^^^^^^^^^^^^^^
    //      Each call creates a new type: WrappedValue<T>, WrappedValue<WrappedValue<T>>, ...
}
```

TinySwift detects recursive instantiation during the monomorphization pass and reports an
error:

```
error: recursive generic instantiation detected
  --> main.swift:5:5
   |
 5 |     recurse(WrappedValue(inner: value))
   |     ^^^^^^^ creates unbounded type nesting
   |
   = note: TinySwift requires all generic instantiations to terminate
   = note: instantiation chain: recurse<T> -> recurse<WrappedValue<T>> -> ...
```

The detection uses a depth limit (default: 128 levels of generic nesting). This matches
C++ template instantiation depth limits.

### 4.7 Conditional Conformances

Conditional conformances (where a type conforms to a protocol only when its generic
parameter also conforms) work in TinySwift because they are resolved at compile time:

```swift
struct Pair<A, B> {
    var first: A
    var second: B
}

// Conditional conformance:
extension Pair: Equatable where A: Equatable, B: Equatable {
    static func == (lhs: Pair, rhs: Pair) -> Bool {
        return lhs.first == rhs.first && lhs.second == rhs.second
    }
}

// Usage:
let p1 = Pair(first: Int32(1), second: Int32(2))
let p2 = Pair(first: Int32(1), second: Int32(2))
let eq = p1 == p2  // OK: Int32 is Equatable, so Pair<Int32, Int32> is Equatable
```

The type checker verifies that `Int32: Equatable`, therefore `Pair<Int32, Int32>: Equatable`.
The monomorphizer then specializes `Pair.==` for `<Int32, Int32>`, producing a direct call
to `Int32.==` for each field comparison.

---

## 5. TinySwift Builtins Design

### 5.1 Overview

The TinySwift "standard library" is a single file: `Builtins.swift`. It defines all types
and protocols available to TinySwift programs. There is no separate standard library module;
`Builtins.swift` is compiled into a `.swiftmodule` that TinySwift loads as its implicit
import.

### 5.2 Design Principles

1. **Real Builtin intrinsics**: All types use genuine `Builtin.XYZ` intrinsics from the
   Swift compiler. These are the same intrinsics the full standard library uses.

2. **No heap allocation**: No type performs heap allocation. All types are fixed-size value
   types with known layout.

3. **No ARC**: No type uses reference counting. All types are trivially copyable (bitwise
   copy).

4. **Minimal API surface**: Only essential operations. No convenience methods, no string
   interpolation, no collection protocols.

5. **Compile-time attributes**: Heavy use of `@frozen` (fixed layout), `@_transparent`
   (always inline), and `@inlinable` (body available for specialization).

### 5.3 Type Inventory

#### 5.3.1 Integer Types

| Type | Builtin | Size | Notes |
|------|---------|------|-------|
| `Int8` | `Builtin.Int8` | 1 byte | Signed 8-bit |
| `Int16` | `Builtin.Int16` | 2 bytes | Signed 16-bit |
| `Int32` | `Builtin.Int32` | 4 bytes | Signed 32-bit |
| `Int64` | `Builtin.Int64` | 8 bytes | Signed 64-bit |
| `Int` | `Builtin.Int64` | 8 bytes | Platform word-size (always 64-bit in TinySwift) |
| `UInt8` | `Builtin.Int8` | 1 byte | Unsigned 8-bit |
| `UInt16` | `Builtin.Int16` | 2 bytes | Unsigned 16-bit |
| `UInt32` | `Builtin.Int32` | 4 bytes | Unsigned 32-bit |
| `UInt64` | `Builtin.Int64` | 8 bytes | Unsigned 64-bit |
| `UInt` | `Builtin.Int64` | 8 bytes | Platform word-size unsigned |

**Design note**: All integer types in TinySwift use fixed 64-bit for `Int`/`UInt`, even on
32-bit targets. This simplifies cross-compilation. For 32-bit targets needing 32-bit word
size, users should use `Int32`/`UInt32` explicitly.

**Builtin intrinsics used**:
- Arithmetic: `Builtin.add_Int64`, `Builtin.sub_Int64`, `Builtin.mul_Int64`, etc.
- Comparison: `Builtin.cmp_eq_Int64`, `Builtin.cmp_slt_Int64`, etc.
- Overflow-checked: `Builtin.sadd_with_overflow_Int64`, etc.
- Bitwise: `Builtin.and_Int64`, `Builtin.or_Int64`, `Builtin.xor_Int64`
- Shifts: `Builtin.shl_Int64`, `Builtin.ashr_Int64`, `Builtin.lshr_Int64`
- Conversions: `Builtin.truncOrBitCast_Int64_Int32`, `Builtin.zextOrBitCast_Int32_Int64`

#### 5.3.2 Floating-Point Types

| Type | Builtin | Size | Notes |
|------|---------|------|-------|
| `Float` | `Builtin.FPIEEE32` | 4 bytes | IEEE 754 single precision |
| `Double` | `Builtin.FPIEEE64` | 8 bytes | IEEE 754 double precision |

**Builtin intrinsics used**:
- Arithmetic: `Builtin.fadd_FPIEEE64`, `Builtin.fsub_FPIEEE64`, etc.
- Comparison: `Builtin.fcmp_oeq_FPIEEE64`, `Builtin.fcmp_olt_FPIEEE64`, etc.
- Conversions: `Builtin.sitofp_Int64_FPIEEE64`, `Builtin.fptosi_FPIEEE64_Int64`
- Width: `Builtin.fptrunc_FPIEEE64_FPIEEE32`, `Builtin.fpext_FPIEEE32_FPIEEE64`

**Design note**: No `Float16` or `Float80`. `Float16` may be added later for ML workloads;
`Float80` is x86-only and not relevant for embedded targets.

#### 5.3.3 Bool

| Type | Builtin | Size | Notes |
|------|---------|------|-------|
| `Bool` | `Builtin.Int1` | 1 byte (stored) / 1 bit (logical) | Two values: `true`, `false` |

**Builtin intrinsics used**:
- `Builtin.Int1` for the raw value
- `Builtin.trunc_Int8_Int1` for converting stored byte to logical bit
- `Builtin.cmp_eq_Int1` for equality
- `Builtin.xor_Int1` for negation

#### 5.3.4 Optional

```swift
@frozen
enum Optional<Wrapped> {
    case none
    case some(Wrapped)
}
```

Optional uses the standard Swift enum layout. For types with extra inhabitants (like
pointers), the `.none` case uses an extra inhabitant value (e.g., null pointer). For other
types, an extra byte is added for the discriminator.

**Builtin intrinsics used**:
- `Builtin.RawPointer` for bridging to/from pointer types

#### 5.3.5 Unsafe Pointer Types

| Type | Builtin | Notes |
|------|---------|-------|
| `UnsafePointer<Pointee>` | `Builtin.RawPointer` | Read-only typed pointer |
| `UnsafeMutablePointer<Pointee>` | `Builtin.RawPointer` | Read-write typed pointer |
| `UnsafeRawPointer` | `Builtin.RawPointer` | Read-only untyped pointer |
| `UnsafeMutableRawPointer` | `Builtin.RawPointer` | Read-write untyped pointer |

These are the primary memory access types for embedded programming. They map directly to
raw machine pointers.

**Builtin intrinsics used**:
- `Builtin.gepRaw_Word` for pointer arithmetic
- `Builtin.allocRaw` / `Builtin.deallocRaw` for allocation (when allocator is available)
- `Builtin.initialize` for writing through pointers
- `Builtin.take` for reading from pointers
- `Builtin.sizeof`, `Builtin.strideof`, `Builtin.alignof` for type layout
- `Builtin.bindMemory` / `Builtin.rebindMemory` for typed memory binding

#### 5.3.6 MemoryLayout

```swift
@frozen
enum MemoryLayout<T> {
    @_transparent
    static var size: Int { return Int(Builtin.sizeof(T.self)) }

    @_transparent
    static var stride: Int { return Int(Builtin.strideof(T.self)) }

    @_transparent
    static var alignment: Int { return Int(Builtin.alignof(T.self)) }
}
```

`MemoryLayout` is an enum with no cases (like `Never`). It exists purely as a namespace
for compile-time type layout queries. All three properties are resolved to constants by
the compiler.

#### 5.3.7 Never

```swift
@frozen
enum Never {}
```

`Never` is an uninhabited type (enum with zero cases). It is used as the return type of
functions that never return (e.g., `_tinyswift_trap()`).

### 5.4 Protocol Inventory

TinySwift defines a minimal set of protocols:

| Protocol | Requirements | Purpose |
|----------|-------------|---------|
| `Equatable` | `static func == (Self, Self) -> Bool` | Value equality comparison |
| `Comparable` | `static func < (Self, Self) -> Bool` (+ Equatable) | Ordered comparison |
| `Hashable` | `func hash(into: inout Int)` (+ Equatable) | Hash value computation |
| `Copyable` | (marker, no requirements) | Type can be copied |
| `BitwiseCopyable` | (marker, no requirements) | Type can be copied with memcpy |
| `Sendable` | (marker, no requirements) | Type safe to share across threads |

**Design note**: `Copyable` and `BitwiseCopyable` are marker protocols with no runtime
requirements. They affect the type checker and ownership model but generate no code.
`Sendable` is included for forward compatibility with potential future concurrency support,
but TinySwift currently has no concurrency runtime.

**Design note**: `Hashable` uses `func hash(into: inout Int)` rather than the full
`Hasher` type, keeping the protocol simple for embedded use.

### 5.5 Attributes Used

#### 5.5.1 @frozen

Applied to all types. Indicates the type's stored properties and layout are fixed and will
not change. This allows the compiler to:
- Inline the type's storage directly (no indirection)
- Compute size/stride/alignment at compile time
- Skip resilience checks

In TinySwift, **all types are implicitly @frozen**. The attribute is still written explicitly
for clarity and for compatibility with the stock Swift compiler during bootstrapping.

#### 5.5.2 @_transparent

Applied to trivial functions that should always be inlined into the caller at the SIL level.
This is stronger than `@inline(__always)` -- transparent functions are inlined before any
optimization passes run.

Used for: arithmetic operators, comparisons, property accessors on builtin types.

#### 5.5.3 @inlinable

Applied to functions whose body should be serialized into the `.swiftmodule` for
cross-module inlining and specialization. In TinySwift, most functions in `Builtins.swift`
are either `@_transparent` or `@inlinable`.

#### 5.5.4 @usableFromInline

Applied to internal declarations that need to be visible for inlining but should not be
part of the public API. Used for internal initializers that take `Builtin` types.

### 5.6 What Is Not Included

| Type/Feature | Reason for Exclusion |
|-------------|---------------------|
| `String` | Requires heap allocation, Unicode tables (~100KB), complex layout |
| `Array<T>` | Requires heap allocation, ARC for copy-on-write buffer |
| `Dictionary<K,V>` | Requires heap allocation, complex hashing infrastructure |
| `Set<T>` | Same as Dictionary |
| `Character` | Requires String infrastructure |
| `Substring` | Requires String infrastructure |
| `Range<T>` | Can be added later; not essential for initial bootstrap |
| `Error` protocol | Requires existential boxing |
| `Codable` | Requires reflection and existential types |
| `CustomStringConvertible` | Requires String |
| `AnyObject` | Class-related |
| `AnyHashable` | Existential wrapper |
| `Result<T,E>` | Can be added later; users can define their own |

### 5.7 Builtins.swift File Structure

The file is organized in the following order:

```
1. Header comment and license
2. Marker protocols (Copyable, BitwiseCopyable, Sendable)
3. Core protocols (Equatable, Comparable, Hashable)
4. Bool
5. Integer types (Int8, Int16, Int32, Int64, Int, UInt variants)
6. Floating-point types (Float, Double)
7. Optional<T>
8. Never
9. Unsafe pointer types
10. MemoryLayout<T>
11. Global functions (swap, min, max, fatalError)
```

The full implementation is provided in the companion file
`tinyswift-builtins/Sources/TinySwiftBuiltins/Builtins.swift`.

---

## 6. Runtime.c Design

### 6.1 Overview

TinySwift's "runtime" is a C file of approximately 120 lines. Compare this to the full Swift
runtime (`stdlib/public/runtime/`), which contains over 100,000 lines of C++ across dozens
of files, or even the Embedded Swift runtime, which is approximately 5,000 lines.

The TinySwift runtime provides:

1. **Trap handler**: Called when a fatal error occurs (precondition failure, forced unwrap
   of nil, integer overflow, etc.)
2. **Memory operations**: `memcpy`, `memset`, `bzero` -- basic memory primitives
3. **Optional allocator stubs**: `alloc` and `dealloc` that can be overridden for targets
   with heap memory
4. **Stack canary stub**: For stack overflow detection on targets that support it

### 6.2 Design Principles

1. **Freestanding**: Must compile with `-ffreestanding -nostdlib`. No libc dependency.
2. **No C++ runtime**: Pure C. No exceptions, no RTTI, no constructors/destructors.
3. **Platform agnostic**: No platform-specific code in the core. Platform hooks are
   provided via weak symbols that targets can override.
4. **Minimal**: Every function must justify its existence. If the compiler can emit inline
   code instead, we do not include a runtime function.
5. **Deterministic**: No hidden state, no global constructors, no lazy initialization.

### 6.3 Function Inventory

#### 6.3.1 _tinyswift_trap()

```c
__attribute__((noreturn))
void _tinyswift_trap(void);
```

Called when a fatal error occurs. The default implementation enters an infinite loop
(allowing a debugger to catch it). Targets can override this via a weak symbol to:
- Trigger a hardware breakpoint (`__builtin_trap()`)
- Reset the processor
- Log the error to persistent storage
- Blink an LED

The compiler generates calls to `_tinyswift_trap()` for:
- `fatalError()` calls
- Forced unwrap of `nil` (`Optional.none!`)
- Integer overflow (when overflow checking is enabled)
- `preconditionFailure()` / `precondition()` failures
- Array index out of bounds (if arrays are ever added)

#### 6.3.2 _tinyswift_memcpy()

```c
void *_tinyswift_memcpy(void *dest, const void *src, __SIZE_TYPE__ n);
```

Byte-by-byte memory copy. Used for value type copying when the compiler does not inline
the copy (large types or when optimization is disabled).

**Why not use libc memcpy?** TinySwift targets freestanding environments without libc. We
provide our own implementation. For performance-critical targets, the weak symbol can be
overridden with a platform-optimized version (e.g., one that uses DMA or SIMD).

#### 6.3.3 _tinyswift_memset()

```c
void *_tinyswift_memset(void *dest, int value, __SIZE_TYPE__ n);
```

Fills memory with a byte value. Used for zero-initialization of value types.

#### 6.3.4 _tinyswift_bzero()

```c
void _tinyswift_bzero(void *dest, __SIZE_TYPE__ n);
```

Zeros memory. Convenience wrapper around `_tinyswift_memset(dest, 0, n)`. Frequently
called for zero-initialization of structs.

#### 6.3.5 _tinyswift_alloc() / _tinyswift_dealloc()

```c
void *_tinyswift_alloc(__SIZE_TYPE__ size, __SIZE_TYPE__ alignment);
void _tinyswift_dealloc(void *ptr, __SIZE_TYPE__ size, __SIZE_TYPE__ alignment);
```

**These are stubs.** The default implementation calls `_tinyswift_trap()` -- heap allocation
is not available by default. Targets with heap memory can override these weak symbols to
provide allocation.

These functions exist because `UnsafeMutablePointer.allocate(capacity:)` and
`UnsafeMutableRawPointer.allocate(byteCount:alignment:)` lower to `Builtin.allocRaw` and
`Builtin.deallocRaw`, which the compiler emits as calls to these runtime functions.

#### 6.3.6 __stack_chk_guard / __stack_chk_fail

```c
extern unsigned long __stack_chk_guard;
void __stack_chk_fail(void);
```

Stack canary support. Some compiler configurations emit stack canary checks for buffer
overflow detection. These stubs provide the symbols so the linker does not complain. The
guard value is set to a fixed constant (in production, it should be randomized at startup).

### 6.4 Compilation Requirements

The runtime must compile with:

```bash
clang -c -ffreestanding -nostdlib -target arm64-none-eabi Runtime.c -o Runtime.o
clang -c -ffreestanding -nostdlib -target riscv32-none-eabi Runtime.c -o Runtime.o
clang -c -ffreestanding -nostdlib -target x86_64-none-elf Runtime.c -o Runtime.o
clang -c -ffreestanding -nostdlib -target wasm32-unknown-unknown Runtime.c -o Runtime.o
```

The `-ffreestanding` flag tells the compiler:
- Do not assume the presence of libc
- Do not assume `main()` is the entry point
- Do not emit calls to libc functions (like memcpy) for structure copies
- The only headers guaranteed available are `<stddef.h>`, `<stdint.h>`, `<float.h>`,
  `<limits.h>`, `<stdarg.h>`, `<stdbool.h>`, `<stdnoreturn.h>`

### 6.5 Weak Symbol Pattern

All runtime functions use the weak symbol pattern so targets can override them:

```c
// Default implementation (weak):
__attribute__((weak))
void _tinyswift_trap(void) {
    while (1) { }  // Spin forever -- debugger can catch this
}

// Target-specific override (strong, in target's startup code):
void _tinyswift_trap(void) {
    *(volatile unsigned int *)0xE000EDF0 = 0xA05F0003;  // ARM CoreDebug halt
    __builtin_unreachable();
}
```

The weak symbol pattern is supported on all target platforms (ELF, Mach-O, COFF, Wasm).

### 6.6 What Is NOT in the Runtime

| Feature | Full Swift Runtime | TinySwift |
|---------|-------------------|-----------|
| `swift_allocObject` / `swift_deallocObject` | Object allocation with metadata | **Not present** |
| `swift_retain` / `swift_release` | Reference counting | **Not present** |
| `swift_getGenericMetadata` | Runtime generic instantiation | **Not present** |
| `swift_dynamicCast` | Dynamic casting | **Not present** |
| `swift_conformsToProtocol` | Runtime conformance check | **Not present** |
| `swift_getWitnessTable` | Witness table lookup | **Not present** |
| `swift_getAssociatedTypeWitness` | Associated type resolution | **Not present** |
| `swift_allocBox` / `swift_deallocBox` | Box allocation for closures | **Not present** |
| `swift_projectBox` | Box value projection | **Not present** |
| `swift_initStackObject` | Stack-promoted object init | **Not present** |
| `swift_verifyEndOfLifetime` | Object lifetime verification | **Not present** |
| Objective-C bridging | `swift_bridgeObjectRetain`, etc. | **Not present** |
| Async/await runtime | Task creation, suspension, etc. | **Not present** |
| Concurrency runtime | Actor isolation, sendable checking | **Not present** |
| `swift_once` | Thread-safe lazy initialization | **Not present** |
| `swift_isUniquelyReferenced` | COW optimization | **Not present** |

The full Swift runtime has approximately 200 entry points. TinySwift has 6.

### 6.7 Size Budget

| Component | Size (bytes, ARM64) |
|-----------|-------------------|
| `_tinyswift_trap` | ~8 bytes (loop or trap instruction) |
| `_tinyswift_memcpy` | ~40 bytes |
| `_tinyswift_memset` | ~32 bytes |
| `_tinyswift_bzero` | ~16 bytes (calls memset) |
| `_tinyswift_alloc` (stub) | ~12 bytes (calls trap) |
| `_tinyswift_dealloc` (stub) | ~12 bytes (calls trap) |
| `__stack_chk_guard` | 8 bytes (data) |
| `__stack_chk_fail` | ~8 bytes (calls trap) |
| **Total** | **~136 bytes** |

Compare to the full Swift runtime: approximately 10MB on macOS, approximately 50KB for
Embedded Swift. TinySwift's runtime is approximately **136 bytes**.

---

## 7. Bootstrap Strategy

### 7.1 The Bootstrap Problem

TinySwift needs a standard library (`Builtins.swift`), but `Builtins.swift` uses `Builtin.*`
intrinsics that are only available inside the Swift compiler's standard library compilation
mode. How do we compile `Builtins.swift`?

### 7.2 Solution: Use Stock swiftc

The bootstrap strategy uses Apple's stock `swiftc` to compile `Builtins.swift`:

```bash
# Step 1: Compile Builtins.swift with stock swiftc in stdlib mode
swiftc \
    -parse-as-library \
    -parse-stdlib \
    -module-name TinySwiftBuiltins \
    -emit-module \
    -emit-module-path TinySwiftBuiltins.swiftmodule \
    -emit-module-interface-path TinySwiftBuiltins.swiftinterface \
    -Xfrontend -disable-objc-interop \
    -Xfrontend -enable-embedded-swift \
    Builtins.swift
```

The key flags:

| Flag | Purpose |
|------|---------|
| `-parse-stdlib` | Enables access to `Builtin.*` intrinsics. Without this flag, `Builtin` is not visible. |
| `-parse-as-library` | Treats the file as a library (no implicit `main()`). |
| `-module-name TinySwiftBuiltins` | Sets the module name. |
| `-emit-module` | Produces a `.swiftmodule` file (serialized AST + SIL). |
| `-disable-objc-interop` | No Objective-C bridging. |
| `-enable-embedded-swift` | Enables Embedded Swift mode, which restricts language features similarly to TinySwift. |

### 7.3 The .swiftmodule File

The output `.swiftmodule` file contains:

1. **Serialized declarations**: All type, protocol, and function declarations
2. **Serialized SIL**: Bodies of `@inlinable` and `@_transparent` functions
3. **Type layout information**: Size, stride, alignment for all types
4. **Conformance records**: Protocol conformance mappings (compile-time only)

This file is approximately 50-100KB, depending on how much SIL is serialized.

### 7.4 Loading in TinySwift Compiler

The TinySwift compiler loads `TinySwiftBuiltins.swiftmodule` as its implicit standard
library. Every TinySwift source file implicitly imports this module:

```swift
// Every TinySwift file implicitly has:
import TinySwiftBuiltins
```

The compiler's module loading code (in `lib/Serialization/`) already supports loading
arbitrary `.swiftmodule` files. TinySwift changes the default stdlib module name from
`Swift` to `TinySwiftBuiltins`.

### 7.5 Bootstrap Sequence

The full bootstrap sequence for building TinySwift from scratch:

```
Phase 1: Prerequisites
  - Install stock Swift toolchain (swiftc 6.x)
  - Install LLVM/Clang toolchain (for Runtime.c)
  - Clone TinySwift compiler fork

Phase 2: Build the builtins
  $ cd tinyswift-builtins/
  $ swiftc -parse-stdlib -parse-as-library \
      -module-name TinySwiftBuiltins \
      -emit-module -emit-module-path build/TinySwiftBuiltins.swiftmodule \
      -Xfrontend -disable-objc-interop \
      Sources/TinySwiftBuiltins/Builtins.swift

Phase 3: Build the runtime
  $ clang -c -ffreestanding -nostdlib \
      -target arm64-none-eabi \
      Sources/TinySwiftBuiltins/Runtime.c \
      -o build/Runtime.o

Phase 4: Build TinySwift compiler
  $ cd ../swift/  (TinySwift fork)
  $ cmake -G Ninja \
      -DTINYSWIFT_BUILTINS_MODULE=../tinyswift-builtins/build/TinySwiftBuiltins.swiftmodule \
      -DTINYSWIFT_RUNTIME_OBJ=../tinyswift-builtins/build/Runtime.o \
      ...
  $ ninja tinyswift

Phase 5: Test
  $ ./build/bin/tinyswift -c test.swift -o test.o
  $ clang -target arm64-none-eabi -nostdlib test.o Runtime.o -o test.elf
```

### 7.6 Cross-Compilation in Bootstrap

Since TinySwift targets multiple architectures, the runtime must be compiled for each:

```bash
# ARM64 (Cortex-M, Cortex-A baremetal)
clang -c -ffreestanding -nostdlib -target aarch64-none-elf Runtime.c -o Runtime-arm64.o

# RISC-V 32-bit
clang -c -ffreestanding -nostdlib -target riscv32-none-elf -march=rv32imac Runtime.c -o Runtime-rv32.o

# RISC-V 64-bit
clang -c -ffreestanding -nostdlib -target riscv64-none-elf -march=rv64imac Runtime.c -o Runtime-rv64.o

# x86_64 (for testing on desktop)
clang -c -ffreestanding -nostdlib -target x86_64-none-elf Runtime.c -o Runtime-x86_64.o

# WebAssembly
clang -c -ffreestanding -nostdlib -target wasm32-unknown-unknown Runtime.c -o Runtime-wasm32.o
```

The `.swiftmodule` is architecture-independent (it contains SIL, not machine code), so it
only needs to be built once.

### 7.7 Incremental Bootstrap

After the initial bootstrap, changes to `Builtins.swift` can be tested quickly:

1. Edit `Builtins.swift`
2. Recompile with stock `swiftc` (fast -- single file)
3. The TinySwift compiler does not need to be rebuilt (it just reads the `.swiftmodule`)
4. Recompile test programs with TinySwift

This makes iteration on the builtins very fast.

### 7.8 Self-Hosting Considerations

In the future, TinySwift could bootstrap itself (compile `Builtins.swift` with TinySwift
instead of stock `swiftc`). This requires:

1. TinySwift must support `-parse-stdlib` mode
2. TinySwift must support `.swiftmodule` emission
3. TinySwift must handle the `Builtin` module

This is a Phase 3 goal. For Phase 1, stock `swiftc` bootstrap is sufficient.

---

## 8. Cross-Platform Considerations

### 8.1 Target Matrix

TinySwift supports four target architectures:

| Architecture | Triple | Word Size | Endianness | Primary Use Case |
|-------------|--------|-----------|-----------|-----------------|
| ARM64 | `aarch64-none-elf` | 64-bit | Little | Cortex-A/M baremetal, Apple Silicon dev |
| RISC-V 32 | `riscv32-none-elf` | 32-bit | Little | IoT microcontrollers |
| RISC-V 64 | `riscv64-none-elf` | 64-bit | Little | RISC-V SoCs |
| x86_64 | `x86_64-none-elf` | 64-bit | Little | Desktop testing, UEFI |
| WebAssembly | `wasm32-unknown-unknown` | 32-bit | N/A | Browser/WASI targets |

### 8.2 Word Size Implications

The `Int` and `UInt` types are defined as 64-bit in `Builtins.swift`. On 32-bit targets
(RISC-V 32, WebAssembly), this means `Int` operations require 64-bit arithmetic, which
may be emulated in software.

**Rationale**: Using a fixed 64-bit `Int` avoids the complexity of conditional compilation
in the builtins. Users targeting 32-bit platforms who need optimal performance should use
`Int32` explicitly.

**Future**: A `#if` conditional compilation block could be added to select word-size-
appropriate types, but this requires the compiler to support conditional compilation in
the builtins module, which is a Phase 2 feature.

### 8.3 Alignment Requirements

Different architectures have different alignment requirements:

| Architecture | Strictness | Notes |
|-------------|-----------|-------|
| ARM64 | Strict | Unaligned access faults on some configurations |
| RISC-V | Strict | Unaligned access traps (configurable) |
| x86_64 | Relaxed | Unaligned access works but is slower |
| WebAssembly | Strict | Unaligned access is undefined behavior |

The `_tinyswift_memcpy` implementation handles this by doing byte-by-byte copies. For
performance, targets can override with aligned copy implementations.

### 8.4 Floating-Point Support

Not all embedded targets have hardware floating-point units:

| Architecture | FPU | Notes |
|-------------|-----|-------|
| ARM64 | Always | NEON/FP is mandatory in AArch64 |
| RISC-V 32 | Optional | Depends on ISA extensions (F, D) |
| RISC-V 64 | Optional | Depends on ISA extensions |
| x86_64 | Always | SSE2 is mandatory |
| WebAssembly | Always | FP is part of the base spec |

On targets without FPU, floating-point operations are emulated in software by the compiler
(soft-float). TinySwift does not change this -- it inherits LLVM's soft-float support.

### 8.5 WebAssembly Specific Considerations

WebAssembly has unique characteristics:

1. **No raw pointers to hardware**: `UnsafePointer` operates on linear memory, not physical
   addresses
2. **No inline assembly**: The `__builtin_trap()` pattern works differently (uses
   `__builtin_wasm_unreachable()`)
3. **No stack canary**: Stack overflow is caught by the Wasm runtime
4. **Import/export model**: Functions called from the host need `__attribute__((export_name))`

The Runtime.c file handles WebAssembly via `#ifdef __wasm__` guards.

---

## 9. Implementation Roadmap

### 9.1 Phase 1: Foundation (Weeks 1-4)

| Week | Task | Deliverable |
|------|------|-------------|
| 1 | Implement `Builtins.swift` | Compilable builtins module |
| 1 | Implement `Runtime.c` | Compilable runtime for all targets |
| 2 | Bootstrap: compile builtins with stock swiftc | `TinySwiftBuiltins.swiftmodule` |
| 2 | Wire TinySwift compiler to load builtins module | Compiler loads custom stdlib |
| 3 | Implement metadata elimination in IRGen | No metadata in output binaries |
| 3 | Implement existential type rejection in Sema | Clear error messages |
| 4 | Implement mandatory monomorphization pass | All generics specialized |
| 4 | End-to-end test: compile simple TinySwift program | Working binary on ARM64 |

### 9.2 Phase 2: Completeness (Weeks 5-8)

| Week | Task | Deliverable |
|------|------|-------------|
| 5 | Cross-module specialization | Multi-module TinySwift programs |
| 5 | Add remaining integer operations to builtins | Full integer arithmetic |
| 6 | RISC-V target testing | Working binaries on RISC-V |
| 6 | WebAssembly target testing | Working Wasm modules |
| 7 | Comprehensive error message testing | All error messages verified |
| 7 | NoMetadataVerifier pass | Verification of metadata elimination |
| 8 | Performance benchmarking vs Embedded Swift | Comparison data |
| 8 | Documentation and developer guide | Internal docs |

### 9.3 Phase 3: Maturity (Weeks 9-12)

| Week | Task | Deliverable |
|------|------|-------------|
| 9 | Optional: add `StaticString` to builtins | Compile-time string literals |
| 9 | Optional: add `FixedArray<T, N>` to builtins | Stack-allocated arrays |
| 10 | Self-hosting investigation | Feasibility analysis |
| 10 | Optimization tuning | Binary size and performance optimization |
| 11 | Real hardware testing (STM32, ESP32-C3) | Running on actual embedded boards |
| 12 | Release candidate preparation | RC1 |

### 9.4 Success Criteria

Phase 1 is successful when:

1. `Builtins.swift` compiles with stock `swiftc` using `-parse-stdlib`
2. `Runtime.c` compiles with `clang -ffreestanding -nostdlib` for all four target triples
3. A simple TinySwift program (arithmetic, structs, enums, generics) compiles and runs
4. The output binary contains zero Swift metadata sections
5. Existential type usage produces clear error messages
6. All generic code is monomorphized -- no witness tables in the binary
7. Total runtime size is under 200 bytes

---

## Appendix A: Full Builtin Intrinsics Catalog

This appendix catalogs all `Builtin.*` intrinsics used by TinySwift, organized by category.
These are real intrinsics recognized by the Swift compiler's SILGen and IRGen passes.

### A.1 Builtin Types

| Builtin Type | Swift Type | LLVM Type | Notes |
|-------------|-----------|-----------|-------|
| `Builtin.Int1` | `Bool` | `i1` | Single bit |
| `Builtin.Int8` | `Int8`, `UInt8` | `i8` | 8-bit integer |
| `Builtin.Int16` | `Int16`, `UInt16` | `i16` | 16-bit integer |
| `Builtin.Int32` | `Int32`, `UInt32` | `i32` | 32-bit integer |
| `Builtin.Int64` | `Int64`, `UInt64`, `Int`, `UInt` | `i64` | 64-bit integer |
| `Builtin.IntLiteral` | Integer literals | Arbitrary precision | Compile-time only |
| `Builtin.FPIEEE32` | `Float` | `float` | IEEE 754 binary32 |
| `Builtin.FPIEEE64` | `Double` | `double` | IEEE 754 binary64 |
| `Builtin.RawPointer` | `Unsafe[Mutable]RawPointer` | `i8*` | Raw memory pointer |
| `Builtin.Word` | Address offsets | Target-dependent | Platform word size |

### A.2 Integer Arithmetic Intrinsics

All follow the pattern `Builtin.OP_IntN` where `OP` is the operation and `N` is the bit
width. The width is part of the intrinsic name, not a parameter.

| Intrinsic Pattern | Operation | LLVM Instruction |
|------------------|-----------|-----------------|
| `Builtin.add_IntN` | Addition | `add` |
| `Builtin.sub_IntN` | Subtraction | `sub` |
| `Builtin.mul_IntN` | Multiplication | `mul` |
| `Builtin.sdiv_IntN` | Signed division | `sdiv` |
| `Builtin.udiv_IntN` | Unsigned division | `udiv` |
| `Builtin.srem_IntN` | Signed remainder | `srem` |
| `Builtin.urem_IntN` | Unsigned remainder | `urem` |
| `Builtin.and_IntN` | Bitwise AND | `and` |
| `Builtin.or_IntN` | Bitwise OR | `or` |
| `Builtin.xor_IntN` | Bitwise XOR | `xor` |
| `Builtin.shl_IntN` | Shift left | `shl` |
| `Builtin.ashr_IntN` | Arithmetic shift right | `ashr` |
| `Builtin.lshr_IntN` | Logical shift right | `lshr` |

### A.3 Integer Comparison Intrinsics

| Intrinsic Pattern | Operation | LLVM Predicate |
|------------------|-----------|---------------|
| `Builtin.cmp_eq_IntN` | Equal | `icmp eq` |
| `Builtin.cmp_ne_IntN` | Not equal | `icmp ne` |
| `Builtin.cmp_slt_IntN` | Signed less than | `icmp slt` |
| `Builtin.cmp_sle_IntN` | Signed less or equal | `icmp sle` |
| `Builtin.cmp_sgt_IntN` | Signed greater than | `icmp sgt` |
| `Builtin.cmp_sge_IntN` | Signed greater or equal | `icmp sge` |
| `Builtin.cmp_ult_IntN` | Unsigned less than | `icmp ult` |
| `Builtin.cmp_ule_IntN` | Unsigned less or equal | `icmp ule` |
| `Builtin.cmp_ugt_IntN` | Unsigned greater than | `icmp ugt` |
| `Builtin.cmp_uge_IntN` | Unsigned greater or equal | `icmp uge` |

### A.4 Overflow-Checked Arithmetic

Return a tuple of `(result: IntN, overflow: Int1)`:

| Intrinsic | Operation |
|-----------|-----------|
| `Builtin.sadd_with_overflow_IntN` | Signed addition with overflow check |
| `Builtin.uadd_with_overflow_IntN` | Unsigned addition with overflow check |
| `Builtin.ssub_with_overflow_IntN` | Signed subtraction with overflow check |
| `Builtin.usub_with_overflow_IntN` | Unsigned subtraction with overflow check |
| `Builtin.smul_with_overflow_IntN` | Signed multiplication with overflow check |
| `Builtin.umul_with_overflow_IntN` | Unsigned multiplication with overflow check |

### A.5 Integer Conversion Intrinsics

| Intrinsic Pattern | Operation | Example |
|------------------|-----------|---------|
| `Builtin.truncOrBitCast_IntA_IntB` | Truncate (A > B) or bitcast (A == B) | `Int64` -> `Int32` |
| `Builtin.zextOrBitCast_IntA_IntB` | Zero-extend (A < B) or bitcast (A == B) | `UInt32` -> `UInt64` |
| `Builtin.sextOrBitCast_IntA_IntB` | Sign-extend (A < B) or bitcast (A == B) | `Int32` -> `Int64` |

### A.6 Floating-Point Arithmetic Intrinsics

| Intrinsic Pattern | Operation | LLVM Instruction |
|------------------|-----------|-----------------|
| `Builtin.fadd_FPIEEEN` | FP addition | `fadd` |
| `Builtin.fsub_FPIEEEN` | FP subtraction | `fsub` |
| `Builtin.fmul_FPIEEEN` | FP multiplication | `fmul` |
| `Builtin.fdiv_FPIEEEN` | FP division | `fdiv` |
| `Builtin.frem_FPIEEEN` | FP remainder | `frem` |

### A.7 Floating-Point Comparison Intrinsics

| Intrinsic Pattern | Operation | LLVM Predicate |
|------------------|-----------|---------------|
| `Builtin.fcmp_oeq_FPIEEEN` | Ordered equal | `fcmp oeq` |
| `Builtin.fcmp_one_FPIEEEN` | Ordered not equal | `fcmp one` |
| `Builtin.fcmp_olt_FPIEEEN` | Ordered less than | `fcmp olt` |
| `Builtin.fcmp_ole_FPIEEEN` | Ordered less or equal | `fcmp ole` |
| `Builtin.fcmp_ogt_FPIEEEN` | Ordered greater than | `fcmp ogt` |
| `Builtin.fcmp_oge_FPIEEEN` | Ordered greater or equal | `fcmp oge` |
| `Builtin.fcmp_ueq_FPIEEEN` | Unordered equal | `fcmp ueq` |
| `Builtin.fcmp_une_FPIEEEN` | Unordered not equal | `fcmp une` |

### A.8 Floating-Point Conversion Intrinsics

| Intrinsic | Operation |
|-----------|-----------|
| `Builtin.sitofp_IntN_FPIEEEM` | Signed integer to float |
| `Builtin.uitofp_IntN_FPIEEEM` | Unsigned integer to float |
| `Builtin.fptosi_FPIEEEM_IntN` | Float to signed integer |
| `Builtin.fptoui_FPIEEEM_IntN` | Float to unsigned integer |
| `Builtin.fptrunc_FPIEEEM_FPIEEEN` | Float truncation (wider to narrower) |
| `Builtin.fpext_FPIEEEN_FPIEEEM` | Float extension (narrower to wider) |

### A.9 Memory Intrinsics

`Builtin.sizeof<T>`, `Builtin.strideof<T>`, `Builtin.alignof<T>` (compile-time layout),
`Builtin.allocRaw`, `Builtin.deallocRaw` (allocation), `Builtin.gepRaw_Word` (pointer
arithmetic), `Builtin.initialize` / `Builtin.take` (typed memory access),
`Builtin.bindMemory` / `Builtin.rebindMemory` (typed memory binding).

### A.10 Type Query Intrinsics

`Builtin.ispod<T>`, `Builtin.isbitwisetakable<T>`, `Builtin.isConcrete<T>`,
`Builtin.canBeClass<T>`, `Builtin.isOptional<T>` -- all resolved at compile time.

### A.11 Control Flow and Casting Intrinsics

Control flow: `Builtin.unreachable`, `Builtin.conditionallyUnreachable`,
`Builtin.int_expect_Int1`, `Builtin.onFastPath`, `Builtin.assume_Int1`,
`Builtin.staticReport`.

Casting: `Builtin.reinterpretCast<T, U>` (the only one used by TinySwift). Bridge/reference
casting intrinsics (`castToBridgeObject`, `castReference`, etc.) are not used.

---

## Appendix B: Metadata Structures Reference

This appendix documents the metadata structures that TinySwift eliminates, for reference
when auditing the compiler changes.

### B.1 Type Context Descriptor (Base)

All type descriptors share this base layout (from `include/swift/ABI/Metadata.h`):

```c
struct TargetContextDescriptor {
    ContextDescriptorFlags Flags;          // uint32_t
    RelativeDirectPointer<const char> Parent; // int32_t (relative offset)
};

struct TargetTypeContextDescriptor : TargetContextDescriptor {
    RelativeDirectPointer<const char> Name;
    RelativeDirectPointer<MetadataAccessFunction> AccessFunctionPtr;
    RelativeDirectPointer<FieldDescriptor> Fields;
};
```

### B.2 Struct Descriptor

```c
struct TargetStructDescriptor : TargetTypeContextDescriptor {
    uint32_t NumFields;
    uint32_t FieldOffsetVectorOffset;
    // Followed by: generic signature (if generic)
    // Followed by: field offset globals
};
```

### B.3 Enum Descriptor

```c
struct TargetEnumDescriptor : TargetTypeContextDescriptor {
    uint32_t NumPayloadCasesAndPayloadSizeOffset;
    uint32_t NumEmptyCases;
    // Followed by: generic signature (if generic)
    // Followed by: payload size globals
};
```

### B.4 Protocol Descriptor

```c
struct TargetProtocolDescriptor : TargetContextDescriptor {
    RelativeDirectPointer<const char> Name;
    uint32_t NumRequirementsInSignature;
    uint32_t NumRequirements;
    RelativeDirectPointer<ProtocolRequirement> Requirements;
    // Followed by: associated type names
    // Followed by: requirement signature
};

struct TargetProtocolRequirement {
    ProtocolRequirementFlags Flags;
    RelativeDirectPointer<void> DefaultImplementation;
};
```

### B.5 Protocol Conformance Descriptor

```c
struct TargetProtocolConformanceDescriptor {
    RelativeDirectPointer<ProtocolDescriptor> Protocol;
    // Union: type reference (various encodings)
    RelativeDirectPointer<WitnessTable> WitnessTablePattern;
    ConformanceFlags Flags;
};
```

### B.6 Value Witness Table

```c
struct ValueWitnessTable {
    ValueWitnessFunction initializeBufferWithCopyOfBuffer;
    ValueWitnessFunction destroy;
    ValueWitnessFunction initializeWithCopy;
    ValueWitnessFunction assignWithCopy;
    ValueWitnessFunction initializeWithTake;
    ValueWitnessFunction assignWithTake;
    GetEnumTagSinglePayloadFunction getEnumTagSinglePayload;
    StoreEnumTagSinglePayloadFunction storeEnumTagSinglePayload;
    size_t size;
    size_t stride;
    uint32_t flags;     // alignment, POD, bitwiseTakable, etc.
    uint32_t extraInhabitantCount;
};
```

### B.7 Binary Sections Eliminated

TinySwift emits NONE of the Swift metadata sections (`__swift5_types`, `__swift5_proto`,
`__swift5_protos`, `__swift5_fieldmd`, `__swift5_assocty`, `__swift5_builtin`,
`__swift5_capture`, `__swift5_typeref`, `__swift5_reflstr`, `__swift5_replace`,
`__swift5_mpenum`, `__swift5_entry`). The output binary contains only `.text`,
`.data`, `.bss`, `.rodata`, and debug sections (if debug info is enabled).

---

## Appendix C: Error Messages Catalog

This appendix lists all diagnostic messages added for TinySwift's restrictions. These are
defined in `include/swift/AST/DiagnosticsSema.def` (or TinySwift's fork thereof).

### C.1 Existential Type Errors

```
tinyswift_no_existential:
  error: existential type '%0' is not available in TinySwift
  note: TinySwift eliminates runtime metadata required for existential types
  help: use a generic parameter with protocol constraint instead

tinyswift_no_protocol_as_type:
  error: protocol '%0' cannot be used as a type in TinySwift
  note: protocols in TinySwift are compile-time-only constraints for generics
  help: use 'func f<T: %0>(_ x: T)' instead of 'func f(_ x: %0)'

tinyswift_no_any_keyword:
  error: 'any %0' is not available in TinySwift
  note: existential types require runtime metadata that TinySwift does not emit
  help: use a concrete type or generic parameter instead

tinyswift_no_protocol_composition_type:
  error: protocol composition '%0' cannot be used as a type in TinySwift
  help: use a generic constraint: '<T: %0>'
```

### C.2 Dynamic Cast Errors

```
tinyswift_no_dynamic_cast:
  error: dynamic cast ('%0') is not available in TinySwift
  note: all type relationships must be known at compile time in TinySwift

tinyswift_no_is_check:
  error: runtime type check ('is') is not available in TinySwift
  note: the type of every value is known at compile time in TinySwift

tinyswift_no_as_question:
  error: conditional cast ('as?') is not available in TinySwift
  note: use compile-time type constraints instead of runtime type checks

tinyswift_no_as_exclamation:
  error: forced cast ('as!') is not available in TinySwift
  note: use compile-time type constraints instead of runtime type checks
```

### C.3 Class Type Errors

```
tinyswift_no_class:
  error: class types are not available in TinySwift
  note: use structs with manual resource management instead

tinyswift_no_inheritance:
  error: class inheritance is not available in TinySwift
  note: use protocol conformance and composition instead

tinyswift_no_deinit:
  error: deinitializers are not available in TinySwift
  note: resource cleanup is managed through ownership (move/borrow semantics)

tinyswift_no_weak_ref:
  error: 'weak' references are not available in TinySwift
  note: TinySwift has no reference counting; use explicit ownership instead

tinyswift_no_unowned_ref:
  error: 'unowned' references are not available in TinySwift
  note: TinySwift has no reference counting; use explicit ownership instead
```

### C.4 Reflection and Metadata Errors

```
tinyswift_no_mirror:
  error: 'Mirror' and runtime reflection are not available in TinySwift
  note: use DWARF debug info with a debugger for type inspection

tinyswift_no_metatype_value:
  error: metatype values ('.self') are not available as runtime values in TinySwift
  note: metatypes are only valid in MemoryLayout<T> and static member access

tinyswift_no_type_of:
  error: 'type(of:)' is not available in TinySwift
  note: the type of every value is known at compile time
```

### C.5 Generic Specialization Errors

```
tinyswift_cannot_specialize:
  error: cannot specialize generic function '%0' -- type parameter '%1' has no concrete binding
  note: all generic functions must be fully specializable in TinySwift
  note: ensure all call sites use concrete types

tinyswift_recursive_instantiation:
  error: recursive generic instantiation detected in '%0'
  note: instantiation depth exceeded %1 levels
  note: TinySwift requires all generic instantiations to terminate

tinyswift_no_generic_export:
  error: generic function '%0' cannot be exported from TinySwift module without @inlinable
  note: TinySwift requires SIL to be available for cross-module specialization
  help: add @inlinable to the function declaration
```

### C.6 Unsupported Feature Errors

```
tinyswift_no_string:
  error: 'String' is not available in TinySwift
  note: String requires heap allocation and Unicode tables
  help: use fixed-size byte buffers for text data

tinyswift_no_array:
  error: 'Array' is not available in TinySwift
  note: Array requires heap allocation and ARC for copy-on-write
  help: use UnsafeMutablePointer<T> with manual memory management

tinyswift_no_dictionary:
  error: 'Dictionary' is not available in TinySwift
  note: Dictionary requires heap allocation

tinyswift_no_error_protocol:
  error: the 'Error' protocol is not available in TinySwift
  note: Error requires existential boxing
  help: use Optional or custom result types for error handling

tinyswift_no_async:
  error: 'async'/'await' is not available in TinySwift
  note: TinySwift has no concurrency runtime

tinyswift_no_actor:
  error: 'actor' types are not available in TinySwift
  note: TinySwift has no concurrency runtime

tinyswift_no_closure_capture:
  error: closures that capture mutable state are not available in TinySwift
  note: closures in TinySwift must be non-escaping and capture only by value
  help: use a function reference or a struct with explicit state

tinyswift_no_objc:
  error: '@objc' attribute is not available in TinySwift
  note: TinySwift has no Objective-C interop
```

### C.7 Memory Safety Errors

```
tinyswift_alloc_unavailable:
  error: heap allocation is not available on this target
  note: the target does not provide an allocator
  help: use stack allocation or static buffers

tinyswift_overflow:
  error: integer overflow in constant expression
  note: overflow checking is always enabled in TinySwift
```

---

## Appendix D: Testing Strategy

### D.1 Builtins Compilation Test

```bash
swiftc -parse-stdlib -parse-as-library \
    -module-name TinySwiftBuiltins \
    -emit-module -typecheck \
    Builtins.swift
```

### D.2 Runtime Compilation Test

```bash
clang -c -ffreestanding -nostdlib -target x86_64-none-elf Runtime.c -o Runtime.o
```

### D.3 Metadata Elimination Verification

```bash
tinyswift -c test.swift -o test.o
readelf -S test.o | grep swift5    # Expected: empty
nm test.o | grep swift_            # Expected: empty
```

### D.4 Existential Rejection Test

```swift
// Expected to FAIL compilation:
protocol P {}
struct S: P {}
let x: any P = S()  // error: existential type 'any P' is not available
```

### D.5 Monomorphization Verification

```swift
func identity<T>(_ x: T) -> T { return x }
let a = identity(Int32(42))
// nm output should show _identity_Int32 (specialized), not _identity (generic)
```

---

*End of TinySwift Research Task 4: Existentials, Metadata, and Builtins Design*
