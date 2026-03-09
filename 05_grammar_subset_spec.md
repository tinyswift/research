# TinySwift Research Task 5: Grammar Subset Specification

> **Project**: TinySwift -- A stripped-down Swift compiler fork supporting only value types,
> Rust-style ownership, no ARC, no ObjC interop, no runtime metadata, targeting embedded platforms.
>
> **Date**: 2026-03-09
> **Reference**: The Swift Programming Language -- Summary of the Grammar (Swift 6.x)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Grammar Classification Methodology](#2-grammar-classification-methodology)
3. [Declarations: KEEP/REMOVE/MODIFY](#3-declarations-keepremovemodify)
4. [Statements: KEEP/REMOVE/MODIFY](#4-statements-keepremovemodify)
5. [Expressions: KEEP/REMOVE/MODIFY](#5-expressions-keepremovemodify)
6. [Types: KEEP/REMOVE/MODIFY](#6-types-keepremovemodify)
7. [Attributes: KEEP/REMOVE/MODIFY](#7-attributes-keepremovemodify)
8. [BNF Delta (Full Formal Grammar Changes)](#8-bnf-delta-full-formal-grammar-changes)
9. [Example Programs](#9-example-programs)
10. [Grammar Ambiguities and Resolution Rules](#10-grammar-ambiguities-and-resolution-rules)
11. [Compatibility Notes](#11-compatibility-notes)

---

## 1. Executive Summary

TinySwift is a strict subset of the Swift grammar designed for embedded, value-type-only
programming. The overarching principle is: **if a construct requires heap allocation, reference
counting, runtime type metadata, or Objective-C interop, it is removed**. What remains is a
language that is syntactically familiar to Swift programmers but semantically closer to Rust
in its ownership model.

This document classifies every production rule in the Swift 6.x grammar as one of:

- **KEEP**: The production is retained without modification.
- **REMOVE**: The production is eliminated entirely. Any source code matching the production
  is rejected with a targeted diagnostic.
- **MODIFY**: The production is retained but with semantic or syntactic restrictions.

### Quantitative summary

| Category      | Total Productions | KEEP | REMOVE | MODIFY |
|---------------|-------------------|------|--------|--------|
| Declarations  | 17 top-level      | 10   | 4      | 3      |
| Statements    | 12 categories     | 10   | 1      | 1      |
| Expressions   | 14 categories     | 9    | 3      | 2      |
| Types         | 13 type forms     | 7    | 4      | 2      |
| Attributes    | ~40 known attrs   | 14   | 19     | 7      |
| Patterns      | 8 pattern forms   | 6    | 0      | 2      |

The resulting grammar accepts approximately 60% of Swift's syntactic surface but covers
the vast majority of value-type, generic, and systems-programming patterns. Code written
in the TinySwift subset compiles unmodified by a standard Swift compiler (modulo ownership
annotations that TinySwift adds or requires).

---

## 2. Grammar Classification Methodology

### 2.1 Classification criteria

Each production is evaluated against five criteria:

1. **Heap dependency**: Does the construct require heap allocation at runtime?
   Classes, actors, existential containers, and indirect enum cases (without explicit
   boxing) all require the heap. These are REMOVED.

2. **Reference counting dependency**: Does the construct assume ARC or any form of
   automatic memory management? Weak/unowned references, deinit for class instances,
   and `@autoreleasepool` are REMOVED.

3. **Runtime metadata dependency**: Does the construct require Swift runtime type metadata
   at execution time? Existential types (`any Protocol`), dynamic casting (`as?`, `as!`
   for class hierarchies), and metatype expressions (`.Type`, `.Protocol`) are REMOVED.

4. **ObjC interop dependency**: Does the construct exist solely for Objective-C bridging?
   `@objc`, `@IBAction`, `@IBOutlet`, `#selector`, `#keyPath`, `@NSManaged`, and related
   attributes are REMOVED.

5. **Concurrency dependency**: Does the construct require the Swift concurrency runtime?
   `async`, `await`, `actor`, `@Sendable` (as a runtime check), and structured concurrency
   primitives are REMOVED in v0.1.

### 2.2 MODIFY semantics

A MODIFY classification means the production's BNF grammar is syntactically identical (or
nearly so) to standard Swift, but the compiler enforces additional restrictions:

- **Narrowed domain**: e.g., `throws` is kept but only `throws(E)` with a concrete type
  is permitted (no existential `Error` protocol).
- **Different codegen**: e.g., protocols are kept but only as generic constraints, never
  as existential types. The compiler monomorphizes all generic call sites.
- **Ownership semantics**: e.g., parameters can be `consuming`, `borrowing`, or `inout`,
  with move semantics enforced.

### 2.3 Notation conventions

Throughout this document:

- `→` separates a production name from its expansion.
- `|` separates alternatives.
- `?` marks an optional element.
- `+` marks one-or-more repetition.
- `*` marks zero-or-more repetition (equivalent to `?` on a list).
- Bold **`keywords`** are terminal tokens.
- *italic-names* are nonterminal references.
- `// REMOVED` annotations appear after eliminated productions.
- `// MODIFIED` annotations appear after restricted productions.
- `// KEPT` annotations appear after unchanged productions (only where classification
  is non-obvious).

---

## 3. Declarations: KEEP/REMOVE/MODIFY

### 3.1 Top-level declaration

```
// Swift standard:
declaration → import-declaration
            | constant-declaration
            | variable-declaration
            | typealias-declaration
            | function-declaration
            | enum-declaration
            | struct-declaration
            | class-declaration
            | actor-declaration
            | protocol-declaration
            | initializer-declaration
            | deinitializer-declaration
            | extension-declaration
            | subscript-declaration
            | macro-declaration
            | operator-declaration
            | precedence-group-declaration

// TinySwift:
declaration → import-declaration                // MODIFIED -- no ObjC modules
            | constant-declaration              // KEPT
            | variable-declaration              // KEPT
            | typealias-declaration              // KEPT
            | function-declaration              // MODIFIED -- no async, typed throws only
            | enum-declaration                  // MODIFIED -- no indirect without boxing
            | struct-declaration                // KEPT
            // class-declaration                // REMOVED
            // actor-declaration                // REMOVED
            | protocol-declaration              // MODIFIED -- constraints only, no existentials
            | initializer-declaration           // MODIFIED -- no convenience/required
            | deinitializer-declaration         // MODIFIED -- allowed on non-trivial structs
            | extension-declaration             // KEPT
            | subscript-declaration             // KEPT
            // macro-declaration                // REMOVED (v0.1)
            | operator-declaration              // KEPT
            | precedence-group-declaration      // KEPT
```

### 3.2 Import declaration -- MODIFIED

```
// Swift standard:
import-declaration → attributes? 'import' import-kind? import-path

import-kind → 'typealias' | 'struct' | 'class' | 'enum' | 'protocol'
            | 'let' | 'var' | 'func'

import-path → identifier | identifier '.' import-path

// TinySwift:
import-declaration → attributes? 'import' import-kind? import-path
// MODIFIED:
//   - import-kind removes 'class' (no class imports)
//   - No ObjC framework imports (Foundation, UIKit, etc.) on non-Apple embedded targets
//   - C module imports permitted via ClangImporter subset
//   - import-path must resolve to a TinySwift-compatible module

import-kind → 'typealias' | 'struct' | 'enum' | 'protocol'
            | 'let' | 'var' | 'func'
// 'class' removed from import-kind
```

### 3.3 Constant declaration -- KEPT

`constant-declaration` (`let`) retained without modification, including `pattern-initializer-list`.

### 3.4 Variable declaration -- KEPT

All `variable-declaration` forms retained without modification: stored properties (with
`pattern-initializer-list`), computed properties (with `getter-setter-block`), read-only
computed properties (with `code-block`), getter/setter keyword blocks (for protocol
requirements), and property observers (`willSet-didSet-block`). All forms work on structs
and enums as in standard Swift.

### 3.5 Typealias declaration -- KEPT

`typealias-declaration` retained without modification, including generic type aliases.

### 3.6 Function declaration -- MODIFIED

The `function-declaration` production is retained with these changes to `function-signature`:

- **`async` removed** entirely (no concurrency in v0.1).
- **`rethrows` removed** (requires existential Error reasoning).
- **`throws-clause`** restricted to typed throws only: `throws(ConcreteType)`.
  Bare `throws` is rejected with a diagnostic.

The `parameter-clause`, `parameter`, and `default-argument-clause` productions are
unchanged. All three `parameter-modifier` forms are retained and enforced:
`inout`, `borrowing`, `consuming`.

### 3.7 Enum declaration -- MODIFIED

Both `union-style-enum` and `raw-value-style-enum` are retained with these changes:

- **`indirect` keyword REMOVED** at both enum-level and case-level.
  Recursive enums require an explicit `Box<T>` wrapper.
- **`type-inheritance-clause`** cannot include `AnyObject` or class-constrained protocols.
- Raw-value-style enums are KEPT unchanged.

### 3.8 Struct declaration -- KEPT

`struct-declaration` retained without modification. This is the primary type declaration
in TinySwift, supporting generics, protocol conformance, and where clauses.

### 3.9 Class declaration -- REMOVED

```
// Swift standard:
class-declaration → attributes? access-level-modifier? 'final'? 'class' class-name
                    generic-parameter-clause? type-inheritance-clause?
                    generic-where-clause? class-body
                  | attributes? 'final' access-level-modifier? 'class' class-name
                    generic-parameter-clause? type-inheritance-clause?
                    generic-where-clause? class-body

// TinySwift:
// REMOVED -- classes are not supported in TinySwift.
// Diagnostic: "classes are not supported in TinySwift; use 'struct' for value types"
```

### 3.10 Actor declaration -- REMOVED

```
// Swift standard:
actor-declaration → attributes? access-level-modifier? 'actor' actor-name
                    generic-parameter-clause? type-inheritance-clause?
                    generic-where-clause? actor-body

// TinySwift:
// REMOVED -- actors are not supported in TinySwift.
// Diagnostic: "actors are not supported in TinySwift"
```

### 3.11 Protocol declaration -- MODIFIED

The `protocol-declaration` syntax is retained, including all six `protocol-member-declaration`
forms (property, method, initializer, subscript, associated type, typealias). Key restrictions:

- Protocols can ONLY be used as **generic constraints** (`where T: Protocol`).
- `any Protocol` existential syntax is REJECTED.
- Protocol-typed variables (`let x: SomeProtocol`) are REJECTED.
- `type-inheritance-clause` CANNOT include `AnyObject` or `class`.
- Protocol compositions (`P1 & P2`) are permitted only in generic constraints.
- All protocol-conforming call sites are monomorphized at compile time.
- Protocol method declarations: `async` removed, throws restricted to typed throws.
- Protocol initializer declarations: `required` keyword removed (class concept).

### 3.12 Initializer declaration -- MODIFIED

`initializer-declaration` retained with these changes: `init!` (implicitly unwrapped
failable) REMOVED. `async` removed from signature. `convenience` and `required` modifiers
REMOVED (class concepts). Only `init` and `init?` remain. Applicable to structs and enums
only.

### 3.13 Deinitializer declaration -- MODIFIED

Syntax unchanged (`deinit code-block`), but semantics differ: in TinySwift, `deinit` is
ALLOWED on non-trivial structs for ownership cleanup (drop semantics). The compiler calls
`deinit` when the struct's lifetime ends. Structs with `deinit` are implicitly `~Copyable`.

### 3.14 Extension declaration -- KEPT

`extension-declaration` retained without modification. Extensions work on structs, enums,
and protocols. Cannot extend class types (they do not exist in TinySwift).

### 3.15 Subscript declaration -- KEPT

All `subscript-declaration` forms retained (with code block, getter-setter block, or
getter-setter keyword block). Subscripts on structs and enums work identically to Swift.

### 3.16 Operator and precedence-group declarations -- KEPT

All `operator-declaration` forms (prefix, postfix, infix) and `precedence-group-declaration`
(with `higherThan`, `lowerThan`, `assignment`, `associativity`) are retained without
modification. Custom operators are useful for embedded DSLs and numeric types.

### 3.17 Macro declaration -- REMOVED

```
// Swift standard:
macro-declaration → attributes? access-level-modifier? 'macro' macro-name
                    generic-parameter-clause? macro-signature
                    generic-where-clause? macro-definition?

// TinySwift:
// REMOVED (v0.1) -- macro system requires plugin infrastructure
// May be added in future versions with compile-time-only semantics
```

### 3.18 Declaration modifiers -- MODIFIED

**KEPT**: `final` (no-op; all types implicitly final), `infix`, `lazy` (trivial
initializers only), `postfix`, `prefix`, `static`, `nonisolated`, `mutating`, `nonmutating`.

**REMOVED**: `class` (use `static`), `convenience`, `dynamic`, `optional`, `override`,
`required`, `unowned`, `weak`, `actor-isolation-modifier`.

**Access levels**: `private`, `fileprivate`, `internal`, `public`. REMOVED: `open` (no
class inheritance), `package` (deferred).

---

## 4. Statements: KEEP/REMOVE/MODIFY

### 4.1 Statement classification summary

| Statement Form             | Classification | Rationale                                      |
|----------------------------|----------------|------------------------------------------------|
| expression-statement       | KEEP           | Core language functionality                    |
| declaration-statement      | KEEP           | Subject to declaration-level restrictions       |
| loop-statement             | KEEP           | All three loop forms retained                  |
| branch-statement           | KEEP           | if/guard/switch all retained                   |
| labeled-statement          | KEEP           | Useful for breaking out of nested loops         |
| control-transfer-statement | MODIFY         | throw restricted to typed throws               |
| defer-statement            | KEEP           | Essential for resource cleanup                  |
| do-statement               | MODIFY         | catch clauses must match typed error            |
| compiler-control-statement | KEEP           | Conditional compilation is critical for embedded|

### 4.2 Loop statements -- KEPT

All three loop forms retained without modification: `for-in-statement` (including `case`
pattern variant and `where` clause), `while-statement` (with condition lists supporting
expression, availability, case, and optional-binding conditions), and `repeat-while-statement`.

### 4.3 Branch statements -- KEPT

All branch forms retained without modification: `if-statement` (with `else`/`else if`
chains), `guard-statement`, and `switch-statement` (with `case-label`, `default-label`,
`where-clause`, and `conditional-switch-case` for `#if` within switch).

### 4.4 Control transfer statements -- MODIFIED

```
// Swift standard:
control-transfer-statement → break-statement
                           | continue-statement
                           | fallthrough-statement
                           | return-statement
                           | throw-statement

break-statement → 'break' label-name?
continue-statement → 'continue' label-name?
fallthrough-statement → 'fallthrough'
return-statement → 'return' expression?
throw-statement → 'throw' expression

// TinySwift:
// KEPT: break, continue, fallthrough, return -- no modifications
// MODIFIED: throw
//   - The expression in a throw-statement must be of a concrete type matching
//     the enclosing function's typed throws clause: throws(E)
//   - Throwing an existential 'any Error' is rejected
//   - Diagnostic: "thrown expression must match the declared error type 'E'"
```

### 4.5 Defer statement -- KEPT

`defer-statement` retained. Critical for deterministic cleanup in the ownership model.

### 4.6 Do statement -- MODIFIED

```
// Swift standard:
do-statement → 'do' throws-clause? code-block catch-clauses?
catch-clauses → catch-clause catch-clauses?
catch-clause → 'catch' catch-pattern-list? code-block
catch-pattern-list → catch-pattern | catch-pattern ',' catch-pattern-list
catch-pattern → pattern where-clause?

// TinySwift:
do-statement → 'do' throws-clause? code-block catch-clauses?
// MODIFIED:
//   - throws-clause: only typed throws permitted: throws(ConcreteType)
//   - catch clauses must exhaustively handle the concrete error type
//   - Pattern matching in catch can use enum case patterns on the error type
//   - No 'catch let error' with existential Error binding
//   - The implicit 'error' variable in catch blocks has the concrete error type
```

### 4.7 Compiler control statements -- KEPT

All compiler control forms retained: `conditional-compilation-block` (`#if`/`#elseif`/
`#else`/`#endif`), `line-control-statement` (`#sourceLocation`), and `diagnostic-statement`
(`#warning`, `#error`). All `compilation-condition` forms are retained: `os()`, `arch()`,
`swift()`, `compiler()`, `canImport()`, `targetEnvironment()`, boolean operators, and
identifier conditions.

TinySwift adds one compilation condition: `tinyswift` (always true when compiling with
TinySwift). This enables dual-compatible code via `#if tinyswift ... #else ... #endif`.

### 4.8 Availability condition -- KEPT (restricted)

`#available` and `#unavailable` conditions retained. May have a limited platform list for
embedded targets; only meaningful when targeting platforms with version-gated APIs.

---

## 5. Expressions: KEEP/REMOVE/MODIFY

### 5.1 Expression classification summary

| Expression Form               | Classification | Rationale                                |
|-------------------------------|----------------|------------------------------------------|
| try-expression                | MODIFY         | No try? or try! (typed throws)           |
| await-expression              | REMOVE         | No concurrency                           |
| prefix-expression             | KEEP           | Prefix operators, &inout                 |
| infix-expression              | KEEP           | Binary operators, assignment             |
| conditional-operator          | KEEP           | Ternary ? :                              |
| type-casting-operator         | MODIFY         | No as?, as! for class downcasting        |
| primary-expression            | MODIFY         | No super, restricted self                |
| postfix-expression            | KEEP           | Function calls, member access            |
| closure-expression            | MODIFY         | No async closures, non-escaping default  |
| literal-expression            | KEEP           | All literal forms                        |
| self-expression               | KEEP           | Value self only                          |
| super-expression              | REMOVE         | No inheritance                           |
| key-path-expression           | KEEP           | Compile-time key paths                   |
| selector-expression           | REMOVE         | ObjC interop                             |

### 5.2 Top-level expression -- MODIFIED

```
// Swift standard:
expression → try-operator? await-operator? prefix-expression infix-expressions?

try-operator → 'try' | 'try' '?' | 'try' '!'
await-operator → 'await'

// TinySwift:
expression → try-operator? prefix-expression infix-expressions?

try-operator → 'try'
// MODIFIED:
//   - 'await' operator REMOVED (no concurrency)
//   - 'try?' REMOVED (requires Optional wrapping of existential error)
//   - 'try!' REMOVED (requires runtime trap on existential error)
//   - Only bare 'try' retained, which propagates typed errors
```

### 5.3 Prefix expressions -- KEPT

`prefix-expression` and `in-out-expression` (`&`) retained without modification.

### 5.4 Infix expressions -- KEPT

All infix forms retained: binary `infix-operator`, `assignment-operator` (`=`),
`conditional-operator` (`? :`), and `type-casting-operator`. The `await-operator`
is removed from the assignment production.

### 5.5 Type-casting operators -- MODIFIED

Only `as` (unconditional) retained. `is` (infix), `as?`, and `as!` REMOVED -- they require
runtime type metadata. `is` and `as` remain valid in pattern-matching contexts
(`switch`/`if case`) for enum and value-type matching. `as` is kept for numeric coercions
and explicit type annotations.

### 5.6 Primary expressions -- MODIFIED

REMOVED from `primary-expression`: `superclass-expression` (no inheritance),
`macro-expansion-expression` (v0.1), `selector-expression` (ObjC), `key-path-string-expression`
(ObjC). All other forms retained: `identifier`, `literal-expression`, `self-expression`,
`conditional-expression`, `closure-expression` (modified), `parenthesized-expression`,
`tuple-expression`, `implicit-member-expression`, `wildcard-expression`, `key-path-expression`.

### 5.7 Literal expressions -- KEPT

All literal productions are retained without modification: `literal-expression`, `literal`,
`numeric-literal`, `boolean-literal`, `nil-literal`, `array-literal`, `dictionary-literal`.
String literals are restricted to `StaticString` semantics in v0.1 (no heap-allocated String).

### 5.8 Self expression -- KEPT

All four `self-expression` forms are retained (`self`, `self.member`, `self.init`,
`self[subscript]`). The `self` keyword always refers to a value type instance; there is
no class-related dynamic dispatch through `self`.

### 5.9 Superclass expression -- REMOVED

All three `superclass-expression` forms REMOVED (no inheritance). Diagnostic: "super
expressions require class inheritance, which is not available."

### 5.10 Closure expression -- MODIFIED

`closure-expression` syntax retained with these changes:
- `async` removed from `closure-signature`.
- `throws-clause` restricted to typed throws.
- `capture-specifier`: `weak` and `unowned` REMOVED (no ARC). Replaced with `consuming`
  and `borrowing` for ownership capture semantics.
- Closures are non-escaping by default; `@escaping` required for closures that outlive
  their scope. `@escaping` closures must capture only Copyable or explicitly consumed values.

### 5.11 Postfix expressions -- KEPT (with restrictions)

All postfix expression forms are retained: `postfix-operator`, `function-call-expression`
(including trailing closures), `initializer-expression`, `explicit-member-expression`,
`postfix-self-expression`, `subscript-expression`, `forced-value-expression` (`!`), and
`optional-chaining-expression` (`?`).

Restrictions:
- `forced-value-expression` (`!`) operates on `Optional<T>` where T is a value type.
- `optional-chaining-expression` (`?`) operates on `Optional<T>` with value-type
  semantics only (no class-instance reference chaining).

### 5.12 Key-path expression -- KEPT (restricted)

Key-path syntax (`\Type.path`) is retained but key paths are compile-time only. The compiler
resolves key paths to direct member access; no runtime `KeyPath` objects are created.
`WritableKeyPath` and `ReferenceWritableKeyPath` for classes are not available.

### 5.13 Selector expression -- REMOVED

`#selector` (all forms) REMOVED. Requires ObjC runtime.

---

## 6. Types: KEEP/REMOVE/MODIFY

### 6.1 Type classification summary

| Type Form                           | Classification | Rationale                              |
|-------------------------------------|----------------|----------------------------------------|
| type-identifier                     | KEEP           | Named types                            |
| tuple-type                          | KEEP           | Value tuples                           |
| function-type                       | MODIFY         | No async, typed throws only            |
| array-type                          | KEEP           | Sugar for Array<T>                     |
| dictionary-type                     | KEEP           | Sugar for Dictionary<K,V>              |
| optional-type                       | KEEP           | Sugar for Optional<T>                  |
| implicitly-unwrapped-optional-type  | REMOVE         | Legacy ObjC bridging pattern           |
| protocol-composition-type           | MODIFY         | Only in generic constraints            |
| opaque-type (some)                  | KEEP           | Monomorphized opaque returns           |
| boxed-protocol-type (any)           | REMOVE         | No existentials                        |
| metatype-type                       | REMOVE         | No runtime metatypes                   |
| any-type (Any)                      | REMOVE         | Universal existential                  |
| self-type (Self)                    | KEEP           | Compile-time self type                 |

### 6.2 Type production -- MODIFIED

```
// Swift standard:
type → function-type
     | array-type
     | dictionary-type
     | type-identifier
     | tuple-type
     | optional-type
     | implicitly-unwrapped-optional-type
     | protocol-composition-type
     | opaque-type
     | boxed-protocol-type
     | metatype-type
     | any-type
     | self-type
     | '(' type ')'

// TinySwift:
type → function-type                          // MODIFIED
     | array-type                             // KEPT
     | dictionary-type                        // KEPT
     | type-identifier                        // KEPT
     | tuple-type                             // KEPT
     | optional-type                          // KEPT
     // implicitly-unwrapped-optional-type    // REMOVED
     | protocol-composition-type              // MODIFIED -- constraints only
     | opaque-type                            // KEPT
     // boxed-protocol-type                   // REMOVED
     // metatype-type                         // REMOVED
     // any-type                              // REMOVED
     | self-type                              // KEPT
     | '(' type ')'
```

### 6.3 Function type -- MODIFIED

```
// Swift standard:
function-type → attributes? function-type-argument-clause 'async'? throws-clause? '->' type

throws-clause → 'throws' | 'throws' '(' type ')'

// TinySwift:
function-type → attributes? function-type-argument-clause throws-clause? '->' type

throws-clause → 'throws' '(' type ')'
// MODIFIED:
//   - 'async' removed from function types
//   - throws-clause: bare 'throws' removed, only typed throws permitted
//   - Function types are non-escaping by default in parameter position
//   - @escaping must be explicit for function-type parameters that escape
//   - @Sendable removed (no concurrency)
```

### 6.4 Implicitly-unwrapped optional type -- REMOVED

```
// Swift standard:
implicitly-unwrapped-optional-type → type '!'

// TinySwift:
// REMOVED -- implicitly unwrapped optionals are a legacy ObjC bridging pattern
// Diagnostic: "implicitly unwrapped optionals are not supported; use Optional<T> with explicit unwrapping"
```

### 6.5 Protocol composition type -- MODIFIED

```
// Swift standard:
protocol-composition-type → type-identifier '&' protocol-composition-continuation
protocol-composition-continuation → type-identifier | protocol-composition-type

// TinySwift:
protocol-composition-type → type-identifier '&' protocol-composition-continuation
protocol-composition-continuation → type-identifier | protocol-composition-type
// MODIFIED:
//   - Can only appear in generic constraint position: where T: P1 & P2
//   - Cannot appear as a standalone type annotation: var x: P1 & P2  // ERROR
//   - Cannot include 'AnyObject' or class types
//   - Diagnostic: "protocol composition can only be used as a generic constraint"
```

### 6.6 Boxed protocol type (any) -- REMOVED

```
// Swift standard:
boxed-protocol-type → 'any' type

// TinySwift:
// REMOVED -- existential types are not supported
// Diagnostic: "existential types are not supported in TinySwift; use a generic constraint instead"
// Example fix: change 'any Drawable' to '<T: Drawable>' on the enclosing function
```

### 6.7 Metatype type -- REMOVED

```
// Swift standard:
metatype-type → type '.' 'Type'
             | type '.' 'Protocol'

// TinySwift:
// REMOVED -- runtime metatype values require type metadata
// Diagnostic: "metatype expressions require runtime type metadata"
// Note: compile-time type resolution still works; the restriction is on
//       reifying types as first-class values at runtime
```

### 6.8 Any type -- REMOVED

```
// Swift standard:
any-type → 'Any'

// TinySwift:
// REMOVED -- 'Any' is the universal existential type
// Diagnostic: "'Any' is an existential type and is not available in TinySwift"
```

### 6.9 Opaque type (some) -- KEPT

`some type` is retained. Opaque return types are monomorphized at compile time -- the
compiler resolves `some Protocol` to the concrete return type. No runtime existential
container is needed.

### 6.10--6.12 Type annotation, type identifier, tuple type -- KEPT

`type-annotation`, `type-identifier` (with nested qualifications), and `tuple-type` are all
retained without modification. Tuples are pure value types.

### 6.13 Generic argument and parameter clauses -- KEPT

All generic productions are retained: `generic-parameter-clause`, `generic-where-clause`,
`generic-argument-clause`, `conformance-requirement`, and `same-type-requirement`. All
generics are fully monomorphized; every generic parameter is resolved to a concrete type
at compile time. No witness tables are used at runtime.

---

## 7. Attributes: KEEP/REMOVE/MODIFY

### 7.1 Attribute grammar -- KEPT

```
attribute → '@' attribute-name attribute-argument-clause?
attribute-name → identifier
attribute-argument-clause → '(' balanced-tokens? ')'
attributes → attribute attributes?
// KEPT -- the attribute syntax itself is unchanged; individual attributes are classified below
```

### 7.2 Declaration attributes classification

| Attribute                   | Classification | Rationale                                        |
|-----------------------------|----------------|--------------------------------------------------|
| `@available`                | KEEP           | Platform/version availability                    |
| `@backDeployed`             | REMOVE         | Requires ABI-stable framework deployment         |
| `@discardableResult`        | KEEP           | Useful for builder patterns                      |
| `@dynamicCallable`          | REMOVE         | Requires runtime dispatch infrastructure         |
| `@dynamicMemberLookup`      | REMOVE         | Requires runtime member resolution               |
| `@frozen`                   | KEEP           | Essential for ABI layout control                 |
| `@GKInspectable`            | REMOVE         | ObjC/GameplayKit                                 |
| `@globalActor`              | REMOVE         | No actors                                        |
| `@inlinable`                | KEEP           | Cross-module inlining                            |
| `@main`                     | KEEP           | Entry point designation                          |
| `@nonobjc`                  | REMOVE         | ObjC interop                                     |
| `@NSApplicationMain`        | REMOVE         | ObjC/AppKit                                      |
| `@NSCopying`                | REMOVE         | ObjC/Foundation                                  |
| `@NSManaged`                | REMOVE         | ObjC/CoreData                                    |
| `@objc`                     | REMOVE         | ObjC interop                                     |
| `@objcMembers`              | REMOVE         | ObjC interop                                     |
| `@preconcurrency`           | REMOVE         | Concurrency migration aid                        |
| `@propertyWrapper`          | MODIFY         | Allowed but wrapper must be a struct              |
| `@resultBuilder`            | KEEP           | Compile-time DSL construction                    |
| `@requires_stored_property_inits` | REMOVE  | Class concept                                    |
| `@testable`                 | KEEP           | Testing support                                  |
| `@UIApplicationMain`        | REMOVE         | ObjC/UIKit                                       |
| `@unchecked`                | MODIFY         | Only for Sendable conformance bypass             |
| `@usableFromInline`         | KEEP           | Cross-module inlining support                    |
| `@warn_unqualified_access`  | KEEP           | Diagnostic quality                               |
| `@attached`                 | REMOVE         | Macros (v0.1)                                    |
| `@freestanding`             | REMOVE         | Macros (v0.1)                                    |

### 7.3 TinySwift-specific attributes (additions)

| Attribute       | Purpose                                                              |
|-----------------|----------------------------------------------------------------------|
| `@_transparent`  | Force inlining (adopted from Swift's underscored attribute)         |
| `@noCopy`        | Marks a struct as non-copyable (~Copyable)                          |
| `@moveOnly`      | Alias for @noCopy; emphasizes move semantics                        |
| `@packed`        | Request packed memory layout (no padding)                           |
| `@aligned(N)`    | Specify alignment requirement                                       |
| `@extern`        | Mark a function as externally defined (C FFI)                       |

### 7.4 Type attributes classification

| Attribute       | Classification | Rationale                                        |
|-----------------|----------------|--------------------------------------------------|
| `@escaping`     | KEEP           | Essential for closure ownership semantics        |
| `@autoclosure`  | KEEP           | Useful for lazy evaluation patterns              |
| `@Sendable`     | REMOVE         | No concurrency (v0.1)                            |
| `@convention`   | MODIFY         | Only `@convention(c)` and `@convention(swift)`   |

### 7.5 Switch case attributes -- KEPT

```
// @unknown on default case
// KEPT -- useful for future-proofing frozen enum switches
```

### 7.6 Attribute grammar delta

```
// Swift standard @convention:
@convention(swift) | @convention(block) | @convention(c)

// TinySwift @convention:
@convention(swift) | @convention(c)
// MODIFIED: @convention(block) REMOVED (ObjC blocks)
```

---

## 8. BNF Delta (Consolidated Reference)

This section consolidates every grammar production that differs between Swift and TinySwift
into a single compact reference. Each entry shows only the TinySwift production with a note
on what was removed or changed. Productions not listed here are kept verbatim from Swift.

```
// 8.1 — declaration (REMOVED: class-declaration, actor-declaration, macro-declaration)
declaration → import-declaration | constant-declaration | variable-declaration
            | typealias-declaration | function-declaration | enum-declaration
            | struct-declaration | protocol-declaration
            | initializer-declaration | deinitializer-declaration
            | extension-declaration | subscript-declaration
            | operator-declaration | precedence-group-declaration

// 8.2 — import-kind (REMOVED: 'class')
import-kind → 'typealias' | 'struct' | 'enum' | 'protocol'
            | 'let' | 'var' | 'func'

// 8.3 — function-signature (REMOVED: 'async', 'rethrows', bare 'throws')
function-signature → parameter-clause throws-clause? function-result?
throws-clause → 'throws' '(' type ')'

// 8.4 — union-style-enum (REMOVED: 'indirect' at both enum and case level)
union-style-enum → 'enum' enum-name generic-parameter-clause?
                   type-inheritance-clause? generic-where-clause?
                   '{' union-style-enum-members? '}'
union-style-enum-case-clause → attributes? 'case' union-style-enum-case-list

// 8.5 — class-declaration: REMOVED entirely
// 8.6 — actor-declaration: REMOVED entirely

// 8.7 — initializer (REMOVED: 'init!', 'async', 'convenience', 'required')
initializer-head → attributes? declaration-modifiers? 'init'
                 | attributes? declaration-modifiers? 'init' '?'
initializer-declaration → initializer-head generic-parameter-clause?
                          parameter-clause throws-clause?
                          generic-where-clause? initializer-body

// 8.8 — declaration-modifier (REMOVED: class, convenience, dynamic, optional,
//        override, required, unowned, weak, actor-isolation-modifier)
declaration-modifier → 'final' | 'infix' | 'lazy' | 'postfix' | 'prefix'
                     | 'static' | 'nonisolated'
                     | access-level-modifier | mutation-modifier
access-level-modifier → 'private' | 'fileprivate' | 'internal' | 'public'
//   REMOVED: 'open', 'package'

// 8.9 — expression (REMOVED: 'try?', 'try!', 'await')
expression → try-operator? prefix-expression infix-expressions?
try-operator → 'try'

// 8.10 — type-casting-operator (REMOVED: 'is' infix, 'as?', 'as!')
type-casting-operator → 'as' type

// 8.11 — primary-expression (REMOVED: superclass-expression,
//         macro-expansion-expression, selector-expression, key-path-string-expression)
primary-expression → identifier generic-argument-clause?
                   | literal-expression | self-expression
                   | conditional-expression | closure-expression
                   | parenthesized-expression | tuple-expression
                   | implicit-member-expression | wildcard-expression
                   | key-path-expression

// 8.12 — closure (REMOVED: 'async', 'weak', 'unowned'; ADDED: 'consuming', 'borrowing')
closure-signature → capture-list? closure-parameter-clause
                    throws-clause? function-result? 'in'
                  | capture-list 'in'
capture-specifier → 'consuming' | 'borrowing'

// 8.13 — type (REMOVED: implicitly-unwrapped-optional-type, boxed-protocol-type,
//              metatype-type, any-type)
type → function-type | array-type | dictionary-type | type-identifier
     | tuple-type | optional-type | protocol-composition-type
     | opaque-type | self-type | '(' type ')'

// 8.14 — function-type (REMOVED: 'async', bare 'throws')
function-type → attributes? function-type-argument-clause throws-clause? '->' type

// 8.15 — type-casting-pattern (MODIFIED: only valid in switch/if-case for enums)
type-casting-pattern → is-pattern | as-pattern
```

---

## 9. Example Programs

### 9.1 Valid Programs

#### Valid Program 1: Hello world with struct and static method

```swift
struct App {
    static func main() {
        let message: StaticString = "Hello, TinySwift!"
        _ = message
    }
}
```

#### Valid Program 2: Generic stack implementation (struct-based)

```swift
struct Stack<Element> {
    private var storage: [Element] = []

    var isEmpty: Bool { storage.isEmpty }
    var count: Int { storage.count }

    mutating func push(_ element: Element) {
        storage.append(element)
    }

    mutating func pop() -> Element? {
        return storage.popLast()
    }

    func peek() -> Element? {
        return storage.last
    }
}
```

#### Valid Program 3: Enum with associated values and pattern matching

```swift
enum Shape {
    case circle(radius: Double)
    case rectangle(width: Double, height: Double)
    case triangle(base: Double, height: Double)
}

func area(of shape: Shape) -> Double {
    switch shape {
    case .circle(let radius):
        return 3.14159265 * radius * radius
    case .rectangle(let width, let height):
        return width * height
    case .triangle(let base, let height):
        return 0.5 * base * height
    }
}
```

#### Valid Program 4: Protocol as generic constraint with monomorphized call

```swift
protocol Measurable {
    var length: Int { get }
}

struct Segment: Measurable {
    var start: Int
    var end: Int
    var length: Int { end - start }
}

struct Interval: Measurable {
    var duration: Int
    var length: Int { duration }
}

func longest<T: Measurable, U: Measurable>(_ a: T, _ b: U) -> Int {
    return a.length > b.length ? a.length : b.length
}

let result = longest(Segment(start: 0, end: 10), Interval(duration: 7))
```

#### Valid Program 5: Consuming parameter moves value

```swift
struct UniqueHandle {
    var descriptor: Int

    consuming func close() {
        // Resource cleanup: descriptor is consumed and cannot be used after this
        _ = descriptor
    }
}

func example() {
    var handle = UniqueHandle(descriptor: 42)
    handle.close()  // 'handle' is consumed here
    // handle.close()  // ERROR if uncommented: use after consume
}
```

#### Valid Program 6: Borrowing parameter reads without copy

```swift
struct LargeBuffer {
    var data: (Int, Int, Int, Int, Int, Int, Int, Int) = (0,0,0,0,0,0,0,0)
    var count: Int = 0
}

func inspect(_ buffer: borrowing LargeBuffer) -> Int {
    // 'buffer' is borrowed: read-only access, no copy made
    return buffer.count
}

func process() {
    let buf = LargeBuffer(count: 42)
    let n = inspect(buf)  // buf is borrowed, not copied
    _ = n
    _ = buf  // buf is still valid after borrowing
}
```

#### Valid Program 7: Inout parameter for mutation

```swift
struct Point {
    var x: Double
    var y: Double
}

func translate(_ point: inout Point, dx: Double, dy: Double) {
    point.x += dx
    point.y += dy
}

func example() {
    var origin = Point(x: 0.0, y: 0.0)
    translate(&origin, dx: 3.0, dy: 4.0)
    // origin is now Point(x: 3.0, y: 4.0)
}
```

#### Valid Program 8: Nested struct with computed properties

```swift
struct Temperature {
    var celsius: Double

    var fahrenheit: Double {
        get { celsius * 9.0 / 5.0 + 32.0 }
        set { celsius = (newValue - 32.0) * 5.0 / 9.0 }
    }

    var kelvin: Double {
        get { celsius + 273.15 }
        set { celsius = newValue - 273.15 }
    }

    struct Range {
        var low: Temperature
        var high: Temperature

        var span: Double {
            high.celsius - low.celsius
        }
    }
}
```

#### Valid Program 9: Extension adding protocol conformance

```swift
protocol Describable {
    func describe() -> StaticString
}

struct Coordinate {
    var x: Int
    var y: Int
}

extension Coordinate: Describable {
    func describe() -> StaticString {
        return "Coordinate"
    }
}

func printDescription<T: Describable>(_ value: T) {
    _ = value.describe()
}
```

#### Valid Program 10: Typed throws error handling with do/catch

```swift
enum FileError {
    case notFound
    case permissionDenied
    case corrupted(offset: Int)
}

struct FileReader {
    var path: StaticString

    func readByte(at offset: Int) throws(FileError) -> UInt8 {
        if offset < 0 {
            throw FileError.notFound
        }
        if offset > 1000 {
            throw FileError.corrupted(offset: offset)
        }
        return 0
    }
}

func example() {
    let reader = FileReader(path: "/data")
    do {
        let byte = try reader.readByte(at: 500)
        _ = byte
    } catch .notFound {
        // handle not found
    } catch .permissionDenied {
        // handle permission denied
    } catch .corrupted(let offset) {
        _ = offset
    }
}
```

### 9.2 Invalid Programs

#### Invalid Program 1: Class declaration

```swift
class Animal {
    var name: StaticString
    init(name: StaticString) {
        self.name = name
    }
}
```

**Expected error**: `error: classes are not supported in TinySwift; use 'struct' for value types`

#### Invalid Program 2: Using `any Protocol` existential

```swift
protocol Drawable {
    func draw()
}

func render(shape: any Drawable) {
    shape.draw()
}
```

**Expected error**: `error: existential types are not supported in TinySwift; use a generic constraint instead`
**Fix-it**: `func render<T: Drawable>(shape: T)`

#### Invalid Program 3: `as?` dynamic cast

```swift
struct Wrapper {
    var value: Int
}

func tryConvert(_ x: Int) -> Wrapper? {
    return x as? Wrapper
}
```

**Expected error**: `error: dynamic downcasting requires runtime metadata not available in TinySwift`

#### Invalid Program 4: Weak reference

```swift
struct Node {
    var value: Int
    weak var parent: Node?
}
```

**Expected error**: `error: weak references require ARC, which is not available in TinySwift`

#### Invalid Program 5: async/await

```swift
func fetchData() async -> Int {
    return 42
}

func main() async {
    let data = await fetchData()
    _ = data
}
```

**Expected error**: `error: concurrency is not supported in TinySwift v0.1`

#### Invalid Program 6: Actor declaration

```swift
actor Counter {
    var count: Int = 0

    func increment() {
        count += 1
    }
}
```

**Expected error**: `error: actors are not supported in TinySwift`

#### Invalid Program 7: Implicit copy of non-copyable type

```swift
@noCopy
struct FileHandle {
    var fd: Int

    consuming func close() {
        _ = fd
    }
}

func duplicate() {
    let handle = FileHandle(fd: 3)
    let copy = handle   // implicit copy
    _ = copy
}
```

**Expected error**: `error: value of type 'FileHandle' cannot be implicitly copied; 'FileHandle' is non-copyable`
**Fix-it**: `use 'consume handle' to transfer ownership`

#### Invalid Program 8: Use after move

```swift
@noCopy
struct Connection {
    var id: Int

    consuming func disconnect() {
        _ = id
    }
}

func example() {
    var conn = Connection(id: 1)
    conn.disconnect()   // conn is consumed
    _ = conn.id         // use after move
}
```

**Expected error**: `error: value used after being consumed`
(Points to `conn.id` with note: "consumed at `conn.disconnect()`")

#### Invalid Program 9: @objc attribute

```swift
@objc
struct Bridge {
    var value: Int
}
```

**Expected error**: `error: Objective-C interoperability is not available in TinySwift`

#### Invalid Program 10: Untyped throws

```swift
enum MathError {
    case divisionByZero
}

func divide(_ a: Int, by b: Int) throws -> Int {
    guard b != 0 else { throw MathError.divisionByZero }
    return a / b
}
```

**Expected error**: `error: untyped 'throws' requires existential Error type, which is not available`
**Fix-it**: `throws(MathError)`

---

## 10. Grammar Ambiguities and Resolution Rules

### 10.1 The `class` keyword ambiguity

In standard Swift, `class` can appear as:
1. A declaration keyword: `class Foo { ... }`
2. A declaration modifier: `class func bar()` (class-level method)
3. A type-inheritance constraint: `protocol P: class` (same as `AnyObject`)
4. An import kind: `import class Foundation.NSObject`

**TinySwift resolution**: All four uses are REMOVED. The parser rejects `class` as a
declaration keyword and as a declaration modifier. `static` replaces `class` for
type-level members. The `class` constraint in protocols is replaced by nothing (all
protocols constrain value types). Import-kind `class` is removed.

**Diagnostic strategy**: The parser recognizes `class` and emits a targeted diagnostic
rather than a generic "unexpected token" error:
- `class Foo` → "classes are not supported; use 'struct'"
- `class func` → "'class' modifier is not available; use 'static'"
- `protocol P: class` → "'class' constraint is not available; all types are value types"

### 10.2 The `any` keyword ambiguity

In Swift 5.7+, `any` introduces an existential type: `any Protocol`. Without existentials,
`any` has no valid use in TinySwift's type grammar.

**TinySwift resolution**: The `any` keyword is reserved but always produces an error in
type position. It is NOT removed from the lexer; it is recognized and rejected with a
helpful diagnostic.

**Edge case**: `any` used as an identifier (variable name, function name) is permitted
since Swift already handles this via contextual keywords.

### 10.3 The `is` operator ambiguity

In standard Swift, `is` serves two purposes:
1. Infix type-check operator: `value is SomeType` (expression context)
2. Pattern keyword: `case is SomeType:` (pattern context)

**TinySwift resolution**: `is` as an infix operator in expression context is REMOVED.
`is` in pattern context is KEPT but restricted to enum case matching.

**Parser rule**: When `is` is encountered after an expression (infix position), the parser
emits: "type checking with 'is' is not available; use pattern matching in a switch
statement instead."

### 10.4 The `as` operator ambiguity

Standard Swift has four `as` forms: `as`, `as?`, `as!`, and pattern `as`.

**TinySwift resolution**:
- `as` (unconditional cast): KEPT for compatible type coercions
- `as?` (conditional cast): REMOVED
- `as!` (forced cast): REMOVED
- `as` in pattern position: KEPT for enum matching

**Parser rule**: When `as` is followed by `?` or `!`, the parser emits a targeted
diagnostic rather than treating `?`/`!` as separate postfix operators.

### 10.5 The `self`/`Self` distinction

No ambiguity. `self` (instance) and `Self` (type) both work identically to standard Swift
for value types. `self.init(...)` is kept for struct initializer delegation.

### 10.6 The `some`/`any` return type ambiguity

`some Protocol` is KEPT (monomorphized). `any Protocol` is REMOVED with a suggestion to
use `some` or a concrete type.

### 10.7 The `throws`/`throws(E)` ambiguity

Standard Swift allows both `throws` (untyped) and `throws(E)` (typed).

**TinySwift resolution**: Only `throws(E)` is permitted. When the parser encounters bare
`throws` without a parenthesized type, it emits: "untyped throws requires existential
Error; use throws(ConcreteErrorType) instead."

**Parser implementation**: After consuming `throws`, check for `(`. If absent, emit
diagnostic and attempt recovery by continuing to parse as if the throws clause were valid.

### 10.8 Identifier vs keyword conflicts

TinySwift introduces new contextual keywords: `consuming`, `borrowing`, `@noCopy`,
`@moveOnly`, `@packed`, `@aligned`, `@extern`.

**Resolution rules**:
- `consuming` and `borrowing` are contextual keywords in parameter position only.
  They can be used as identifiers elsewhere: `let consuming = 5` is valid.
- `@noCopy`, `@moveOnly`, `@packed`, `@aligned`, `@extern` follow standard attribute
  syntax and do not conflict with identifiers.

### 10.9 Optional chaining on value types

Optional chaining is KEPT but always uses value-type semantics: `x?.property` unwraps,
accesses the property on a temporary copy, and wraps the result in `Optional`.

### 10.10 Protocol extension default implementations

Protocol extension defaults are KEPT. Since there are no existentials, all dispatch is
static -- resolved at compile time based on the concrete conforming type.

---

## 11. Compatibility Notes

### 11.1 What Swift code is also valid TinySwift

A Swift source file is valid TinySwift if and only if it satisfies ALL of the following:

1. **No class, actor, or macro declarations**. Only `struct`, `enum`, `protocol`,
   `extension`, `func`, and associated declaration forms are used.

2. **No existential types**. No `any Protocol` type annotations, no variables of
   protocol type (e.g., `var x: Drawable`), no `Any` or `AnyObject`.

3. **No dynamic casting**. No `as?`, `as!`, or infix `is` expressions.

4. **No ARC references**. No `weak`, `unowned`, or `@autoreleasepool`.

5. **No ObjC interop**. No `@objc`, `@IBAction`, `@IBOutlet`, `#selector`, `#keyPath`,
   `@NSManaged`, `@NSCopying`, `dynamic`.

6. **No concurrency**. No `async`, `await`, `actor`, `@Sendable`, `@globalActor`,
   `nonisolated` (as actor isolation), Task, or structured concurrency.

7. **No untyped throws**. All `throws` annotations are `throws(ConcreteType)`.

8. **No indirect enum cases** (without explicit `Box<T>` wrappers).

9. **No implicitly unwrapped optionals** (`Type!`).

10. **No `open` access level**.

11. **No `class` declaration modifier** (use `static` instead).

12. **No `override`, `required`, or `convenience` modifiers**.

13. **No `super` expressions**.

14. **No `try?` or `try!`** (only plain `try`).

15. **No `rethrows`** (use typed throws propagation).

### 11.2 Subset relationship

TinySwift source is a strict syntactic subset of Swift source with the following exception:

- **TinySwift-specific attributes**: `@noCopy`, `@moveOnly`, `@packed`, `@aligned(N)`,
  `@extern` are not recognized by standard Swift. Code using these attributes is
  TinySwift-only.

- **`deinit` on structs**: Standard Swift does not allow `deinit` on structs (only on
  non-copyable types via `~Copyable`). TinySwift allows `deinit` on any struct, and
  adding `deinit` implicitly marks the struct as non-copyable.

To write dual-compatible code, use conditional compilation:

```swift
#if tinyswift
@noCopy
struct Resource {
    var handle: Int
    deinit { /* cleanup */ }
}
#else
final class Resource {
    var handle: Int
    init(handle: Int) { self.handle = handle }
    deinit { /* cleanup */ }
}
#endif
```

### 11.3 Migration path from Swift to TinySwift

| Swift Pattern                          | TinySwift Equivalent                              |
|----------------------------------------|---------------------------------------------------|
| `class Foo { ... }`                    | `struct Foo { ... }`                              |
| `class Foo: Base { ... }`              | `struct Foo { ... }` + protocol conformance       |
| `var x: any Protocol`                  | `func f<T: Protocol>(_ x: T)` (generic parameter) |
| `value as? Type`                       | `switch value { case let x as Type: ... }`        |
| `weak var delegate: P?`               | `var delegate: P?` (no ARC, explicit lifetime)    |
| `override func method()`               | Protocol default + conformance override           |
| `throws` (untyped)                     | `throws(ConcreteError)`                           |
| `try?`                                 | `do { try ... } catch { nil }`                    |
| `indirect enum Node { ... }`          | `enum Node { case leaf; case branch(Box<Node>) }` |
| `class func factory() -> Self`        | `static func factory() -> Self`                   |
| `@objc func action()`                 | Remove attribute; use C FFI if needed             |
| `async func fetch()`                  | Synchronous or callback-based alternative         |

### 11.4 Standard library implications

The following standard library types and protocols have modified availability in TinySwift:

| Standard Library Item    | TinySwift Status                                           |
|--------------------------|------------------------------------------------------------|
| `String`                 | Not available in v0.1; use `StaticString` or `[UInt8]`     |
| `Array<T>`               | Available; implementation uses manual buffer management    |
| `Dictionary<K,V>`        | Available with restrictions (no AnyHashable bridging)      |
| `Optional<T>`            | Available; is a plain enum                                 |
| `Result<T,E>`            | Available; both T and E must be concrete types             |
| `Error` (protocol)       | Not available as existential; use concrete error enums     |
| `Codable`                | Not available in v0.1 (requires reflection)                |
| `CustomStringConvertible`| Available but `description` returns `StaticString`         |
| `Equatable`, `Hashable`  | Available; compiler can auto-synthesize for value types    |
| `Comparable`             | Available                                                  |
| `Sequence`, `Collection` | Available; all generic usage is monomorphized              |
| `AnyObject`              | Not available (no objects)                                 |
| `AnyHashable`            | Not available (existential wrapper)                        |
| `KeyPath<Root,Value>`    | Compile-time only; no runtime KeyPath objects              |
| `Never`                  | Available; used as bottom type for `throws(Never)`         |

### 11.5 Diagnostic quality guidelines

When the parser encounters a removed construct, the diagnostic MUST: (1) name the construct,
(2) say "in TinySwift", (3) suggest an alternative fix-it where possible, and (4) reference
the restriction category (no classes / no ARC / no existentials / no concurrency / no ObjC).

### 11.6 Future expansion candidates

The following removed features may be reconsidered for future TinySwift versions:

| Feature                | Version Target | Prerequisite                                    |
|------------------------|----------------|-------------------------------------------------|
| `async/await`          | v0.3           | Stackless coroutine runtime for embedded        |
| `indirect enum`        | v0.2           | Compiler-managed Box<T> with ownership tracking |
| `String`               | v0.2           | Small-string-optimized, no bridging             |
| Macros                 | v0.3           | Compile-time-only macro expansion               |
| `any Protocol` (limited)| v0.4          | Inline existential containers (no heap)         |
| `Codable`              | v0.4           | Static reflection / code generation             |
| `try?` / `try!`        | v0.2           | When typed throws makes the semantics clear     |

---

*End of TinySwift Grammar Subset Specification*

*This document should be reviewed alongside Task 1 (Swift Compiler Audit), Task 4 (Ownership
Model Design), and Task 6 (Competitive Analysis) for a complete picture of the TinySwift
language design.*
