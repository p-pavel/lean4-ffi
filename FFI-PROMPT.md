# Prompt: Reproducing or Updating `FFI.md`

Use this document when you need to **recreate `FFI.md` from scratch** (e.g. after a major Lean change) or **update it for a new Lean version**. It encodes the knowledge and conventions used while building the guide.

---

## Purpose of `FFI.md`

- **Practical Lean 4 FFI guide**: purpose-oriented, with Lean and C/C++ sides for each pattern.
- **Project-independent**: no references to this repo’s modules or file paths; examples use generic names (`my_add`, `my_open_file`, etc.).
- **Covers both directions**: Lean calling C (`@[extern]`) and C calling Lean (`@[export]`).
- **Not the authority**: the official reference and `lean.h` are. The guide simplifies discovery; when in doubt, defer to them.
- **Version-bound**: written for a specific Lean 4 version (e.g. 4.27.0). Update the version in the opening disclaimer when updating the guide.

---

## Authoritative sources to use

When writing or updating the guide, base content on:

1. **Official FFI reference**  
   https://lean-lang.org/doc/reference/latest/Run-Time-Code/Foreign-Function-Interface.html  
   - ABI: owned vs borrowed, unboxed types, IO representation.  
   - Check for new sections or renames when updating.

2. **`lean.h`**  
   - In installation: `$(lean --print-libdir)/include/lean/lean.h`  
   - In repo: Lean 4 `src/runtime/` (or equivalent) and include path.  
   - Use for: exact function names, parameter types (`lean_obj_arg`, `b_lean_obj_arg`), `lean_io_result_*`, `lean_mk_io_error_*`, `lean_register_external_class`, boxing/unboxing APIs.

3. **Lean standard library (stdlib)**  
   - `Init/Data/ByteArray/Basic.lean` — `@& ByteArray`, `lean_byte_array_size`, etc.  
   - `Init/System/IO.lean` — `@& String` for paths, IO primitives, error handling.  
   - `Init/Data/SInt/Basic.lean` — fixed-width integers, `tagged_return`, small-int externs.  
   - Use for: real `@[extern]` names, borrowed args, IO result patterns.

4. **Lean 4 repository examples**  
   - `tests/lake/examples/ffi` — C/Lean `@[extern]` setup.  
   - `tests/lake/examples/reverse-ffi` — `@[export]`, init sequence, C calling Lean.  
   - `tests/compiler/foreign` — external objects, finalizers (e.g. `myfuns.cpp`).  
   - Use for: build layout, init order, symbol names, external class registration.

5. **Doc links**  
   - Reference “find” URLs (e.g. `array-ffi`, `inductive-types-ffi`) can change with doc rebuilds. When updating, **recheck every external URL** in `FFI.md`; replace broken ones with stable anchors or “see FFI reference” + section name.

---

## Structure of `FFI.md` (section list)

Keep this section order and numbering. After edits, **verify there are no duplicate section numbers** (e.g. two “## 8”); renumber sequentially (8, 9, 10, …).

1. **What `lean.h` contains** — API groups (object model, RC, boxing, constructors, strings, arrays, IO results, closures, tasks, external objects, numerics, init/panic). Subsections 1.1–1.12. Each group: short description + “*Usage in Lean:*” pointing to stdlib/runtime.
2. **Simple non-IO externs** — Unboxed args/return; list of unboxed types (incl. `Float` as `double`); small example (`my_add` Int64).
3. **Borrowed arguments (`@&`)** — Ownership rule; Lean `@&` and C `b_lean_obj_arg`; stdlib examples (ByteArray.size, readFile).
4. **Returning values in `IO`** — `lean_io_result_mk_ok` / `lean_io_result_mk_error`; `IO Unit` = `lean_box(0)`; owned args and consuming refs; **IO errors**: `lean_io_result_mk_error(e)` expects **`IO.Error`**, not raw `String` — use `lean_mk_io_user_error(lean_mk_string("..."))` or `lean_mk_io_error_*`; errno → constructor table; example failure path.
5. **Passing and returning Lean values (owned)** — `lean_object*`, consume owned args, return owned; when to use `@&` vs owned.
6. **Reverse FFI (`@[export]`)** — Lean exposes symbol; C declares and calls; init sequence (lean_initialize_runtime_module, lean_initialize, module init, lean_io_mark_end_initialization); summary table C→Lean vs Lean→C.
7. **External objects: lifecycle and finalization** — Register class (finalize, foreach); wrap/unwrap; **example: file handle** with automatic `fclose` in finalizer (Lean: `FileHandle`, `openFile`, `readLine`; C: `lean_register_external_class`, `lean_alloc_external`, `lean_get_external_data`).
8. **Scalar arrays (ByteArray, FloatArray) on the C side** — Generic sarray vs ByteArray vs FloatArray; accessing elements (uget/uset, lean_sarray_cptr); allocating and returning (lean_alloc_sarray, set m_size, return); using array as C buffer (lean_sarray_cptr + lean_sarray_size); set and shared vs exclusive (copy-on-write in *_uset; direct writes only when exclusive). See §1.6, runtime object.cpp, socket.lean.
9. **Boxing and unboxing (FFI helpers)** — Quick reference table (USize, Unit, String, Nat/Int, Float, Float32, Arrays); pointer to §2 for unboxed-at-boundary; pointer to §1.3; §8 for scalar arrays.
10. **Lake: linking C/C++ and using `@[extern]`** — Where to put C/C++ code, include path, object files, `moreLinkObjs`, shared library / `precompileModules` for interpreter and `#eval`.
11. **Where to look in the Lean 4 tree** — Table: topic → stdlib path or doc link; include §4, §6, §8 for in-guide refs.

---

## Conventions to follow

- **Examples**: Use generic names (`my_add`, `my_open_file`, `my_read_line`, `my_length`) and C-style snippets (or C++ with `extern "C"` where relevant). No project-specific module or path names.
- **Cross-references**: Use **§N** for section N (e.g. “See **§4**”). After renumbering, grep for `§[0-9]` and fix any that point to the wrong section.
- **Ownership**: Always state for C: owned args must be consumed (or `lean_dec_ref`); borrowed (`@&`) must not be decref’d. Mention `lean_obj_arg` vs `b_lean_obj_arg` where relevant.
- **IO errors**: Never show `lean_io_result_mk_error(lean_mk_string(...))`; the argument must be an `IO.Error` value (e.g. `lean_mk_io_user_error(lean_mk_string("..."))`).
- **Float at FFI boundary**: State explicitly that `Float` is passed as `double` (unboxed). List all unboxed types in §2.
- **Disclaimer**: Keep the opening “About this guide” paragraph and the “Authoritative sources” list; update the Lean version when targeting a new release.

---

## What to recheck when updating for a new Lean version

1. **ABI and reference**  
   - Re-read the official FFI reference for the new version.  
   - Check for changes in: owned/borrowed convention, unboxed type list, representation of `IO`/`IO.Error`, initialization sequence.

2. **`lean.h`**  
   - Diff or skim the new `lean.h` for: renames, new `lean_io_result_*` or `lean_mk_io_error_*` functions, changes in `lean_register_external_class` or external object API, boxing/unboxing helpers.

3. **Stdlib**  
   - `Init/Data/ByteArray/Basic.lean`, `Init/System/IO.lean`, `Init/Data/SInt/Basic.lean`: confirm extern names and signatures still match the guide (e.g. `lean_byte_array_size`, `@& String` for paths).

4. **Repo examples**  
   - Re-run or skim `tests/lake/examples/ffi`, `tests/lake/examples/reverse-ffi`, `tests/compiler/foreign` for the new tree; adjust any paths, init order, or symbol names cited in the guide.

5. **Links**  
   - Open every URL in `FFI.md` (reference, find/?domain=…, GitHub). Fix or replace broken links.

6. **Section numbering**  
   - Ensure sections are numbered 1–11 (or current end) with no duplicate numbers. Update any **§N** references if sections were added or removed.

7. **Version in disclaimer**  
   - Set the “written with **Lean 4.x.y**” (or similar) in the first paragraph to the target version.

---

## Pitfalls (known fixes)

- **Duplicate section numbers**: There were two “## 8” in an earlier draft. Always number sections sequentially (8, 9, 10) and grep for `^## [0-9]` to verify.
- **IO.Error vs String**: `lean_io_result_mk_error` takes an `IO.Error` value. Use `lean_mk_io_user_error(lean_mk_string("msg"))` for simple errors; use `lean_mk_io_error_*` for structured system errors (see errno table in §4).
- **Init block in reverse FFI**: On error, the example uses `lean_dec(res)` before returning; on success, `lean_dec_ref(res)`. Keep this pattern consistent with `lean.h` and the reference.
- **External object example**: The file-handle example uses borrowed `path` and `h` (`@& String`, `@& FileHandle`); C side uses `b_lean_obj_arg` and must not decref them. Finalizer must not call Lean runtime (no alloc/decref).

---

## Validation checklist

Before considering the guide done (new or updated):

- [ ] All external links open and point to the right place.
- [ ] Section headings are unique and numbered 1 through 11 (or current end).
- [ ] Every **§N** reference points to the correct section.
- [ ] No project-specific names (e.g. `P1`, `Glue`) in examples.
- [ ] IO error examples use `lean_mk_io_user_error` or `lean_mk_io_error_*`, never raw `lean_mk_string` as the error payload.
- [ ] Unboxed types in §2 explicitly include `Float` as `double` and any other types that are unboxed at the boundary.
- [ ] Disclaimer and “Authoritative sources” are present; version number is set if targeting a specific release.
