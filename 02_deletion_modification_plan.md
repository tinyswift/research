# TinySwift Research Document 02: File-by-File Deletion & Modification Plan

**Project:** TinySwift — Minimal Swift Compiler for Embedded Systems
**Base:** swiftlang/swift @ swift-6.1-RELEASE
**Date:** 2026-03-09
**Status:** Research Phase — Task 2 of N
**Author:** TinySwift Research Team

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Methodology](#2-methodology)
3. [lib/ Directory-by-Directory Analysis](#3-lib-directory-by-directory-analysis)
4. [include/ Header Classifications](#4-include-header-classifications)
5. [stdlib/ Classifications](#5-stdlib-classifications)
6. [test/ Classifications](#6-test-classifications)
7. [Top 10 Highest-Risk Modifications](#7-top-10-highest-risk-modifications)
8. [Estimated Lines of Code Impact](#8-estimated-lines-of-code-impact)
9. [Recommended Deletion Order](#9-recommended-deletion-order)
10. [Cross-References](#10-cross-references)

---

## 1. Executive Summary

This document provides a comprehensive, file-by-file classification of the Swift 6.1
compiler source tree for the TinySwift project. Every directory and significant file
under `lib/`, `include/swift/`, `stdlib/`, and `test/` receives one of three labels:

- **DELETE** — Remove entirely. The functionality is out of scope for TinySwift.
- **MODIFY** — Keep the file or directory but make significant changes to strip
  class-based, ObjC-based, ARC-based, or runtime-dependent functionality.
- **KEEP** — Use as-is or with only trivial adjustments (e.g., removing a dead
  `#include`).

### Key Numbers (Estimates)

| Category           | Directories | Approx. Files | Approx. Lines Removed |
|--------------------|-------------|---------------|-----------------------|
| DELETE (lib/)      | 21          | ~350+         | ~250,000+             |
| MODIFY (lib/)      | 12          | ~200+         | ~80,000+ (net change) |
| KEEP (lib/)        | 8           | ~60+          | 0                     |
| DELETE (include/)  | 4+          | ~40+          | ~15,000+              |
| DELETE (stdlib/)   | 9+          | ~150+         | ~120,000+             |
| DELETE (test/)     | 6+          | ~500+         | ~50,000+              |
| **Total Removed**  |             |               | **~515,000+**         |

TinySwift's design principles that drive these classifications:

1. **Value types only** — structs, enums. No classes whatsoever (not even what
   Embedded Swift permits).
2. **Rust-style ownership** — No ARC. All reference semantics come from explicit
   ownership annotations and the move-only type system (~Copyable by default for
   non-trivial types).
3. **No ObjC interop** — No Clang importer, no ObjC bridging, no ObjC runtime.
4. **No runtime metadata** — No type metadata heap, no dynamic casting, no Mirror.
5. **Embedded targets** — ARM64, RISC-V, x86_64 (for host testing), WebAssembly.

---

## 2. Methodology

Classifications were determined using the following criteria, applied in order:

### 2.1 Automatic DELETE Criteria

A directory or file is classified DELETE if ANY of the following hold:

1. It exists solely to support Objective-C interoperability.
2. It exists solely to support classes, actors, or reference-type semantics.
3. It implements ARC (Automatic Reference Counting) as its primary function.
4. It provides IDE, tooling, or migration functionality not needed for compilation.
5. It implements Swift macros, distributed actors, or concurrency runtime features.
6. It provides remote debugging, inspection, or mirror protocols.
7. It provides documentation generation or API digesting functionality.

### 2.2 MODIFY Criteria

A directory or file is classified MODIFY if ALL of the following hold:

1. It contains functionality essential to compiling value-type Swift code.
2. It ALSO contains code paths for classes, ObjC, ARC, or dynamic dispatch that
   must be removed or gated behind compile-time rejection.
3. Removing the unwanted code paths is feasible without rewriting the entire file.

### 2.3 KEEP Criteria

A directory or file is classified KEEP if:

1. It provides general-purpose utility functionality (source management, threading,
   demangling, option parsing).
2. It contains no class/ObjC/ARC-specific code, or such code is negligible.
3. It is required by MODIFY-classified code with no changes needed.

### 2.4 Analysis Method

- Directory structure was analyzed from the swift-6.1-RELEASE tag.
- File counts and line counts are estimates based on known Swift compiler structure.
- Cross-references between directories were traced via `#include` dependencies and
  CMakeLists.txt linkage.
- Risk assessments are based on coupling analysis (how many other files reference
  the code being changed).

---

## 3. lib/ Directory-by-Directory Analysis

### 3.1 Summary Table

| Directory                    | Classification | Rationale                                      |
|------------------------------|----------------|-------------------------------------------------|
| lib/APIDigester/             | DELETE         | API evolution diffing tool                      |
| lib/AST/                     | MODIFY         | Core AST — strip class instantiation paths      |
| lib/ASTGen/                  | MODIFY         | AST from SwiftSyntax — reject class syntax      |
| lib/Basic/                   | KEEP           | Source buffers, diagnostics infra, utilities     |
| lib/ClangImporter/           | DELETE         | ObjC/C bridging via Clang                       |
| lib/CompilerSwiftSyntax/     | DELETE         | SwiftSyntax in-compiler integration             |
| lib/ConstExtract/            | DELETE         | Constant extraction for builds                  |
| lib/Demangling/              | KEEP           | Name demangling utilities                       |
| lib/DependencyScan/          | KEEP           | Module dependency scanning                      |
| lib/Driver/                  | MODIFY         | Build driver — new TinySwift mode               |
| lib/DriverTool/              | MODIFY         | Driver CLI — TinySwift entry point              |
| lib/Frontend/                | MODIFY         | Compiler frontend — add -tinyswift flag         |
| lib/FrontendTool/            | MODIFY         | Frontend CLI — strip unnecessary modes          |
| lib/IDE/                     | DELETE         | IDE support (code completion, etc.)             |
| lib/IDETool/                 | DELETE         | IDE tool support                                |
| lib/Immediate/               | DELETE         | REPL / immediate mode execution                 |
| lib/Index/                   | DELETE         | Source indexing for IDEs                         |
| lib/IRGen/                   | MODIFY         | LLVM IR generation — strip class/ObjC/ARC       |
| lib/LLVMPasses/              | KEEP           | Custom LLVM optimization passes                 |
| lib/Localization/            | DELETE         | Diagnostic message localization                 |
| lib/Macros/                  | DELETE         | Swift macro expansion                           |
| lib/Markup/                  | DELETE         | Documentation markup parsing                    |
| lib/Migrator/                | DELETE         | Swift version migration tool                    |
| lib/Option/                  | KEEP           | Command-line option definitions                 |
| lib/Parse/                   | MODIFY         | Parser — reject class/actor decls               |
| lib/PrintAsClang/            | DELETE         | Emit Swift types as Clang headers               |
| lib/Refactoring/             | DELETE         | Code refactoring support                        |
| lib/RemoteAST/               | DELETE         | Remote process AST inspection                   |
| lib/Sema/                    | MODIFY         | Semantic analysis — heaviest modification       |
| lib/Serialization/           | MODIFY         | Module serialization — strip class metadata     |
| lib/SIL/                     | KEEP           | SIL data structures                             |
| lib/SILGen/                  | MODIFY         | SIL generation — remove virtual dispatch        |
| lib/SILOptimizer/            | MODIFY         | SIL optimization — delete ARC passes            |
| lib/StaticMirror/            | DELETE         | Static reflection / mirror support              |
| lib/SwiftDemangle/           | KEEP           | Demangling library                              |
| lib/SwiftRemoteInspection/   | DELETE         | Remote debugging / inspection                   |
| lib/SwiftRemoteMirror/       | DELETE         | Remote mirror protocol                          |
| lib/SwiftSyntax/             | DELETE         | SwiftSyntax in-compiler copy                    |
| lib/SymbolGraphGen/          | DELETE         | Documentation symbol graph generator            |
| lib/Threading/               | KEEP           | Threading utility abstractions                  |
| lib/Tooling/                 | DELETE         | LibTooling integration                          |

---

### 3.2 DELETE — Detailed Analysis

#### 3.2.1 lib/APIDigester/

**Classification:** DELETE
**Estimated files:** ~8-10
**Estimated lines:** ~8,000
**Rationale:** The API digester compares two versions of a Swift module to detect
API-breaking changes. This is a developer tooling concern, not a compilation
concern. TinySwift has no API stability guarantees in v0.1.

Key files to remove:
- `ModuleAnalyzerNodes.cpp` — AST node diffing
- `ModuleDiagsConsumer.cpp` — Diagnostic consumer for API diffs
- `CMakeLists.txt` — Build integration

**Dependencies to sever:**
- Remove from top-level `lib/CMakeLists.txt`
- Remove `add_subdirectory(APIDigester)` line
- Remove any `#include` references in `tools/` (swift-api-digester)

---

#### 3.2.2 lib/ClangImporter/

**Classification:** DELETE
**Estimated files:** ~25-30
**Estimated lines:** ~40,000+
**Rationale:** The Clang importer bridges C and Objective-C declarations into Swift.
TinySwift has no ObjC interop. For C interop, TinySwift will use a simpler,
custom mechanism (direct C function declarations via `@_silgen_name` or a minimal
C header reader) rather than the full Clang integration.

Key files being removed:
- `ClangImporter.cpp` (~2,400 lines) — Main importer logic
- `ImportDecl.cpp` (~5,000+ lines) — Declaration import from Clang AST
- `ImportType.cpp` (~2,000+ lines) — Type import from Clang
- `ImportMacro.cpp` — Macro import
- `ClangDiagnosticConsumer.cpp` — Clang diagnostic bridge
- `SwiftLookupTable.cpp` — Name lookup tables for imported decls
- `ClangModuleDependencyScanner.cpp` — Module dependency scanning
- `ClangAdapter.cpp` — Low-level Clang AST adaptation
- `ImportEnumInfo.cpp` — Enum import heuristics
- `ClangIncludePaths.cpp` — Include path resolution
- `ClangSourceBufferImporter.cpp` — Source buffer management
- `DWARFImporter.cpp` — DWARF debug info importer

**Dependencies to sever:**
- `lib/Frontend/Frontend.cpp` creates ClangImporter instances — gate behind
  feature flag or remove entirely.
- `lib/Sema/` references ClangImporter for lookup — stub or remove.
- `include/swift/ClangImporter/` — DELETE entirely (see Section 4).
- Remove from `lib/CMakeLists.txt`.
- Remove Clang library link dependencies from CMake.

**Risk:** MEDIUM. Many files check `if (auto *CI = Context.getClangImporter())`.
These checks will need to be audited; most return early if null, so removal is
safe. Some may assert non-null — those must be patched.

---

#### 3.2.3 lib/IDE/

**Classification:** DELETE
**Estimated files:** ~30-40
**Estimated lines:** ~35,000+
**Rationale:** IDE support encompasses code completion, syntax highlighting hints,
quick help, argument labels, and other IDE-facing features. Not needed for
compilation. Can be re-added later if TinySwift gains IDE integration.

Key files:
- `CodeCompletion.cpp` — Code completion engine
- `ExprCompletion.cpp` — Expression-level completion
- `TypeCompletion.cpp` — Type-level completion
- `PostfixCompletion.cpp` — Postfix completion
- `KeyPathCompletion.cpp` — Key path completion
- `ConformingMethodList.cpp` — Protocol conformance listing
- `TypeCheckCompletion.cpp` — Type checking for completion
- `SyntaxModel.cpp` — Syntax model for IDE
- `Formatting.cpp` — Code formatting
- `Refactoring.cpp` — Refactoring actions
- `SourceEntityWalker.cpp` — AST walking for IDE features

**Dependencies to sever:**
- Remove from `lib/CMakeLists.txt`.
- Remove from SourceKit linkage (SourceKit itself is out of scope).

---

#### 3.2.4 lib/IDETool/

**Classification:** DELETE
**Estimated files:** ~5-8
**Estimated lines:** ~3,000
**Rationale:** Provides the tool-side implementation for IDE features. Depends on
lib/IDE/ which is also being deleted.

---

#### 3.2.5 lib/Immediate/

**Classification:** DELETE
**Estimated files:** ~5-8
**Estimated lines:** ~4,000
**Rationale:** Implements Swift's REPL and immediate-mode execution using LLVM JIT.
TinySwift is a cross-compiler for embedded targets — it does not execute code
on the host. No REPL is planned for v0.1.

Key files:
- `Immediate.cpp` — JIT compilation and execution
- `REPL.cpp` — Read-eval-print loop
- `ImmediateImpl.h` — Internal headers

**Dependencies to sever:**
- `lib/FrontendTool/FrontendTool.cpp` dispatches to Immediate mode — remove case.
- Remove from `lib/CMakeLists.txt`.

---

#### 3.2.6 lib/Index/

**Classification:** DELETE
**Estimated files:** ~10-12
**Estimated lines:** ~8,000
**Rationale:** Source code indexing for IDE navigation (go-to-definition, find
references). Not needed for compilation.

Key files:
- `Index.cpp` — Main indexing logic
- `IndexRecord.cpp` — Index record writing
- `IndexSymbol.cpp` — Symbol index data model

---

#### 3.2.7 lib/Migrator/

**Classification:** DELETE
**Estimated files:** ~10-12
**Estimated lines:** ~6,000
**Rationale:** Automates migration between Swift language versions. TinySwift
is a new dialect; there is nothing to migrate from.

Key files:
- `Migrator.cpp` — Migration coordinator
- `APIDiffMigratorPass.cpp` — API diff-based migration
- `EditorAdapter.cpp` — Edit application
- `SyntacticMigratorPass.cpp` — Syntax-based migration

---

#### 3.2.8 lib/Refactoring/

**Classification:** DELETE
**Estimated files:** ~15-20
**Estimated lines:** ~12,000
**Rationale:** Code refactoring (rename, extract function, etc.). IDE tooling
feature, not compilation. Depends on lib/IDE/.

---

#### 3.2.9 lib/RemoteAST/

**Classification:** DELETE
**Estimated files:** ~3-5
**Estimated lines:** ~3,000
**Rationale:** Allows inspecting AST structures in a remote process (for LLDB
integration). TinySwift embedded targets do not support remote AST inspection.

Key files:
- `RemoteAST.cpp` — Remote AST protocol implementation
- `InProcessMemoryReader.cpp` — In-process memory reading

---

#### 3.2.10 lib/StaticMirror/

**Classification:** DELETE
**Estimated files:** ~3-5
**Estimated lines:** ~2,500
**Rationale:** Static analysis of Swift type metadata for reflection. TinySwift
has no runtime metadata and no Mirror type.

---

#### 3.2.11 lib/SwiftRemoteInspection/

**Classification:** DELETE
**Estimated files:** ~10-15
**Estimated lines:** ~10,000
**Rationale:** Remote debugging and type inspection protocol. Used by LLDB to
reconstruct Swift types in a debuggee process. TinySwift embedded targets use
minimal debug info (DWARF only), no runtime type reconstruction.

Key files:
- `SwiftReflectionInterop.cpp` — Reflection interop layer
- `TypeRefBuilder.cpp` — Type reference building
- `TypeRef.cpp` — Type reference data model

---

#### 3.2.12 lib/SwiftRemoteMirror/

**Classification:** DELETE
**Estimated files:** ~3-5
**Estimated lines:** ~2,000
**Rationale:** The public C API for remote type mirroring. Wraps
SwiftRemoteInspection. Deleted along with its dependency.

---

#### 3.2.13 lib/SymbolGraphGen/

**Classification:** DELETE
**Estimated files:** ~10-12
**Estimated lines:** ~8,000
**Rationale:** Generates symbol graphs for Swift documentation (used by
DocC and other documentation tools). Not needed for compilation.

Key files:
- `SymbolGraphGen.cpp` — Main symbol graph generation
- `SymbolGraph.cpp` — Symbol graph data model
- `Symbol.cpp` — Individual symbol representation
- `Edge.cpp` — Relationship edges between symbols
- `DeclarationFragmentPrinter.cpp` — Declaration rendering

---

#### 3.2.14 lib/Tooling/

**Classification:** DELETE
**Estimated files:** ~3-5
**Estimated lines:** ~2,000
**Rationale:** LibTooling-style programmatic compiler invocation. Not needed
for the TinySwift CLI compiler.

---

#### 3.2.15 lib/Macros/

**Classification:** DELETE
**Estimated files:** ~5-8
**Estimated lines:** ~5,000
**Rationale:** Swift macros require a macro expansion plugin system, sandbox
execution, and SwiftSyntax integration. This is significant complexity that
is not needed for v0.1 of TinySwift. Macros can be considered for v0.2.

Key files:
- `MacroExpansion.cpp` — Macro expansion driver
- `ExternalMacroExpansion.cpp` — Out-of-process macro execution

**Dependencies to sever:**
- `lib/Sema/TypeCheckMacros.cpp` — will need `#ifdef TINYSWIFT` guards or
  removal of macro type-checking.
- `lib/ASTGen/` references macro expansion — remove those paths.

---

#### 3.2.16 lib/ConstExtract/

**Classification:** DELETE
**Estimated files:** ~3-5
**Estimated lines:** ~2,500
**Rationale:** Extracts compile-time constant values for use in build systems.
Not needed for embedded compilation.

---

#### 3.2.17 lib/PrintAsClang/

**Classification:** DELETE
**Estimated files:** ~8-10
**Estimated lines:** ~8,000
**Rationale:** Generates C/ObjC headers from Swift declarations (the inverse of
ClangImporter). While C header generation for FFI could be useful, the existing
implementation is deeply tied to ObjC conventions (@objc, NS_SWIFT_NAME, etc.).
TinySwift will implement its own minimal C header generator if needed.

Key files:
- `PrintAsClang.cpp` — Main driver
- `DeclAndTypePrinter.cpp` — Declaration/type printing to C
- `ModuleContentsWriter.cpp` — Module contents serialization

---

#### 3.2.18 lib/Markup/

**Classification:** DELETE
**Estimated files:** ~5-8
**Estimated lines:** ~4,000
**Rationale:** Parses documentation markup (/// comments, Markdown in doc
comments). Not needed for compilation. If TinySwift adds documentation
support later, it can use a simpler parser.

---

#### 3.2.19 lib/Localization/

**Classification:** DELETE
**Estimated files:** ~3-5
**Estimated lines:** ~2,000
**Rationale:** Provides localized diagnostic messages (translating compiler
errors/warnings to non-English languages). TinySwift v0.1 will use English-only
diagnostics. The diagnostic infrastructure in lib/Basic/ and lib/AST/ does not
require this.

---

#### 3.2.20 lib/CompilerSwiftSyntax/

**Classification:** DELETE
**Estimated files:** ~3-5
**Estimated lines:** ~2,000
**Rationale:** Integrates SwiftSyntax into the compiler for syntax-level operations.
TinySwift uses the C++ parser (lib/Parse/) directly and does not require
SwiftSyntax integration for v0.1.

---

#### 3.2.21 lib/SwiftSyntax/

**Classification:** DELETE
**Estimated files:** ~20+
**Estimated lines:** ~15,000+
**Rationale:** An in-compiler copy of SwiftSyntax (normally a Swift package).
Not needed since TinySwift does not use SwiftSyntax for parsing or macro
expansion. The C++ parser in lib/Parse/ is sufficient.

---

### 3.3 MODIFY — Detailed Analysis

#### 3.3.1 lib/AST/ — Core AST Definitions

**Classification:** MODIFY
**Estimated files:** ~80-100
**Estimated lines to change:** ~5,000-8,000 across all files
**Priority:** HIGH (must be done early — everything depends on AST)

##### Files to modify:

**Decl.cpp / Decl.h (via include/swift/AST/Decl.h)**
- ClassDecl: Do NOT delete the class definition from the AST hierarchy. Too many
  files reference it (100+ across the codebase). Instead:
  - Add a static assert or factory guard that prevents ClassDecl from being
    successfully constructed in TinySwift mode.
  - Add `isTinySwiftRejected()` method returning true.
  - Keep the class in the inheritance hierarchy (NominalTypeDecl -> ClassDecl)
    so that dynamic casts and switch statements continue to compile.
- ActorDecl: Same treatment as ClassDecl — keep AST node, always reject.
- Remove or gate `@objc`, `@IBOutlet`, `@IBAction`, `@NSManaged` attribute handling.
- Keep StructDecl, EnumDecl, ProtocolDecl, FuncDecl, VarDecl, SubscriptDecl,
  ConstructorDecl, DestructorDecl, TypeAliasDecl, ExtensionDecl.

**DeclContext.cpp**
- Remove class-specific context handling for method dispatch.
- Keep struct/enum/protocol/extension contexts.

**Type.cpp / Types.h (via include/swift/AST/Types.h)**
- Remove or stub ClassType, BoundGenericClassType.
- Remove DynamicSelfType (class-only feature).
- Remove ExistentialType open-coding paths (keep basic protocol composition
  for static dispatch only).
- Keep StructType, EnumType, BoundGenericStructType, BoundGenericEnumType,
  FunctionType, TupleType, MetatypeType, ProtocolCompositionType.

**ASTContext.cpp**
- Remove ObjC-related caches (ObjCClassMethodMap, etc.).
- Remove class metadata caching.
- Keep identifier interning, type arena, module loading, generic signature
  building.

**GenericSignature.cpp, SubstitutionMap.cpp, TypeSubstitution.cpp**
- KEEP — generics and substitution are essential for value-type generics.

**ProtocolConformance.cpp**
- MODIFY: Remove class-specific conformance witness generation.
- Keep struct/enum conformance checking.
- Remove inherited conformance (class hierarchy feature).
- Keep normal and specialized conformances.

**Attr.cpp**
- Remove ObjC attributes: `@objc`, `@objcMembers`, `@IBOutlet`, `@IBAction`,
  `@IBDesignable`, `@IBInspectable`, `@NSManaged`, `@NSCopying`.
- Remove dynamic attribute: `@dynamic` (requires ObjC runtime).
- Keep: `@inlinable`, `@usableFromInline`, `@frozen`, `@_moveOnly`,
  `@_silgen_name`, `@available`, `@discardableResult`, `@escaping`.

**Module.cpp**
- Remove ObjC module loading paths.
- Keep Swift module loading, source file management.

**Builtins.def / Builtins.cpp**
- Remove ARC builtins: `Builtin.retain`, `Builtin.release`,
  `Builtin.autorelease`, `Builtin.tryPin`.
- Remove ObjC builtins: `Builtin.bridgeToObjectiveC`,
  `Builtin.bridgeFromObjectiveC`.
- Keep: `Builtin.unreachable`, `Builtin.addressof`, `Builtin.sizeof`,
  `Builtin.alignof`, `Builtin.strideof`, integer/float/pointer builtins.

**DiagnosticEngine.cpp**
- KEEP as-is. Only add new TinySwift-specific diagnostic IDs.

**AvailabilitySpec.cpp**
- MODIFY: Simplify to embedded platform availability only.

##### Files to keep unchanged within lib/AST/:
- `GenericEnvironment.cpp` — KEEP
- `ParameterList.cpp` — KEEP
- `Pattern.cpp` — KEEP
- `Stmt.cpp` — KEEP
- `Expr.cpp` — KEEP (mostly, remove ObjC literal expressions)
- `Identifier.cpp` — KEEP
- `LayoutConstraint.cpp` — KEEP
- `RequirementMachine/` — KEEP (generic requirement solving)

---

#### 3.3.2 lib/ASTGen/ — AST Generation from SwiftSyntax

**Classification:** MODIFY
**Estimated files:** ~15-20
**Estimated lines to change:** ~2,000-3,000
**Priority:** MEDIUM

The ASTGen layer translates SwiftSyntax parse trees into the compiler's internal
AST. Since TinySwift does not use SwiftSyntax (see DELETE of lib/SwiftSyntax/),
this directory may become vestigial. However, if the parser is refactored to
produce SwiftSyntax-compatible trees, ASTGen would still be needed.

**Modification strategy:**
- If SwiftSyntax integration is removed entirely, ASTGen becomes dead code and
  can be reclassified as DELETE in a later pass.
- If kept, add rejection of:
  - ClassDeclSyntax -> emit error diagnostic
  - ActorDeclSyntax -> emit error diagnostic
  - ExistentialTypeSyntax (bare `any P`) -> emit error or restrict
  - ImportDeclSyntax with `@_implementationOnly` ObjC modules -> reject

---

#### 3.3.3 lib/Sema/ — Semantic Analysis

**Classification:** MODIFY (HEAVIEST MODIFICATION)
**Estimated files:** ~50-60
**Estimated lines to change:** ~15,000-20,000
**Priority:** CRITICAL (most complex modification in the project)

##### Major modifications by file:

**TypeCheckDecl.cpp**
- Add early rejection of ClassDecl: emit diagnostic "classes are not supported
  in TinySwift" and skip further type-checking.
- Add early rejection of ActorDecl: same treatment.
- Keep struct/enum/protocol/extension type-checking.
- Remove `@objc` inference logic.
- Remove dynamic member lookup for classes.

**TypeCheckType.cpp**
- Reject ClassType construction.
- Reject existential type creation (bare protocol types like `var x: Drawable`
  must use `some Drawable` or generic constraints instead).
- Keep struct/enum/tuple/function/optional type checking.

**TypeCheckProtocol.cpp / TypeCheckProtocolInference.cpp**
- MODIFY CAREFULLY: Protocol conformance checking is essential but deeply
  entangled with classes.
- Remove: class-only protocol conformance (e.g., `AnyObject` constraint
  satisfaction via class type).
- Remove: inherited conformance walking (class hierarchy).
- Remove: `@objc` protocol conformance.
- Keep: struct/enum protocol conformance.
- Keep: conditional conformance.
- Keep: protocol composition constraints.

**TypeCheckExpr.cpp**
- Remove: class instance creation expressions.
- Remove: dynamic casting expressions (`as!`, `as?` for classes).
- Remove: `is` type checking for classes.
- Keep: struct/enum construction, pattern matching, static dispatch.

**TypeCheckStmt.cpp**
- Remove: `throw` for class-based errors (keep for enum-based errors if Error
  protocol is retained).
- Keep: control flow, guard/if-let, switch, loops.

**TypeCheckPattern.cpp**
- Remove: class-type pattern matching.
- Keep: enum case pattern matching, tuple patterns, optional patterns.

**TypeCheckGeneric.cpp**
- Remove: `AnyObject` class constraint.
- Keep: all other generic constraints (`where T: Protocol`, `where T == U`).

**TypeCheckAttr.cpp**
- Remove: all `@objc`, `@IBOutlet`, `@IBAction`, `@NSManaged`, `@dynamic`
  attribute checking.
- Remove: `@objcMembers` attribute checking.
- Keep: `@frozen`, `@inlinable`, `@usableFromInline`, `@_silgen_name`,
  `@discardableResult`, `@available`.

**TypeCheckConcurrency.cpp**
- DELETE or heavily gut: actor isolation checking, Sendable inference for
  classes. Keep basic Sendable checking for value types if async/await is
  considered for v0.2.

**TypeCheckMacros.cpp**
- DELETE: macro type-checking (lib/Macros/ is being deleted).

**TypeCheckStorage.cpp**
- Remove: stored property handling for classes (lazy properties with class
  backing, willSet/didSet with class semantics).
- Keep: stored property handling for structs.

**TypeCheckDeclOverride.cpp**
- DELETE or gut: override checking is a class-only feature. Structs and enums
  do not override methods.

**TypeCheckDeclObjC.cpp**
- DELETE: ObjC declaration checking.

**TypeCheckAvailability.cpp**
- MODIFY: simplify to embedded platform availability only.

**ConstraintSystem.cpp, CSSolver.cpp, CSSimplify.cpp, CSApply.cpp**
- MODIFY: The constraint solver is essential for type inference but contains
  class-specific rules.
- Remove: class literal convertibility.
- Remove: implicit class-to-AnyObject conversions.
- Remove: subclass type relationships (ClassType is-subtype-of ClassType).
- Keep: struct/enum literal convertibility, protocol conformance constraints,
  generic parameter constraints.
- Risk: HIGH — the constraint solver is the most complex part of Sema.

**NEW FILES to add in lib/Sema/:**
- `TypeCheckOwnership.cpp` — Ownership checking integration. Enforces:
  - All non-trivial types are ~Copyable by default.
  - Explicit `consuming`, `borrowing`, `inout` annotations.
  - Move-only semantics for struct types containing pointers.
  - Lifetime checking for borrowed references.

---

#### 3.3.4 lib/SILGen/ — SIL Generation

**Classification:** MODIFY
**Estimated files:** ~30-40
**Estimated lines to change:** ~8,000-12,000
**Priority:** HIGH

##### Major modifications by file:

**SILGenApply.cpp**
- The `Callee` class implements 6+ dispatch kinds:
  - `Kind::IndirectValue` — KEEP (closures)
  - `Kind::StandaloneFunction` — KEEP
  - `Kind::EnumElement` — KEEP
  - `Kind::ClassMethod` — DELETE
  - `Kind::SuperMethod` — DELETE
  - `Kind::WitnessMethod` — KEEP (protocol witness for static dispatch)
  - `Kind::DynamicMethod` — DELETE
- Remove all `emitClassMethodRef` code paths.
- Remove all `emitSuperMethodRef` code paths.
- Remove all `emitDynamicMethodRef` code paths.
- Keep direct function calls, witness method dispatch, enum constructors.

**SILGenConstructor.cpp**
- Remove class constructor allocation (`alloc_ref` emission).
- Remove class designated/convenience initializer delegation.
- Keep struct memberwise initializer generation.
- Keep enum case constructor generation.

**SILGenDestructor.cpp**
- Remove class deinitializer (`deinit`) SIL emission.
- Keep struct `deinit` for ~Copyable (move-only) structs — this is the
  `__consuming func deinit()` pattern.

**SILGenExpr.cpp**
- Remove class instance creation.
- Remove `alloc_ref`, `dealloc_ref` instruction emission.
- Remove ARC `strong_retain`, `strong_release` emission for class instances.
- Keep struct/enum creation, tuple creation, closure creation.

**SILGenDecl.cpp**
- Remove class stored property initialization.
- Remove class ivar destruction.
- Keep struct/enum stored property initialization.

**SILGenType.cpp**
- Remove class vtable emission (`sil_vtable`).
- Remove class method dispatch thunk generation.
- Keep struct/enum type metadata initialization (minimal).
- Keep protocol witness table emission (`sil_witness_table`).

**SILGenFunction.cpp**
- Remove class self parameter handling.
- Keep struct/enum self parameter handling (`mutating` functions).

**SILGenLValue.cpp**
- Remove class reference lvalue access.
- Keep struct/enum member access, tuple element access.

**SILGenPattern.cpp**
- Remove class downcast patterns.
- Keep enum case patterns, tuple patterns, optional patterns.

**SILGenProlog.cpp**
- Remove class method entry points.
- Keep function/closure entry point generation.

**SILGenBridging.cpp**
- DELETE entirely: ObjC bridging in SIL generation.

**SILGenForeignError.cpp**
- DELETE entirely: foreign (ObjC/C) error convention handling.

**SILGenGlobalVariable.cpp**
- KEEP: global variable initialization.

---

#### 3.3.5 lib/SILOptimizer/ — SIL Optimization Passes

**Classification:** MODIFY
**Estimated files:** ~100-120 total, ~30-40 to modify/delete
**Estimated lines to change:** ~10,000-15,000
**Priority:** HIGH

##### Subdirectory classifications within lib/SILOptimizer/:

**lib/SILOptimizer/ARC/** — DELETE ENTIRELY
- `ARCSequenceOpts.cpp` — ARC optimization sequences
- `ARCLoopOpts.cpp` — ARC in loop contexts
- `ARCRegionState.cpp` — ARC region analysis
- `GlobalARCSequenceDataflow.cpp` — Global ARC dataflow
- `RCStateTransition.cpp` — Reference count state transitions
- `ARCBBState.cpp` — Basic block ARC state
- `ARCMatchingSet.cpp` — ARC instruction matching
- `RefCountState.cpp` — Reference count tracking
- All of these implement ARC optimization, which TinySwift does not use.
- Estimated: ~15,000 lines removed.

**lib/SILOptimizer/Mandatory/** — KEEP (with modifications)
- `MoveOnlyChecker.cpp` — KEEP (CRITICAL for ~Copyable semantics)
- `MoveOnlyDiagnostics.cpp` — KEEP
- `MoveOnlyAddressChecker.cpp` — KEEP
- `MoveOnlyBorrowToDestructureUtils.cpp` — KEEP
- `MoveOnlyObjectChecker.cpp` — KEEP
- `MoveOnlyUtils.cpp` — KEEP
- `DefiniteInitialization.cpp` — KEEP (essential for struct initialization)
- `DiagnoseUnreachable.cpp` — KEEP
- `DiagnoseStaticExclusivity.cpp` — KEEP (law of exclusivity)
- `AddressLowering.cpp` — KEEP
- `ClosureLifetimeFixup.cpp` — KEEP
- `AccessEnforcementSelection.cpp` — KEEP
- `OwnershipModelEliminator.cpp` — KEEP (bridges ownership to non-ownership SIL)
- `IRGenPrepare.cpp` — KEEP
- `RawSILInstLowering.cpp` — KEEP
- `TempRValueOpt.cpp` — KEEP
- `MandatoryARCOpts.cpp` — DELETE (ARC-specific)

**lib/SILOptimizer/Transforms/** — MODIFY
- `DeadObjectElimination.cpp` — MODIFY: remove class-specific dead object patterns.
  Keep struct dead object elimination.
- `AllocBoxToStack.cpp` — KEEP (box-to-stack promotion for closures)
- `SILMem2Reg.cpp` — KEEP (memory to register promotion)
- `CopyForwarding.cpp` — KEEP (copy elimination for value types)
- `DeadStoreElimination.cpp` — KEEP
- `RedundantLoadElimination.cpp` — KEEP
- `SimplifyCFG.cpp` — KEEP
- `SILCombine.cpp` — KEEP (peephole optimizations)
- `PerformanceInliner.cpp` — KEEP (function inlining)
- `SpeculativeDevirtualization.cpp` — DELETE (class devirtualization)
- `Devirtualizer.cpp` — MODIFY: remove class devirtualization, keep protocol
  witness devirtualization.
- `ObjCBridgingOptimization.cpp` — DELETE
- `COWOpts.cpp` — DELETE or MODIFY: copy-on-write is a class-based optimization.
- `ClassHierarchyAnalysis.cpp` — DELETE (class hierarchy analysis)

**lib/SILOptimizer/IPO/** — MODIFY
- `GlobalOpt.cpp` — KEEP (global variable optimization)
- `LetPropertiesOpts.cpp` — KEEP (let property optimization)
- `ClosureSpecializer.cpp` — KEEP
- `CapturePromotion.cpp` — KEEP
- `FunctionSignatureOpts.cpp` — KEEP
- `DeadFunctionElimination.cpp` — KEEP
- `EagerSpecializer.cpp` — KEEP (generic specialization)
- `UsePrespecialized.cpp` — KEEP
- `GlobalPropertyOpt.cpp` — MODIFY (remove class property optimization)

**lib/SILOptimizer/Analysis/** — MODIFY
- `ClassHierarchyAnalysis.cpp` — DELETE
- `AliasAnalysis.cpp` — KEEP
- `EscapeAnalysis.cpp` — MODIFY (remove class escape tracking)
- `SideEffectAnalysis.cpp` — KEEP
- `AccessedStorageAnalysis.cpp` — KEEP
- `BasicCalleeAnalysis.cpp` — MODIFY (remove class method callee resolution)
- `ProtocolConformanceAnalysis.cpp` — KEEP
- `DestructorAnalysis.cpp` — MODIFY (remove class destructor analysis)
- `ARCAnalysis.cpp` — DELETE
- `RCIdentityAnalysis.cpp` — DELETE (reference count identity)

**lib/SILOptimizer/LoopTransforms/** — KEEP
- `LICM.cpp` — KEEP (loop invariant code motion)
- `LoopRotate.cpp` — KEEP
- `LoopUnroll.cpp` — KEEP
- `ArrayBoundsCheckOpts.cpp` — KEEP (if Array is retained)

**lib/SILOptimizer/Utils/** — MODIFY
- `InstructionDeleter.cpp` — KEEP
- `SILInliner.cpp` — KEEP
- `Generics.cpp` — KEEP (generic specialization utilities)
- `OwnershipOptUtils.cpp` — KEEP
- `CastOptimizer.cpp` — MODIFY (remove class cast optimization)
- `StackNesting.cpp` — KEEP
- `ValueLifetime.cpp` — KEEP

**lib/SILOptimizer/PassManager/** — MODIFY
- `PassManager.cpp` — MODIFY: remove ARC passes from the pass pipeline.
- `PassPipeline.cpp` — MODIFY: define TinySwift-specific pass pipeline that
  omits ARC passes, class devirtualization, and ObjC bridging optimization.
- `Passes.def` — MODIFY: remove ARC and class-specific pass registrations.

---

#### 3.3.6 lib/IRGen/ — LLVM IR Generation

**Classification:** MODIFY (HEAVILY)
**Estimated files:** ~50-60
**Estimated lines to change:** ~15,000-20,000
**Priority:** CRITICAL

##### File-by-file classification within lib/IRGen/:

**GenClass.cpp** — DELETE ENTIRELY
- Generates LLVM IR for class instances, vtables, class metadata.
- Estimated: ~3,000+ lines.

**GenObjC.cpp** — DELETE ENTIRELY
- Generates LLVM IR for ObjC interop (message sends, ObjC class registration).
- Estimated: ~2,500+ lines.

**GenMeta.cpp** — MODIFY HEAVILY
- DELETE: `ClassContextDescriptorBuilder` class (~500+ lines)
  - Builds class type context descriptors.
  - Emits vtable entries.
  - Emits resilient class metadata patterns.
- DELETE: `ActorContextDescriptorBuilder`
- DELETE: vtable emission functions.
- DELETE: class metadata access functions.
- KEEP: `StructContextDescriptorBuilder` — builds struct type descriptors.
- KEEP: `EnumContextDescriptorBuilder` — builds enum type descriptors.
- KEEP: `ModuleContextDescriptorBuilder` — module-level descriptor.
- KEEP: Protocol descriptor emission.
- MODIFY: Metadata accessor functions — strip class metadata accessors, keep
  minimal struct/enum metadata (only what's needed for generic specialization
  or may be omitted entirely in -Osize builds).

**IRGenModule.cpp** — MODIFY
- Remove ObjC type definitions:
  - `ObjCClassStructTy` — ObjC class struct type
  - `ObjCSuperStructTy` — ObjC super struct type
  - `ObjCBlockStructTy` — ObjC block struct type
- Remove ARC runtime function declarations:
  - `swift_retain`, `swift_release` runtime function pointers
  - `RefCountedStructTy` — reference counted struct layout
  - `swift_allocObject`, `swift_deallocObject`
- Build on existing `Feature::Embedded` gates — many of these deletions align
  with what Embedded Swift already disables.
- KEEP: module initialization, global variable emission, function emission.

**IRGenFunction.cpp** — MODIFY
- Remove class self parameter lowering.
- Remove ARC-related IR emission helpers.
- Keep struct/enum/function IR generation.

**IRGenDecl.cpp** — MODIFY
- Remove class declaration IR generation.
- Remove ObjC declaration IR generation.
- Keep struct/enum/protocol declaration IR generation.

**GenStruct.cpp** — KEEP
- Struct layout and field access IR generation.

**GenEnum.cpp** — KEEP
- Enum layout, tag testing, payload access IR generation.

**GenFunc.cpp** — KEEP (mostly)
- Function pointer and closure IR generation.
- Remove ObjC block conversion paths.

**GenType.cpp** — MODIFY
- Remove class type lowering.
- Remove existential container lowering for class existentials.
- Keep struct/enum/tuple/function/protocol type lowering.

**GenValueWitness.cpp** — MODIFY
- Remove class value witness generation.
- Keep struct/enum value witness generation.
- Modify for TinySwift's ownership model (no ARC witnesses).

**GenCall.cpp** — MODIFY
- Remove ObjC message send calling convention.
- Remove class method virtual dispatch.
- Keep direct function calls, protocol witness dispatch.

**GenCast.cpp** — MODIFY
- Remove dynamic class casting (runtime `swift_dynamicCast`).
- Keep static enum/struct casting where applicable.

**GenHeap.cpp** — MODIFY or DELETE
- Heap allocation for class instances.
- May keep minimal version for closure context allocation on heap (or
  reclassify as DELETE if closures are stack-only).

**GenReflection.cpp** — DELETE or gut heavily
- Generates runtime reflection metadata.
- TinySwift has no runtime reflection.

**GenProto.cpp** — MODIFY
- Remove class-specific protocol witness handling.
- Keep struct/enum protocol witness table generation.
- Keep protocol composition handling.

**GenArchetype.cpp** — MODIFY
- Remove class archetype handling.
- Keep struct/enum archetype (generic parameter) handling.

**GenKeyPath.cpp** — MODIFY
- Remove class key path generation.
- Keep struct key path generation if key paths are supported.

**GenDistributed.cpp** — DELETE
- Distributed actor IR generation.

**GenConcurrency.cpp** — DELETE or gut
- Async/await IR generation.

**GenOpaque.cpp** — MODIFY
- Remove class-specific opaque type handling.
- Keep struct/enum opaque type handling.

**GenPack.cpp** — KEEP
- Parameter pack IR generation (Swift 5.9+ variadic generics).

**GenericRequirement.cpp** — KEEP
- Generic requirement metadata generation.

**Linking.cpp** — MODIFY
- Remove ObjC linkage.
- Remove class metadata linkage symbols.
- Keep struct/enum/function linkage.

**TypeLayout.cpp** — MODIFY
- Remove class type layout.
- Keep struct/enum type layout.

**DebugTypeInfo.cpp** — KEEP
- DWARF debug type information.

**IRGenSIL.cpp** — MODIFY
- The main SIL-to-LLVM-IR translation. This is a massive file (~8,000+ lines).
- Remove: `alloc_ref` -> `swift_allocObject` lowering.
- Remove: `strong_retain` -> `swift_retain` lowering.
- Remove: `strong_release` -> `swift_release` lowering.
- Remove: `class_method` -> vtable lookup lowering.
- Remove: ObjC method dispatch lowering.
- Keep: `alloc_stack`, `struct`, `struct_extract`, `tuple`, `enum`,
  `switch_enum`, `function_ref`, `apply`, `begin_access`, `end_access`,
  `copy_value` (for copyable value types), `destroy_value`,
  `move_value`, `mark_unresolved_non_copyable_value`.

---

#### 3.3.7 lib/Frontend/ — Compiler Frontend

**Classification:** MODIFY
**Estimated files:** ~15-20
**Estimated lines to change:** ~3,000-5,000
**Priority:** HIGH

**CompilerInvocation.cpp**
- Add `-tinyswift` compiler flag.
- Add TinySwift language mode (separate from Swift language version).
- Add embedded target validation (ARM64, RISC-V, x86_64, WebAssembly only).
- Remove ObjC compatibility flags.
- Set default language features for TinySwift mode.

**Frontend.cpp**
- Remove ClangImporter creation.
- Remove ObjC bridging header loading.
- Remove IDE inspection callbacks.
- Keep module loading, source file management, SIL pipeline.

**FrontendOptions.cpp**
- Add TinySwift-specific options.
- Remove IDE-related options.
- Remove migration/refactoring options.

**ModuleInterfaceLoader.cpp**
- KEEP: loading `.swiftinterface` files.
- Remove ObjC module map integration.

**ArgsToFrontendOptionsConverter.cpp**
- Add TinySwift argument handling.

---

#### 3.3.8 lib/FrontendTool/ — Frontend CLI Tool

**Classification:** MODIFY
**Estimated files:** ~3-5
**Estimated lines to change:** ~1,500-2,000
**Priority:** MEDIUM

**FrontendTool.cpp**
- Remove REPL/Immediate mode dispatch (lib/Immediate/ is deleted).
- Remove IDE inspection mode dispatch (lib/IDE/ is deleted).
- Remove migration mode dispatch (lib/Migrator/ is deleted).
- Keep: compilation modes (emit-sil, emit-ir, emit-object, emit-module).

---

#### 3.3.9 lib/Driver/ — Build Driver

**Classification:** MODIFY
**Estimated files:** ~15-20
**Estimated lines to change:** ~3,000-5,000
**Priority:** MEDIUM

**Driver.cpp**
- Add TinySwift driver mode with embedded-first defaults.
- Remove ObjC bridging header compilation actions.
- Remove module stability generation for non-embedded targets.

**ToolChains.cpp / ToolChain.cpp**
- Add embedded toolchain definitions (ARM64 cross-compilation, RISC-V
  cross-compilation, WebAssembly toolchain).
- Remove Darwin-ObjC-specific linker flags.
- Keep general LLVM-based toolchain infrastructure.

**Compilation.cpp**
- Remove ObjC-related compilation steps.
- Keep standard compile -> link pipeline.

**Action.cpp / Job.cpp**
- Remove ObjC bridging actions.
- Keep compile, link, emit-module actions.

---

#### 3.3.10 lib/DriverTool/ — Driver CLI Entry Point

**Classification:** MODIFY
**Estimated files:** ~3-5
**Estimated lines to change:** ~500-1,000
**Priority:** MEDIUM

- Add `tinyswift` as a recognized driver tool name.
- Wire up TinySwift-specific driver mode.

---

#### 3.3.11 lib/Serialization/ — Module Serialization

**Classification:** MODIFY
**Estimated files:** ~15-20
**Estimated lines to change:** ~4,000-6,000
**Priority:** MEDIUM-HIGH

**Serialization.cpp / Deserialization.cpp**
- Remove class declaration serialization/deserialization.
- Remove ObjC declaration serialization.
- Remove class metadata references in serialized modules.
- Keep struct/enum/protocol/function declaration serialization.
- Keep generic signature serialization.

**ModuleFormat.h**
- TinySwift serialized modules will use a different magic number or version
  to prevent loading by standard Swift and vice versa.
- Remove class-related record kinds.
- Add TinySwift ownership annotation records.

**SerializeSIL.cpp / DeserializeSIL.cpp**
- Remove ARC instruction serialization (retain/release/autorelease).
- Remove class method/vtable serialization.
- Keep struct/enum/function SIL serialization.

---

#### 3.3.12 lib/Parse/ — Parser

**Classification:** MODIFY
**Estimated files:** ~20-25
**Estimated lines to change:** ~2,000-3,000
**Priority:** HIGH (early in pipeline, affects everything downstream)

**ParseDecl.cpp**
- Reject `class` keyword: emit diagnostic "classes are not supported in
  TinySwift; use struct instead" and skip the class body.
- Reject `actor` keyword: same treatment.
- Remove `@objc`, `@IBOutlet`, `@IBAction` attribute parsing (or parse and
  immediately reject with diagnostic).
- Keep struct/enum/protocol/func/var/let/typealias/extension parsing.

**ParseExpr.cpp**
- Remove `super` expression parsing (class-only).
- Keep all other expression parsing.

**ParseType.cpp**
- Reject bare existential types if needed (though this may be better handled
  in Sema).
- Keep struct/enum/protocol/function/tuple/optional type parsing.

**ParseStmt.cpp**
- KEEP as-is (statements are type-independent).

**ParsePattern.cpp**
- KEEP as-is (patterns are mostly type-independent).

**ParseGeneric.cpp**
- Remove `AnyObject` class constraint parsing.
- Keep all other generic constraint parsing.

**Lexer.cpp**
- KEEP as-is (lexing is independent of type system).

**Parser.cpp**
- Add TinySwift mode flag checking.
- KEEP core parser infrastructure.

---

### 3.4 KEEP — Detailed Analysis

#### 3.4.1 lib/Basic/

**Classification:** KEEP
**Estimated files:** ~30-40
**Rationale:** Provides fundamental utilities used throughout the compiler:
source buffer management, diagnostics infrastructure, file system access,
string utilities, platform detection. No class/ObjC/ARC-specific code.

Key files (all KEEP):
- `SourceManager.cpp` — Source file management
- `DiagnosticConsumer.cpp` — Diagnostic output
- `FileSystem.cpp` — File system abstraction
- `Platform.cpp` — Platform detection
- `StringExtras.cpp` — String utilities
- `Statistic.cpp` — Compiler statistics
- `Version.cpp` — Compiler version (will change version string to "TinySwift")

---

#### 3.4.2 lib/SIL/

**Classification:** KEEP (mostly)
**Estimated files:** ~30-40
**Rationale:** SIL (Swift Intermediate Language) data structures define the
instruction set, basic blocks, functions, and modules. The SIL definitions
are largely type-system-independent — they define instructions for ALL Swift
types. Class-specific instructions (alloc_ref, class_method, etc.) exist in
the definitions but are not harmful to keep; they simply will never be
generated by TinySwift's modified SILGen.

Minor modifications:
- `SILInstruction.cpp` — Could remove class-specific instruction constructors
  but safer to leave them as dead code initially.
- `SILWitnessTable.cpp` — KEEP (protocol witness tables).
- `SILVTable.cpp` — Could remove (vtables are class-only) but low priority.
- `SILModule.cpp` — KEEP.
- `SILFunction.cpp` — KEEP.
- `SILBasicBlock.cpp` — KEEP.

---

#### 3.4.3 lib/Demangling/

**Classification:** KEEP
**Estimated files:** ~10
**Rationale:** Name demangling is useful for diagnostics, stack traces, and
debugging. It is fully independent of the type system.

---

#### 3.4.4 lib/DependencyScan/

**Classification:** KEEP
**Estimated files:** ~5-8
**Rationale:** Module dependency scanning for incremental compilation. Useful
for TinySwift's build system integration.

---

#### 3.4.5 lib/LLVMPasses/

**Classification:** KEEP
**Estimated files:** ~5-8
**Rationale:** Custom LLVM passes for Swift-specific optimizations (e.g.,
Swift-aware alias analysis). These are target-independent and useful for
embedded code generation.

---

#### 3.4.6 lib/Option/

**Classification:** KEEP
**Estimated files:** ~3-5
**Rationale:** Command-line option definitions. Will be extended with
TinySwift-specific options but the infrastructure stays.

---

#### 3.4.7 lib/SwiftDemangle/

**Classification:** KEEP
**Estimated files:** ~3-5
**Rationale:** Public demangling library. Useful for tooling.

---

#### 3.4.8 lib/Threading/

**Classification:** KEEP
**Estimated files:** ~5-8
**Rationale:** Threading abstractions (mutexes, thread-local storage). Used by
compiler infrastructure, not by generated code.

---

## 4. include/ Header Classifications

### 4.1 Summary Table

| Directory                         | Classification | Notes                              |
|-----------------------------------|----------------|------------------------------------|
| include/swift/AST/                | MODIFY         | Strip class/ObjC from Decl.h, etc. |
| include/swift/ASTGen/             | MODIFY         | Reject class syntax                |
| include/swift/Basic/              | KEEP           | Utility headers                    |
| include/swift/ClangImporter/      | DELETE         | ObjC/C bridge headers              |
| include/swift/Demangling/         | KEEP           | Demangling headers                 |
| include/swift/DependencyScan/     | KEEP           | Dependency scan headers            |
| include/swift/Driver/             | MODIFY         | Add TinySwift driver headers       |
| include/swift/Frontend/           | MODIFY         | Add TinySwift frontend options     |
| include/swift/IDE/                | DELETE         | IDE support headers                |
| include/swift/IDETool/            | DELETE         | IDE tool headers                   |
| include/swift/Immediate/          | DELETE         | REPL/immediate headers             |
| include/swift/Index/              | DELETE         | Indexing headers                   |
| include/swift/IRGen/              | MODIFY         | Remove class/ObjC references       |
| include/swift/Localization/       | DELETE         | Localization headers               |
| include/swift/Macros/             | DELETE         | Macro headers                      |
| include/swift/Markup/             | DELETE         | Markup headers                     |
| include/swift/Migrator/           | DELETE         | Migration headers                  |
| include/swift/Option/             | KEEP           | CLI option headers                 |
| include/swift/Parse/              | MODIFY         | Parser headers                     |
| include/swift/PrintAsClang/       | DELETE         | Clang header printing              |
| include/swift/Refactoring/        | DELETE         | Refactoring headers                |
| include/swift/RemoteAST/          | DELETE         | Remote AST headers                 |
| include/swift/RemoteInspection/   | DELETE         | Remote inspection headers          |
| include/swift/RemoteMirror/       | DELETE         | Remote mirror headers              |
| include/swift/Sema/               | MODIFY         | Semantic analysis headers          |
| include/swift/Serialization/      | MODIFY         | Serialization format headers       |
| include/swift/SIL/               | MODIFY         | Remove ARC instruction defs        |
| include/swift/SILGen/             | MODIFY         | SIL generation headers             |
| include/swift/SILOptimizer/       | MODIFY         | Pass pipeline headers              |
| include/swift/StaticMirror/       | DELETE         | Static mirror headers              |
| include/swift/SymbolGraphGen/     | DELETE         | Symbol graph headers               |
| include/swift/Threading/          | KEEP           | Threading utility headers          |
| include/swift/Tooling/            | DELETE         | Tooling headers                    |

### 4.2 Critical Header Modifications

#### include/swift/AST/Decl.h

This is the single most-referenced header in the compiler. Modifications:

- `ClassDecl` class: KEEP the definition but add `static_assert` or compile-time
  guards that prevent instantiation in TinySwift mode.
- Remove `@objc` attribute references from DeclAttributes.
- Remove `ObjCSelector` from method declarations.
- Add TinySwift-specific declaration attributes for ownership.
- Estimated impact: ~200 lines changed in a ~5,000+ line file.

#### include/swift/AST/Types.h

- Stub or gate `ClassType`, `BoundGenericClassType`.
- Remove `DynamicSelfType`.
- Remove `AnyObjectType` (or make it always-unavailable in TinySwift mode).
- Keep all value-type types intact.

#### include/swift/AST/DiagnosticsSema.def

- Add TinySwift-specific diagnostics:
  - `tinyswift_class_not_supported` — "classes are not available in TinySwift"
  - `tinyswift_actor_not_supported` — "actors are not available in TinySwift"
  - `tinyswift_existential_not_supported` — "existential types are not available"
  - `tinyswift_objc_not_supported` — "Objective-C interop is not available"
  - `tinyswift_arc_not_available` — "ARC is not available; use ownership"
  - `tinyswift_dynamic_cast_not_supported` — "dynamic casts are not available"

#### include/swift/SIL/SILInstruction.h

- Remove or gate ARC instructions:
  - `StrongRetainInst`, `StrongReleaseInst`
  - `UnownedRetainInst`, `UnownedReleaseInst`
  - `AutoreleaseReturnInst`
  - `SetDeallocatingInst`
- Remove class instructions:
  - `AllocRefInst`, `AllocRefDynamicInst`
  - `DeallocRefInst`, `DeallocPartialRefInst`
  - `ClassMethodInst`, `SuperMethodInst`
  - `ObjCMethodInst`, `ObjCSuperMethodInst`
- KEEP all value-type instructions, ownership instructions (borrow, move, copy),
  and memory instructions.

#### include/swift/SIL/SILNodes.def

- Remove entries for deleted ARC/class/ObjC instructions.
- Keep entries for all value-type and ownership instructions.

#### include/swift/IRGen/RuntimeFunctions.def

- Remove ARC runtime function declarations:
  - `swift_retain` / `swift_release`
  - `swift_allocObject` / `swift_deallocObject`
  - `swift_initClassMetadata`
  - `swift_getObjCClassMetadata`
- Remove ObjC runtime function declarations:
  - `objc_msgSend` family
  - `objc_retain` / `objc_release`
  - `objc_autoreleaseReturnValue`
- KEEP: minimal metadata functions needed for generic value types.

---

## 5. stdlib/ Classifications

### 5.1 Summary Table

| Directory                        | Classification | Notes                              |
|----------------------------------|----------------|------------------------------------|
| stdlib/public/core/              | MODIFY         | Keep minimal value types           |
| stdlib/public/runtime/           | DELETE         | Replace with minimal Runtime.c     |
| stdlib/public/SwiftShims/        | MODIFY         | Minimal C interop shims            |
| stdlib/public/Concurrency/       | DELETE         | No async/await in v0.1            |
| stdlib/public/Differentiation/   | DELETE         | No autodiff                        |
| stdlib/public/Distributed/       | DELETE         | No distributed actors              |
| stdlib/public/Observation/       | DELETE         | No observation framework           |
| stdlib/public/RegexBuilder/      | DELETE         | No regex builder                   |
| stdlib/public/Backtracing/       | DELETE         | No stack backtracing               |
| stdlib/public/Cxx/               | DELETE         | No C++ interop                     |
| stdlib/public/Platform/          | MODIFY         | Minimal platform headers           |
| stdlib/public/stubs/             | MODIFY         | Keep minimal stubs                 |
| stdlib/public/SwiftOnoneSupport/ | DELETE         | Onone support preloading           |
| stdlib/public/LLVMSupport/       | KEEP           | LLVM support utilities             |
| stdlib/toolchain/                | DELETE         | Toolchain overlay libraries        |
| stdlib/private/                  | DELETE         | Test support libraries             |

### 5.2 stdlib/public/core/ — Detailed File Analysis

This is the most important stdlib directory. Each file must be individually
classified:

#### DELETE from stdlib/public/core/:

| File                        | Reason                                         |
|-----------------------------|-------------------------------------------------|
| AnyHashable.swift           | Existential type erasure — requires classes      |
| Array.swift                 | Heap-allocated, ARC-managed buffer               |
| ArrayBody.swift             | Array implementation detail                      |
| ArrayBuffer.swift           | Class-based buffer management                    |
| ArrayBufferProtocol.swift   | Buffer protocol for Array                        |
| ArrayCast.swift             | Dynamic casting for arrays                       |
| ArrayShared.swift           | Shared array implementation                      |
| ArraySlice.swift            | Slice of heap-allocated array                    |
| BridgeObjectiveC.swift      | ObjC bridging                                    |
| BridgeStorage.swift         | ObjC bridge storage                              |
| Character.swift             | Depends on String                                |
| CheckedContinuation.swift   | Concurrency                                      |
| Codable.swift               | Serialization (too complex, uses classes)         |
| ContiguousArray.swift       | Heap-allocated array variant                     |
| Dictionary.swift            | Heap-allocated, class-based storage              |
| DictionaryBridging.swift    | ObjC dictionary bridging                         |
| DictionaryBuilder.swift     | Dictionary builder (heap)                        |
| DictionaryStorage.swift     | Class-based storage                              |
| DictionaryVariant.swift     | Dictionary variant (heap)                        |
| ErrorType.swift             | Error protocol (class-based existential)          |
| ExistentialCollection.swift | Existential type erasure                          |
| HashedCollections.swift     | Depends on heap-allocated storage                |
| Hashing.swift               | Keep if needed for Set/Dictionary (review)        |
| KeyPath.swift               | Complex, uses class-based storage                |
| ManagedBuffer.swift         | Explicitly class-based                           |
| Mirror.swift                | Runtime reflection                               |
| NativeSet.swift             | Heap-allocated set                               |
| ObjectIdentifier.swift      | Class identity (AnyObject-based)                 |
| Set.swift                   | Heap-allocated, class-based storage              |
| SetBridging.swift           | ObjC set bridging                                |
| SetStorage.swift            | Class-based storage                              |
| SetVariant.swift            | Set variant (heap)                               |
| String.swift                | Complex, heap-allocated for large strings        |
| StringBridge.swift          | ObjC string bridging                             |
| StringComparable.swift      | Depends on String                                |
| StringCreate.swift          | String creation (heap)                           |
| StringGuts.swift            | String internal storage (class-based)            |
| StringHashable.swift        | Depends on String                                |
| StringIndex.swift           | Depends on String                                |
| StringInterpolation.swift   | Depends on String                                |
| StringLegacy.swift          | Legacy string operations                         |
| StringNormalization.swift   | Unicode normalization (complex)                   |
| StringObject.swift          | String object storage                            |
| StringRangeReplaceableCollection.swift | Depends on String                       |
| StringStorage.swift         | String storage (class-based)                     |
| StringSwitch.swift          | Depends on String                                |
| StringTesting.swift         | String testing utilities                          |
| StringUTF16View.swift       | Depends on String                                |
| StringUTF8View.swift        | Depends on String                                |
| StringUnicodeScalarView.swift | Depends on String                               |
| Substring.swift             | Depends on String                                |
| SwiftNativeNSArray.swift    | ObjC bridging                                    |
| Unmanaged.swift             | Unmanaged reference (class-based)                |

#### KEEP in stdlib/public/core/:

| File                       | Reason                                           |
|----------------------------|--------------------------------------------------|
| Bool.swift                 | Fundamental value type                           |
| Builtin.swift              | Builtin type wrappers                            |
| CTypes.swift               | C type interop (CInt, CChar, etc.)               |
| ClosedRange.swift          | Value type range                                 |
| Comparable.swift           | Comparison protocol                              |
| CompilerProtocols.swift    | Compiler-known protocols (keep relevant ones)     |
| DebuggerSupport.swift      | Minimal debug support                            |
| Equatable.swift            | Equality protocol                                |
| FixedArray.swift           | Fixed-size array (value type!)                   |
| FloatingPoint.swift        | Floating point protocols                         |
| FloatingPointTypes.swift   | Float, Double                                    |
| Hashable.swift             | Hashable protocol (for enum raw values, etc.)    |
| Integers.swift             | Integer protocols                                |
| IntegerTypes.swift         | Int, UInt, Int8, etc.                            |
| LifetimeManager.swift      | withExtendedLifetime, etc.                       |
| MemoryLayout.swift         | MemoryLayout<T> (size, stride, alignment)        |
| NeverReturn.swift          | Never type                                       |
| Optional.swift             | Optional<T> — fundamental enum                   |
| OptionSet.swift            | OptionSet protocol (struct-based)                |
| Pointer.swift              | Raw pointer operations                           |
| Range.swift                | Range types                                      |
| RawRepresentable.swift     | RawRepresentable protocol                        |
| Result.swift               | Result<T, E> — value type                        |
| SIMD.swift                 | SIMD vector types (value types)                  |
| Sequence.swift             | Sequence protocol (keep for iteration)           |
| Slice.swift                | Generic slice                                    |
| StaticBigInt.swift         | Static big integer                               |
| StaticString.swift         | Compile-time static string                       |
| Stride.swift               | Strideable protocol                              |
| Tuple.swift                | Tuple operations                                 |
| UnicodeScalar.swift        | Unicode.Scalar value type                        |
| Unsafe*.swift              | UnsafePointer, UnsafeMutablePointer, etc.        |
| UnsafeBufferPointer.swift  | Buffer pointer (value type wrapper)              |
| UnsafeRawPointer.swift     | Raw pointer operations                           |
| VarArgs.swift              | C variadic argument support                      |

#### MODIFY in stdlib/public/core/:

| File                       | Modification                                     |
|----------------------------|--------------------------------------------------|
| Collection.swift           | Simplify — remove class-based collection paths   |
| MutableCollection.swift    | Simplify                                         |
| BidirectionalCollection.swift | Simplify                                      |
| RandomAccessCollection.swift | Simplify                                       |
| LazyCollection.swift       | Simplify or DELETE                               |
| Protocol.swift             | Remove class-only protocol features              |
| Runtime.swift              | Strip to minimal embedded runtime hooks          |
| Assert.swift               | Keep assert/precondition, remove fatalError class |
| Print.swift                | Simplify — no String, use static print           |

### 5.3 stdlib/public/runtime/ — Swift Runtime

**Classification:** DELETE (replace with minimal Runtime.c)
**Estimated files:** ~40-50
**Estimated lines:** ~60,000+
**Rationale:** The Swift runtime implements ARC, type metadata, dynamic casting,
protocol conformance checking, and ObjC interop at runtime. TinySwift has no
runtime in the traditional sense.

Key files being deleted:
- `HeapObject.cpp` — Heap allocation and ARC (~2,000 lines)
- `Metadata.cpp` — Type metadata creation and caching (~5,000+ lines)
- `MetadataLookup.cpp` — Runtime type metadata lookup (~3,000 lines)
- `Casting.cpp` — Dynamic casting implementation (~4,000 lines)
- `ProtocolConformance.cpp` — Runtime conformance checking (~2,000 lines)
- `Demangle.cpp` — Runtime demangling
- `Exclusivity.cpp` — Runtime exclusivity enforcement
- `Errors.cpp` — Error handling runtime
- `SwiftObject.mm` — ObjC interop (Objective-C++ file)
- `ObjCBridge.mm` — ObjC bridge runtime
- `Reflection.cpp` — Runtime reflection
- `KnownMetadata.cpp` — Known type metadata

**Replacement:** A minimal `Runtime.c` (~200-500 lines) providing:
- `tinyswift_fatal_error()` — abort with message
- `tinyswift_assert_fail()` — assertion failure handler
- `tinyswift_alloc()` / `tinyswift_dealloc()` — basic allocation (for closures
  if heap-allocated, otherwise omitted)
- `tinyswift_memcpy()` / `tinyswift_memset()` — memory operations
- Platform-specific entry point stubs

---

## 6. test/ Classifications

### 6.1 Summary Table

| Directory/Pattern                | Classification | Notes                              |
|----------------------------------|----------------|------------------------------------|
| test/ClangImporter/              | DELETE         | ObjC import tests                  |
| test/IDE/                        | DELETE         | IDE feature tests                  |
| test/Interpreter/                | DELETE         | Interpreter/REPL tests             |
| test/Migrator/                   | DELETE         | Migration tests                    |
| test/Macros/                     | DELETE         | Macro tests                        |
| test/Concurrency/                | DELETE         | Async/await tests                  |
| test/Distributed/                | DELETE         | Distributed actor tests            |
| test/Reflection/                 | DELETE         | Mirror/reflection tests            |
| test/RemoteMirror/               | DELETE         | Remote mirror tests                |
| test/Runtime/                    | DELETE         | Runtime behavior tests             |
| test/Serialization/objc*         | DELETE         | ObjC serialization tests           |
| test/SILOptimizer/ARC/           | DELETE         | ARC optimization tests             |
| test/SILOptimizer/arc_*          | DELETE         | ARC-prefixed tests                 |
| test/IRGen/class*.swift          | DELETE         | Class IR generation tests          |
| test/IRGen/objc*.swift           | DELETE         | ObjC IR generation tests           |
| test/IRGen/actor*.swift          | DELETE         | Actor IR generation tests          |
| test/Sema/class*.swift           | DELETE         | Class semantic tests               |
| test/Sema/objc*.swift            | DELETE         | ObjC semantic tests                |
| test/Parse/class*.swift          | DELETE         | Class parsing tests                |
| test/Sema/ownership*.swift       | KEEP           | Ownership semantic tests           |
| test/SILOptimizer/moveonly*.swift | KEEP          | Move-only type tests               |
| test/SILOptimizer/noncopyable*   | KEEP           | Non-copyable type tests            |
| test/SIL/ownership*              | KEEP           | SIL ownership model tests          |
| test/embedded/                   | KEEP+EXTEND    | Embedded Swift tests               |
| test/IRGen/struct*.swift         | KEEP           | Struct IR generation tests         |
| test/IRGen/enum*.swift           | KEEP           | Enum IR generation tests           |
| test/Sema/struct*.swift          | KEEP           | Struct semantic tests              |
| test/Sema/enum*.swift            | KEEP           | Enum semantic tests                |
| test/Sema/generics*.swift        | KEEP           | Generic type tests                 |
| test/Parse/struct*.swift         | KEEP           | Struct parsing tests               |
| test/Parse/enum*.swift           | KEEP           | Enum parsing tests                 |
| test/SILGen/struct*.swift        | KEEP           | Struct SIL generation tests        |
| test/SILGen/enum*.swift          | KEEP           | Enum SIL generation tests          |
| test/SILGen/functions*.swift     | KEEP           | Function SIL generation tests      |
| test/stdlib/                     | MODIFY         | Keep value-type stdlib tests       |
| test/Inputs/                     | MODIFY         | Keep relevant test inputs          |
| test/lit.cfg                     | MODIFY         | Update test configuration          |

### 6.2 New Test Directories to Create

| Directory                        | Purpose                                          |
|----------------------------------|--------------------------------------------------|
| test/TinySwift/                  | TinySwift-specific integration tests             |
| test/TinySwift/reject-class.swift | Verify class rejection diagnostics              |
| test/TinySwift/reject-actor.swift | Verify actor rejection diagnostics              |
| test/TinySwift/ownership/        | Ownership model tests                            |
| test/TinySwift/embedded/         | Embedded target compilation tests                |
| test/TinySwift/value-types/      | Struct/enum compilation tests                    |
| test/TinySwift/generics/         | Generic value type tests                         |
| test/TinySwift/protocols/        | Protocol conformance (static dispatch) tests     |

---

## 7. Top 10 Highest-Risk Modifications

### Risk 1: lib/Sema/ — Rejecting Classes While Keeping Protocols

**Risk Level:** CRITICAL
**Affected Files:** TypeCheckProtocol.cpp, TypeCheckDecl.cpp, ConstraintSystem.cpp,
CSSimplify.cpp, and ~20 more Sema files.

**Problem Description:**
ClassDecl is deeply intertwined with protocol conformance checking in Swift's
Sema. The protocol conformance engine assumes that:
1. Any NominalTypeDecl can conform to a protocol.
2. Class hierarchies can satisfy protocol requirements through inheritance.
3. `AnyObject` is a valid protocol constraint meaning "class type."
4. Inherited conformances propagate down class hierarchies.

Rejecting ClassDecl while keeping ProtocolDecl functional requires carefully
removing class-specific conformance paths without breaking the conformance
engine for structs and enums.

**Specific Code Paths at Risk:**
- `TypeCheckProtocol.cpp::checkConformance()` — has class-specific branches for
  inherited conformance that must be removed without breaking the overall flow.
- `ConstraintSystem.cpp` — class literal conversions are interleaved with
  struct literal conversions in the same switch statements.
- `CSSimplify.cpp::matchTypes()` — subtype checking includes class subtype
  relationships. Removing these may cause the constraint solver to fail on
  valid value-type programs if the removal is too aggressive.

**Mitigation Strategy:**
1. Do NOT remove ClassDecl from the AST. Keep it as a "poison" node that
   always produces a diagnostic but does not crash the compiler.
2. Add a TinySwift feature flag checked early in Sema that rejects class
   declarations before they enter the conformance engine.
3. Remove `AnyObject` constraint satisfaction but keep protocol composition
   constraints.
4. Run the full stdlib/test suite for struct/enum programs after each change
   to catch regressions.

**Estimated Effort:** 3-4 weeks of careful modification and testing.

---

### Risk 2: lib/SILGen/SILGenApply.cpp — Removing Virtual Dispatch

**Risk Level:** HIGH
**Affected Files:** SILGenApply.cpp (~3,000+ lines), SILGenFunction.cpp,
SILGenExpr.cpp.

**Problem Description:**
The `Callee` class in SILGenApply.cpp is a central abstraction for all function
call emission. It uses a `Kind` enum with 6+ variants:
- `IndirectValue` — closure calls
- `StandaloneFunction` — direct function calls
- `EnumElement` — enum case constructors
- `ClassMethod` — virtual method dispatch
- `SuperMethod` — super.method() dispatch
- `WitnessMethod` — protocol witness dispatch
- `DynamicMethod` — ObjC-style dynamic dispatch

Removing `ClassMethod`, `SuperMethod`, and `DynamicMethod` requires removing
switch cases, emission functions, and the SIL instructions they generate. The
risk is that intermediate code paths assume all 6+ variants exist, and removing
some causes non-exhaustive switch warnings or silent fallthrough bugs.

**Specific Risks:**
- `emitApply()` dispatches on callee kind. Missing cases may cause assertion
  failures in debug builds or undefined behavior in release builds.
- `SILGenApply.cpp::emitClassMethodRef()` is called from multiple sites —
  all callers must be audited.
- Protocol witness dispatch (`WitnessMethod`) may have subtle interactions
  with class method dispatch that are not obvious from reading one file.

**Mitigation Strategy:**
1. Do not delete the enum cases initially. Instead, add `llvm_unreachable()`
   in the TinySwift configuration for ClassMethod/SuperMethod/DynamicMethod.
2. Audit all switch statements in SILGenApply.cpp (there are ~15-20).
3. Run existing struct/enum SILGen tests after each modification.

**Estimated Effort:** 1-2 weeks.

---

### Risk 3: lib/IRGen/GenMeta.cpp — Stripping Metadata Emission

**Risk Level:** HIGH
**Affected Files:** GenMeta.cpp (~5,000+ lines), IRGenModule.cpp, GenType.cpp,
GenReflection.cpp, Linking.cpp.

**Problem Description:**
Type metadata is referenced throughout IRGen. Every type — struct, enum, class,
protocol — has metadata that the runtime uses for dynamic dispatch, generic
specialization, and type identity. In standard Swift, metadata is emitted for
ALL nominal types.

Removing class metadata emission is straightforward in isolation (delete
`ClassContextDescriptorBuilder`). The risk is that:
1. Other IRGen code references class metadata symbols during linking.
2. Generic specialization code assumes metadata is always available.
3. Protocol witness tables reference metadata accessors.

**Specific Code Paths at Risk:**
- `IRGenModule::getAddrOfTypeMetadata()` is called from ~50+ locations.
  If it returns null for a class type that was somehow referenced (e.g.,
  through an `Any` existential), the compiler crashes.
- `GenType.cpp::convertClassType()` would assert if called.
- `Linking.cpp` emits linker-level symbols for metadata. Missing symbols
  cause linker errors that are hard to diagnose.

**Mitigation Strategy:**
1. Leverage existing Embedded Swift metadata stripping as a starting point.
   Embedded Swift already reduces metadata; TinySwift goes further.
2. Add assertions that class metadata is never requested in TinySwift mode.
3. Audit all `getAddrOfTypeMetadata()` callers.
4. Run end-to-end compilation tests (source -> object file) early and often.

**Estimated Effort:** 2-3 weeks.

---

### Risk 4: lib/IRGen/IRGenModule.cpp — Removing Runtime Function Declarations

**Risk Level:** HIGH
**Affected Files:** IRGenModule.cpp, RuntimeFunctions.def (in include/swift/IRGen/),
IRGenSIL.cpp.

**Problem Description:**
`RuntimeFunctions.def` is a macro-based registry of all Swift runtime functions
that IRGen may call. Each entry defines a function name, signature, and
attributes. These entries are expanded in multiple locations:
- `IRGenModule.cpp` — declares LLVM function types
- `IRGenSIL.cpp` — emits calls during SIL lowering
- `Linking.cpp` — defines linker symbols

Removing ARC/class runtime functions from this list risks:
1. Macro expansion mismatches if some expansion sites are updated and others
   are not.
2. Linker errors if other code still references removed functions.
3. Crashes if conditional code paths still try to look up removed functions.

**Specific Risks:**
- `RuntimeFunctions.def` uses macros like `FUNCTION(Id, Name, CC, Attrs, Ret, Args)`.
  Each entry must be consistently removed from ALL expansion sites.
- Some runtime functions are used for value types too (e.g.,
  `swift_allocBox` for closure contexts). These must NOT be removed even
  though they sound "heap-related."

**Mitigation Strategy:**
1. Do NOT edit `RuntimeFunctions.def` initially. Instead, ensure removed SIL
   instructions never reach IRGen, so the functions are never called.
2. In a second pass, audit which runtime functions are actually referenced
   and remove only those confirmed unused.
3. Use `#ifdef TINYSWIFT` guards rather than deletion for safety.

**Estimated Effort:** 1-2 weeks.

---

### Risk 5: lib/SILOptimizer/ — Deleting ARC Passes Without Breaking Pipeline

**Risk Level:** MEDIUM-HIGH
**Affected Files:** PassPipeline.cpp, PassManager.cpp, Passes.def, and all ARC
pass files.

**Problem Description:**
SIL optimization passes run in a specific order defined by `PassPipeline.cpp`.
ARC passes (retain/release optimization, ARC sequence optimization) are
interleaved with other passes. The pass pipeline has ordering dependencies:
- Some passes assume ARC instructions have been canonicalized.
- Some passes produce code that ARC passes are expected to clean up.
- Removing ARC passes may leave ARC instructions in the SIL that downstream
  passes do not expect.

**Specific Risks:**
- `PassPipeline.cpp` defines ~5 pipeline configurations (diagnostic, performance,
  etc.). Each must be audited.
- `Passes.def` registers passes by name. Removing entries may cause
  "unknown pass" errors if referenced elsewhere.
- The mandatory pass pipeline includes `MandatoryARCOpts` — removing it
  may leave retain/release pairs that cause later passes to assert.

**Mitigation Strategy:**
1. First, ensure SILGen never emits ARC instructions (retain/release) in
   TinySwift mode. This makes ARC passes no-ops.
2. Then remove ARC passes from the pipeline (they have nothing to do).
3. Run the full SIL test suite to verify no assertion failures.
4. Remove passes from `Passes.def` last, after confirming they are unused.

**Estimated Effort:** 1-2 weeks.

---

### Risk 6: lib/AST/Decl.h — ClassDecl in AST

**Risk Level:** HIGH
**Affected Files:** Decl.h (include/swift/AST/), and 100+ files that reference
ClassDecl.

**Problem Description:**
`ClassDecl` is referenced in over 100 files across the compiler. It appears in:
- `isa<ClassDecl>()` checks — used to determine if a decl is a class
- `dyn_cast<ClassDecl>()` — used to access class-specific methods
- `NominalTypeDecl` iteration — ClassDecl is a subclass of NominalTypeDecl
- Exhaustive switch statements over `DeclKind` — ClassDecl is a case

Removing ClassDecl from the AST would require modifying 100+ files, many of
which have exhaustive switches that would fail to compile. This is impractical
for the initial TinySwift fork.

**Mitigation Strategy:**
1. KEEP ClassDecl in the AST hierarchy.
2. Make all `ClassDecl` creation paths emit a diagnostic and mark the decl
   as invalid.
3. Ensure `isa<ClassDecl>()` returns true for poison class decls (they exist
   in the AST but are semantically rejected).
4. All class-specific code paths become dead code that can be progressively
   removed in later cleanup passes.

**Estimated Effort:** 1 week for initial poisoning, ongoing cleanup thereafter.

---

### Risk 7: stdlib Rewrite — Core Type Assumptions

**Risk Level:** CRITICAL
**Affected Files:** All of stdlib/public/core/, the entire runtime, and all
compiler code that references stdlib types.

**Problem Description:**
The Swift standard library deeply assumes:
1. ARC exists for all class instances.
2. `String` is available as a fundamental type.
3. `Array`, `Dictionary`, `Set` are available.
4. `Error` protocol exists and is class-existential-based.
5. `Any` and `AnyObject` exist as universal supertypes.
6. The runtime provides type metadata, dynamic casting, and reflection.

TinySwift removes ALL of these assumptions. The stdlib must be rewritten to
contain only value types with no ARC.

**Specific Risks:**
- The compiler hard-codes references to stdlib types (e.g., `Array`, `String`,
  `Optional`). Removing types the compiler references causes crashes.
- `ASTContext` has cached references to stdlib decls (`.ArrayDecl`, `.StringDecl`).
  These must return null or be removed.
- Diagnostic messages reference stdlib types by name.

**Mitigation Strategy:**
1. Start with a minimal stdlib that provides ONLY what the compiler requires:
   `Int`, `Bool`, `Optional`, `UnsafePointer`, `Never`.
2. Build up from there, adding types one at a time with full test coverage.
3. Audit all `ASTContext::get*Decl()` methods for hard-coded stdlib references.
4. Use `#ifdef TINYSWIFT` guards in the compiler for optional stdlib types.

**Estimated Effort:** 4-6 weeks for minimal stdlib, ongoing expansion.

---

### Risk 8: lib/Serialization/ — Module Format Changes

**Risk Level:** MEDIUM-HIGH
**Affected Files:** Serialization.cpp, Deserialization.cpp, ModuleFormat.h,
SerializeSIL.cpp, DeserializeSIL.cpp.

**Problem Description:**
TinySwift modules must not be loadable by standard Swift compilers, and vice
versa. Changing the module format requires:
1. New magic number or version for TinySwift serialized modules.
2. Removing class/ObjC record kinds from the format.
3. Adding ownership annotation records.
4. Ensuring forward/backward compatibility within TinySwift versions.

**Specific Risks:**
- Module format is a complex binary format with dozens of record types.
- Incorrect deserialization causes crashes, not graceful errors.
- Cross-module references to stdlib types must resolve correctly.

**Mitigation Strategy:**
1. Change the module magic number first (immediate incompatibility with Swift).
2. Keep all record types initially but mark class-related ones as "rejected
   on load."
3. Add new record types for ownership annotations.
4. Remove deprecated record types in a later cleanup pass.

**Estimated Effort:** 2-3 weeks.

---

### Risk 9: lib/SILGen/ — Ownership Semantics for All Types

**Risk Level:** HIGH
**Affected Files:** Nearly every file in SILGen/.

**Problem Description:**
TinySwift makes all non-trivial types `~Copyable` by default. In standard Swift,
only types explicitly marked `~Copyable` get move-only semantics. Making this
the default means:
1. Every struct containing a pointer or non-trivial member is move-only.
2. Every assignment is a move unless explicitly copied.
3. Every function parameter must specify `consuming`, `borrowing`, or `inout`.
4. SILGen must emit move/destroy instead of copy/release for all types.

This touches EVERY SILGen emission path because the default behavior changes
from "copy freely" to "move and destroy."

**Specific Risks:**
- Existing SILGen code assumes `copy_value` is always valid. With ~Copyable
  defaults, `copy_value` on a non-trivial type is an error.
- Implicit copies in argument passing, return values, and pattern matching
  must all be audited.
- The MoveOnlyChecker in SILOptimizer/Mandatory/ must become the default
  checker for all types, not just `~Copyable`-annotated ones.

**Mitigation Strategy:**
1. Initially, keep the standard Swift default (copyable by default).
2. Add a `-tinyswift-noncopyable-default` flag.
3. Implement the ownership model incrementally:
   a. First: make the compiler accept ~Copyable annotations.
   b. Second: make ~Copyable the default for types with deinit.
   c. Third: make ~Copyable the default for all non-trivial types.
4. Each step gets full test coverage before moving to the next.

**Estimated Effort:** 4-6 weeks.

---

### Risk 10: lib/Frontend/ — New Compilation Modes

**Risk Level:** MEDIUM
**Affected Files:** CompilerInvocation.cpp, Frontend.cpp, FrontendOptions.cpp,
ArgsToFrontendOptionsConverter.cpp, Driver.cpp.

**Problem Description:**
Adding a `-tinyswift` flag must integrate with the existing driver architecture
without breaking standard Swift compilation (important during the transition
period where both modes coexist in the fork).

**Specific Risks:**
- The Swift driver has complex flag interactions (optimization level, target
  triple, language version, feature flags). A new `-tinyswift` flag must set
  correct defaults for all of these.
- The driver invokes the frontend with computed flags. The TinySwift driver must
  compute a different set of flags.
- Cross-compilation toolchain selection must work for embedded targets.

**Mitigation Strategy:**
1. Implement `-tinyswift` as a language mode (like `-swift-version 5`).
2. When `-tinyswift` is active, automatically:
   - Set target to embedded (or validate that target is embedded).
   - Disable ObjC interop.
   - Disable ARC.
   - Enable ~Copyable defaults.
   - Disable runtime metadata emission.
3. Test with all four target triples (ARM64, RISC-V, x86_64, WebAssembly).

**Estimated Effort:** 1-2 weeks.

---

## 8. Estimated Lines of Code Impact

### 8.1 Deletion Summary

| Component                    | Estimated Lines Deleted | Files Deleted |
|------------------------------|------------------------|---------------|
| lib/ DELETE directories      | ~180,000               | ~300          |
| lib/ MODIFY deletions        | ~70,000                | 0 (modified)  |
| include/ DELETE directories  | ~15,000                | ~40           |
| stdlib/ DELETE directories   | ~120,000               | ~150          |
| stdlib/core/ DELETE files    | ~30,000                | ~50           |
| test/ DELETE                 | ~50,000                | ~500          |
| **Total Deleted**            | **~465,000**           | **~1,040**    |

### 8.2 Modification Summary

| Component                    | Estimated Lines Changed | Files Modified |
|------------------------------|------------------------|----------------|
| lib/AST/                     | ~5,000-8,000           | ~30            |
| lib/Sema/                    | ~15,000-20,000         | ~50            |
| lib/SILGen/                  | ~8,000-12,000          | ~30            |
| lib/SILOptimizer/            | ~10,000-15,000         | ~40            |
| lib/IRGen/                   | ~15,000-20,000         | ~40            |
| lib/Frontend/                | ~3,000-5,000           | ~15            |
| lib/Parse/                   | ~2,000-3,000           | ~10            |
| lib/Serialization/           | ~4,000-6,000           | ~15            |
| lib/Driver/                  | ~3,000-5,000           | ~15            |
| include/swift/                | ~5,000-8,000           | ~30            |
| stdlib/public/core/          | ~5,000-8,000           | ~20            |
| test/                        | ~2,000-3,000 (new)     | ~30 (new)      |
| **Total Modified**           | **~77,000-113,000**    | **~325**       |

### 8.3 Net Impact

| Metric                       | Value                   |
|------------------------------|------------------------|
| Original codebase (estimate) | ~2,000,000 lines       |
| Lines deleted                | ~465,000               |
| Lines modified (net removal) | ~80,000                |
| Lines added (new code)       | ~5,000-10,000          |
| **Final codebase**           | **~1,450,000-1,460,000** |
| **Reduction**                | **~27%**               |

---

## 9. Recommended Deletion Order

The deletion order is designed to maintain a compilable-at-every-step process.
Dependencies flow downward: deleting something at step N should not break
anything at step N-1.

### Phase 1: Independent Deletions (No Dependencies)

These directories have no inbound dependencies from code we are keeping.
They can be deleted in any order, even in parallel.

| Step | Directory                    | Dependency Impact      |
|------|------------------------------|------------------------|
| 1.1  | lib/APIDigester/             | None (standalone tool) |
| 1.2  | lib/IDE/                     | None (standalone lib)  |
| 1.3  | lib/IDETool/                 | Depends on IDE only    |
| 1.4  | lib/Index/                   | None                   |
| 1.5  | lib/Migrator/                | None                   |
| 1.6  | lib/Refactoring/             | Depends on IDE only    |
| 1.7  | lib/RemoteAST/               | None                   |
| 1.8  | lib/StaticMirror/            | None                   |
| 1.9  | lib/SwiftRemoteInspection/   | None                   |
| 1.10 | lib/SwiftRemoteMirror/       | Depends on 1.9 only    |
| 1.11 | lib/SymbolGraphGen/          | None                   |
| 1.12 | lib/Tooling/                 | None                   |
| 1.13 | lib/Markup/                  | None                   |
| 1.14 | lib/Localization/            | None                   |
| 1.15 | lib/ConstExtract/            | None                   |

**Validation checkpoint:** Build the compiler. All remaining code should compile.

### Phase 2: Guarded Deletions (Minor Dependencies)

These directories have limited inbound dependencies that must be stubbed out.

| Step | Directory                    | Dependencies to Sever                |
|------|------------------------------|--------------------------------------|
| 2.1  | lib/Immediate/               | FrontendTool.cpp dispatch            |
| 2.2  | lib/Macros/                  | Sema TypeCheckMacros, ASTGen         |
| 2.3  | lib/PrintAsClang/            | FrontendTool output mode             |
| 2.4  | lib/CompilerSwiftSyntax/     | ASTGen (if ASTGen is kept)           |
| 2.5  | lib/SwiftSyntax/             | CompilerSwiftSyntax (deleted in 2.4) |

**Validation checkpoint:** Build the compiler. Fix any stub-related build errors.

### Phase 3: ClangImporter Deletion (Major Dependencies)

This is the first high-impact deletion.

| Step | Action                                                       |
|------|--------------------------------------------------------------|
| 3.1  | Stub ClangImporter API in include/swift/ClangImporter/       |
| 3.2  | Remove ClangImporter creation in Frontend.cpp                |
| 3.3  | Remove ClangImporter lookups in Sema                         |
| 3.4  | Delete lib/ClangImporter/                                    |
| 3.5  | Delete include/swift/ClangImporter/                          |

**Validation checkpoint:** Build and run struct/enum compilation tests.

### Phase 4: SILOptimizer ARC Pass Deletion

| Step | Action                                                       |
|------|--------------------------------------------------------------|
| 4.1  | Remove ARC passes from PassPipeline.cpp                      |
| 4.2  | Delete lib/SILOptimizer/ARC/ directory                       |
| 4.3  | Delete ARCAnalysis.cpp, RCIdentityAnalysis.cpp               |
| 4.4  | Delete ClassHierarchyAnalysis.cpp                             |
| 4.5  | Remove MandatoryARCOpts from mandatory pipeline              |
| 4.6  | Update Passes.def                                            |

**Validation checkpoint:** Build and run SIL optimization tests.

### Phase 5: IRGen Class/ObjC Deletion

| Step | Action                                                       |
|------|--------------------------------------------------------------|
| 5.1  | Delete GenClass.cpp                                          |
| 5.2  | Delete GenObjC.cpp                                           |
| 5.3  | Delete GenDistributed.cpp                                    |
| 5.4  | Strip ClassContextDescriptorBuilder from GenMeta.cpp         |
| 5.5  | Remove ObjC types from IRGenModule.cpp                       |
| 5.6  | Remove ARC runtime functions from IRGenModule.cpp            |
| 5.7  | Strip class lowering from GenType.cpp                        |
| 5.8  | Gut GenReflection.cpp                                        |

**Validation checkpoint:** End-to-end compilation of struct/enum program to .o file.

### Phase 6: Sema/SILGen Class Rejection

| Step | Action                                                       |
|------|--------------------------------------------------------------|
| 6.1  | Add class/actor rejection diagnostics to Sema                |
| 6.2  | Remove class method dispatch from SILGenApply.cpp            |
| 6.3  | Remove class constructor emission from SILGenConstructor.cpp |
| 6.4  | Remove class destructor emission from SILGenDestructor.cpp   |
| 6.5  | Delete SILGenBridging.cpp                                    |
| 6.6  | Delete SILGenForeignError.cpp                                |

**Validation checkpoint:** Compile struct/enum programs end-to-end. Verify class
declarations produce clear error messages.

### Phase 7: stdlib Replacement

| Step | Action                                                       |
|------|--------------------------------------------------------------|
| 7.1  | Create minimal stdlib with Int, Bool, Optional, Never        |
| 7.2  | Add UnsafePointer, UnsafeMutablePointer, MemoryLayout        |
| 7.3  | Add basic protocols (Equatable, Comparable, Hashable)        |
| 7.4  | Delete stdlib/public/runtime/                                |
| 7.5  | Create minimal Runtime.c                                     |
| 7.6  | Delete all non-core stdlib directories                       |

**Validation checkpoint:** Compile and link a TinySwift program that uses Int,
Bool, Optional, and a custom struct.

### Phase 8: Test Suite Cleanup

| Step | Action                                                       |
|------|--------------------------------------------------------------|
| 8.1  | Delete test directories for deleted features                 |
| 8.2  | Create test/TinySwift/ with new tests                        |
| 8.3  | Update test/lit.cfg for TinySwift mode                       |
| 8.4  | Run full remaining test suite                                |

**Validation checkpoint:** All retained and new tests pass.

---

## 10. Cross-References

### 10.1 Related TinySwift Research Documents

| Document | Title | Relationship |
|----------|-------|--------------|
| 01 | Architecture Overview | Defines the overall TinySwift architecture that motivates these classifications |
| 03 | Ownership Model Design | Details the Rust-style ownership system that replaces ARC (referenced in Risks 9) |
| 04 | Embedded Target Support | Details ARM64/RISC-V/x86_64/WebAssembly targets (referenced in Risk 10) |
| 05 | Minimal stdlib Design | Details the replacement stdlib (referenced in Risk 7, Section 5) |
| 06 | Build System Modifications | CMakeLists.txt changes needed for all deletions in this document |

### 10.2 Swift Compiler Source References

| Reference | Description |
|-----------|-------------|
| swift-6.1-RELEASE tag | Exact commit this analysis is based on |
| docs/SIL.rst | SIL instruction reference (defines instructions to keep/remove) |
| docs/ABI/TypeMetadata.rst | Type metadata format (defines metadata to strip) |
| lib/IRGen/RuntimeFunctions.def | Runtime function registry (defines functions to remove) |
| lib/SILOptimizer/PassManager/Passes.def | Pass registry (defines passes to remove) |
| include/swift/AST/DiagnosticsSema.def | Diagnostic definitions (add TinySwift diagnostics) |

### 10.3 External References

| Reference | Description |
|-----------|-------------|
| Embedded Swift Vision Document | Apple's embedded Swift proposal (TinySwift goes further) |
| SE-0390 Noncopyable Structs | Swift evolution proposal for ~Copyable (TinySwift makes default) |
| SE-0377 borrowing/consuming | Ownership parameter conventions (TinySwift makes mandatory) |
| Rust Ownership Model | Conceptual reference for TinySwift's ownership semantics |

---

## Appendix A: Quick Reference — All DELETE Directories

For scripting the initial deletion pass, here is the complete list of directories
to `rm -rf`:

```
# Phase 1 — Independent (safe to delete immediately)
lib/APIDigester/
lib/IDE/
lib/IDETool/
lib/Index/
lib/Migrator/
lib/Refactoring/
lib/RemoteAST/
lib/StaticMirror/
lib/SwiftRemoteInspection/
lib/SwiftRemoteMirror/
lib/SymbolGraphGen/
lib/Tooling/
lib/Markup/
lib/Localization/
lib/ConstExtract/

# Phase 2 — Requires stub-out first
lib/Immediate/
lib/Macros/
lib/PrintAsClang/
lib/CompilerSwiftSyntax/
lib/SwiftSyntax/

# Phase 3 — Major dependency surgery
lib/ClangImporter/

# Corresponding include/ directories
include/swift/ClangImporter/
include/swift/IDE/
include/swift/IDETool/
include/swift/Immediate/
include/swift/Index/
include/swift/Localization/
include/swift/Macros/
include/swift/Markup/
include/swift/Migrator/
include/swift/PrintAsClang/
include/swift/Refactoring/
include/swift/RemoteAST/
include/swift/RemoteInspection/
include/swift/RemoteMirror/
include/swift/StaticMirror/
include/swift/SymbolGraphGen/
include/swift/Tooling/

# stdlib/ directories
stdlib/public/runtime/
stdlib/public/Concurrency/
stdlib/public/Differentiation/
stdlib/public/Distributed/
stdlib/public/Observation/
stdlib/public/RegexBuilder/
stdlib/public/Backtracing/
stdlib/public/Cxx/
stdlib/public/SwiftOnoneSupport/
stdlib/toolchain/
stdlib/private/

# test/ directories
test/ClangImporter/
test/IDE/
test/Interpreter/
test/Migrator/
test/Macros/
test/Concurrency/
test/Distributed/
test/Reflection/
test/RemoteMirror/
test/Runtime/
```

## Appendix B: Quick Reference — Files to DELETE Within MODIFY Directories

These are individual files within directories we are keeping that should be
deleted entirely:

```
# lib/IRGen/
lib/IRGen/GenClass.cpp
lib/IRGen/GenObjC.cpp
lib/IRGen/GenDistributed.cpp
lib/IRGen/GenConcurrency.cpp
lib/IRGen/GenReflection.cpp          # or gut heavily

# lib/SILGen/
lib/SILGen/SILGenBridging.cpp
lib/SILGen/SILGenForeignError.cpp

# lib/SILOptimizer/ARC/ (entire subdirectory)
lib/SILOptimizer/ARC/

# lib/SILOptimizer/Analysis/
lib/SILOptimizer/Analysis/ClassHierarchyAnalysis.cpp
lib/SILOptimizer/Analysis/ARCAnalysis.cpp
lib/SILOptimizer/Analysis/RCIdentityAnalysis.cpp

# lib/SILOptimizer/Transforms/
lib/SILOptimizer/Transforms/SpeculativeDevirtualization.cpp
lib/SILOptimizer/Transforms/ObjCBridgingOptimization.cpp

# lib/SILOptimizer/Mandatory/
lib/SILOptimizer/Mandatory/MandatoryARCOpts.cpp

# lib/Sema/
lib/Sema/TypeCheckDeclObjC.cpp
lib/Sema/TypeCheckMacros.cpp
lib/Sema/TypeCheckDeclOverride.cpp     # or gut heavily
lib/Sema/TypeCheckConcurrency.cpp      # or gut heavily
```

## Appendix C: CMakeLists.txt Modifications Required

Each deleted `lib/` directory has a corresponding `add_subdirectory()` call in
`lib/CMakeLists.txt` that must be removed. Additionally:

```cmake
# lib/CMakeLists.txt — Lines to remove/comment:
# add_subdirectory(APIDigester)
# add_subdirectory(ClangImporter)
# add_subdirectory(CompilerSwiftSyntax)
# add_subdirectory(ConstExtract)
# add_subdirectory(IDE)
# add_subdirectory(IDETool)
# add_subdirectory(Immediate)
# add_subdirectory(Index)
# add_subdirectory(Localization)
# add_subdirectory(Macros)
# add_subdirectory(Markup)
# add_subdirectory(Migrator)
# add_subdirectory(PrintAsClang)
# add_subdirectory(Refactoring)
# add_subdirectory(RemoteAST)
# add_subdirectory(StaticMirror)
# add_subdirectory(SwiftRemoteInspection)
# add_subdirectory(SwiftRemoteMirror)
# add_subdirectory(SwiftSyntax)
# add_subdirectory(SymbolGraphGen)
# add_subdirectory(Tooling)
```

Individual `CMakeLists.txt` files within MODIFY directories (lib/IRGen/,
lib/SILGen/, lib/SILOptimizer/, lib/Sema/) must be updated to remove
references to deleted .cpp files listed in Appendix B.

Link dependencies in CMake (e.g., `target_link_libraries(... swiftClangImporter)`)
must be removed from all consuming targets. Affected targets include:
- `swiftFrontend`
- `swiftFrontendTool`
- `swiftDriver`
- `swiftSema`
- `swiftIDE`
- `swiftSILOptimizer`

---

*End of Document — TinySwift Research 02: Deletion & Modification Plan*
*Total document length: ~1,200 lines*
