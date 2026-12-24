# Gotchas

Non-obvious failure modes: Ghidra behaviour, this server's transaction model, and RE practice.
Read this when a tool behaves unexpectedly. Promote durable rules into SKILL.md.

## Transactions, batch and execute

- **One failing op discards the whole batch.** That is the point, but it means a single
  phantom variable or stale name costs every other edit in the batch. The error carries
  `op_index`, `tool` and `error_type`: fix that op and resend. `dry_run=true` checks a plan
  without keeping anything.
- **A renamed symbol's old name is gone inside the same batch.** `FUN_00401000` used as an
  address after `rename_function` fails with `NotFound`. Use `"$N.address"` from the rename.
- **`$N` must point backwards.** A reference to the current or a later op fails with
  `InvalidReference`. A whole-string `"$N.path"` keeps the JSON type (int stays int);
  `"${N.path}"` inside a longer string becomes text.
- **Refused inside batch (`InvalidOp`)**: `open_database`, `close_database`,
  `save_database`, `wait_for_analysis`, `undo`, `redo`, `run_auto_analysis`,
  `reanalyze_range`, `set_image_base`, `run_ghidra_script`, `list_targets`, and the meta
  tools. Most of these are also missing from `tools.<name>` inside `execute` (AttributeError).
  Call them on their own.
- **`revision` moves on every transaction, including rolled-back ones.** Take the revision
  from your latest result (success or error), not from an earlier read, before passing
  `if_revision`.
- **`operation_id` replays only successful writes.** A retry with the same id after a failure
  runs again. Results of the last 256 successful writes are kept per worker.
- **`execute` timeout is checked between Python lines.** One long Java call (a decompile of a
  huge function, a big memory scan) can overrun `timeout_s`. Break long work into Python-level
  loops.
- **`execute` returns `str()` of Java objects.** Build plain dicts, lists, ints and strings
  yourself. Java `byte` values are signed in Python: `b & 0xFF`.
- **`execute` output caps**: stdout 64 KiB, result 256 KiB (`truncated` says so). Return
  counts and the first N items, not everything.
- **`run_ghidra_script(timeout_s=...)` stops a Python script at its next line, but a Java
  script only where it checks the monitor** (`monitor.checkCancelled()` or a Ghidra API that
  takes it). A Java loop that never checks runs on and blocks that database. A timeout rolls
  the script's changes back.
- **Nothing is on disk until `save_database`.** Batches, execute and scripts change the open
  program only. `close_database` saves by default.

## Version Tracking

- **Opening or closing a Version Tracking session clears the target's undo history.**
  Ghidra joins the session to the program's transactions; `version_track`,
  `auto_version_track` and `match_functions(algorithm="vt"|"bsim")` report
  `undo_history_cleared`. Undo what you want undone first.
- **While a session is open, one undo step covers the program and the session**: undoing an
  apply reverts the copied markup and the accepted statuses together.
- **The source is read as last saved.** Unsaved edits in the source database are invisible to
  VT; `version_track` refuses (`UnsavedSource`) unless `save_source=true`.
- **Similarity scores are per correlator.** Exact and symbol-name correlators give 1.0; the
  reference correlators give less even for unchanged code. Compare scores within one
  correlator, and use `view="best"` for the merged one-to-one pairs.
- **A tool call that never returns**: restart the server with `GHIDRA_MCP_STALL_DUMP_S=<seconds>`
  and `RE_MCP_LOG_DIR=<dir>`; a call running that long writes every Python and Java thread's
  stack (with lock owners) to the worker's log. Do not use `jcmd` on a worker: the JVM prints
  its dump on stdout, which is the MCP channel, and the worker is lost.
- **Identical bodies cannot be told apart by body.** Two functions with the same code (two
  `*_end` cleanup routines) can be swapped by any body-based matcher, BSim included. Check
  names, callers or data references for such pairs.

## Decompiler variable edits

- **A wider type can silently delete a neighbouring stack variable** (measured, Ghidra 12.0):
  retyping a 4-byte local to 8 bytes over its neighbour keeps the edit and removes the
  neighbour. `edit_decompiler_variables` refuses with `EditDisplaced` unless
  `allow_displace=true`; it reads every edit back and reports what did not hold.
- **Decompiler storage strings are not unique** (two variables can both be `RBP:8`, several
  flags `ZF:1`). Address variables by name, or by storage plus the first-use address.

## Types and prototypes

- **`uint8_t`, `size_t` and SDK typedefs fail to parse** unless a type archive defines them:
  `int f(uint8_t *buf, size_t len)` raises a C ParseException; `int f(byte *buf, uint len)`
  works. Use Ghidra builtins.
- **Plate comments survive `set_function_prototype`** on this server (measured). Older notes
  that a prototype change wipes plate comments do not apply here.
- **Re-read locals after a prototype change.** It re-runs the decompiler; take local names
  from a fresh `list_decompiler_variables`, not from one read before the change.
- **The decompiler's display type can differ from the stored type.** Trust
  `list_decompiler_variables`, and set types explicitly.
- **`apply_type_at_address` needs the exact, case-sensitive type name**; `set_type` accepts C
  spellings (`char *`, `unsigned short`) and matches names case-insensitively.
- **Deleting a type that is still used is refused** (`TypeInUse`, with the uses listed):
  Ghidra would silently turn every use (data, return types, parameters, locals, members,
  typedefs) into `undefined`. Retype the uses first, or pass `force=true` and read
  `replaced_uses`.

## Wrongly non-returning callees

The "Non-Returning Functions - Discovered" analyzer marks a callee `noreturn` when enough
of its call sites look like dead ends (an error path, a call followed by padding). Every
call to it then loses its fall-through, and the code after each call is left undefined or
cleared: handlers vanish, functions end early, `find_code_gaps` grows. Symptom: a call with
no fall-through edge, no `ret` or epilogue after it, and a callee that plainly returns.

Fix: `set_function_flags(address=<callee>, noreturn=false)`, then
`clear_flow_and_repair(address=<a call site>)` to rebuild the code it cut off (one undo
step). On a fresh import of a binary where this keeps happening, turn the analyzer off
first: `configure_analyzer(name="Non-Returning Functions - Discovered", enabled="off")`,
then `run_auto_analysis`.

## Switches in Rust and LLVM PIC code

- A `jmp reg` with no or few targets (`get_switch_info` num_cases 0-2), "Could not recover
  jumptable", or a function that fails with "Bad instruction count exceeded" is usually a
  relative jump table Ghidra did not bound (Rust enum switches have no bounds check).
  Run `recover_jump_tables` before documenting the function, or the documentation
  covers only the cases Ghidra found.
- An empty `get_switch_info` does not mean the decompiler failed: Ghidra's switch analyzer
  often writes no references for switches decompile_function recovers itself. The tool
  checks with the decompiler before overriding (`override="auto"`).
- The C of a switch can show code of other functions although the jump's references are
  right: the decompiler ignores references and measures an unbounded table itself, often
  into the next table. The same `recover_jump_tables` call overrides those
  (`decompiler: over_read`).
- **Run `repair_got_flow` again after `recover_jump_tables`** in a no-PLT binary. The
  cases it makes code can hold new calls and tail jumps through GOT slots.
- A table never leads out of the jump's own function, so its length also ends at the
  jump's unwind entry (`.eh_frame`). The exception is a case GCC moved to `foo.cold`,
  which has an entry of its own: it counts as a case when it is in the same stack state
  as the jump, and the false `foo.cold` function is removed (`reason` says so). Without
  `.eh_frame` neither check applies.
- A skipped table's `reason` names the entry and address in the way. A table reported
  `applied` with "ends at entry N" was cut there: compare N with the source or the bound.
- AArch64 tables hold 1-, 2- or 4-byte offsets, scaled by 4, from a code address of their
  own (`adr xB, L; ldrb wO,[xT,xI]; add xB,xB,xO,lsl #2; br xB`). The same tool recovers
  them. A guessed length (`next_reference`) is harder to check by eye than on x86-64: a
  junk byte times 4 still leads into the same function. `length_rule: classes` is a
  two-level table (printf-like format parsers), and exact.

## Computed goto (interpreters, regex engines)

`mov rax,[rbx]; jmp rax` repeated all over one function, each time with "Could not recover
jumptable", is threaded code: every bytecode instruction holds the address of its handler.
No table or index is at the jump (or an indexed one, `ldr x,[t,i,lsl #3]; br x`, whose
handlers are then the run of pointers at `t`). `recover_jump_tables` takes the labels from data
(pointers into the middle of that function, `length_rule: labels`), so the handlers join
the function and every dispatch jump references all of them. Only one jump gets a
decompiler override: the C shows one switch over all handlers, and each handler ends in an
indirect call, which is the next dispatch. Do not override the rest by hand; with
dozens of handlers the decompiler then times out.

A large interpreter can also exhaust memory during auto-analysis: "Decompiler Switch
Analysis" decompiles pieces of the loop side by side, one process per core, and each took
3.4 GB on CPython 3.11. Before analysing such a binary, open it without auto-analysis, call
`configure_analyzer(name="Decompiler Switch Analysis", enabled="off")`, then
`run_auto_analysis`, and let `recover_jump_tables` find the switches.

## Calls through GOT slots (Rust, `-fno-plt`)

Code built without a PLT calls even its own functions through a GOT slot: `call [slot]`
/ `jmp [slot]` on x86-64, `adrp; ldr xN, [xN, #off]; blr / br xN` on AArch64. The
decompiler resolves such a call's target only after it has followed the flow, so:

- A call to a noreturn function (Rust's panic and bounds-check helpers) falls through
  into whatever follows, usually the next function: the C shows that function's code
  after the call, or the whole decompile fails with "Bad instruction count exceeded".
  Marking the callee noreturn does not help on its own.
- A tail jump through a slot reads as a one-entry switch and the callee's code is
  spliced in.
- Ghidra grows the caller's body over code it reaches that way, so another function's
  entry ends up inside it, and noreturn never propagates through the GOT (a function
  whose only exit is `jmp [slot of abort]` stays unmarked).

Signs: `get_xrefs_to` on a panic helper shows hundreds of COMPUTED_CALL callers; decompiled
C continues after a call to a `panic`/`index` helper; `decompile_function` fails with "Bad
instruction count exceeded" in a function with no big switch. Fix: `repair_got_flow`
(whole program, one undo step; `verify=true` reports `failed_before`, `decompiles_now`,
`spliced_before`, `spliced_after`). Run `recover_jump_tables` first: a stored switch
override that moves to another function goes with its jump.

On AArch64 the register that held the target would show as an extra argument of the
repaired call, so the tool gives the call a call-site prototype with the arguments the
callee itself uses (`arguments_set`; `list_call_prototypes` shows them). When the callee's
real prototype is known, `set_function_prototype` on it replaces them all. Do not run
Decompiler Parameter ID for this: a committed prototype also changes the calls inside that
function, and on a measured library it spoiled more calls than it fixed.

A function that starts in the middle of a string or other data, and "fails with no pcode",
comes from the same missing noreturn: constant propagation carried the panic's argument
into the next function. The tool removes these (`false_functions`).

Measured on a large Rust binary (x86-64, 23,000 functions): before, 74 functions failed to
decompile and 3,172 showed code from outside their body; after one call, 4 and 321.

## Conditional tail calls and merged functions

`jcc f` to another function is a tail call that Ghidra leaves a jump (it converts only
`jmp f`), so f's code is decompiled into the caller. A followed jump can also put a whole
function inside another one's body: its entry has callers but no function.

Fix: `repair_tail_jumps` (ELF with `.eh_frame`; whole program, one undo step), after
`repair_got_flow`. The target must start an unwind entry with the stack as a call leaves
it, and be called, have its address taken, or be jumped to. GCC's `foo.cold` parts have
unwind entries too, but start inside foo's frame (or unaligned, when foo has none); turning
that jump into a call would be wrong, so it is skipped with that reason. The new call prints
no arguments until the callee has a prototype.

"Error recovering jumptable: Bad partial clone" is a decompiler limit: a conditional tail
call to a function that does not return, in a function with a jump table. The tool leaves
such a jump a jump and says so. If you marked the callee noreturn afterwards, run the tool
again: it takes the override back.

## Strings and xrefs

- **Strings and xrefs exist only after the analyzers that create them ran.** On a program
  opened without auto-analysis, `list_strings` and `get_xrefs_to` can be nearly empty. Run
  `run_auto_analysis`, or search raw bytes (`search_bytes` with the string's ASCII hex).
- **Test a negative with a positive control.** Before concluding "this string is never used",
  run the same search for a string you know is used.
- **`get_xrefs_to` reaching its `limit`** (default 100) is a signal: a global with 100+
  references is a central state or config variable.
- **`get_xrefs_to(context_lines=N)`** returns the decompiled lines around each reference,
  decompiling the page's referencing functions in parallel (a few seconds for ~50 callers).
  `context` is empty for references outside any function (pointer tables, unwind data).

## Addresses and porting between builds

- **How a string becomes an address.** `0x401000` is hex. Zero-padded digits (`00401000`,
  what Ghidra and `str(addr)` print) are hex. Other all-digit strings (`4198400`) are
  decimal. A word spelled like hex (`dead`, `cafe12`) is a symbol name when one exists,
  and the number only otherwise. When in doubt, write `0x`.

- **Ghidra addresses include the image base.** Read `image_base` from `get_database_info`;
  RVA = Ghidra address - image base, live address = runtime base + RVA. PE EXEs commonly base
  at `0x400000` and DLLs at `0x10000000`, but read the actual value: a relocated module loads
  at a different runtime base than its preferred one.
- **Porting offsets between two builds of one codebase**: anchor ONE global in the new build
  via a unique nearby string (find the string, follow its xref to the function that uses the
  global), then apply the known internal struct deltas from the reference build and check each
  derived address lands on a sane global. Deltas survive global-base shifts only if the struct
  layout is unchanged; after a major version bump, re-verify each field.

## Live-memory RE: match the exact binary the target maps

- **Reverse the exact binary the live process maps, not a same-named local copy.** Offsets
  from one build are garbage against another. Compare `md5sum` and size of the analyzed file
  against the one in `/proc/<pid>/maps` (or pull the mapped file out and analyze that). For a
  stable harness, pin the target's version and reverse that build once.
- **All-zero reads at a plausible base do not prove a wrong offset.** It usually means the
  wrong binary or a global not yet initialized. If several independent globals also read 0
  while the process clearly runs, suspect a build mismatch before your offset math.

## Wine crash-triage misreads

- **"Process terminated cleanly" does not mean no crash.** If a Wine guest installs a top-level
  handler (`SetUnhandledExceptionFilter` / a `__try` around the frame loop) that catches an
  access violation and exits through its own shutdown, the exit looks orderly and
  `winedbg --auto` / interactive winedbg break on nothing (they act only on unhandled or pass
  first-chance silently). Catch it with gdb attached and `catch signal SIGSEGV`: the host
  SIGSEGV fires before the guest handler. See [dynamic-analysis.md](dynamic-analysis.md) §2.
- **The post-crash "Missing shutdown function for X : Y" / "File ... never closed" storm is a
  red herring.** Those are `code=40010006` (`OutputDebugString`) lines from the application's
  normal shutdown audit, which runs on any quit. Grep for the single `code=c0000005` above
  them. A storm with no `c0000005` means a controlled exit, not a crash.
- **Do not NOP a guest's `SetUnhandledExceptionFilter` call to force the crash unhandled.** In
  an MSVCRT-static binary those call sites are CRT internals (install, then restore), and
  NOPping them breaks CRT exception setup and boot. Use a host-level SIGSEGV catcher.
