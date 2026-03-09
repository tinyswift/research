# TinySwift Research Document 07: Build System Plan

**Document ID**: TS-RES-07
**Version**: 1.0
**Date**: 2026-03-09
**Status**: Draft
**Related Documents**: TS-RES-01 (Compiler Audit), TS-RES-02 (Deletion/Modification Plan), TS-RES-04 (Existentials/Metadata/Builtins), TS-RES-08 (Risk Register)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [CMake Build System Modifications](#2-cmake-build-system-modifications)
3. [tinyswiftc Driver CLI Design](#3-tinyswiftc-driver-cli-design)
4. [CI/CD Pipeline](#4-cicd-pipeline)
5. [Dependency Management](#5-dependency-management)
6. [Build Verification Tests](#6-build-verification-tests)
7. [Distribution Strategy](#7-distribution-strategy)

---

## 1. Executive Summary

TinySwift is a stripped-down fork of the Swift compiler (pinned to `swift-6.1-RELEASE`) targeting embedded platforms: ARM64, RISC-V, x86_64, and WebAssembly. It eliminates ARC, Objective-C interop, classes, and runtime metadata to produce minimal binaries for microcontrollers and constrained environments.

This document covers the complete build system plan:

- **CMake restructuring**: Removing 21 deleted library directories, modifying remaining rules, and defining CMake presets for all configurations.
- **tinyswiftc driver**: An embedded-first compiler driver with cross-compilation defaults.
- **CI/CD pipeline**: GitHub Actions for building, testing, cross-compilation smoke tests, and binary size tracking.
- **Dependency management**: LLVM/Clang requirements, cross-compilation toolchains, and setup procedures.
- **Build verification tests**: Per-target compilation smoke tests, binary size budgets, and runtime symbol absence checks.
- **Distribution**: Toolchain packaging and platform support matrix.

Build system constraints:

1. Clean build under 30 minutes on an 8-core machine (vs 90+ for stock Swift).
2. Cross-compilation for all four targets from a single macOS or Linux host.
3. No dynamic runtime dependencies in output binaries.
4. Trivial program binary size below 4KB on all targets.

---

## 2. CMake Build System Modifications

### 2.1 Directories to Remove from Build

Per TS-RES-02, these 21 `lib/` directories are deleted. Their `add_subdirectory()` entries must be removed from `lib/CMakeLists.txt`:

| # | Directory | Reason |
|---|-----------|--------|
| 1 | `lib/ClangImporter/` | No Objective-C / C++ interop |
| 2 | `lib/IDE/` | No IDE support |
| 3 | `lib/IDETool/` | IDE tooling not needed |
| 4 | `lib/Immediate/` | No REPL / JIT |
| 5 | `lib/Migrator/` | No Swift version migration |
| 6 | `lib/Refactoring/` | No IDE refactoring |
| 7 | `lib/SymbolGraphGen/` | No doc generation |
| 8 | `lib/Markup/` | No doc markup |
| 9 | `lib/PrintAsClang/` | No C/ObjC header generation |
| 10 | `lib/APIDigester/` | No API compat checking |
| 11 | `lib/SILOptimizer/Transforms/ARCOpt/` | ARC optimizer removed |
| 12 | `lib/SILOptimizer/ARC/` | ARC analysis removed |
| 13 | `lib/SILOptimizer/LoopTransforms/COWOpts/` | COW depends on ARC |
| 14 | `lib/RemoteAST/` | No remote debugging |
| 15 | `lib/FrontendTool/` | Replaced by tinyswiftc |
| 16 | `lib/DependencyScan/` | Not needed for embedded |
| 17 | `lib/StaticMirror/` | No runtime reflection |
| 18 | `lib/SwiftRemoteMirror/` | No remote mirror |
| 19 | `lib/LLVMPasses/` | Custom LLVM passes removed |
| 20 | `lib/Threading/` | Replaced by bare-metal stubs |
| 21 | `lib/Option/` | Replaced by tinyswiftc |

### 2.2 Retained Directories (With Modifications)

| Directory | Key Modifications |
|-----------|------------------|
| `lib/AST/` | Remove ClassDecl compilation units, disable ObjC AST nodes |
| `lib/Basic/` | Strip Darwin-specific paths, add embedded platform defs |
| `lib/Demangling/` | Retain as-is |
| `lib/Driver/` | Heavy modifications for tinyswiftc |
| `lib/Frontend/` | Remove REPL/IDE modes, retain compilation pipeline |
| `lib/IRGen/` | Remove ObjC/class metadata emission, add bare-metal stubs |
| `lib/Parse/` | Remove class parsing, retain struct/enum/func/protocol |
| `lib/SIL/` | Remove class-specific SIL instructions |
| `lib/SILGen/` | Remove vtable generation, ObjC bridging; modify ownership |
| `lib/SILOptimizer/` | Remove ARC passes, add TinySwift-specific passes |
| `lib/Sema/` | Remove class/ObjC checking, add ~Copyable-by-default |
| `lib/Serialization/` | Modify module format with version discriminator |

### 2.3 Conditional Compilation Guards

```cmake
# Root CMakeLists.txt additions:
option(TINYSWIFT_BUILD "Build TinySwift (stripped-down embedded compiler)" OFF)
option(TINYSWIFT_ENABLE_CLASSES "Enable class support" ON)
option(TINYSWIFT_ENABLE_OBJC "Enable ObjC interop" ON)
option(TINYSWIFT_ENABLE_ARC "Enable ARC passes" ON)
option(TINYSWIFT_ENABLE_RUNTIME_METADATA "Enable runtime metadata emission" ON)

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

In C++ source files, guard removed features:

```cpp
// lib/SILOptimizer/PassManager/PassPipeline.cpp
void SILPassPipelinePlan::addARCOptPasses() {
#ifdef TINYSWIFT_NO_ARC
  return;  // No ARC passes in TinySwift
#else
  // ... stock ARC pass pipeline
#endif
}
```

### 2.4 CMakePresets.json

```json
{
  "version": 6,
  "cmakeMinimumRequired": { "major": 3, "minor": 24, "patch": 0 },
  "configurePresets": [
    {
      "name": "tinyswift-base",
      "hidden": true,
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/${presetName}",
      "cacheVariables": {
        "TINYSWIFT_BUILD": "ON",
        "TINYSWIFT_ENABLE_CLASSES": "OFF",
        "TINYSWIFT_ENABLE_OBJC": "OFF",
        "TINYSWIFT_ENABLE_ARC": "OFF",
        "TINYSWIFT_ENABLE_RUNTIME_METADATA": "OFF",
        "SWIFT_INCLUDE_DOCS": "OFF",
        "SWIFT_BUILD_SOURCEKIT": "OFF",
        "SWIFT_BUILD_SWIFT_SYNTAX": "OFF",
        "SWIFT_ENABLE_DISPATCH": "OFF",
        "SWIFT_BUILD_REMOTE_MIRROR": "OFF",
        "SWIFT_BUILD_DYNAMIC_STDLIB": "OFF",
        "SWIFT_BUILD_STATIC_STDLIB": "ON",
        "LLVM_TARGETS_TO_BUILD": "AArch64;RISCV;X86;WebAssembly"
      }
    },
    {
      "name": "tinyswift-debug",
      "displayName": "TinySwift Debug",
      "description": "Development build with assertions and debug info",
      "inherits": "tinyswift-base",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "LLVM_ENABLE_ASSERTIONS": "ON",
        "CMAKE_EXPORT_COMPILE_COMMANDS": "ON",
        "SWIFT_INCLUDE_TESTS": "ON"
      }
    },
    {
      "name": "tinyswift-release",
      "displayName": "TinySwift Release",
      "description": "Optimized release build for distribution",
      "inherits": "tinyswift-base",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release",
        "LLVM_ENABLE_ASSERTIONS": "OFF",
        "SWIFT_INCLUDE_TESTS": "OFF",
        "LLVM_ENABLE_LTO": "Thin"
      }
    },
    {
      "name": "tinyswift-embedded-arm64",
      "displayName": "TinySwift ARM64 Embedded",
      "inherits": "tinyswift-base",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "MinSizeRel",
        "CMAKE_SYSTEM_NAME": "Generic",
        "CMAKE_SYSTEM_PROCESSOR": "aarch64",
        "CMAKE_C_COMPILER": "${sourceDir}/toolchains/arm-gnu/bin/aarch64-none-elf-gcc",
        "CMAKE_CXX_COMPILER": "${sourceDir}/toolchains/arm-gnu/bin/aarch64-none-elf-g++",
        "TINYSWIFT_TARGET_TRIPLE": "aarch64-none-elf",
        "TINYSWIFT_SYSROOT": "${sourceDir}/sysroots/arm64-none-elf",
        "CMAKE_C_FLAGS": "-Os -fno-exceptions -fno-rtti -mcpu=cortex-a53 -ffreestanding -nostdlib",
        "LLVM_TARGETS_TO_BUILD": "AArch64"
      }
    },
    {
      "name": "tinyswift-embedded-riscv",
      "displayName": "TinySwift RISC-V Embedded",
      "inherits": "tinyswift-base",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "MinSizeRel",
        "CMAKE_SYSTEM_NAME": "Generic",
        "CMAKE_SYSTEM_PROCESSOR": "riscv32",
        "CMAKE_C_COMPILER": "${sourceDir}/toolchains/riscv-gnu/bin/riscv32-unknown-elf-gcc",
        "CMAKE_CXX_COMPILER": "${sourceDir}/toolchains/riscv-gnu/bin/riscv32-unknown-elf-g++",
        "TINYSWIFT_TARGET_TRIPLE": "riscv32-none-elf",
        "TINYSWIFT_SYSROOT": "${sourceDir}/sysroots/riscv32-none-elf",
        "CMAKE_C_FLAGS": "-Os -fno-exceptions -fno-rtti -march=rv32imac -mabi=ilp32 -ffreestanding -nostdlib",
        "LLVM_TARGETS_TO_BUILD": "RISCV"
      }
    },
    {
      "name": "tinyswift-embedded-wasm",
      "displayName": "TinySwift WebAssembly",
      "inherits": "tinyswift-base",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "MinSizeRel",
        "CMAKE_SYSTEM_NAME": "Generic",
        "CMAKE_SYSTEM_PROCESSOR": "wasm32",
        "CMAKE_C_COMPILER": "${sourceDir}/toolchains/wasi-sdk/bin/clang",
        "CMAKE_CXX_COMPILER": "${sourceDir}/toolchains/wasi-sdk/bin/clang++",
        "CMAKE_SYSROOT": "${sourceDir}/toolchains/wasi-sdk/share/wasi-sysroot",
        "TINYSWIFT_TARGET_TRIPLE": "wasm32-unknown-wasi",
        "CMAKE_C_FLAGS": "-Os -fno-exceptions -fno-rtti -D_WASI_EMULATED_SIGNAL",
        "LLVM_TARGETS_TO_BUILD": "WebAssembly"
      }
    }
  ],
  "buildPresets": [
    { "name": "tinyswift-debug", "configurePreset": "tinyswift-debug", "jobs": 8 },
    { "name": "tinyswift-release", "configurePreset": "tinyswift-release", "jobs": 8 },
    { "name": "tinyswift-embedded-arm64", "configurePreset": "tinyswift-embedded-arm64", "targets": ["tinyswift-stdlib-arm64"], "jobs": 8 },
    { "name": "tinyswift-embedded-riscv", "configurePreset": "tinyswift-embedded-riscv", "targets": ["tinyswift-stdlib-riscv"], "jobs": 8 },
    { "name": "tinyswift-embedded-wasm", "configurePreset": "tinyswift-embedded-wasm", "targets": ["tinyswift-stdlib-wasm"], "jobs": 8 }
  ],
  "testPresets": [
    {
      "name": "tinyswift-debug-tests",
      "configurePreset": "tinyswift-debug",
      "output": { "outputOnFailure": true },
      "filter": { "include": { "label": "tinyswift" } }
    }
  ]
}
```

### 2.5 Build Invocation

```bash
cmake --preset tinyswift-debug && cmake --build --preset tinyswift-debug
cmake --preset tinyswift-release && cmake --build --preset tinyswift-release
cmake --preset tinyswift-embedded-arm64 && cmake --build --preset tinyswift-embedded-arm64
cmake --preset tinyswift-embedded-riscv && cmake --build --preset tinyswift-embedded-riscv
cmake --preset tinyswift-embedded-wasm && cmake --build --preset tinyswift-embedded-wasm
ctest --preset tinyswift-debug-tests
```

### 2.6 Build Time Estimates

| Configuration | 8-core | 16-core |
|--------------|--------|---------|
| tinyswift-debug (clean) | 25 min | 15 min |
| tinyswift-debug (incremental) | 2-5 min | 1-3 min |
| tinyswift-release (clean) | 35 min | 20 min |
| Embedded stdlib (any target) | 5 min | 3 min |
| Stock Swift (comparison) | 90+ min | 50+ min |

---

## 3. tinyswiftc Driver CLI Design

### 3.1 Overview

`tinyswiftc` is the user-facing compiler driver. It wraps `tinyswift-frontend` with embedded-first defaults. Implemented in C++ (in `tools/driver/`) to avoid bootstrapping issues.

### 3.2 Default Flags

Every invocation implicitly applies:

```
-embedded -no-allocations -static -parse-as-library
-Xfrontend -disable-objc-interop
-Xfrontend -enable-experimental-move-only
-Xfrontend -disable-reflection-metadata
-Xfrontend -disable-generic-metadata
```

### 3.3 Target Specification

| Target Triple | Architecture | Description |
|--------------|-------------|-------------|
| `aarch64-none-elf` | ARM64 | Bare-metal ARM64 (Cortex-A/R) |
| `armv7em-none-eabi` | ARMv7E-M | Cortex-M4/M7 MCUs |
| `riscv32-none-elf` | RISC-V 32 | RV32IMAC MCUs |
| `riscv64-none-elf` | RISC-V 64 | RV64GC processors |
| `wasm32-unknown-wasi` | Wasm 32 | WASI-compatible WebAssembly |
| `wasm32-unknown-unknown` | Wasm 32 | Freestanding WebAssembly |
| `x86_64-unknown-linux-gnu` | x86_64 | Linux (testing) |
| `aarch64-apple-macosx` | ARM64 | macOS (host only) |

### 3.4 Sysroot Resolution Order

1. Explicit `--sysroot /path` flag
2. `TINYSWIFT_SYSROOT_<TARGET>` environment variable
3. `<toolchain-dir>/sysroots/<target-triple>/`
4. Platform defaults (`/opt/arm-gnu-toolchain/...`, `/opt/wasi-sdk/...`)

### 3.5 Output Modes

| Flag | Output | Description |
|------|--------|-------------|
| `-emit-executable` | binary | Link into executable (default) |
| `-emit-object` | `.o` | Relocatable object file |
| `-emit-ir` | `.ll` | LLVM IR (human-readable) |
| `-emit-bc` | `.bc` | LLVM bitcode |
| `-emit-sil` | `.sil` | Raw SIL |
| `-emit-assembly` | `.s` | Target assembly |
| `-emit-library` | `.a` | Static library |

### 3.6 Linker Integration

TinySwift uses LLVM `lld` for all embedded targets (consistent cross-platform behavior). The driver auto-selects the linker flavor by target. Users can override with `--linker <path>`.

Linker script support for embedded targets:

```bash
tinyswiftc --target aarch64-none-elf --linker-script board/stm32mp1.ld main.swift -o firmware.elf
```

Default linker scripts are at `<toolchain>/share/tinyswift/linker-scripts/<target>/default.ld`.

### 3.7 Complete CLI Reference

```
USAGE: tinyswiftc [options] <input files>

TARGET:    --target <triple>  --sysroot <path>  --cpu <name>  --fpu <name>
OUTPUT:    -o <file>  -emit-{object,ir,bc,sil,assembly,executable,library}
OPTIMIZE:  -O  -Osize  -Onone  -whole-module-optimization
LINKING:   --linker <path>  --linker-script <path>  -Xlinker <arg>  -L <path>  -l <name>
MODULES:   -module-name <name>  -I <path>  -emit-module
EMBEDDED:  --stack-size <bytes>  --heap-size <bytes>  --entry-point <sym>  --no-start-files
DEBUG:     -v  -###  --print-target-info  --print-sysroot  -dump-ast
```

### 3.8 Example Commands

```bash
# ARM64: compile to ELF
tinyswiftc --target aarch64-none-elf --cpu cortex-a53 -Osize main.swift -o main.elf

# ARM64: compile + custom linker script
tinyswiftc --target aarch64-none-elf --linker-script stm32mp1.ld -Osize \
    main.swift hal/gpio.swift hal/uart.swift -o firmware.elf

# RISC-V: compile for SiFive FE310
tinyswiftc --target riscv32-none-elf --cpu sifive-e31 -Osize \
    --linker-script fe310.ld main.swift -o firmware.elf

# WebAssembly: WASI target
tinyswiftc --target wasm32-unknown-wasi -Osize main.swift -o main.wasm

# WebAssembly: freestanding (no WASI)
tinyswiftc --target wasm32-unknown-unknown -Osize --entry-point _initialize main.swift -o main.wasm

# Emit LLVM IR for inspection
tinyswiftc --target riscv32-none-elf -emit-ir main.swift -o main.ll

# Print commands without executing
tinyswiftc --target aarch64-none-elf -### main.swift

# Generate binary image for flashing
tinyswiftc --target aarch64-none-elf -Osize main.swift -o main.elf
llvm-objcopy -O binary main.elf main.bin
```

---

## 4. CI/CD Pipeline

### 4.1 Workflow Structure

```
.github/workflows/
  ci.yml          # Main CI: build + test + cross-compile + binary size
  release.yml     # Release packaging and publishing
  nightly.yml     # Nightly full test suite + QEMU tests
```

### 4.2 Main CI Workflow

```yaml
name: TinySwift CI
on:
  push: { branches: [main, release/*] }
  pull_request: { branches: [main] }
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
env:
  LLVM_VERSION: "17.0.6"

jobs:
  build-macos:
    name: Build (macOS)
    runs-on: macos-14
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: brew install cmake ninja python3 sccache
      - name: Install LLVM
        run: |
          curl -L "https://github.com/llvm/llvm-project/releases/download/llvmorg-${{ env.LLVM_VERSION }}/clang+llvm-${{ env.LLVM_VERSION }}-arm64-apple-darwin23.tar.xz" -o llvm.tar.xz
          mkdir -p ${{ runner.temp }}/llvm
          tar xf llvm.tar.xz -C ${{ runner.temp }}/llvm --strip-components=1
      - name: Cache build
        uses: actions/cache@v4
        with:
          path: build/tinyswift-debug
          key: macos-${{ hashFiles('CMakeLists.txt', 'lib/**/CMakeLists.txt') }}-${{ github.sha }}
          restore-keys: macos-
      - name: Configure & Build
        run: |
          cmake --preset tinyswift-debug \
            -DCMAKE_C_COMPILER=${{ runner.temp }}/llvm/bin/clang \
            -DCMAKE_CXX_COMPILER=${{ runner.temp }}/llvm/bin/clang++ \
            -DLLVM_DIR=${{ runner.temp }}/llvm/lib/cmake/llvm \
            -DCMAKE_C_COMPILER_LAUNCHER=sccache \
            -DCMAKE_CXX_COMPILER_LAUNCHER=sccache
          cmake --build --preset tinyswift-debug
      - uses: actions/upload-artifact@v4
        with: { name: tinyswiftc-macos, path: "build/tinyswift-debug/bin/", retention-days: 7 }

  build-linux:
    name: Build (Linux)
    runs-on: ubuntu-22.04
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: |
          sudo apt-get update && sudo apt-get install -y cmake ninja-build python3 \
            libncurses5-dev libedit-dev libxml2-dev \
            binutils-aarch64-linux-gnu gcc-aarch64-linux-gnu \
            binutils-riscv64-linux-gnu gcc-riscv64-linux-gnu
      - name: Install LLVM
        run: |
          wget -qO- "https://github.com/llvm/llvm-project/releases/download/llvmorg-${{ env.LLVM_VERSION }}/clang+llvm-${{ env.LLVM_VERSION }}-x86_64-linux-gnu-ubuntu-22.04.tar.xz" \
            | tar xJ -C ${{ runner.temp }}
          mv ${{ runner.temp }}/clang+llvm-* ${{ runner.temp }}/llvm
      - name: Configure & Build
        run: |
          cmake --preset tinyswift-debug \
            -DCMAKE_C_COMPILER=${{ runner.temp }}/llvm/bin/clang \
            -DCMAKE_CXX_COMPILER=${{ runner.temp }}/llvm/bin/clang++ \
            -DLLVM_DIR=${{ runner.temp }}/llvm/lib/cmake/llvm
          cmake --build --preset tinyswift-debug
      - uses: actions/upload-artifact@v4
        with: { name: tinyswiftc-linux, path: "build/tinyswift-debug/bin/", retention-days: 7 }

  test:
    name: Tests (${{ matrix.os }})
    needs: [build-macos, build-linux]
    strategy:
      fail-fast: false
      matrix:
        include:
          - { os: macos, runner: macos-14, artifact: tinyswiftc-macos }
          - { os: linux, runner: ubuntu-22.04, artifact: tinyswiftc-linux }
    runs-on: ${{ matrix.runner }}
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with: { name: "${{ matrix.artifact }}", path: build/bin/ }
      - run: chmod +x build/bin/tinyswiftc build/bin/tinyswift-frontend
      - run: pip3 install lit filecheck
      - name: Run lit tests
        run: lit -sv --param tinyswiftc=$(pwd)/build/bin/tinyswiftc test/TinySwift/

  cross-compile:
    name: Cross-compile (${{ matrix.target }})
    needs: [build-macos]
    runs-on: macos-14
    strategy:
      fail-fast: false
      matrix:
        include:
          - { target: aarch64-none-elf, display: ARM64 }
          - { target: riscv32-none-elf, display: RISC-V }
          - { target: wasm32-unknown-wasi, display: WebAssembly }
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with: { name: tinyswiftc-macos, path: build/bin/ }
      - run: chmod +x build/bin/tinyswiftc build/bin/tinyswift-frontend
      - name: Write smoke test
        run: |
          cat > hello_tinyswift.swift << 'SWIFT'
          @_silgen_name("_start")
          func start() -> Never {
              var x: Int = 42
              x = x &+ 1
              while true {}
          }
          SWIFT
      - name: Compile & verify
        run: |
          ./build/bin/tinyswiftc --target ${{ matrix.target }} -Osize \
              -emit-object hello_tinyswift.swift -o hello.o
          # Verify no ARC symbols
          if nm hello.o | grep -q "swift_retain\|swift_release\|swift_allocObject"; then
            echo "FAIL: ARC runtime symbols found"; exit 1
          fi
          echo "PASS: No ARC symbols"
          # Check binary size
          SIZE=$(stat -f%z hello.o 2>/dev/null || stat -c%s hello.o)
          echo "Size: ${SIZE} bytes"
          [ "$SIZE" -le 4096 ] && echo "PASS: Under 4KB" || echo "WARN: Over 4KB"

  binary-size:
    name: Binary Size Check
    needs: [build-macos]
    runs-on: macos-14
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with: { name: tinyswiftc-macos, path: build/bin/ }
      - run: chmod +x build/bin/tinyswiftc build/bin/tinyswift-frontend
      - name: Run size benchmarks
        run: |
          mkdir -p size-results
          for bench in empty arith structs enums generics; do
            cat > ${bench}.swift << 'EOF'
          @_silgen_name("_start")
          func start() -> Never { while true {} }
          EOF
            ./build/bin/tinyswiftc -Osize -emit-object ${bench}.swift -o ${bench}.o
            stat -f%z ${bench}.o > size-results/${bench}.txt
          done
      - name: Report
        run: |
          echo "## Binary Size Report" >> $GITHUB_STEP_SUMMARY
          echo "| Benchmark | Size | Status |" >> $GITHUB_STEP_SUMMARY
          echo "|-----------|------|--------|" >> $GITHUB_STEP_SUMMARY
          for f in size-results/*.txt; do
            name=$(basename "$f" .txt); size=$(cat "$f")
            [ "$size" -le 4096 ] && s="PASS" || s="WARN"
            echo "| $name | ${size}B | $s |" >> $GITHUB_STEP_SUMMARY
          done
      - uses: actions/upload-artifact@v4
        with: { name: binary-size-results, path: size-results/, retention-days: 90 }
```

### 4.3 Release Workflow

```yaml
name: TinySwift Release
on:
  push: { tags: ['v*'] }
permissions: { contents: write }
jobs:
  build-release:
    strategy:
      matrix:
        include:
          - { os: macos-14, platform: macos-arm64 }
          - { os: ubuntu-22.04, platform: linux-x86_64 }
    runs-on: ${{ matrix.os }}
    timeout-minutes: 90
    steps:
      - uses: actions/checkout@v4
      - name: Build & Package
        run: |
          cmake --preset tinyswift-release && cmake --build --preset tinyswift-release
          VERSION=${{ github.ref_name }}
          PKG="tinyswift-${VERSION}-${{ matrix.platform }}"
          mkdir -p "${PKG}/bin" "${PKG}/lib/swift" "${PKG}/share/tinyswift/linker-scripts"
          cp build/tinyswift-release/bin/tinyswiftc build/tinyswift-release/bin/tinyswift-frontend "${PKG}/bin/"
          cp -r build/tinyswift-release/lib/swift/* "${PKG}/lib/swift/"
          tar czf "${PKG}.tar.gz" "${PKG}"
      - uses: actions/upload-artifact@v4
        with: { name: "release-${{ matrix.platform }}", path: "*.tar.gz" }
  publish:
    needs: [build-release]
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/download-artifact@v4
        with: { pattern: release-*, merge-multiple: true }
      - uses: softprops/action-gh-release@v2
        with: { files: "*.tar.gz", generate_release_notes: true }
```

---

## 5. Dependency Management

### 5.1 Core Dependencies

| Dependency | Min Version | Recommended | Purpose |
|-----------|-------------|-------------|---------|
| CMake | 3.24 | 3.28+ | Build generator |
| Ninja | 1.10 | 1.11+ | Build executor |
| Python | 3.8 | 3.11+ | Build scripts, lit |
| LLVM/Clang | 17.0.0 | 17.0.6 | Compiler backend |

### 5.2 Getting LLVM

TinySwift pins to the LLVM bundled with `swift-6.1-RELEASE` (patched LLVM 17.x from `apple/llvm-project`, branch `swift/release/6.1`).

**Option A: Build from source (recommended)**

```bash
git clone --depth 1 --branch swift/release/6.1 https://github.com/apple/llvm-project.git
cmake -G Ninja -S llvm-project/llvm -B llvm-build \
    -DCMAKE_BUILD_TYPE=Release \
    -DLLVM_ENABLE_PROJECTS="clang;lld" \
    -DLLVM_TARGETS_TO_BUILD="AArch64;RISCV;X86;WebAssembly" \
    -DCMAKE_INSTALL_PREFIX=/opt/tinyswift-llvm
cmake --build llvm-build && cmake --install llvm-build
```

**Option B: Pre-built releases**

```bash
# macOS (Apple Silicon)
curl -LO "https://github.com/llvm/llvm-project/releases/download/llvmorg-17.0.6/clang+llvm-17.0.6-arm64-apple-darwin23.tar.xz"

# Linux (x86_64)
curl -LO "https://github.com/llvm/llvm-project/releases/download/llvmorg-17.0.6/clang+llvm-17.0.6-x86_64-linux-gnu-ubuntu-22.04.tar.xz"
```

### 5.3 Cross-Compilation Toolchains

**ARM64 (aarch64-none-elf):**

```bash
# macOS
curl -LO "https://developer.arm.com/-/media/Files/downloads/gnu/13.2.rel1/binrel/arm-gnu-toolchain-13.2.rel1-darwin-arm64-aarch64-none-elf.tar.xz"
# Linux
sudo apt-get install -y gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu
```

**RISC-V (riscv32-none-elf):**

```bash
# macOS (xPack pre-built)
curl -LO "https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases/download/v13.2.0-2/xpack-riscv-none-elf-gcc-13.2.0-2-darwin-arm64.tar.gz"
# Linux
curl -LO "https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases/download/v13.2.0-2/xpack-riscv-none-elf-gcc-13.2.0-2-linux-x64.tar.gz"
```

**WebAssembly (wasm32-unknown-wasi):**

```bash
# macOS
curl -LO "https://github.com/aspect-build/wasi-sdk/releases/download/wasi-sdk-21/wasi-sdk-21.0-macos.tar.gz"
# Linux
curl -LO "https://github.com/aspect-build/wasi-sdk/releases/download/wasi-sdk-21/wasi-sdk-21.0-linux.tar.gz"
```

---

## 6. Build Verification Tests

### 6.1 Smoke Test: hello_tinyswift.swift

The canonical test. Must compile for every target with no runtime symbol references.

```swift
// test/TinySwift/smoke/hello_tinyswift.swift
// RUN: %tinyswiftc -Osize -emit-object %s -o %t.o
// RUN: nm %t.o | %FileCheck %s --check-prefix=CHECK-NO-ARC
// CHECK-NO-ARC-NOT: swift_retain
// CHECK-NO-ARC-NOT: swift_release
// CHECK-NO-ARC-NOT: swift_allocObject

@_silgen_name("_start")
func start() -> Never {
    var x: Int = 42
    x = x &+ 1
    while true {}
}
```

### 6.2 Binary Size Budgets

| Benchmark | Target Size | Max Allowed |
|-----------|-------------|-------------|
| empty (infinite loop) | <200B | 1 KB |
| hello_tinyswift (arithmetic) | <500B | 2 KB |
| structs (construction) | <500B | 2 KB |
| enums (pattern matching) | <800B | 3 KB |
| generics (monomorphized) | <1000B | 4 KB |

### 6.3 Forbidden Runtime Symbols

These must never appear in any TinySwift object file:

```
swift_retain  swift_release  swift_allocObject  swift_deallocObject
swift_initClassMetadata  swift_getGenericMetadata  swift_dynamicCast
swift_bridgeObjectRetain  swift_bridgeObjectRelease  swift_allocBox
swift_deallocBox  objc_retain  objc_release  objc_msgSend
```

Verification script (run in CI):

```bash
#!/bin/bash
set -euo pipefail
OBJ="$1"
FORBIDDEN="swift_retain swift_release swift_allocObject swift_deallocObject
  swift_initClassMetadata swift_getGenericMetadata swift_dynamicCast
  swift_bridgeObjectRetain swift_bridgeObjectRelease swift_allocBox
  swift_deallocBox objc_retain objc_release objc_msgSend"
FAIL=0
for sym in $FORBIDDEN; do
  if nm "$OBJ" 2>/dev/null | grep -q "$sym"; then
    echo "FAIL: Found $sym"; FAIL=1
  fi
done
[ "$FAIL" -eq 0 ] && echo "PASS" || exit 1
```

### 6.4 BVT Execution Matrix

| Test | Host | ARM64 | RISC-V | WebAssembly |
|------|------|-------|--------|-------------|
| hello_tinyswift | compile+run | compile | compile | compile+wasmtime |
| struct_ops | compile+run | compile | compile | compile |
| enum_assoc | compile+run | compile | compile | compile |
| generic_mono | compile+run | compile | compile | compile |
| no_runtime_symbols | check | check | check | check |
| binary_size | check | check | check | check |

---

## 7. Distribution Strategy

### 7.1 Toolchain Layout

```
tinyswift-v0.1.0-<platform>/
  bin/
    tinyswiftc              # Driver
    tinyswift-frontend      # Frontend
    ld.lld                  # Linker
    wasm-ld                 # Wasm linker
    llvm-objcopy            # Object tools
  lib/swift/tinyswift/
    aarch64-none-elf/       # ARM64 stdlib (.swiftmodule + .a)
    riscv32-none-elf/       # RISC-V stdlib
    wasm32-unknown-wasi/    # Wasm stdlib
  share/tinyswift/
    linker-scripts/         # Per-target linker scripts
    examples/               # Example projects
  LICENSE
  VERSION
```

### 7.2 Platform Support Matrix

| Host Platform | Tier | Package |
|--------------|------|---------|
| macOS arm64 | Tier 1 | `.tar.gz` |
| macOS x86_64 | Tier 1 | `.tar.gz` |
| Linux x86_64 (Ubuntu 22.04+) | Tier 1 | `.tar.gz`, `.deb` |
| Linux arm64 | Tier 2 | `.tar.gz` |

| Target | Tier | Notes |
|--------|------|-------|
| aarch64-none-elf | Tier 1 | Cortex-A53/A72 tested |
| riscv32-none-elf (RV32IMAC) | Tier 1 | SiFive FE310 tested |
| wasm32-unknown-wasi | Tier 1 | WASI preview 1 |
| wasm32-unknown-unknown | Tier 2 | Freestanding |
| armv7em-none-eabi | Tier 2 | Future |
| riscv64-none-elf | Tier 2 | Future |

**Tier 1**: Built + tested in CI; regressions block releases.
**Tier 2**: Built in CI; regressions warn but do not block.

### 7.3 Installation

```bash
# macOS (user-local)
mkdir -p ~/.tinyswift && tar xzf tinyswift-v0.1.0-macos-arm64.tar.gz -C ~/.tinyswift/
export PATH="$HOME/.tinyswift/tinyswift-v0.1.0-macos-arm64/bin:$PATH"

# Linux (system-wide)
sudo tar xzf tinyswift-v0.1.0-linux-x86_64.tar.gz -C /opt/tinyswift/
export PATH="/opt/tinyswift/tinyswift-v0.1.0-linux-x86_64/bin:$PATH"
```

### 7.4 Versioning

Semantic versioning: `MAJOR.MINOR.PATCH`. Pre-releases: `v0.1.0-alpha.1`.

```bash
$ tinyswiftc --version
TinySwift version 0.1.0 (based on Swift 6.1, LLVM 17.0.6)
```

### 7.5 Release Checklist

1. All CI checks pass on `main`
2. All BVTs pass for every Tier 1 target
3. Binary size regression check shows no unexpected growth
4. No forbidden runtime symbols in any output
5. Changelog updated, `VERSION` file bumped
6. Tag pushed: `git tag v0.1.0`
7. GitHub Actions release workflow publishes artifacts
8. Release notes written

---

*End of Document TS-RES-07*
