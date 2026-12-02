# Rust

How to think in Rust, then what to do. Distilled from correctness and
performance work in long-lived Rust systems: async runtimes, search engines,
editors, application frameworks. Every entry is the general idea, not the case
it came from. The working method is in [`coding`](../SKILL.md); the design
layer is in [`system-architect`](../../system-architect/SKILL.md); test rules
are in [testing](testing.md). This file holds only what is specific to Rust.

## How to think in Rust

**The compiler is a design reviewer, and it reviews coupling.** When the borrow
checker fights you, it has usually found two owners for one piece of state, or
a lifetime that crosses a boundary it should not. Reshape the ownership before
reaching for `Rc<RefCell<_>>`, `clone()`, or `unsafe`. Those are all ways of
telling the reviewer to be quiet.

**Whoever owns the value decides who may change it.** Ownership is the
mechanism for "responsibility goes where the information is". A `&mut`
parameter is a statement about who is allowed to decide; a shared reference is a
promise not to. Design the ownership graph first and the API follows.

**Costs are visible, so put each one where the caller can see it.** Allocation,
cloning, locking, blocking, and dynamic dispatch all show in the signature or
at the call site if you let them. The job is to make sure they do.

**Make the illegal state unrepresentable, then make the invariant local.** A
type that cannot express the broken state removes a class of failure from
review and memory. Where the type system cannot express a rule (who may touch a
field from which thread, when an `unsafe` precondition holds), the rule lives
in a comment at the declaration, numbered so review can cite it.

**Every `await` is a place your function can stop existing.** Cancellation is
not an error path; it is a normal exit that runs no code after the current
await. Every async function is designed for being dropped there.

**Every `?` is a way out of the function, and so is every panic.** If
something must happen on the way out (free a handle, bump a counter, flush,
record a time), either do it before the first `?` or put it in a guard whose
`Drop` does it. If you rely on remembering it on every path, the error path is
the one that forgets.
Record the guard's new cleanup obligation before tracing, formatting, waking,
or another call-out can unwind. Queue membership and cleanup state must already
agree with ownership when a callback can see them.

**A promise made with `unsafe` is a proof over the whole safe API.** Marking
something `Send`, `Sync`, or sound is a claim about every safe operation
reachable from that type, now and after the next refactor, not about the fields
at the impl site. For native registration, `AsFd` or `AsRawFd` alone does not
prove the same underlying resource stays open and unchanged until deregistration;
enforce that through ownership or an explicit unsafe caller contract.

---

## API shape

**Take the most general thing, return the most specific.** `&str` over
`&String`, `&[T]` over `&Vec<T>`, `impl IntoIterator` over a concrete
collection. Return concrete types so callers keep their options. Generality in
the parameter position costs nothing; in the return position it leaks your
implementation.

**Let the caller allocate when the caller reuses.** A function that writes
into `&mut String` or `&mut Vec<T>` lets a caller reuse a buffer across a loop;
one that returns a fresh value forces an allocation and hides it. When callers
write repeatedly, provide the writing form and build the allocating form on
top, never the reverse. A one-shot builder that returns a collection sized up
front is fine on its own; add the buffer form when a caller needs it.

**Pass context first.** A handle, a config, a clock threaded through a call
chain goes in the first position. It reads as "in this context, do this", and
adding or removing context does not churn the interesting arguments.

**Push conditionals up, loops down.** A function that sometimes does nothing
based on state it reads itself cannot be reasoned about locally; hoist the
condition. A function called in a loop should usually take the batch. A
per-item skip that reads the item's own attributes stays in the loop. When an
iterator chain becomes a loop, keep which index each output uses: with a skip,
the item's original position and the output length differ. The exception is a
check another thread can invalidate: that stays with the state owner, as one
operation that decides and acts under the same lock and returns what
happened.

**Minimise what is `pub`.** Everything public is a promise. Prefer
`pub(crate)`; make a thing public when something outside needs it, not because
it seems generally useful.

**When an API takes ownership, hand it storage rather than copying into it.**
Search a consuming call for `clone`, `to_vec`, `to_owned`, and `collect` that
could have been a move. `Cow::into_owned` still allocates for borrowed input,
so the honest claim is "reuses owned storage when there is some", not "zero
copy".

**Check which implementation the receiver actually calls.** An inherent method
and a trait default with the same name can take different receivers. Check
concrete, aliased and trait-object calls, especially cleanup; an intentional
no-op default needs no override when it promises no effect. Prefer a combined
trait operation over splitting it when that preserves downstream specialization
and the same error semantics. A wrapper or adapter forwards the optional
methods it can, such as vectored writes, instead of letting the trait default
fall back to the one-at-a-time path. Test it with an inner value whose simple
method fails, so the test cannot pass through the fallback.

## Types and invariants

**Mutable access can bypass the invariant's owner.** Follow the
[owner's rule](../../system-architect/SKILL.md#4-tactical-rules-inside-a-context).
`DerefMut`, `AsMut`, a `&mut Inner` getter, or a
mutable iterator lets the caller do *anything* the inner type allows. Say a
wrapper promises its list stays sorted: `DerefMut` to the `Vec` lets anyone
`push` and unsort it. Only offer `&mut` if every change it allows keeps the
promise. Otherwise expose just the safe operations, and put raw access behind
`unsafe`, saying which change would break it.

**Do not invent a postcondition the producer never promised.** A range handed
into a matcher or decoder is not a bound on what comes back; with look-around
or multiline modes a match can legally end past the slice. Handle the wider
case, or get the bound stated and tested on the producer's side. Likewise a
list of accepted names may hold several aliases for one value: do not treat
its length or positions as the number or index of distinct values.

**Compare path components, not byte suffixes.** A fast path over `OsStr` bytes
must isolate the last component before treating `.` or `..` as special; a
name like `foo.` is still a real name. Check repeated separators, an embedded
`./`, and non-UTF-8 bytes against what `Path::components` says, and fall back
to component parsing when the byte shortcut cannot decide.

**Newtype anything with a unit or a meaning.** `SessionId(String)`,
`Millis(u64)`. The compiler cannot tell you that you passed a width where a
height belonged unless you let it.

**Encode roles in distinct types.** When one structure has two access
disciplines, such as a producer half for one thread and a consumer half for
many, give them two names. The rule then appears at every use site and cannot
be violated by accident.

**Exploit forbidden values.** If zero or empty is not a legal value, encode
that with `NonZero*` or an offset representation. `Option<T>` becomes free and
an illegal state becomes impossible.

**Do not let a rare case fatten a shared type.** A large, rarely used variant
or field is paid for by every instance. The same goes for a pool where every
slot is as big as the biggest thing that might go in it: one huge future
makes every slot huge. Box it, or move it to a structure only the rare path
carries, and add a compile-time check on the size so it cannot quietly grow
back.

**Size matters when the count is large.** For a type with millions of
instances, its byte size *is* the memory profile. Count the bytes, pack where
the win is real, and document the layout at the declaration. Before packing,
look for fields that are the same for every instance under one owner: move
them into one shared context the instances point to, and compute what can be
derived. Pin Rust-owned size with a `size_of` assertion. Foreign buffers use
the consumer's size, alignment and stride contract; test a one-element type
whose layouts differ. For internal layout tuning, inspect generated code and
measure the workload rather than assuming extra alignment helps.

**Cloning an `Arc<Mutex<_>>` shares the state; it does not copy it.** When a
type that derives `Clone` holds one, decide per field whether copies are meant
to share it or each needs its own. Two copies of a plan that share one cache
will overwrite each other's answers. Test it by making two copies, using them
differently, in both orders.

When mutating a `Copy` value from an accessor or `Option`, check whether it is
a temporary: `unwrap()` can copy, while `as_mut()` borrows stored state. Read
back from the owner, or explicitly replace it with the transformed value.

**A private field still shapes public facts.** Whether the type is `Send`,
`Sync`, or `Unpin`, its size, and whether `Option<T>` costs extra space are all
worked out from its fields, and debuggers and snapshot tests read the layout.
Before swapping a field's type, check each of these and keep or deliberately
change each one. Pointer-wrapper swaps can also change coercions, auto-trait
resolution and compiler-recognized layout; check downstream generic consumers
when those contracts are exposed.

## Allocation

**Grow around address-sensitive values without moving them.** Once storage
hands out a stable pointer or a pinned value whose address must stay fixed,
growth cannot move it. Add stable chunks or move pointers to stable pointees,
keeping the owner needed to return each allocation to the right chunk. Ordinary
reallocation is fine when no live value requires address stability.

**Reserve what you will actually write.** A capacity hint that does not match
the write either wastes memory or triggers the reallocation it was meant to
prevent. A configured maximum is not demand: a batch that may never receive
an item reserves on its first item, not at construction, unless the API
promises the reservation up front. Test the empty path
with a huge accepted maximum, and the first-item path.

**Keep spare capacity while reuse is likely.** Clear and refill a fully consumed
buffer to reuse storage; preserve any unsent suffix. Reclaim a consumed prefix
when growth would otherwise be needed, weighing copying against peak capacity.
At a long-lived cache or immutable boundary, consider releasing excess capacity.
Scratch reuse does not decide an output stream's buffering or flush contract.

**Watch for the defensive copy inside a loop.** The most common accidental
quadratic in Rust is a `clone()` made for a good local reason, ownership or a
borrow conflict, sitting in a loop over something that grows. The fix is
usually a small index or handle type rather than the value.

**Construct errors lazily.** `ok_or_else`, not `ok_or`; build the message in
the closure. An error path that allocates on every success taxes the common
case.

**Lazy and memoised beats eager global beats recomputed.** Initialise expensive
state on first use, especially behind a strategy selector where most
alternatives are never used.

## Generics, monomorphisation, code size

**Outline the non-generic body of a generic function.** A generic function is
copied per instantiation; move the part that does not depend on the type
parameter into a private non-generic function behind a thin shim. Binary size
and instruction cache improve. Compile time usually does but not always, so
report build wall and CPU time alongside the size win rather than assuming.
A generic wrapper used everywhere can make the compiler re-prove traits such
as `Send` at every use; when builds are slow or memory-hungry, profile the
compiler, because a few concrete types can be far cheaper.
For a branch on a property of `T`, check whether both concrete paths are being
instantiated even though only one can run. A type-dependent constant may let
the compiler discard the unused path without adding runtime dispatch. Check
generated instances and build wall/CPU time on representative callers and the
supported compiler; do not assume every compiler benefits.

**Make helper types generic over the minimum.** A combinator generic over the
*input* type rather than the *item* type it handles multiplies across every
combination.

**Type erasure is a trade, not an upgrade.** A `dyn` boundary buys a stable,
non-generic handle and runtime selection; it costs dynamic dispatch, downcast
paths, and a runtime-mismatch error that did not exist before. Do the cheap
concrete work before erasing, keep a static-dispatch path where specialisation
or code size matters, and never erase merely to avoid writing a type parameter.

**Mark cold paths cold.** `#[cold]` and `#[inline(never)]` on error
construction, slow-path refills, and panics keep them out of every call site.

**Inline when the consumer proves the benefit.** A small cross-crate leaf or
hot forwarding wrapper may benefit, but shared forced inlining spends size and
compile-time budget across callers. Compare representative and ordinary callers,
generated code and build cost. Prefer a local fast path when it avoids forcing
the shared helper into everyone; codegen tests assert shape, not helper names.

## Concurrency

**State the access rules per field.** For any structure touched by more than
one thread, a comment at the declaration says, per field, who may read, who may
write, under what condition. Number the rules so review can cite them. It is
the only place that information can exist.

**Do not call out while holding a lock.** A user-supplied callback, a `Drop`, a
`Clone`, a `Display` run under a non-reentrant lock can re-enter you, block on
you, or panic mid-transition. Before dispatching, draw the cycle: held resource
→ callback → public APIs it can reach → resources they acquire, including your
own wrappers such as a one-shot listener that removes itself. Count a foreign
runtime's global lock (an interpreter lock, a UI main thread) as one of those
resources: thread A holds your lock and calls into the interpreter while thread
B holds the interpreter lock and waits for yours, and neither can move. Snapshot
the registry and release, or queue mutations and replay after. Holding across
the call is acceptable only when re-entry is impossible by a local, durable
guarantee. Where an operation must happen under the lock, check the actual mutex
wrapper's behaviour on panic, and drop the replaced value after unlocking.
Waking or destroying a replaced `Waker` can re-enter too; release the guard
before either when re-entry is possible. The callback's signature shapes which
of these is open to you. With `&mut self` or
`FnMut`, calls must happen one at a time, and the framework has to arrange that
without calling plugin code under the registry lock: take the callback out,
release, call it, put it back, or run calls through one owner or queue. With
`&self` and `Fn + Sync`, stored as `Arc`s so the list is cheap to copy, the
framework can copy the list, release the lock, then call each one, and each
plugin handles its own locking. Switching later breaks every plugin, so choose
before you ship. Silently skipping a callback because `try_lock` failed is not a
fix.

**A callback that may run on another thread should only touch thread-safe
data.** Move just the few fields it needs into an `Arc` with atomics. Leave the
rest (`Cell`s, handles, timers that belong to one thread) where they are. Do
not make the whole struct `Send` or `Sync` just to make the callback compile.

**A manual `unsafe impl Send` or `Sync` is a transitive proof.** Enumerate every
way the inner state can escape through safe code: `Clone`, public fields and
getters, `Arc` extraction, closure capture, trait-object conversion, child
handles, destructuring. Put the assertion on the narrowest outer type whose API
actually enforces the invariant, keep the inner types non-`Send`, and pin it
with a compile-fail test and a run under Miri or a race detector.

**Move the shared counter from the frequent event to the rare transition.** If
every unit of work touches one atomic, that atomic is the bottleneck. A count
of *active workers* updated on sleep and wake often answers the same question.

**Measure wake-ups, not just throughput.** When a scheduling change alters who
gets notified, track unsuccessful wake-ups and useful work per wake alongside
latency. Fewer notifications is not a win if progress stalls; more is not a win
if CPU per completed operation rises.

**A forced poll can hide a missing wake.** Follow the
[notification rule](../SKILL.md#3-failure-first).
In a manually polled test, assert a pending future owed the transition was
*woken* before polling it again; a forced poll hides a missing wake.

**A hand-written poll loop can go wrong two ways.** Every place it returns
`Pending` needs something that will wake it again, or it sleeps forever. Every
place it loops straight back needs real progress to be possible, or it spins.
A flush that keeps returning `Ready` while the actual write is still `Pending`
is not progress; looping on it burns a whole core. Test both: a stream that
only becomes ready when polled, and one whose flush is always ready while its
write never is.

**Construct the whole worker set before starting any of it.** A factory that
panics partway leaves an active count including participants that never
existed. Test the panic at the first, middle, and last position.

**Wrapping chronology needs a bounded comparison window.** A `usize` counter
can wrap sooner on a narrower target. Define relative order once, and prove the
live comparison window is strictly smaller than half the counter space;
otherwise add an epoch
or a stronger representation. Test near wrap with an older owner still live.
Equality-only identifiers do not need a chronological order.

**A fixed pool or cache capacity is a concurrency ceiling.** A constant that was
generous on four cores serialises on thirty-two. Size from available
parallelism where that is the right envelope, and say what the extra slots
cost.

**Changing how a field is protected is a protocol change**, in either
direction: splitting a lock, weakening an atomic ordering, or turning an atomic
into a plain field because a lock now covers it. Write the old and new
ownership maps side by side, then list the orderings the old protection gave
you for free: admission against shutdown, publication against sleeping, last
worker exiting against new work arriving. Proving each shard thread-safe says
nothing about those. A weaker ordering must hold for every reader, including
code elsewhere that reads a *different* atomic after this one tells it to look.
Before removing an atomic, check that every access, `Drop` included, really
holds the lock. Details in
[patterns](../../system-architect/references/patterns.md#concurrency-and-failure).

**Route synchronisation primitives through one internal module** that
re-exports either the real ones or instrumented ones under a build flag, so the
exhaustive checker is a build configuration rather than a refactor. Shrink
capacity constants under that flag so it terminates.

**Bootstrap code must not call back into its own initialization.** Trace cold
paths through allocator or foreign-runtime helpers: their first lock or attach
may allocate and re-enter the allocator. Use a narrower primitive or prove the
cycle impossible; warm-path success does not establish cold-start safety.

## Errors, panics, and unsafe

**Panics are API.** Document the exact condition, annotate so the panic is
attributed to the caller, and collect the tests asserting it in one place so
the panic surface is reviewable as a set.

**Decide what an overflow means before turning it into a panic.** Use checked
arithmetic at the boundary. If the input breaks the API's rule, reject it there
with a documented panic or error naming the parameter, rather than letting an
overflow deep in a constructor produce something incomprehensible. If the input
is valid but your internal type cannot hold the result, map it to a state the
contract allows: a timeout too large for the clock means "wait forever", not a
panic. Your integer range must not quietly decide what the API accepts.
Check the arithmetic that builds a bound before comparing against it, and the
step that prepares a checked call: negating the signed minimum overflows
before any checked add runs. Pick helpers that exist on your oldest supported
Rust. If a
combined step cannot fit, preserve the API's meaning with equivalent stages or
a typed refusal; clamping is correct only when the contract says so. A wide
total need not fit one platform-sized call: check narrowing and cap each call
without truncating the remaining total, including on 32-bit targets.

**Guard the algorithm's forbidden inputs at construction.** A zero seed, an
empty set where the loop assumes one element: reject them where the value is
built. For input-controlled recursive descent, carry a stack/work budget
through every recursive entry and refuse before exhaustion; adapters must not
reset it. Distinguish semantic container depth from native stack/work: a wrapper
may spend the latter without adding a container. Document a new limit as a
compatibility change.

**Order the fallible step before you are holding something that needs
cleanup.** Any call that can panic between "took ownership" and "stored it
safely" is a leak or a double free waiting to happen. If the API makes you get
the handle first, wrap it right away in something that frees it on drop (an
`OwnedHandle`, an `OwnedFd`, or a small `Drop` type that calls the C free
function). Do the risky steps while it is wrapped, and unwrap only at the very
end when you hand it over. Only wrap handles you own, never borrowed ones.
Before turning a field from a C or OS API into a Rust reference, string, or
slice, check whether the docs say it can be null.

**Foreign status decides which output is valid.** Read an out-parameter or
callback result only when the foreign status and exception contract say it is
initialized and usable. Some failures promise a valid partial result; handle
those explicitly. An exception must not leave a success path reading an unset
or invalid return value.

**If a type stops cleaning up after itself, someone else has to.** When you
take out of an inner type the thing it needed to clean up, the nearest outer
type that has it must do the cleanup in its `Drop`, and on every other path
that frees or replaces the inner value, such as a reset. Any lower method that
could skip that cleanup becomes private, or `unsafe` with a comment saying
what the caller must do. If another thread, such as a timer driver, can still
reach the inner value, keep the cleanup with the value itself, so no path can
free it before unregistering.

**`Drop` cannot break a cycle that prevents `Drop`.** Draw strong ownership
edges in pure Rust as well as foreign runtimes. Break a cycle with non-owning
edges or explicit lifecycle release; safe `Arc` code can leak too.

**Field order can be a teardown contract.** Rust struct fields drop in
declaration order. If a guard must unregister or join before another field
closes its resource, encode that order or use explicit teardown. Explain it
next to the fields and check the resource is still live during the guard's drop.

**Native handles belong to the branch that uses them.** Acquire as late as
possible, after deciding which branch runs, and release on every path
including `?` and platform fallbacks. Progressive degradation (latency or
memory climbing over minutes) is the symptom; count retained handles alongside
CPU. A native container retaining a handle may not retain the Rust wrapper
that owns its callbacks; keep that wrapper alive for the callback lifetime.

**Prefer early returns.** `let Some(x) = .. else { return }` and `?` keep the
happy path at one indentation level. But not past bookkeeping that must happen
on every run, such as "record when this last ran": save the result, do the
bookkeeping, then return the result. Or put the bookkeeping in a guard.

**Let callers ask an error for its details directly.** If a file path, a depth,
or a location can each be attached to an error, give the error methods like
`.path()`. Do not make callers unwrap layers in a particular order to find
them. Only nest errors when one really caused the other.

## Async

**An `async fn` body starts when polled; a future's constructor can act sooner.**
A regular function returning a `Future` runs ordinary synchronous code and can
reserve capacity or enqueue a waiter immediately. Treat that timing as part of
the API. Check construction followed by drop without a poll, and two futures
constructed before either is polled, including cancellation and reversed poll
order. An optimized path keeps the same promised reservation timing and queue
fairness. Work that must happen independently of polling needs an explicit owner,
usually a spawned task.
Creating a lazy async operation and never polling it does not run its body.
For graceful drain, closing admission may leave sends reserved before close.
If the contract promises those sends, keep the receiving owner alive until they
complete or roll back; an explicit discard-on-close contract can stop earlier.

**Say what happens on cancellation.** Any `async fn` that can be dropped
mid-way documents whether partial work is visible, and every `select!` arm is a
cancellation point. If a spawned task now owns the work, dropping your handle
to it does not stop it; it has to be told. See
[`system-architect`](../../system-architect/SKILL.md#9-failure-and-invariants-first).

**Say when output becomes observable.** Anything with `flush`, line buffering,
or incremental delivery in its vocabulary has a latency contract as well as a
throughput one, and buffering breaks it silently. Test the open-ended producer
that emits one unit at a time.

**A `buffered(n)` in one consumer is pacing, not a limit.** If the resource is
shared, the bound lives at the lowest owner every entry path traverses, as a
semaphore or an admission queue, and the caller's window shapes latency on top
of it. Test a second entry path, and that cancellation returns capacity.

**Never block a thread that other work is waiting on.** That means async
workers, but also UI and event-loop callbacks, even when the callback is a
plain non-async function. One slow file read there freezes every window.
Inspect the whole path before offload, including file open and transitive
blocking primitives. Use a blocking pool for bounded blocking work; unbounded
waits must not exhaust the same finite pool needed to release them. An isolated
thread or nonblocking protocol still needs a resource budget and failure policy.
Check the actual host: a main-thread blocking primitive may be forbidden
there. If the API gives you a "respond later" handle, hand the work
off, return straight away, and answer when it is done. Ask "does this ever
block?" of every new dependency. Never wait by freezing the very loop that has
to tell you the wait is over; if you cannot pause there, return an error
instead.

**Do not hold a lock across an `await`.** It converts a fast mutex into a
source of deadlock.

## Testing, Rust specifics

The rules are in [testing](testing.md). What Rust adds:

- **Locate integration executables through Cargo's contract** when the test
  mode supplies it, rather than assuming a target-directory layout. Keep
  cross-runner and fallback behavior explicit.

- **Compile-fail tests protect type-level invariants**, with a snapshot of the
  error. Without one, a later refactor can quietly make the illegal state
  legal and nothing goes red.
- **Run the checkers as separate jobs**: Miri for undefined behaviour,
  sanitisers, the exhaustive concurrency checker, a fuzzer for anything parsing
  untrusted input, and a semver check on the public interface. Each answers one
  question.
- **Build every feature combination, the oldest supported Rust, and fresh
  dependencies.** It is the only way to know optional features really are
  optional. If there are too many combinations, at least build each feature on
  its own with defaults off. Check the oldest Rust version for *each published
  crate*: a library that inherits the workspace's setting can quietly require
  a newer Rust from its users. A passing build on an old version shows that
  version works, not that nothing older does. Your lockfile is only one of the
  dependency sets your users might end up with, so also build without it.
  For foreign imports, link downstream consumers on the minimum supported SDK
  or host-tool version, with the capability off and on where supported. A
  runtime-disabled capability can still pull a symbol into the final link;
  Rust compilation alone proves neither that symbol nor its ABI and fallback.
- **A macro is a small compiler; test the code it writes.** Compile what the
  macro produces on the oldest Rust and the editions your users have, not just
  the macro crate itself. Test by actually calling the macro, because pasting
  its expanded output into a file loses edition and naming details. If the
  macro expands differently per platform, test each different version. If the
  generated code calls private parts of a companion crate, use only its public
  API or version the private one, so a mismatch fails at build time instead of
  quietly linking the wrong thing.
  Include a nested-macro invocation: generated bindings and uses need matching
  hygiene, while user tokens need useful diagnostic spans. Keep these separate.
  Check named-field and newtype paths; generated locals need matching binding
  and use spans without replacing user diagnostic spans.
  A new hard error on accepted input is a compatibility decision, including
  builds that deny warnings. Scope warning suppression to generated uses that
  need it, and check user helper code still gets its own warnings.
  Moving spans or marking generated impls changes what lints and coverage
  tools treat as user code, even when the runtime behaviour is unchanged; run
  those tools on a user crate when you do. A branch removed by `#[cfg]` must
  leave nothing behind: no storage, index, or share of a random pick. When
  upgrading the syntax-tree crate a macro uses, check each renamed or reshaped
  node you match on and the oldest-Rust CI job that builds it.
- **Key a mode on what the compiler sees.** A mode that can be switched on
  several ways (a feature, a `--cfg` flag, an environment variable a hosted
  builder sets) is keyed to the condition the compiler actually sees, and built
  each supported way, including from a downstream crate.
- **Build-script effects respect the build's purpose.** In a documented docs
  or metadata mode, skip unnecessary native-project writes before attempting
  them; swallowing filesystem errors hides failures in real builds. Keep
  required effects in supported writable outputs and check the application
  build still performs them.

## Performance in Rust

The method is in [`coding`](../SKILL.md#5-performance). What Rust adds:

- **Benchmark the contention, not only the throughput.** A change that improves
  single-threaded speed can lose under concurrency, and the reverse. If the
  code is shared, exercise it from several threads and report the row that
  loses.
- **A source-level reduction is a mechanism claim.** Removing a clone or a
  second lock acquisition is real, and it is not a measured speedup. Say which.
  When one change carries two optimisations, attribute the evidence per
  mechanism so a later regression can be reverted by the hunk that caused it.
- **Name the consumer of generated-code performance.** An editor-analysis
  claim needs a downstream IDE workload, distinct from runtime or compiler
  speed; use [consumer validation](testing.md#rules) for the generated artifact.
- **Preserve representation across a transport boundary.** Bytes that are
  already bytes do not go through a text encoding and back because the
  convenient API takes a string. Text may be the correct stable contract; the
  thing to avoid is accidental amplification, not text.
