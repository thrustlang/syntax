<img src= "https://github.com/thrustlang/.github/blob/main/assets/logos/new%20logo/thrustlang-logo-banner-text-italic.png" alt= "logo" style= "width: 80%; height: 80%;"></img>

# Builtins

<img src= "https://github.com/thrustlang/.github/blob/main/assets/standard-text-separator.png" alt= "standard-separator" style= "width: 1hv;"> </img>

Built-in functions are part of the compiler and the language. They come in two groups:

- **Compile-time builtins.** They run while the compiler processes the code. They are called with normal call syntax and their result is known at compile time.
- **Token builtins.** They are reserved words that the compiler lowers to LLVM operations directly.

All builtins in this page are **stable**.

## Compile-time builtins

### Type layout

- ``sizeOf(Type)`` Returns the size of a type in bytes, as ``usize``. Example: ``sizeOf(u32)`` is ``4``.
- ``alignOf(Type)`` Returns the memory alignment of a type, as ``u32``.
- ``typeWidth(Type)`` Returns the bit width of a type, as ``usize``.
- ``fieldCount(Type)`` Returns the number of fields of a struct type, as ``usize``.

```thrust
const PAIR_SIZE: usize = sizeOf(pair_u32);
const PAIR_ALIGN: u32 = alignOf(pair_u32);
const PAIR_FIELDS: usize = fieldCount(pair_u32);
```

### Type information

- ``fixedArraySize(Type)`` Returns the element count of a fixed array type, as ``usize``. Example: ``fixedArraySize(array[u8; 4])`` is ``4``.
- ``isSameType(A, B)`` Returns ``true`` when both types are exactly the same.
- ``isPtrLike(Type)`` Returns ``true`` when the type is a pointer or otherwise pointer-like.
- ``isFixedArrayOfSize(Type, N)`` Returns ``true`` when the type is a fixed array of exactly ``N`` elements.
- ``typeInfo(Type, detailed)`` Returns a constant ``CString`` with the type metadata used by ``std::debug``. ``detailed`` must be a constant ``bool``. See [Type metadata format](#type-metadata-format).
- ``isStructTypeFromModule(Type, path)`` Returns ``true`` when the struct type comes from the module named by ``path``. Paths with ``::`` name standard library modules. Paths with ``/`` or ``\`` name local files relative to the current file. Returns ``false`` for non-struct types and non-matching modules.
- ``hasDeallocator(Type)`` Returns ``true`` when the type has a deallocator: a ``@deallocator`` function whose single pointer parameter matches the type, or a deallocator derived by ``@runtimeDealloc``. The value is resolved when the type is concrete, so it can depend on a generic parameter.
- ``deallocatorOf(Type)`` Returns a ``Fn[ptr] -> s32`` value that calls the deallocator of the type with a pointer to the value and returns zero. Compilation fails with ``E0019`` when the type has no deallocator. The value is resolved when the type is concrete.

```thrust
if fixedArraySize(array[u8; 4]) != 4 { return 1; }
if isSameType(u32, u32) == false { return 2; }
if isPtrLike(ptr[u32]) == false { return 3; }
if isFixedArrayOfSize(array[u8; 4], 4) == false { return 4; }
```

### Source location

- ``file()`` Returns the current source file as a constant string.
- ``fileLine()`` Returns the current source line, as ``u32``.
- ``currentCallLocation()`` Returns ``absolute-path:line:column`` for the call site as a constant string.
- ``currentFuncName()`` Returns the name of the current function as a constant string.
- ``currentModulePath()`` Returns the path of the module that contains the call, as a constant string with ``::`` separators. Standard library files report paths like ``std::collections::vector``; the root file and locally imported files report their base name.

### Compile-time checks

- ``staticAssert(condition, "message")`` Fails the compilation when the condition is not a constant true value.
- ``compileError("message")`` Always fails the compilation with the given message.
- ``compileWarning("message")`` Always reports a warning with the given message.

```thrust
staticAssert(sizeOf(u32) == 4, "u32 must be 4 bytes");
```

### Compiler information

- ``compilerVersion()`` Returns the compiler version as a constant string.
- ``isDebugBuild()`` Returns ``true`` when the compiler is a debug build.

```thrust
if stringLength(compilerVersion()) == 0 { return 1; }
if isDebugBuild() != false { return 2; }
```

### Strings

- ``stringLength(string)`` Returns the length of a constant string, as ``usize``.

```thrust
if stringLength("hello") != 5 { return 1; }
```

### Type predicates

Each predicate takes a type argument and returns a ``bool``:

``isSigned``, ``isUnsigned``, ``isInteger``, ``isFloat``, ``isBool``,
``isChar``, ``isPointer``, ``isArray``, ``isFixedArray``, ``isStruct``,
``isVoid``, ``isConst``, ``isNumeric``, ``isFunction``.

```thrust
if isInteger(u32) == false { return 1; }
if isPointer(ptr[u32]) == false { return 2; }
```

### Target information

The compiler targets a machine described by its target triple. These builtins report about it:

- ``targetOS()``, ``targetArch()``, ``targetVendor()``, ``targetAbi()``, ``targetTriple()`` Return constant strings.
- ``isUnix()``, ``isLinux()``, ``isWindows()``, ``isDarwin()``, ``isApple()``, ``isAix()``, ``isBSD()``, ``isFreeBSD()``, ``isNetBSD()``, ``isOpenBSD()``, ``isAndroid()``, ``isIOS()``, ``isSolaris()``, ``isHaiku()`` Return whether the target runs on that platform or OS family. ``isUnix()`` is true for any Unix-like target (Linux, Darwin/macOS, BSDs, Solaris/Illumos, AIX, Haiku).
- ``is64Bit()``, ``is32Bit()`` Return the pointer width.
- ``isBigEndian()``, ``isLittleEndian()`` Return the endianness.
- ``isX86()``, ``isX86_64()``, ``isArm()``, ``isAarch64()``, ``isRiscV64()``, ``isPPC()``, ``isPPC64()``, ``isMips64()``, ``isSystemZ()``, ``isLoongarch64()``, ``isWasm()``, ``isWasm32()``, ``isWasm64()`` Return the target architecture.
- ``isElf()``, ``isMachO()``, ``isCoff()`` Return the object file format.
- ``hasPosixThreads()``, ``hasSysVABI()`` Return platform capabilities.
- ``pointerWidth()``, ``isizeWidth()``, ``usizeWidth()`` Return the width in bits of ``ptr``, ``ssize``, and ``usize``, as ``usize``.
- ``pointerAlign()``, ``maxAlignment()`` Return the alignment in bytes of a pointer and the maximum supported alignment, as ``usize``.
- ``targetCPU()``, ``targetCpuFeatures()`` Return the target CPU name and its enabled features as constant strings.
- ``hasFeature("name")`` Returns whether the target CPU supports the given feature.

These flags are useful with the compile-time conditionals documented in ``statements/compiletime.md``.

## Host information

The machine running the compiler reports information through these builtins:

- ``hostOsName()``, ``hostArch()``, ``hostEndian()`` Return the host operating system, architecture, and endianness as constant strings.
- ``currentTimestamp()`` Returns the current timestamp, as ``usize``.
- ``processorCount()`` Returns the number of host processors visible to the compiler, as ``usize``.
- ``pageSize()`` Returns the host memory page size, as ``usize``.
- ``cpuCacheLineSize()`` Returns the host CPU cache line size, as ``usize``.
- ``hostName()`` Returns the host name as a constant string.

## Token builtins

These names are reserved words. The compiler translates them directly to LLVM operations.

- ``halloc(Type)`` Allocates memory on the heap for a value of the given type. Returns ``ptr[Type]``.

```thrust
var p: ptr[u32] = halloc(u32);
```

- ``memcpy(src, dst, size)`` Copies a memory block from ``src`` into ``dst``. Returns ``ptr``.
- ``memmove(src, dst, size)`` Moves a memory block from ``src`` into ``dst``. Returns ``ptr``.
- ``memset(dst, value, size)`` Fills a memory block with a byte value. Returns ``ptr``.

```thrust
var a: ptr[u32] = halloc(u32);
var b: ptr[u32] = halloc(u32);

memcpy(a as ptr, b as ptr, sizeOf(u32));
```

- ``abiSizeOf(Type)`` Returns the size in bytes as the ABI defines it, as ``u64``.
- ``bitSizeOf(Type)`` Returns the size in bits, as ``u64``.
- ``abiAlignOf(Type)`` Returns the alignment as the ABI defines it, as ``u32``.

### Variadic functions

Two builtins support functions with arbitrary arguments:

- ``arbitraryArgs()`` Returns the current variadic argument list, as ``ptr``.
- ``arbitraryArg(Type)`` Reads one variadic argument of the given type.

```thrust
fn print(fmt: const array[char]) s32 @public @arbitraryArgs @extern("printf") @convention("C");
```

## Builtin type

- ``CString`` is a builtin alias for ``array[char]``. String literals are constant string values; use ``const array[char]`` when the value must be viewed as immutable.

Normal string literals, written ``"text"``, are null-terminated. Non-null-terminated string literals are written ``n#"text"``.

> [!NOTE]
> ``isSameType(A, B)`` compares types after removing ``const`` wrappers, so it checks practical type equivalence rather than strict spelling identity.


## Type metadata format

``typeInfo`` returns a script that describes how to read a value of a given type. The script separates literal text from values that the consumer reads from memory.

The ``detailed`` argument controls whitespace. ``false`` produces the compact form. ``true`` adds line breaks and four-space indentation to structs and fixed arrays. Value tokens are the same in both forms.

### Grammar

```text
script  = { literal | value }
literal = "l|" text "|"
value   = "v|" kind "|" size "|" offset "|"
```

``text`` may contain any character except ``|``. The protocol does not escape ``|``. ``size`` and ``offset`` are decimal numbers in bytes.

The consumer scans the script from left to right. For an ``l`` token, it prints ``text`` unchanged. For a ``v`` token, it reads ``kind``, ``size`` and ``offset``, then reads ``size`` bytes from ``base + offset``.

``offset`` is relative to the start of the value described by the current script. Nested structs and arrays use offsets relative to the top-level value because the compiler adds each parent offset while it writes the script.

The ``kind`` field selects the reader:

- ``b``: bool, 1 byte.
- ``c``: char, 1 byte.
- ``i``: signed integer, 1, 2, 4 or 8 bytes.
- ``u``: unsigned integer, 1, 2, 4, 8 or 16 bytes.
- ``f``: floating-point value, 4 or 8 bytes.
- ``p``: pointer, pointer width.
- ``s``: C string, pointer width.
- ``t``: ``TString`` value. The size field is 0 and the consumer uses the ``TString`` layout.

### Compact example

For this struct on a 64-bit target:

```thrust
struct Point {
    x: s32,
    y: u64,
}
```

``typeInfo(Point, false)`` produces:

```text
l|Point|l| { |l|x|l|: |v|i|4|0|l|,|l| |l|y|l|: |v|u|8|8|l| }|
```

The consumer prints ``Point``, then `` { ``, then the field name ``x``. The token ``v|i|4|0|`` reads a signed 4-byte value at offset 0. The field ``y`` uses ``v|u|8|8|`` because the layout places it at byte 8.

With ``x = 42`` and ``y = 7``, the output is:

```text
Point { x: 42, y: 7 }
```

### Detailed example

``typeInfo(Point, true)`` produces the same value tokens with literal line breaks and indentation:

```text
l|Point|l| {\n|l|    |l|x|l|: |v|i|4|0|l|,|l|\n|l|    |l|y|l|: |v|u|8|8|l|\n|l|}|
```

``\n`` represents an actual line break inside the literal text. The consumer prints:

```text
Point {
    x: 42,
    y: 7
}
```

### Arrays

Fixed arrays are flattened. Each element emits its own value token with an offset relative to the first element.

For ``array[u16; 3]``, the compact script is:

```text
l|[|v|u|2|0|l|,|l| |v|u|2|2|l|,|l| |v|u|2|4|l|]|
```

The offsets are 0, 2 and 4. A detailed script adds line breaks and indentation between the elements.

### Collection form of typeInfo

For ``TArray`` and ``Vector``, ``typeInfo`` returns a collection header followed by an element script:

```text
C|data_offset|length_offset|element_size|detailed|script_length|element_script
```

The offsets and element size are bytes. ``detailed`` is ``1`` or ``0``. ``script_length`` is the byte length of the element script. ``std::debug`` uses this form to print the contents of ``TArray`` and ``Vector``.

For an empty collection, ``length`` is ``0`` and the reader prints ``[]``. For a non-empty collection, the reader advances from the data pointer by ``element_size`` bytes for each element.

### Limits

- A ``|`` inside a literal breaks the script.
- ``offset`` depends on the target layout.
- The ``detailed`` argument must be a compile-time constant.
- Types without a value representation use literal fallbacks such as ``<NativeVector>``, ``<extended-float>``, ``<fn>`` and ``void``.
- ``isStructTypeFromModule`` compares canonical module identities. A local path is resolved relative to the file that contains the builtin call.
