# Lean 4 FFI: a practical guide

**About this guide.** This document was produced in collaboration between an AI assistant and a human. It is based on the official Lean FFI reference, the Lean 4 language reference, `lean.h` and runtime sources, the standard library (`Init/Data/ByteArray/Basic.lean`, `Init/System/IO.lean`, etc.), and the FFI examples in the Lean 4 repository. The human set the direction and reviewed the result briefly but did not check it thoroughly; most of the work was done by the assistant. Lean 4’s FFI is a moving target; this guide was written with **Lean 4.27.0** in mind and may lag or diverge from later versions. It is meant to simplify getting to know the FFI compared to scrolling through the reference and source files. Use the official reference and `lean.h` as the authority.

It is a purpose-oriented guide with Lean and C/C++ sides for each pattern, **independent of any particular project**. Lean can both call C (`@[extern]`) and export symbols for C to call (`@[export]`); this guide covers both.

**Authoritative sources:**

- [Official FFI reference](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html)
- [FFI examples](https://github.com/leanprover/lean4/tree/master/tests/lake/examples/ffi), [reverse FFI](https://github.com/leanprover/lean4/tree/master/tests/lake/examples/reverse-ffi)
- Lean standard library: `Init/Data/ByteArray/Basic.lean`, `Init/Data/SInt/Basic.lean`, `Init/System/IO.lean`
- Lean runtime and `lean.h` in the Lean 4 repository / installation (e.g. `$(lean --print-libdir)/include/lean/lean.h`)

---

## 1. What `lean.h` contains

The C/C++ side of the FFI is implemented against the runtime API declared in `lean.h`. This section groups the main parts of that API and how they are used in Lean’s own sources. It is not an exhaustive list of every function; for that, open `lean.h` in the Lean 4 repo or your installation. For groups of similar functions (e.g. boxing/unboxing), the **common meaning** is described; you can infer the rest from the naming pattern.

### 1.1 Types and object model

- **`lean_object`** — Base type for all Lean values at runtime. Every heap-allocated value is a pointer to a `lean_object`; the header contains a tag, reference count, and other metadata.
- **Object tags** — The tag (e.g. `LeanString`, `LeanArray`, `LeanClosure`, `LeanExternal`) identifies the kind of object. Macros like `LeanMaxCtorTag`, `LeanString`, etc. are defined in `lean.h`. Use **`lean_is_scalar`** to detect small integers encoded in the pointer itself (no heap object).
- **Typedefs for calling convention** — **`lean_obj_arg`** = owned argument (caller transfers ownership; callee must consume or decref). **`b_lean_obj_arg`** = borrowed argument (caller keeps ownership; callee must not decref). **`lean_obj_res`** = owned return (caller receives ownership). **`b_lean_obj_res`** = borrowed return. Use these in your C signatures to match Lean’s `@&` and owned parameters.

*Usage in Lean:* The runtime and all `@[extern]` glue code use these types. The standard library’s extern declarations are compiled to C functions whose parameter types follow this convention (see `Init/System/IO.lean`, `Init/Data/ByteArray/Basic.lean`).

### 1.2 Reference counting

- **`lean_inc(o)`** / **`lean_dec(o)`** — Increment or decrement the reference count of a heap object. No-op for scalars (small integers encoded in the pointer). Use `lean_inc` when you need to turn a borrowed reference into an owned one (e.g. store it or return it).
- **`lean_inc_ref`** / **`lean_dec_ref`** — Same idea, but always operate on the ref-count (no scalar check). Prefer `lean_inc`/`lean_dec` in FFI code unless you know the value is not a scalar.

*Rule:* For **owned** arguments you receive one “virtual RC token”; you must consume it (pass to another consuming function once, or call `lean_dec`). For **borrowed** arguments you must not call `lean_dec`. Return values from your extern functions are owned (caller will decref).

*Usage in Lean:* The entire runtime and IO layer rely on this. See the comments in `lean.h` on “standard” vs “borrowed” calling convention.

### 1.3 Boxing and unboxing (scalars and heap representation)

- **Scalar encoding** — Small `Nat` and some integers are represented *in the pointer*: low bit set, value in the upper bits. **`lean_is_scalar(o)`** is true for these. **`lean_box(n)`** builds a scalar from a `size_t`; **`lean_unbox(o)`** reads it. Used for small naturals and certain `Int` values.
- **Types that are always or often heap-allocated** — For those, `lean.h` provides **box** and **unbox** helpers that build or read a constructor object:
  - **`lean_box_usize`** / **`lean_unbox_usize`** — `USize`
  - **`lean_box_uint64`** / **`lean_unbox_uint64`** — `UInt64` (when boxed)
  - **`lean_box_float`** / **`lean_unbox_float`** — `Float`
  - **`lean_box_float32`** / **`lean_unbox_float32`** — `Float32`
  - Similarly **`lean_box_uint32`** / **`lean_unbox_uint32`** on 64-bit; on 32-bit `USize` may use scalar encoding.

*Common meaning:* **Box** = take a C value and produce an **owned** Lean value. **Unbox** = read a Lean value (usually borrowed) as a C value; do not decref the object. For other fixed-width integers (`UInt8`, `Int8`, etc.) the ABI may pass them unboxed at the FFI boundary; see the [reference](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html) and `Init/Data/SInt/Basic.lean` for tagged representations.

*Usage in Lean:* Runtime and stdlib use these whenever a value crosses the Lean/C boundary (e.g. `lean_box(0)` for `Unit`, `lean_box_usize` for `USize`, `lean_unbox_usize` for reading a `USize`).

### 1.4 Constructors (inductive values)

- **`lean_alloc_ctor(tag, num_objs, scalar_sz)`** — Allocate a constructor object with the given tag, number of object fields, and size of scalar tail.
- **`lean_ctor_get(o, i)`** — Get the `i`-th object field (borrowed). **`lean_ctor_set(o, i, v)`** — Set it (consumes `v`).
- **`lean_ctor_get_usize`**, **`lean_ctor_set_float`**, etc. — Access scalar fields in the tail.

*Usage in Lean:* All inductive values (including `Option`, `Result`, lists, and IO result) are built with constructors. For example, **`lean_io_result_mk_ok(a)`** is implemented by allocating a 2-constructor type and setting the first field to `a`.

### 1.5 Strings

- **`lean_mk_string(char const* s)`** — Build an owned Lean `String` from a NUL-terminated C string.
- **`lean_string_cstr(o)`** — Get a `char const*` to the string data (use only while the Lean object is valid; do not free).
- **`lean_string_size(o)`** — Byte size (including NUL); **`lean_string_len(o)`** — UTF-8 length.

*Usage in Lean:* Used everywhere in IO (file paths, environment, errors). See `Init/System/IO.lean` and the runtime file/process bindings.

### 1.6 Arrays and ByteArray

- **Object arrays** — **`lean_array_size`**, **`lean_array_cptr`**, **`lean_array_get_core`**, **`lean_array_set_core`**, **`lean_alloc_array`**, **`lean_array_push`**, etc. Lean `Array α` is represented as `lean_array_object`.
- **Scalar arrays** — **`lean_sarray_size`**, **`lean_sarray_cptr`**, **`lean_sarray_elem_size`**. **ByteArray** is a scalar array with element size 1: **`lean_byte_array_size`** (in Lean, `ByteArray.size` calls `lean_sarray_size`), **`lean_byte_array_uget`** / **`lean_byte_array_uset`**, **`lean_alloc_sarray(1, ...)`** for allocation. **FloatArray** uses **`lean_float_array_*`** helpers.

*Usage in Lean:* `Init/Data/ByteArray/Basic.lean` uses `lean_sarray_size` (via extern `lean_byte_array_size`); the runtime uses array and sarray APIs for buffers and data structures. See **§8** for scalar arrays on the C side (element access, allocation, buffers, set and shared/exclusive).

### 1.7 IO results

- **`lean_io_result_mk_ok(a)`** — Build `IO` success with payload `a` (consumes `a`).
- **`lean_io_result_mk_error(e)`** — Build `IO` failure with error `e` (consumes `e`; do not decref `e` separately—the result takes ownership).
- **`lean_io_result_is_ok(r)`** / **`lean_io_result_is_error(r)`** — Inspect the result.
- **`lean_io_result_get_value(r)`** / **`lean_io_result_get_error(r)`** — Get the payload (borrowed).
- **`lean_io_result_show_error(r)`** — Print error to stderr (e.g. after failed init).

*Usage in Lean:* Every `IO α`-returning extern returns one of these. See **§4** for examples and for building `IO.Error` values (e.g. `lean_mk_io_user_error`).

### 1.8 Closures and callbacks

- **`lean_alloc_closure(fun, arity, num_fixed)`** — Allocate a closure with C function pointer and fixed arguments.
- **`lean_apply_1(f, a1)`** … **`lean_apply_n`** — Call a Lean closure from C (arguments and return are owned).

*Usage in Lean:* Used when the runtime or C code needs to call back into Lean (e.g. event handlers, task continuations).

### 1.9 Tasks

- **`lean_task_spawn`**, **`lean_task_pure`**, **`lean_task_bind`**, **`lean_task_map`**, **`lean_task_get`** — Create and wait for `Task α`.
- **`lean_init_task_manager`**, **`lean_finalize_task_manager`** — Lifecycle for the task runtime.

*Usage in Lean:* The async IO and parallelism APIs in the standard library and runtime are built on these.

### 1.10 External objects

- **`lean_alloc_external(cls, data)`** — Wrap a C pointer in a Lean “external” object with a finalizer class.
- **`lean_get_external_data(o)`** — Get the pointer back.
- **`lean_register_external_class(finalize, foreach)`** — Register a class that implements finalization and optional GC traversal.

*Usage in Lean:* Used to represent handles (file descriptors, C pointers) as Lean values with correct cleanup. See **§7** for lifecycle, registering handlers, and an example (e.g. closing a file).

### 1.11 Nat, Int, and fixed-width numerics

- **Nat / Int** — **`lean_nat_add`**, **`lean_int_add`**, **`lean_usize_to_nat`**, **`lean_int64_to_int`**, **`lean_nat_big_*`**, **`lean_int_big_*`** for bignum cases. Small values use scalar encoding; large ones use heap objects.
- **UInt8 … UInt64, USize, Int8 … Int64, ISize** — Large families of primitives: **`lean_uint8_of_nat`**, **`lean_uint8_to_nat`**, **`lean_int8_to_int`**, arithmetic (**`lean_uint8_add`**, etc.), comparisons (**`lean_uint8_dec_eq`**, etc.). The naming pattern is consistent: *type_of_nat*, *type_to_nat*, *type_add*, *type_dec_eq*, etc.

*Usage in Lean:* `Init/Data/SInt/Basic.lean`, `Init/Data/ByteArray/Basic.lean`, and the rest of the numeric hierarchy call these via `@[extern]`. For FFI you often pass fixed-width integers unboxed (e.g. `int64_t`); when they are boxed, use the corresponding box/unbox or conversion helpers in `lean.h`.

### 1.12 Initialization, panic, and helpers

- **`lean_initialize`**, **`lean_initialize_runtime_module`**, **`lean_setup_args`** — One-time setup when embedding Lean. Module init functions return IO-like results; use **`lean_io_result_is_ok`** and **`lean_io_result_show_error`**.
- **`lean_panic`**, **`lean_internal_panic`** — Fatal errors.
- **IO error constructors** — **`lean_mk_io_user_error(str)`** builds a simple `IO.Error`; **`lean_mk_io_error_*`** (e.g. **`lean_mk_io_error_no_file_or_directory(path, errno, desc)`**) build structured `IO.Error` values. Use as the argument to **`lean_io_result_mk_error(...)`**. See **§4** for the errno → constructor table and examples.

*Usage in Lean:* The runtime and any C main that loads Lean call the init sequence; see the [reference on initialization](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html).

---

## 2. Simple non-IO externs (unboxed args/return)

### What can be passed unboxed at the FFI boundary

According to the Lean ABI, the following types are **passed and returned as plain C values** (unboxed) at the `@[extern]` boundary; your C function receives the natural C type, not `lean_object*`:

- **Fixed-width unsigned integers** — `UInt8`, …, `UInt64`, `USize` → C types `uint8_t`, …, `uint64_t`, `size_t`. (If the runtime representation would box them, they are unboxed at the FFI boundary.)
- **Fixed-width signed integers** — When not using a tagged encoding, types like `Int64` map to the corresponding C signed type (e.g. `int64_t`). Small signed integers may use a **tagged** representation; see below.
- **`Char`** — represented by `uint32_t`.
- **`Float`** — represented by **`double`**. Float is always unboxed at the FFI boundary.
- **`Float32`** — represented by **`float`** (when used at the boundary; see the [reference](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html) for the exact ABI).

All other types (**`Nat`**, **`Int`** (when boxed), **`String`**, and any inductive type) are passed and returned as **`lean_object*`** (boxed); you use the `lean_*` helpers to read or build them.

For pure functions that only use unboxed types, the C signature uses the C types directly (e.g. `double` for `Float`, `int64_t` for `Int64`).

**Lean side**

```lean
@[extern "my_add"]
def myAdd (a b : Int64) : Int64 := (a + b)
```

**C/C++ side**

```c
#include <stdint.h>
#include <lean/lean.h>

extern "C" int64_t my_add(int64_t a, int64_t b) {
  return a + b;
}
```

For small fixed-width integers the compiler may use a **tagged** representation. The standard library uses `@[extern "lean_int8_to_int", tagged_return]` (and similar) in `Init/Data/SInt/Basic.lean`; the C side then receives/returns the tagged encoding. For the exact mapping, see `lean.h` and the reference.

---

## 3. Borrowed arguments (`@&`)

By default, every `lean_object*` argument to an `@[extern]` function is **owned**: the C function receives a “virtual RC token” and must either pass it on (exactly once) to another consuming function or call `lean_dec`. For read-only or non-consuming use, mark the parameter as **borrowed** with `@&` so the caller keeps ownership and the callee must **not** decrement the reference count or treat the pointer as the sole owner. See **§1.2** for the ownership rules.

- **Lean:** prefix the *type* of the argument with `@&` (e.g. `@& ByteArray`, `@& String`).
- **C:** use the borrowed parameter type. In `lean.h`, owned parameters are often typed `lean_obj_arg` and borrowed ones `b_lean_obj_arg`. Do not call `lean_dec` (or `lean_dec_ref`) on borrowed arguments.

Borrowed objects may only be: passed to other non-consuming (borrowed) APIs, or converted to owned with `lean_inc` if you need to store or pass ownership. See the [reference subsection on borrowing](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html).

### Example: read-only inspection (stdlib-style)

From `Init/Data/ByteArray/Basic.lean`:

**Lean side**

```lean
@[extern "lean_byte_array_size"]
opaque ByteArray.size (b : @& ByteArray) : USize
```

**C side**

```c
size_t lean_byte_array_size(b_lean_obj_arg b) {
  return lean_sarray_size(b);
  /* do not lean_dec(b); caller owns b */
}
```

### Example: IO with borrowed path (stdlib-style)

`Init/System/IO.lean` uses borrowed `String` for file paths and similar:

**Lean side**

```lean
@[extern "lean_io_read_file"]
opaque readFile (path : @& String) : IO String
```

**C side**

```c
lean_object* lean_io_read_file(b_lean_obj_arg path) {
  char const* cpath = lean_string_cstr(path);
  /* ... read file ... */
  return lean_io_result_mk_ok(lean_mk_string(content));
  /* do not lean_dec(path); caller owns it */
}
```

Use `@&` for any argument that the external function only inspects or passes along without taking ownership. Return values and parameters of `@[export]` are always owned.

---

## 4. Returning values in `IO`

`IO α` is represented at the FFI boundary as an **owned** result: either success with a value of type `α` or failure. The C implementation must return a `lean_object*` that is either:

- **Success:** `lean_io_result_mk_ok(x)` — `x` is the payload (owned by the result; do not decref it separately).
- **Failure:** `lean_io_result_mk_error(e)` — `e` must be an **`IO.Error`** value. The result takes ownership of `e` (do not decref `e` separately). Build it with **`lean_mk_io_user_error(str)`** for a simple message, or with one of the **`lean_mk_io_error_*`** constructors for structured system errors (see below).

The Lean runtime and standard library use this pattern for all IO primitives (file, process, environment, etc.). On the Lean side you declare e.g. `opaque foo : IO T` or `opaque bar : IO Unit`; on the C side you always return one of these two constructors.

### Success with a value

**Lean side**

```lean
@[extern "my_get_message"]
opaque getMessage : IO String
```

**C/C++ side**

```c
lean_object* my_get_message(void) {
  return lean_io_result_mk_ok(lean_mk_string("Hello from C"));
}
```

### Success with `IO Unit`

The success payload for `IO Unit` is the `Unit` value: `lean_box(0)`.

**Lean side**

```lean
@[extern "my_flush"]
opaque flush : IO Unit
```

**C/C++ side**

```c
lean_object* my_flush(void) {
  fflush(stdout);
  return lean_io_result_mk_ok(lean_box(0));
}
```

### IO with owned arguments

If the Lean declaration has owned arguments (e.g. `path : String` without `@&`), the C function receives ownership of those arguments. You must consume each owned argument: either pass it to another consuming function (exactly once) or call `lean_dec_ref` (or `lean_dec`) before returning; do not leak references. See **§1.2** for the ownership rules.

**Lean side**

```lean
@[extern "my_write_file"]
opaque writeFile (path : String) (contents : String) : IO Unit
```

**C/C++ side**

```c
lean_object* my_write_file(lean_object* path, lean_object* contents) {
  FILE* f = fopen(lean_string_cstr(path), "w");
  if (!f) {
    lean_dec_ref(path);
    lean_dec_ref(contents);
    return lean_io_result_mk_error(lean_mk_io_user_error(lean_mk_string("open failed")));
  }
  fprintf(f, "%s", lean_string_cstr(contents));
  fclose(f);
  lean_dec_ref(path);
  lean_dec_ref(contents);
  return lean_io_result_mk_ok(lean_box(0));
}
```

### IO errors: `IO.Error` and `lean_mk_io_error_*`

The argument to **`lean_io_result_mk_error(e)`** must be a value of Lean’s **`IO.Error`** inductive type, not a raw `String`. Returning `lean_io_result_mk_error(e)` from an `IO` extern causes that error to be propagated on the Lean side (like a thrown exception in the `EIO` monad).

- **Simple message:** Use **`lean_mk_io_user_error(lean_mk_string("message"))`**. This builds `IO.Error.userError` in Lean. You own the string; the constructor consumes it.
- **Structured system errors:** Use the appropriate **`lean_mk_io_error_*`** from `lean.h` so that Lean code can pattern-match on the error kind (e.g. `noFileOrDirectory`, `permissionDenied`). Many of these take a path (owned), an error code (`uint32_t`, e.g. `errno`), and a description string (owned). See `lean.h` for full signatures.

**Errno / situation → C constructor (in `lean.h`):**

| errno / situation     | C function (typical use) |
|------------------------|---------------------------|
| `ENOENT` (no file/dir) | `lean_mk_io_error_no_file_or_directory(path, errno, desc)` |
| `EACCES`, `EPERM`      | `lean_mk_io_error_permission_denied(errno, desc)` or `..._file(path, errno, desc)` |
| `EEXIST`               | `lean_mk_io_error_already_exists(errno, desc)` or `..._file(path, errno, desc)` |
| `EINTR`                | `lean_mk_io_error_interrupted(path, errno, desc)` |
| `ENOMEM`               | `lean_mk_io_error_resource_exhausted(errno, desc)` or `..._file(path, errno, desc)` |
| `EBUSY`                | `lean_mk_io_error_resource_busy(errno, desc)` |
| `EINVAL`               | `lean_mk_io_error_invalid_argument(errno, desc)` or `..._file(path, errno, desc)` |
| `EPIPE`                | `lean_mk_io_error_resource_vanished(errno, desc)` |
| `ETIMEDOUT`            | `lean_mk_io_error_time_expired(errno, desc)` |
| Other / generic        | `lean_mk_io_user_error(lean_mk_string("..."))` or `lean_mk_io_error_other_error(errno, desc)` |

All `lean_mk_io_error_*` functions return an owned `lean_object*` (the `IO.Error` value); pass it directly to `lean_io_result_mk_error(...)`. For the `_file` variants, pass an owned path string; the function consumes it. Build `desc` with `lean_mk_string(strerror(errno))` or similar if you want a system message.

### Error case (simple message)

**Lean side**

```lean
@[extern "my_read_file"]
opaque myReadFile (path : @& String) : IO String
```

**C/C++ side (failure)**

```c
lean_object* my_read_file(b_lean_obj_arg path) {
  FILE* f = fopen(lean_string_cstr(path), "r");
  if (!f) {
    lean_object* err = lean_mk_io_user_error(lean_mk_string("file not found"));
    return lean_io_result_mk_error(err);
  }
  /* ... read and return lean_io_result_mk_ok(...) */
}
```

Initialization of Lean modules also returns an IO-like result. You check it with `lean_io_result_is_ok(res)` and report errors with `lean_io_result_show_error(res)`; see the [reference on initialization](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html).

---

## 5. Passing and returning Lean values (owned; `lean_object*`)

When the type is not unboxed at the ABI (e.g. `String`, `Nat`, `Int`, or a custom inductive), arguments and return values are `lean_object*` in C. **Owned** arguments: you receive a reference and must consume it (pass on once or `lean_dec_ref`); do not leak references. **Return:** you must return an owned value; the caller will decref it when done. See **§1.2** for the ownership rules.

If you only *read* an argument and do not pass it to another consumer, you have two options:

1. Declare it as **owned** (no `@&`): then in C you must call `lean_dec_ref(arg)` (or pass it along) before returning.
2. Declare it as **borrowed** (`@&`): then in C you use `b_lean_obj_arg` and must **not** call `lean_dec` on it.

**Lean side (owned parameter)**

```lean
@[extern "wrap_string"]
opaque wrapString (s : String) : String
```

**C side (correct ownership)**

```c
lean_object* wrap_string(lean_object* s) {
  char const* cstr = lean_string_cstr(s);
  lean_dec_ref(s);  /* we own s; consume the ref */
  /* ... build new string ... */
  return lean_mk_string(result);  /* caller will own the return value */
}
```

If the Lean type were `s : @& String`, you would **not** call `lean_dec_ref(s)` and would use `b_lean_obj_arg s` in C.

---

## 6. Reverse FFI: calling Lean from C (`@[export]`)

With **`@[export "symbol_name"]`** you expose a Lean declaration as a C symbol so that C (or C++) code can call into Lean. The C side declares the symbol with the same ABI as for `@[extern]`: the Lean type determines the C parameter and return types (see **§2** for unboxed types; otherwise `lean_object*`). **Parameters and return values of exported functions are always owned** at the boundary: when C calls the Lean function, C passes ownership of each argument to Lean (Lean consumes them); when the function returns, Lean passes ownership of the return value to C (C must decref it when done, unless it is an unboxed type).

### Lean side

Attach **`@[export "c_symbol_name"]`** to a `def` or `opaque`. The symbol name is the one C will use. Example (from the [reverse-ffi](https://github.com/leanprover/lean4/tree/master/tests/lake/examples/reverse-ffi) example):

```lean
@[export "my_length"]
def myLength (s : String) : UInt64 :=
  s.length.toUInt64
```

You can also export functions that return `IO α` or other types; the C signature will be the ABI translation of the Lean type (e.g. `IO α` → return type `lean_object*` for the IO result).

### C side: declaration and call

In C you declare the symbol with the ABI-matching signature, then call it after **initializing the Lean runtime and the module** that contains the export. Exported symbols are only valid after the module initializer has been run.

**Declaration (e.g. in a header or at top of `.c`):**

```c
#include <stdint.h>
#include <lean/lean.h>

extern uint64_t my_length(lean_obj_arg s);
```

Here `String` is owned (one argument), and `UInt64` is unboxed so the return type is `uint64_t`. For a function returning `IO String` you would declare e.g. `extern lean_object* my_lean_io_action(lean_obj_arg x);` and the caller would treat the return value as an owned IO result (e.g. check `lean_io_result_is_ok`, then decref).

**Initialization (once before any call into Lean):**

```c
extern void lean_initialize_runtime_module(void);
extern void lean_initialize(void);
extern void lean_io_mark_end_initialization(void);
extern lean_object* initialize_YourPkg_YourModule(uint8_t builtin);

/* In main or startup: */
lean_initialize_runtime_module();
lean_initialize();
uint8_t builtin = 1;
lean_object* res = initialize_YourPkg_YourModule(builtin);
if (!lean_io_result_is_ok(res)) {
  lean_io_result_show_error(res);
  lean_dec(res);
  return 1;  /* do not call into Lean */
}
lean_dec_ref(res);
lean_io_mark_end_initialization();
```

Replace `YourPkg_YourModule` with your package and module name (e.g. `rffi_RFFI` for package `rffi`, module `RFFI`). See the [reference on initialization](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html).

**Calling the exported function:**

```c
lean_object* s = lean_mk_string("hello!");
uint64_t l = my_length(s);   /* C passes ownership of s to Lean; Lean consumes it. Do not use s or decref(s) after. */
printf("length: %lu\n", (unsigned long)l);
```

C constructed `s` and passed it to `my_length`; the Lean function receives ownership and consumes it, so C must not use `s` or call `lean_dec_ref(s)` after the call. The return value `l` is unboxed so there is nothing to decref.

### Summary

| Direction      | Attribute       | Who implements | Who calls   |
|----------------|-----------------|----------------|------------|
| C → Lean (call C from Lean) | `@[extern "sym"]` | C/C++          | Lean code  |
| Lean → C (call Lean from C) | `@[export "sym"]` | Lean           | C/C++ code |

For reverse FFI you build the Lean library (e.g. as a shared library), link your C program with it and the Lean runtime, run the module initializer, then call the exported symbol. The [reverse-ffi](https://github.com/leanprover/lean4/tree/master/tests/lake/examples/reverse-ffi) example in the Lean 4 repo shows a minimal setup with a Makefile and `main.c`.

---

## 7. External objects: lifecycle and finalization

**External objects** let you wrap a C/C++ resource (e.g. a file handle, a pointer) in a Lean value whose **lifetime is tied to the Lean value**. When no Lean reference to the wrapper remains, the runtime calls your **finalizer** so you can close or free the resource. You don’t have to call “close” from Lean—the GC does it when the value is no longer needed.

### Registering a class (once)

Before creating any external object of a given kind, you **register** a class that describes how to finalize (and optionally how to traverse nested Lean objects):

- **`lean_register_external_class(finalize, foreach)`** — Returns a `lean_external_class*` to use with **`lean_alloc_external`**. Call it once per “kind” of resource (e.g. once for file handles).
- **`finalize`** has type `void (*)(void *)`. The runtime calls `finalize(data)` when the external object is collected. Use it to close the file, free memory, release the handle, etc. You must not access the Lean runtime in the finalizer (no alloc, no decref of other Lean objects).
- **`foreach`** has type `void (*)(void *, b_lean_obj_arg)`. The runtime uses it to traverse **nested** `lean_object*` fields inside your C struct so the GC can see them. If your wrapped resource does **not** store any Lean objects, pass **`NULL`** (or a no-op function). If it does store `lean_object*` fields, you must call the provided function on each of them.

### Creating and using wrapped resources

- **Wrap:** **`lean_alloc_external(cls, data)`** — Allocates a Lean external object. `data` is your C pointer (e.g. `FILE*`); you “give” it to Lean—the finalizer will receive it when the object is collected. Typically `data` is something you allocated or opened (e.g. `fopen`); the finalizer will close/free it.
- **Unwrap:** **`lean_get_external_data(o)`** — Returns the `void*` you stored. Use it in other externs that operate on the handle (e.g. read from the file). The handle is only valid while the Lean object exists; do not use it after the object is collected.
- **Replace data:** **`lean_set_external_data(o, data)`** — Updates the stored pointer (e.g. if you close and reopen). See `lean.h` for copy-on-write behavior when the object is shared.

### Example: file handle with automatic close

Wrap a `FILE*` so that when the Lean value is dropped, the file is closed via `fclose`.

**Lean side**

```lean
opaque FileHandle : Type

@[extern "my_open_file"]
opaque openFile (path : @& String) : IO FileHandle

@[extern "my_read_line"]
opaque readLine (h : @& FileHandle) : IO String
```

**C side**

```c
#include <stdio.h>
#include <lean/lean.h>

static void file_finalize(void* ptr) {
  FILE* f = (FILE*)ptr;
  if (f) fclose(f);
}

static lean_external_class* g_file_class = NULL;

static lean_external_class* get_file_class(void) {
  if (g_file_class == NULL)
    g_file_class = lean_register_external_class(file_finalize, NULL);  /* no nested Lean objects */
  return g_file_class;
}

lean_object* my_open_file(b_lean_obj_arg path) {
  FILE* f = fopen(lean_string_cstr(path), "r");
  if (!f)
    return lean_io_result_mk_error(lean_mk_io_user_error(lean_mk_string("open failed")));
  lean_object* h = lean_alloc_external(get_file_class(), f);
  return lean_io_result_mk_ok(h);
}

lean_object* my_read_line(b_lean_obj_arg h) {
  FILE* f = (FILE*)lean_get_external_data(h);
  char buf[256];
  if (!fgets(buf, sizeof(buf), f))
    return lean_io_result_mk_error(lean_mk_io_user_error(lean_mk_string("read failed")));
  return lean_io_result_mk_ok(lean_mk_string(buf));
}
```

When the Lean value of type `FileHandle` is no longer referenced (e.g. it goes out of scope and is not stored anywhere), the runtime will call `file_finalize` with the `FILE*`, and the file is closed. The Lean code never calls “close” explicitly.

For a C++ struct that needs `delete` in the finalizer and has no Lean fields, see the [foreign test](https://github.com/leanprover/lean4/tree/master/tests/compiler/foreign) (`myfuns.cpp`). For handles in the Lean runtime (e.g. libuv), search for `lean_alloc_external` and `lean_register_external_class` in the Lean 4 repo.

---

## 8. Scalar arrays (ByteArray, FloatArray) on the C side

The runtime represents **scalar arrays** (packed elements, no pointers) as **`LeanScalarArray`** (tag 248). **ByteArray** and **FloatArray** are the only two *named* scalar array types in Lean; both use this representation and have dedicated C helpers in `lean.h`. For other element sizes you use the **generic sarray** API and index manually.

### Three layers

- **Generic sarray** — **`lean_sarray_size(o)`**, **`lean_sarray_cptr(o)`** → `uint8_t*`, **`lean_sarray_elem_size(o)`**, **`lean_sarray_capacity(o)`**, **`lean_alloc_sarray(elem_size, size, capacity)`**. There are no typed get/set helpers; use the byte pointer and `elem_size` to compute offsets (e.g. for `double`: `((double*)lean_sarray_cptr(o))[i]`). See the comment in `lean.h`: “Remark: expand sarray API after we add better support in the compiler.”
- **ByteArray** — Element size 1. **`lean_byte_array_size`**, **`lean_byte_array_uget(a, i)`** / **`lean_byte_array_uset(a, i, v)`**, **`lean_byte_array_push`**, **`lean_mk_empty_byte_array(capacity)`**, **`lean_alloc_sarray(1, size, capacity)`**. Stdlib: `Init/Data/ByteArray/Basic.lean`.
- **FloatArray** — Element size `sizeof(double)`. **`lean_float_array_size`**, **`lean_float_array_cptr(a)`** → `double*`, **`lean_float_array_uget`** / **`lean_float_array_uset`**, **`lean_float_array_push`**, **`lean_mk_empty_float_array(capacity)`**, **`lean_alloc_sarray(sizeof(double), ...)`**.

### Accessing elements

- **ByteArray / FloatArray:** Use **`lean_byte_array_uget`** / **`lean_byte_array_uset`** and **`lean_float_array_uget`** / **`lean_float_array_uset`** (all in `lean.h`). For borrowed arrays use `b_lean_obj_arg` and do not decref.
- **Generic sarray:** Read/write via **`lean_sarray_cptr(o)`** and **`lean_sarray_elem_size(o)`** (e.g. `memcpy` or index with the correct stride). The runtime does this in `object.cpp` (e.g. `lean_byte_array_mk`, `lean_float_array_push`).

### Allocating and returning scalar arrays

To create a scalar array in C and return it to Lean (e.g. as `IO ByteArray`):

1. **Allocate:** **`lean_alloc_sarray(elem_size, size, capacity)`** — `size` is the logical length; `capacity` must be ≥ `size`. For ByteArray use `elem_size = 1`; for FloatArray use `sizeof(double)`.
2. **Fill:** Use **`lean_sarray_cptr(r)`** (or **`lean_float_array_cptr(r)`** for FloatArray) and write into the buffer. If the logical length is less than capacity (e.g. after a read), set **`lean_to_sarray(r)->m_size = n`**.
3. **Return:** Return the object (e.g. **`lean_io_result_mk_ok(r)`**). The caller receives ownership.

**Example (receive into ByteArray, return to Lean):** allocate with **`lean_alloc_sarray(1, 0, maxBytes)`**, pass **`lean_sarray_cptr(buf)`** and length to C (e.g. `recv(fd, lean_sarray_cptr(buf), maxBytes, 0)`), set **`lean_to_sarray(buf)->m_size = recvBytes`**, then return **`lean_io_result_mk_ok(buf)`**. See the [socket.lean](https://github.com/hargonix/socket.lean) `Socket.recv` implementation. The runtime also does this in **`lean_string_to_utf8`** (alloc sarray, `memcpy`, return).

### Using an array as a C buffer (pointer + length)

When C expects a `void*` buffer and a size (e.g. `send`, `read`), pass **`lean_sarray_cptr(buf)`** and **`lean_sarray_size(buf)`**. Do not decref a borrowed buffer; use **`b_lean_obj_arg`** for the parameter. Example (send): **`send(fd, lean_sarray_cptr(buf), lean_sarray_size(buf), 0)`**. Again, socket send/recv in [socket.lean](https://github.com/hargonix/socket.lean) are good references.

### Set operations and shared vs. exclusive arrays

- **Official set API (**`lean_byte_array_uset`**, **`lean_float_array_uset`**):** These helpers in `lean.h` implement **copy-on-write**. They check **`lean_is_exclusive(a)`**; if the array is shared they copy first (e.g. **`lean_copy_byte_array(a)`**), then mutate the copy. So you may call them on shared arrays; you must use the **return value** (the possibly new array), not assume in-place update.
- **Direct writes to the buffer:** If you write through **`lean_sarray_cptr(a)`** (e.g. `((uint8_t*)lean_sarray_cptr(a))[i] = x`) without using the `*_uset` API, you **must** ensure the array is **exclusive** (e.g. **`lean_is_exclusive(a)`** true, or you have just allocated/copied it). Otherwise you mutate shared data and can break immutability or cause races. When in doubt, use the official set API or copy first (**`lean_copy_byte_array`** / **`lean_sarray_ensure_exclusive`** in the runtime).

---

## 9. Boxing and unboxing (FFI helpers)

Quick reference (see `lean.h` for the full API). See **§2** for which types are passed unboxed at the FFI boundary.

| Lean type   | C read / create                    | Notes |
|------------|-------------------------------------|-------|
| `USize`    | `lean_box_usize`, `lean_unbox_usize` |       |
| `Unit`     | `lean_box(0)`                        | single constructor, no fields |
| `String`   | `lean_string_cstr`, `lean_mk_string` | `lean_mk_string` returns owned |
| `Nat`/`Int`| `lean_is_scalar`, `lean_unbox`, `lean_box` | bignum or scalar encoding |
| `Float`    | `lean_box_float`, `lean_unbox_float` | At FFI boundary: passed as `double`. Use box/unbox when building or reading heap values from C. |
| `Float32`  | `lean_box_float32`, `lean_unbox_float32` | At FFI boundary: passed as `float`. |
| Arrays     | `lean_sarray_*`, `lean_byte_array_*`  | **§8** for scalar arrays; [Array FFI](https://lean-lang.org/doc/reference/latest/find/?domain=Verso.Genre.Manual.section&name=array-ffi) |

See **§1.3** for the general meaning of boxing/unboxing and the main groups in `lean.h`. Unsigned or small int types may be boxed in the runtime; the ABI then passes them as `lean_object*` and you use the corresponding box/unbox helpers. The reference and `lean.h` are the authority.

---

## 10. Lake: linking C/C++ and using `@[extern]`

- Implement the external symbols in `.c` or `.cpp` files; include `lean/lean.h`. Get the include path from `lean --print-libdir` (e.g. `$(lean --print-libdir)/include`).
- Compile to object files with the same conventions as the Lean toolchain (e.g. `-fPIC` for shared libraries).
- Attach the object files to your `lean_lib` (e.g. `moreLinkObjs := #[my_ffi.o]` in Lake).
- For the interpreter and `#eval` to resolve `@[extern]` symbols, the module must be available as a shared library (e.g. `precompileModules := true` or a shared facet) and loaded appropriately. See the [reference on @[extern] in the interpreter](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html) and the Lake documentation.

---

## 11. Where to look in the Lean 4 tree

| Topic            | Location |
|------------------|----------|
| **Borrowed args**| `Init/Data/ByteArray/Basic.lean` (`@& ByteArray`), `Init/System/IO.lean` (`@& String` for paths, etc.) |
| **Scalar arrays (ByteArray, FloatArray)** | **§8** of this guide; runtime `object.cpp`; [socket.lean](https://github.com/hargonix/socket.lean) (send/recv buffers) |
| **IO results**   | Search for `lean_io_result_mk_ok`, `lean_io_result_mk_error` in the Lean 4 repo; runtime and `Init/System/IO.lean` |
| **IO errors (errno → constructor)** | **§4** of this guide |
| **Numerics / tagging** | `Init/Data/SInt/Basic.lean` (`tagged_return`, small int externs) |
| **ABI and types**| [FFI reference](https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html), [inductive representation](https://lean-lang.org/doc/reference/latest/find/?domain=Verso.Genre.Manual.section&name=inductive-types-ffi), `lean.h` |
| **Reverse FFI (`@[export]`)** | [reverse-ffi example](https://github.com/leanprover/lean4/tree/master/tests/lake/examples/reverse-ffi), **§6** of this guide |

This guide is a practical summary; for the exact ABI, lifecycle rules, and edge cases, rely on the official reference and `lean.h`.
