# Changelog

Notable changes to CStructSharp, newest first. Release versions and dates were reconstructed from the original
Git history preserved before the repository history reset. Entries focus on features, fixes, and migration steps.
Related changes are consolidated; routine formatting and benchmark bookkeeping are omitted. Each version uses these
headings in this order and omits the empty ones: *Breaking changes* (each with its
migration), *Added*, *Changed*, *Fixed*, *Performance*, and *Documentation and tooling*.

## 0.20.0 — 2026-12-27

### Changed

- The browser and npm packages are built with .NET 10.0.16, which fixes two high-severity denial-of-service
  vulnerabilities (CVE-2026-128145 and CVE-2026-136570). The release build now names SDK 10.0.405.

### Performance

- Memory sessions keep reading quickly after a process has used many different paths. The parsed paths are shared by
  the whole process, and once 256 of them were stored, each new path was parsed again on every use and paid for counting
  the full set. Now up to 1,024 are kept and a full set starts again. In a process that has used 512 paths, 64 member
  reads by name take 84 µs instead of 1,172 µs, and a read of one member of a small record takes 0.07 µs instead of 17 µs.

### Documentation and tooling

- Update build, test, documentation, benchmark and app dependencies, including Roslynator 5.1.0, Stryker.NET 5.2.0,
  docfx 2.82.0, MessagePack 4.1.2 (benchmarks only), Vite 8.4.4, Vue 3.5.48, Monaco 0.58.0, `file-type` 22.4.0,
  Playwright 1.66.1, cspell 10.7.0, `actions/setup-node` 7.2.0 and `actions/upload-pages-artifact` 5.0.1. The test
  projects use `System.Text.Json` 10.0.16, because the copy that MSTest brings has the vulnerabilities named above.

## 0.19.0 — 2026-11-16

### Breaking changes

- `MappedMemorySource.Read` (`IMemorySource.Read`) now returns a positive short count at a mapping boundary instead
  of filling the whole destination from successive mappings. Migration: callers that invoke `Read` directly must
  continue from the returned count, or use `MemoryRegion.ReadExactly` or `ReadPartial`, which assemble complete
  transfers. Bytes from completed mappings stay confirmed when a later mapping or backing extent is missing,
  including through nested mappings, and failures keep their original coordinates.
- `StructValue.Add`, `ContainsKey`, `Remove` and `TryGetValue` name their first parameter `key`, matching the
  dictionary interfaces they implement and `UnionValue`. Migration: callers that pass it as a named argument write
  `key:` instead of `name:`; positional calls are unchanged.

### Added

- `PdbMetadata` prepares the type and symbol metadata of a native Windows PDB (an MSF 7 container with CodeView V70
  or V80 records) as a deterministic ISF 6.2.0 profile that `IsfMetadata` imports, with no debugger, symbol server or
  network access. It reads only the metadata streams, bounds loading with `maxMetadataBytes` and a per-table
  `maxRecords` limit, and gives `WriteIsf` its own `maxTraversalSteps` limit.
  - Types: structs, classes, unions, enums, arrays, bitfields and flat pointers. Each pointer keeps its own recorded
    32-bit or 64-bit width, also when a legacy record omits the size bits, and the ISF `pointer` base has the target
    machine's width. C++ classes export their instance members and skip methods, base classes, nested types, static
    members and vtable entries.
  - Identity: the GUID, both native age fields and the original DBI machine. When that machine is zero, construction
    requires an explicit `targetMachine`; a nonzero machine cannot be overridden.
  - Symbols: public, global and file-local image-relative addresses after OMAP remapping, with absolute values kept
    separately. A file-local name with several addresses is reported in `Diagnostics` instead of being exported, and a
    PDB without a symbol stream still provides its types.
  - When a forward declaration has several complete definitions of the same size, every definition stays available
    through an explicit union instead of one being chosen by its display name.
- ISF import accepts format 6.1.0 as well as 6.2.0 and preserves flattened native member aliases. Members whose
  physical bits overlap are grouped into a generated union, held by a promoted `__overlay_{offset}` member, so every
  original member path still resolves and unrelated members keep struct semantics. A whole-value write supplies each
  group as a `UnionValue`. Ordinary struct validation remains strict.
- The Inspector recognizes Apple Core Audio Format (`.caf`) and DSDIFF (`.dff`) files, newly detected by `file-type`
  22.3.0, and shows each file header with its required first chunk (`desc` and `FVER`).

### Fixed

- Honor an ISF pointer's explicit integer storage base independently of the default target pointer width, including
  that base's byte order. Native and WOW64 representations can coexist in one schema and in field-directed imports
  without widening, truncating or byte-swapping stored addresses.
- `CachedMemorySource` stores positive short reads with their confirmed count, so repeated transfers that cross a
  mapped boundary are answered from the cache. Eviction releases the bytes each entry actually retained.

### Documentation and tooling

- Update build, test, documentation, benchmark and app dependencies to their latest compatible releases, including
  StyleCop.Analyzers 1.3.180, MSTest 4.5.3, Stryker.NET 5.1.0, Vite 8.3.8, Vitest 5.1.0, ESLint 10.15.0, Playwright
  1.65.1, cspell 10.5.1, markdownlint-cli2 0.24.1 and `actions/setup-dotnet` 6.1.0. Source documentation now meets
  StyleCop 1.3's rules for record parameters and partial types; the changed-documentation check accepts `<content>`
  on secondary partial declarations. The markdownlint-cli2 update removes a high-severity `re2js` advisory
  (GHSA-gg6h-894w-4m9c) from the documentation toolchain.

## 0.18.0 — 2026-10-28

### Added

- `PrepareMatcher` creates an immutable recognition plan with explicit checked and excluded rules. Repeated execution
  uses typed pooled slots, preserves expression and missing-variable behavior, and keeps execution state local.
- Buffer field probes and prepared raw byte-array readers support allocation-free reads with explicit schema identity,
  custom-codec, byte ownership and text-decoding policies.
- Partial reads report the confirmed copied prefix. Bounded sparse scan windows retain later readable islands, identify
  unknown bytes, own each candidate start once, and report coverage, cancellation and budget stop reasons.
- Selected-field read sets capture independently readable fields with per-field validity. Opt-in coalesced reads
  recover readable fields when a gap in the combined request is unavailable.
- Optional memory mapping sources describe logical addresses and backing fragments on demand. Bounded streaming graph
  traversal preserves breadth-first or depth-first order, alias identity, partial results and explicit stop reasons.

### Changed

- Runtime `Matches` lazily reuses its prepared recognition plan. Existing magic/expect selection, supports exclusion,
  short-input behavior and documented dynamic-layout limits remain unchanged.

### Fixed

- Runtime recognition excludes dynamically placed byte comparisons without dereferencing an unavailable fixed offset.
- Required zero predicates reject unknown bytes even when a presentation buffer contains zero padding. Sparse scans
  preserve readable prefixes and later islands without joining candidates across gaps or unrelated address spaces.

### Performance

- Repeated runtime recognition eliminates per-call dictionary and scalar-box allocations. Controlled Release measurements
  reduced runtime matching from 893.5 to 325.7 ns on JIT and from 252.6 to 83.7 ns on Native AOT, with zero allocated bytes.
- Read coalescing remains opt-in: larger selected-field workloads improved, while two-field controls were slower and
  allocated more. First-use recognition costs and other regressions are reported in `PERFORMANCE.md`.

### Documentation and tooling

- Added the memory-discovery guide, executable sparse-discovery examples, API contracts and reproducible Release JIT
  and Native AOT controls covering preparation, complete results, sparse coverage, allocations and retained memory.
- Documented supported measurements, regressions and rejected reverse-reference and shared-filter experiments in
  `PERFORMANCE.md` and the discovery benchmark guide.
- Kept the published measurement guides reproducible without dependencies on ignored local execution notes.
- Refreshed the Explorer catalog for 25 added managed tests while preserving all 2,263 existing entries and 160
  runnable inputs.

## 0.17.0 — 2026-10-28

### Breaking changes

- **Breaking (source and binary):** custom `MemorySession` pointer resolvers receive `(PointerRequest, MemoryAccessContext)`.
  Migration: accept the second parameter and forward it to every translation or source read. Do not create a replacement
  context or retain the context between operations. Cancellation and exhausted budgets terminate the shared operation.
- **Breaking (binary):** `MemoryWalker.SentinelList` and `Tree` gained a trailing optional identity callback. Recompile
  existing consumers. Source calls keep their existing source-object/address identity unless they explicitly provide the
  callback; aliased source views can supply canonical keys while returned nodes retain their original read views.

### Added

- Schema-only `Select`/`TrySelect`, immutable `Bind<T>`/`TryBind<T>` scalar readers and structured selection/read failures.
  Prepared readers retain schema decisions, resolve pointers on each operation and reject a different schema instance.
- Public exact region reads into caller spans, including `TryReadExactly`; missing bytes preserve their source coordinates
  and any copied prefix instead of becoming zero padding.
- Owned and caller-owned raw byte-array reads, typed numeric destinations, stored-pointer destinations and explicitly
  bounded caller-counted array reads. Bulk transport is opt-in and reports every complete element before unavailable bytes.
- `BorrowedMemorySource` presents a stable caller-managed buffer at an unsigned base address without copying, including a
  readable prefix for truncated records. Reads charge decoding work; generation stays zero and the caller guarantees stability.
- Shallow ISF descriptions report direct member descriptors without importing referenced types.
- BTF and ISF `ImportProjection` import selected member, index and pointer paths while preserving native sizes,
  offsets and identities. Projected composites list omitted members; deliberately unselected pointer targets remain
  explicit address-only identities. Whole-value writes reject omitted members; selected-field updates remain supported.

### Fixed

- Custom codec cancellation propagates without being wrapped as invalid data, and prepared non-throwing reads preserve
  core read limits as terminating failures.
- Signed enum bit slices extend the sign before constructing their enum result, consistently with signed numeric slices.
- Web dependency locks use patched DOMPurify, Happy DOM and fast-uri releases; the shared editor's sanitizer override
  applies directly to its dependency.

### Performance

- Composite compilation transfers completed field buffers without copying them, keeping conditional-layout
  construction within its allocation budget while preserving lazy slot-table creation.
- Fixed numeric bindings and caller-owned elementwise numeric arrays allocate no intermediate regions, selections or
  scalar boxes when a caller supplies the operation context; regression tests cover warmed reads.
- ISF imports share bounded successful scalar and bit-slice compilation within one metadata document. Root graphs,
  options, validation, diagnostics and cancellation remain independent.

### Documentation and tooling

- Memory guides and executable examples cover prepared reads, partial completion, borrowed ownership and operation budgets.
- A synthetic JIT/Native AOT probe separates binding, repeated reads, arrays, metadata browsing and validated field-directed
  imports, with the restricted projection prototype retained as an explicit comparison control.

## 0.16.0 — 2026-10-25

### Breaking changes

- **Breaking (binary only):** the `CStructConstraintException` constructor gained a trailing `string? description = null`
  parameter after `label`, so the old four-parameter constructor no longer exists. Source that calls it is unchanged; code
  compiled against 0.15 must be recompiled.

- **Breaking (source):** the unnamed root readers of generated layouts (`Parse` and `TryParse` for the span, array, memory,
  sequence and stream forms, and `ParseAsync`) take `variables` before `options`, so a layout with caller variables can be
  parsed from the root form: `Parse(source, [order], variables = null, options = null)`. A call that passes the options
  positionally as the second argument, `Wire.Parse(bytes, options)`, no longer compiles. Migration: name the argument,
  `Wire.Parse(bytes, options: options)`, or pass `null` first, `Wire.Parse(bytes, null, options)`. The limits forms
  take `variables` too (see the next entry). `Wire.Parse(bytes, default)` is ambiguous between the variables and the limits and does not compile; write `default(ReadLimits)`.

- **Breaking (source):** the `ReadLimits` forms of the generated readers (`Parse<Name>`, `TryParse<Name>`, and the unnamed root
  `Parse` and `TryParse`) take the caller variables before the limits, like the `ReadOptions` forms:
  `Parse<Name>(source, [order], variables, in limits)` and `TryParse<Name>(source, [order], out value, out failure, variables, in limits)`.
  `variables` is required there (pass `null` for none); a read with limits and no variables keeps the shorter forms
  `Parse<Name>(source, [order], in limits)` and `TryParse<Name>(source, [order], out value, out failure, in limits)`, so a call that
  passes only the limits is unchanged. Migration: a call that passed variables after the limits,
  `Wire.ParseEntry(bytes, in limits, variables)`, swaps the two arguments, `Wire.ParseEntry(bytes, variables, in limits)`. The two argument
  types differ, so a stale call fails to compile and never binds to another overload.

- **Breaking (source, only for a project that declares the same name):** the integer `#define`s of a generated layout are now
  `public const` members of the generated class (see *Added*). A class that already declares a member with the same name, for
  example a hand-written `const int EXT_MAGIC` in its own part of the partial class, no longer compiles. Migration: delete the
  hand-written constant and use the generated one. A `#define` named like a generated member or type is reported as `CSG003`.

- **Breaking (behavior):** the generated `Matches` throws an `ArgumentException` when a condition names a caller variable that
  `variables` does not supply; 0.15 answered `false`. Migration: pass the variables the layout's conditions use. A missing
  variable is a mistake in the call, so it no longer looks like "not this format".

### Added

- **Constraint messages.** `@expect(condition, "label", "message")` and `@supports(condition, "label", "message")` carry the
  wording of a failure in the layout. `CStructConstraintException.Description` returns it (`null` when absent), it replaces the
  generated sentence in `Message` (which still ends with the label in brackets and the position facts), and `ToDefinition()`
  prints it back. A message follows a label.
- **Reads without constraints.** `ReadOptions.Constraints` and `ReadLimits.Constraints` take a `ConstraintPolicy`: the default
  `Enforce` evaluates the `@expect` and `@supports` conditions, `Skip` evaluates and collects none, so a layout that states its header
  rules can be read leniently at another site with one visible argument. The runtime layout, every generated reader and a view's
  `Validate` honor it; `Matches` takes no read settings and still evaluates. `Skip` together with `ConstraintViolations` is an
  `ArgumentException` when the read starts. `ReadLimits` is still 40 bytes: the policy shares a byte with `InvalidText`.
- **Constraint diagnostics.** The analyzer reports `CSG018` (warning) when the conditions on one integer member exclude every value
  its type can hold, such as `uint8 big @expect(big > 300)` or `@expect(kind == 1) @expect(kind == 2)`, and `CSG019` (info) when
  one constraint label names different conditions in a layout. Both are certain-only: a condition the analysis cannot reduce
  is never reported.
- **`@magic`.** `field @magic(condition, "label", "message")` marks the field that identifies a format. It is checked first for
  its struct (the conditions of the members in front of it are held back until it has passed; a magic inside an `if` or `switch`
  arm keeps declaration order), fails as `ConstraintKind.Unsupported`, and is the only constraint `Matches` evaluates for a struct
  that has one (several are all required). `CSG020` (warning) reports a magic that follows a variable-size member. The portable
  language contract is revision 5, and older engines and npm versions reject a layout that uses the suffix. Migration for a
  signature currently written `@expect`: its failure becomes unsupported instead of malformed, the reported offset and the order of
  collected violations follow the new check order, and `Matches` ignores that struct's `@expect` conditions (unless none of its `@magic`
  conditions can be evaluated, as for a magic inside an `if` arm). The readers hold back the conditions of earlier members until the
  magic has passed, so one rule serves the runtime, generated and view readers; a struct with a magic is read member by member, not
  through the static plan.
- **Byte-string comparisons in constraints.** A condition can compare a fixed-size `uint8` or `char` array with a byte string of
  the same length: `uint8 oem[8] @expect(oem == "NTFS    ")`, `uint8 sig[4] @magic(sig == b"\x7fELF")`, also `!=`, combined
  with `&&`, `||` and `!`. The comparison is on the array's raw bytes (`TrimFixedText` does not change it), generated readers use a
  span comparison with no allocation, and `Matches` and a view's `Validate` evaluate it. Any other use of an array in a condition
  is still a layout error. The portable language contract is revision 5, and older engines reject a layout that uses byte
  strings. Public API: `Expressions.BytesEqual` and `Expressions.TextEquals`, the helpers generated code calls. A struct with a
  byte-string condition is read member by member in the runtime engine (the static plan decodes scalars only).
- **`Matches` on views and runtime layouts.** The `Views` surface generates `Matches` and `Matches<Name>` like the reader surfaces, and
  `CStruct.Matches(declaration, source, variables)` answers the same question for a layout compiled at run time: it evaluates the
  `@expect` conditions (the `@magic` conditions alone when the struct has any) of members at build-time offsets, never throws for
  short or wrong input (a condition that names a caller variable `variables` does not supply is an `ArgumentException`, in the generated `Matches` too), and throws `CStructLayoutException` for a struct with no condition it can evaluate.
- **Unread members.** `CSG023` (info) lists the members of a `Reader` or `Parser` layout that no code in the project reads, to guide which
  bytes to declare as `_` padding. It has the same limits as `CSG016` and `CSG017`: it needs a class no other assembly can see.
- **Shape suggestions.** `CSG021` and `CSG022` (info) say when a layout generated as classes on the `Reader` or `Parser` surface qualifies
  for `Shape = Scalar` (one number at offset 0) or `Shape = Struct` (every struct is fixed in size and fits a value type). A layout that sets
  `Shape` is not reported. Raise the severity in an `.editorconfig` or set the rule to `none` to silence it.
- **`#define` constants.** The integer `#define`s of a layout are `public const` members of the generated class under their layout
  names: `int` when the value fits, otherwise `long`; a define that depends on a caller variable, a text define and a value beyond 64 bits
  are not emitted. A define named like a generated member or type is `CSG003`; a constant that has the same name as a member you wrote
  in your own part of the partial class is a C# compile error (rename one of them), which is the only way this addition can
  affect existing code.
- **Format exceptions from generated readers.** `[CStructLayout(ConstraintFailures = ConstraintFailureMode.FormatExceptions)]`, or
  the build property `CStructSharpConstraintFailures`, makes the throwing generated entry points (`Parse` for every input kind,
  `Records`, a view's `Validate` and `ToObject`) throw `InvalidDataException` for `@expect` and `NotSupportedException` for
  `@supports`, with the `CStructConstraintException` as `InnerException`. The default stays `Constraint`; `TryParse`,
  `TryValidate`, `Matches`, collected violations and the runtime and browser engines still use `CStructConstraintException`.

## 0.15.0 — 2026-10-24

This release adds the diagnostics a project needs to report what a read found (labels, every broken constraint, offsets in the
image), exception-free ways to recognize and check a format, and the remaining shapes of generated code: value types that
hold arrays of structs and enums, `Auto`, and a scalar form for one-field layouts. It has one source-breaking change in
the generated-code helpers: see *Breaking changes*.

### Breaking changes

- **Breaking (source, generated code):** the `Length` of a generated inline array (`InlineArrays.ByteArray4`) is an instance
  property, as an array's is, not a `const`, so `ByteArray4.Length` no longer compiles; write `entry.Signature.Length`. Four
  helpers that generated code calls gained a trailing optional parameter: `ReadCursor.FailConstraint` and the
  `CStructConstraintException` constructor take a constraint label, and `RecordSequence.Partial` and `Empty` take the offset
  base. A call compiled against 0.14 must be rebuilt (the generator regenerates it); source that passes the arguments by position
  is unchanged.

### Added

- **Constraint labels.** `@expect(condition, "label")` and `@supports(condition, "label")` give a constraint a stable name that
  `CStructConstraintException.Label` carries and the message ends with in brackets, so a program that sorts failures matches a
  name instead of a message. A label is part of the layout text and survives `ToDefinition()`.
- **Every broken constraint of a read.** `ReadOptions.ConstraintViolations` takes a collection that receives each broken
  `@expect` and `@supports` condition, in field order and with the member, path, offset and label of a thrown failure, while
  the read continues. The runtime layout, the generated readers, the fixed-struct constraint pass and a view's new
  `Validate(violations)` all honor it. Any other failure still ends the read.
- **Offsets in the larger input.** `ReadOptions.OffsetBase` and `ReadLimits.OffsetBase` (at most 2^48 - 1) give the position of
  the source's first byte in the image or file it was cut from; it is added to the `Offset`, and the offset in the message, of
  every failure and collected violation of a span, array, memory or generated stream read. The runtime layout's stream readers
  and the record sequences over a stream report absolute positions already and ignore it.
- **Recognition without exceptions.** A generated layout with `@expect` conditions has a static `Matches(bytes)` (and
  `Matches<Name>`): it decodes only the members the conditions name, at their build-time offsets, builds no value and throws
  nothing, so a probe that asks "is this the format?" costs a few loads. A generated view of such a struct has
  `TryValidate(out failure)`.
- **`Shape = GeneratedShape.Auto`** (project default `CStructSharpShape=Auto`) generates value types where the layout
  qualifies and classes where it does not, with nothing reported, so one setting covers a project of mixed layouts. The inline
  array's `Length` and `AsSpan()` and an array's are the same spelling, so code that reads either shape compiles. A view of a
  value-type layout converts to the struct with `ToObject()` without allocating (tested; no new method).
- **Wider value types.** A value-type layout holds fixed arrays of structs, of enums and of `int8` as inline arrays filled in
  place, and the size cap is `MaxValueBytes` (default 1,024; 1 to 65,536; project default `CStructSharpMaxValueBytes`).
- **`Shape = GeneratedShape.Scalar`** generates, for a layout whose only member is a number, an enum or an identifier at offset
  0, a static `Parse` (and `TryParse` on the reader surface) that returns the value and no type: about half the generated
  source of the class form for a one-field layout (69 lines against 116, comments excluded), with the same limits, failures,
  byte order option and constraints. Anything else is the new error CSG015.
- **Analyzer suggestions CSG016 and CSG017** (Info) report a `[CStructLayout]` class that no code references and one that
  generates a larger surface or more views than the members it uses need, with the options to write. They stay silent where a
  friend assembly or a `[CStructMapped]` class may use the layout, and a test checks the table of what each surface generates
  against the generator.

### Changed

- The generated `TryParse` of a fixed-size struct with constraints, and the constraint pass behind `Parse` and the views, return
  a broken condition as a failure value instead of throwing it and catching it: no exception is raised for a value that breaks a
  constraint. A limit and a layout that is not of fixed size still throw and are caught.
- The generated `TryParse` of a fixed-size struct returns a source shorter than the struct as a failure without raising an
  exception. Its message names the struct's size and the bytes available ("Not enough bytes: needed 12, available 6") instead
  of the member the bytes ran out in. When a limit or cancellation would also have stopped the read, the short-input failure is
  reported first.

### Fixed

- `Matches` decodes a member only when a condition names it exactly, so a condition on `flagMask` no longer requires the bytes
  of a member `flag`.
- Collected constraint violations (`ReadOptions.ConstraintViolations`) of a record sequence carry the record's index in their
  path and its position in the input, like a thrown failure; a buffered read that has to run again over more of its input
  reports each violation once; a violation of a read by path carries the path.
- A runtime async read of a stream, and the record sequences over a stream, no longer add `OffsetBase` to positions that
  are the stream's own already.
- A fixed array of an `int8` enum in a value-type layout compiles.
- A layout with a struct named `matches` (or `matches_<name>`) next to conditions, or a view member `try_validate`, is
  reported as CSG003 or renamed instead of failing to compile inside the generated file.
- `Shape = Auto` keeps the class for a type the code declares as a class, and `Shape = Struct` reports it as CSG014, instead
  of failing with CS0261.
- A condition written across several lines no longer leaves code outside its comment in the generated file.
- CSG017 no longer advises `Views = false` together with the Views surface, and records a used view without a data race.

### Performance

- Generated `TryParse` of a fixed class-shaped struct checks its constraints on the bytes before building the object, so a
  rejected input allocates no value. `CStructConstraintException` composes its message on first use, so a returned or collected
  violation that is never printed costs no string formatting. `ReadCursor` is one field smaller, one `ViolationScope` serves a
  whole record enumeration, `Matches` shares one `try`/`catch` across its conditions, and the layout-usage analyzer walks each
  declaration once. Allocations of the existing parse benchmarks are unchanged.

### Documentation and tooling

- The field-constraints, options, errors, generated-code and diagnostics pages describe labels, collected violations, offset
  bases, `Matches`, the shapes and CSG015 to CSG017.
- The README introduces field constraints and the generator's surface, shape, byte-order and `Matches` options; the language
  index links the field-constraints page, the generated-code overview lists the options, and the browser notes say how a
  constraint failure reaches JavaScript.


## 0.14.0 — 2026-10-24

This minor release adds field constraints (`@expect` and `@supports`), run-time byte order, value-type structs, a
`ReadLimits` value, and project-wide generator defaults. It has one source-breaking change: a call that passes the
`default` literal as the options argument of a generated `Parse` no longer compiles; see *Breaking changes*.

### Breaking changes

- **Breaking (source):** every generated `Parse`, `Parse<Name>` and `TryParse` over a span has a new overload that takes
  `in ReadLimits`, so a call that passes the `default` literal as the options argument (`Parse(bytes, default)`) no longer
  compiles (CS0121: `default` converts to both `ReadOptions?` and `ReadLimits`). Migration: pass `null` (the defaults),
  `new ReadLimits()`, or name the argument (`Parse(bytes, options: default)`).

### Added

- **Project-wide defaults for the generator.** The build properties `CStructSharpSurface`, `CStructSharpViews`,
  `CStructSharpKeepNames`, `CStructSharpAligned`, `CStructSharpLittleEndian`, `CStructSharpPointerSize`,
  `CStructSharpBitfieldPacking`, `CStructSharpBitfieldAllocation`, `CStructSharpCLongWidth` and
  `CStructSharpDefaultEnumStorage` set the default of each `[CStructLayout]` option the attribute does not name; an
  option the attribute names keeps its own value. A project of hundreds of layouts sets
  `<CStructSharpSurface>Reader</CStructSharpSurface>` once instead of editing every attribute, and a new layout cannot
  silently grow to the full surface. The new warning CSG012 reports a property value that does not parse, which is then
  ignored. The analyzer and `[CStructMapped]` layout resolution see the same defaults.
- **A smaller reader surface.** `GeneratedSurface.Parser` generates the typed classes, one `Parse<Name>` over a
  `ReadOnlySpan<byte>` per declaration and the unnamed root `Parse`, the `Sizes` and `Offsets` constants and the views,
  and leaves out `TryParse`, the array and `ReadOnlyMemory` overloads, and the `Definition` and `RootName` constants. A
  project that parses with `Parse(span, options)` everywhere generates about 45% less than with the `Reader` surface for a
  small layout.
- **View enumerators on every surface.** `Enumerators = true` (project default `CStructSharpEnumerators`) gives the views
  of fixed-size structs on the `Reader`, `Parser` and `Views` surfaces the same allocation-free `foreach` enumerator
  (`RootView.Enumerate`) that the full surface always has; it is off by default there because it adds code to every
  fixed-size struct. On those surfaces `Enumerate` returns the enumerator itself (`RootViewEnumerator`, its own `foreach`
  source), one generated type instead of two.
- **Views over arrays of structs.** A view exposes an array of fixed-size structs or unions, fixed or runtime-sized, as
  `Entries(i)`, a nested view of element `i` at the element's stride, plus `EntriesBytes`; structs with bitfields work as
  elements (`view.Entries(i).Compressed`), the members after a runtime-sized array of structs find their offset, and
  an element past the source fails with the reader's short-read message naming the array.
- **Views take caller variables.** When a runtime-sized array's count uses a name the layout does not define, or a
  `#define` the caller may override, the layout's views (and their enumerators) take the values as an optional third
  argument and evaluate the count with them as the reader does; such an array, and the members after it, were hidden
  before. `ToObject()` reads with the variables the view carries.
- **Limits as a value.** The new `ReadLimits` struct holds the array, string, total-byte and nesting limits,
  `TrimFixedText`, `InvalidText` and the cancellation token (its zeroed value has the defaults), and every generated
  `Parse` and `Parse<Name>` over a span has an overload that takes it, so a reader that parses many small records no
  longer allocates a `ReadOptions` (88 bytes) per call. `ReadLimits.From(options)` and `ToOptions()` convert between the
  two; the pointer policy keeps its defaults. The non-throwing `TryParse` forms take limits too.
- **Run-time byte order.** `[CStructLayout(RuntimeByteOrder = true)]` (project default `CStructSharpRuntimeByteOrder`)
  generates one layout that reads both byte orders: every `Parse`, `Parse<Name>` and `TryParse`, and every view
  constructor and `Enumerate`, takes a `bool littleEndian` after the source, and a neutral value (one spelled without
  a `<` or `>` suffix) is decoded in that order, including bitfield storage, fixed-point values, wide characters,
  terminated UTF-16 strings and pointer addresses, while an explicit suffix keeps its own. It replaces a pair of
  layouts that differ only in `LittleEndian`. It needs a reader surface and a layout whose bitfields sit in the same
  place in both orders; anything else is the new error CSG013. `ReadCursor.LittleEndian` exposes the order to generated
  code.
- **Field constraints in the layout language.** A declarator can carry `@expect(condition)` and `@supports(condition)`
  suffixes (any number, in any order among the other suffixes): the condition is an integer expression that may name the
  field itself, earlier fields, `#define` constants, enum members and caller variables, and a read fails when it
  evaluates to zero. A value outside `@expect` is malformed data and one outside `@supports` is unsupported data; the
  new `CStructConstraintException` (a `CStructReadException` with the code `ReadFailed`) carries `Kind`
  (`ConstraintKind.Malformed` or `Unsupported`), the `Constraint` text, the field and the offset. The runtime layout,
  every generated reader and a generated view's new `Validate()` report the same failure. A fixed struct with
  constraints on its own or its anonymous struct members' fields is decoded by its fixed-offset plan with each condition checked right after its field,
  so no fast path can skip one (a constraint in a nested struct or an anonymous union keeps the struct on the member-by-member
  reader), and writes ignore constraints and keep the fixed-offset writer. A whole root read from memory is decoded
  directly and its conditions checked without the engine; a failing condition re-reads the root through the engine, which
  raises the failure. A constraint on a union member,
  padding or an unnamed bitfield is a layout error. A generated reader keeps its fixed-offset reader for a struct with
  constraints and checks them in field order after decoding, and a condition that cannot fail (comparisons, logical
  and bitwise operators) is evaluated without an exception handler.
- **Value-type structs.** `[CStructLayout(Shape = GeneratedShape.Struct)]` (project default `CStructSharpShape`) generates
  every struct of a fixed-size layout as a C# `struct` instead of a class, so a read allocates nothing for the value and
  the value can be stored, returned and used across `await`. A fixed array of numbers becomes a generated inline array
  (`InlineArrays.ByteArray4`, with an indexer, `AsSpan()`, `ToArray()` and `Length`); text stays a `string`. It needs the
  `Reader` or `Parser` surface and a layout without a union, conditional member, pointer, runtime-sized or
  multidimensional array, array of structs or enums, custom codec or terminated string; anything else is the new error
  CSG014 with the member that does not fit. The members of a value-type struct are public fields (an array is read in
  place and no property copies it), a struct may be at most 1,024 bytes, and the generated fixed reader fills it
  without zeroing it first; a value type saves allocation rather than time.

### Performance

- A fixed struct with field constraints is decoded through its fixed-offset plan, with each condition checked right after
  its field, instead of member by member; this includes the fields of its anonymous struct members. A whole root with
  constraints on its own fields, read from memory, is decoded and checked without the engine, and a constrained root is
  serialized by the direct fixed-root writer (a write checks nothing). In a micro-benchmark of a 28-byte header, a parse
  with one constraint that names its own field went from about 278 to 160 ns, and constrained
  serialization from about 164 to 66 ns, the cost of an unconstrained one. A layout without constraints is unchanged.
- A static plan binds the slot of each captured field once per layout and caches whether the field is an integer, instead
  of looking both up on every read.

## 0.13.0 — 2026-10-24

This minor release lets a project choose how much code the generator writes, makes generated views reach far more
members, and adds an option to read invalid text without failing. The changes are additive: no existing API changed.

### Added

- **Generate less code.** `[CStructLayout(Surface = ...)]` chooses how much the generator writes. `GeneratedSurface.Full`
  (the default) is today's output. `GeneratedSurface.Reader` keeps the typed classes, `Parse` and `TryParse` over a span,
  an array or a `ReadOnlyMemory<byte>`, `Sizes`, `Offsets` and the views, and leaves out the writers, `Update`, the
  sequence, stream and asynchronous readers, `Records`, the path operations, the runtime `Layout` and the view
  enumerators. `GeneratedSurface.Views` keeps only the views, the constants and the enums. Every struct costs the same
  generated code however small it is, so a project with hundreds of layouts of which it reads a few members each compiles
  and ships much less. `Surface = Views` with `Views = false` generates nothing and reports the new error CSG011.
- **Views reach more members.** A view exposes an array whose length comes from earlier members (`CountOf<Name>()`, the
  bytes, one element and `Copy<Name>To(Span<T>)`, which decodes the whole array in one pass) and every member placed
  after such an array, reading it at an offset the view computes with the reader's own count limits and failures.
  Aligned layouts round the computed offset up to the member's alignment. A view also exposes encoded text arrays
  (`utf8`, `latin1`, `cp437`, `utf16le`, `utf16be`) as bytes and as a string, fixed custom codec members as bytes and as
  the codec's value, and a bulk copy for fixed numeric arrays. A count that needs a caller variable, a value that is not
  read yet, or a member after something the view cannot measure is not exposed, as before, and a newly reachable
  member named like one of the view's own members (`bytes`, `to_object`) stays hidden instead of breaking a build that
  compiled before. A derived member that would clash with a member of the layout (`data_bytes` next to `data[n]`, or
  `ptr_address` next to a pointer `ptr`) takes a trailing underscore, and a count that names a member of a nested struct
  whose view has no property for it hides the array instead of generating code that does not compile. A nested view at a
  computed offset keeps the bytes after it, as one at a constant offset does, so its pointer targets resolve alike.
- **Read invalid text without failing.** `ReadOptions.InvalidText = InvalidTextHandling.Replace` reads each invalid UTF-8
  sequence, unpaired UTF-16 surrogate and non-ASCII byte of an ASCII string as U+FFFD and continues, for `utf8` and UTF-16
  buffers, `wchar[N]` and terminated strings, in the runtime, in generated readers and in generated views. The default,
  `Fail`, is unchanged, and lengths, offsets and read budgets are the same either way. The option is managed API only:
  the browser bridge does not expose it.

### Performance

- A generated view checks the element count of a runtime-sized array against the array limit without building a read
  cursor unless the count fails, and skips the exception handler when the count is only a view property. A loop over
  `Name(i)` is about four times faster, and the count call itself about twice as fast. The new public
  `ReadCursor.ArrayLimit(ReadOptions?)` supports this; it is additive. Reading the bytes once or calling
  `Copy<Name>To` remains the fastest way to visit every element.

### Documentation and tooling

- The views guide explains which view members exist, how derived member names are chosen, and how to loop over a
  runtime-sized array without paying for the count on every element.
- The documentation lint tool `markdownlint-cli2` moves to 0.24.0, which resolves two high `markdown-it` advisories, and
  the audit exception that no longer matched an advisory is removed. Dependabot updates for the frontend, documentation
  and benchmark dependencies are applied.

## 0.12.1 — 2026-10-04

This patch reduces allocations and speeds up memory analysis, numeric matrices, text handling and fixed-record
operations. It also reduces the NuGet package size and adds reproducible performance comparisons.

### Changed

- The NuGet package's `CStructSharp.xml` documents only the public API. The compiler also wrote the documentation of
  every internal and private member, about three quarters of the file, which IntelliSense never shows. Each copy
  shrinks from 2.1 MB to 0.5 MB and the package from 1.68 MB to 1.15 MB. No public documentation is removed, and
  package validation now rejects internal documentation.

### Performance

- Reduce memory-session member-selection allocations for wide structs and share equivalent built-in scalar
  preparation within each memory schema. Preserve promoted-member failures, source interactions and per-type
  validation; caller-supplied codecs and declarations keep independent preparation.
- Materialize memory-session numeric arrays directly into owned storage while preserving element-by-element source
  requests, cancellation and budgets. Bound BTF name lookup caching and share successful scalar/bit-slice compilation
  within each metadata table, keeping independent root graphs, diagnostics and validation.
- Reduce temporary allocations when serializing bounded text and short wide-character fields, including runtime
  span, stream and async output. Runtime writes retain normal tiered compilation to limit first-use cost.
  Generated bounded-text writes encode directly into their destination after validation.
- Reduce temporary storage and per-character work when runtime readers decode wide and byte-counted text from
  memory, including buffered async input, while preserving owned strings and original failure behavior.
- Materialize runtime numeric matrix rows without a temporary flat reference array, and reduce allocation while
  validating matrices for serialization. Specialize generated fixed bitfield leaf readers while preserving repeated
  read charges, caller construction effects and original failure paths.
- Bulk-encode generated numeric matrix rows into owned serialization output, retaining scalar writes for borrowed
  spans and failure fallbacks. Construct complete nested runtime values inside general-engine static plans without
  repeated presence bookkeeping; preserve captures, mutable ownership and cancellation checkpoints.
- Decode generated numeric multidimensional arrays directly into owned rows, removing flat temporary arrays and
  copying. Reduce generated UTF/Latin-1 text scratch storage and padded Latin-1 string allocations while preserving
  strict validation and error details.
- Speed up fixed-root runtime reads by constructing complete member slots, reduce runtime numeric call overhead,
  and inline bounded generated fixed-record helpers. Preserve validation, conversions, ordering, mutation and
  owned results; retain general-path fallbacks.

**Measured against 0.11.1.** These results include the changes shipped in 0.12.0 as well as this patch; the
0.12.0 migrations below still apply. Identical benchmark sources, inputs and complete owned results were measured
on an AMD Ryzen 9 9950X, Windows 11, .NET 10.0.12, with production tiering and PGO enabled. Three alternating
process pairs used 24 warmup iterations and 15 measured iterations each. Times are medians of launch medians;
speedup ranges are the observed paired ratios, not confidence intervals. Every measured iteration was retained.

| Operation | 0.11.1 | 0.12.1 | Observed speedup range | Allocated per operation, before → after |
| --- | ---: | ---: | ---: | ---: |
| Generated bitfield leaf parse | 57.7 ns | 16.5 ns | 3.45–3.55× | 32 → 32 B |
| Generated 256 × 256 `uint16` matrix parse | 55.7 µs | 3.48 µs | 15.93–16.23× | ≈264.1 → 136.0 KiB |
| Generated matrix serialization, same input | 116.2 µs | 46.5 µs | 2.48–2.51× | ≈128.1 → 128.1 KiB |
| Runtime fixed-record serialization, 28 bytes | 44.8 ns | 34.1 ns | 1.29–1.32× | 56 → 56 B |
| Runtime matrix serialization, same input | 712.5 µs | 580.5 µs | 1.18–1.29× | ≈1,150.7 → 640.4 KiB |
| Runtime text parse, 4 KiB | 5.42 µs | 0.848 µs | 6.38–6.43× | 26,952 → 12,568 B |
| Memory-session owned byte-array read, 16 bytes | 468 ns | 387 ns | 1.21–1.27× | 1,912 → 224 B |
| Memory-session owned byte-array read, 4 KiB | 108.4 µs | 86.2 µs | 1.23–1.28× | ≈430,313 → 4,304 B |

These eight cases showed repeatable reductions under the comparison's screening rules. Of the other 22 selected
cases, five stayed within the timing margin and 17 remained unstable. In particular, small generated serialization,
mapped packet reads and 256 generated text records do **not** support a speedup claim. Wide-member selection
still reduced allocation from 26,400 to 288 bytes, and preparation of 1,000 pointer definitions from 18.7–19.0 MB
to about 0.515 MB, but their timings remained variable. The initial six-warmup campaign also remains inconclusive.
See the [complete measurements, limitations and reproduction commands](benchmarks/experiments/release-0.12.1/README.md),
including every selected case and the retained samples. These observations do not establish performance on other
workloads or machines.

**Complete memory-image workflows.** The application sources are identical on both versions. Three fresh process
pairs per runtime use one private Linux memory image with a warm operating-system cache. Bootstrap and first calls
include preparation; repeated calls start after five seconds of warmup. All workflow-result and symbol hashes match
across all 12 JIT/Native AOT processes. These are capture-specific results, not cold-disk throughput measurements.

| Runtime / operation | 0.11.1 | 0.12.1 | Observed speedup range |
| --- | ---: | ---: | ---: |
| JIT: bootstrap (first) | 1,061.9 ms | 259.8 ms | 4.04–4.09× |
| JIT: process listing (repeated) | 18.5 ms | 2.294 ms | 7.96–8.14× |
| JIT: open-file listing (repeated) | 12.7 ms | 2.673 ms | 4.67–4.74× |
| JIT: module listing (first) | 898.7 ms | 26.3 ms | 32.73–35.43× |
| JIT: network listing (repeated) | 85.6 ms | 37.6 ms | 2.22–2.32× |
| Native AOT: bootstrap (first) | 695.2 ms | 152.7 ms | 4.49–4.72× |
| Native AOT: process listing (repeated) | 31.9 ms | 5.300 ms | 5.93–6.07× |
| Native AOT: open-file listing (repeated) | 22.5 ms | 5.435 ms | 4.12–4.15× |
| Native AOT: module listing (first) | 503.9 ms | 11.0 ms | 42.58–58.29× |
| Native AOT: network listing (repeated) | 128.4 ms | 70.9 ms | 1.81–1.82× |

### Documentation and tooling

- Refresh the README serializer comparison and add a measured comparison with 0.11.1, including allocation costs,
  production JIT and Native AOT results, uncertainty, and reproduction instructions.
- Refresh the explorer catalog for 73 added regression tests. Re-review mutation-equivalence entries after codec
  changes and remove four proofs that no longer apply; test and mutation scopes remain unchanged.
- Add a fast managed development test profile, bounded parallel test orchestration and parallel generator tests.
  Keep exhaustive sweeps in full, CI and release runs, and document the edit-loop and final-validation commands.
- Document the measured speed and reliability limits of short Impact comparisons, with isolated runners that reuse
  existing benchmark cases, including a production tiering/PGO comparison runner. Clarify that 3% flags and
  smallest-median selection do not establish confidence.
- Add development performance comparisons with immutable, source-validated build bundles, automatic CPU affinity,
  full-sample timing and allocation reports, and targeted confirmation. Document the workflow for contributors and agents.

## 0.12.0 — 2026-10-03

Buffered reads (multi-segment sequences, `*Async` reads and generated stream parsing) now give exactly the span
result at every read budget, debug records name pointer targets by their result path, and the npm package recovers
from very large parses by replacing its worker. ISF imports and large numeric arrays are faster. Four changes are
breaking; each entry below gives its migration.

### Breaking changes

- **Breaking (debug records):** every pointer level a debug read follows adds a `value` segment to the paths of the
  target's records, in `ParseWithDebug` and `ReadValueWithDebug` alike. A struct target's members are
  `root.ptr.value.a` (was `root.ptr.a`), a union target's own record is `root.uptr.value` (was `root.uptr`, the path of
  the pointer's address record), a selected scalar target is `root.bytep.value` (was `root.bytep`), the levels of
  `uint8 **deep` are `root.deep.value` and `root.deep.value.value`, and element 3 of a counted target is
  `root.nodes.value[3].a` (was `root.nodes[3].a`). Every element of a pointer array keeps its index: the pointers of
  `uint8 *bytes[2]` are `root.bytes[0]` and `root.bytes[1]` (both were `root.bytes`), with the targets
  `root.bytes[0].value` and `root.bytes[1].value`. A whole-root debug parse now also records scalar, enum, string and
  caller-codec pointer targets, intermediate pointer levels, and each element of a counted target of numbers,
  characters, enums or values; a selection of a pointer with a level left records that level's target too. The record
  of a pointer's stored address keeps the pointer's path, so no target record shares it. Apart from the elements of a
  scalar array, which still share their member's path, a record's path is now its value's path in the result and,
  except inside a counted target, a valid selection path. Update conflict detection compares the same ranges as
  before. Migration: match target records by the path with `.value` inserted after each pointer, as in the result's
  `Pointer.Value` and in `ReadValue` paths, and match each pointer-array element by its index; code that inserted the
  `value` step itself (as the inspector's JSON highlighting did) drops that step. (#55)
- **Breaking (browser bridge, contract v10):** a parse or other operation that runs out of WebAssembly memory now fails
  with the new error code `resource-exhausted` instead of `operation-failed`, with a message that suggests a fresh
  worker or process or a narrower root; the explorer and the inspector show a recovery hint for it. Envelopes report
  `contractVersion` 10. Migration: code that switches on `error.code` should handle `resource-exhausted`; code that
  checks `contractVersion === 9` should accept 10 (#51).
- **Breaking (stream consumption):** a buffered read of a stream that cannot seek (`ParseAsync` and the other `*Async`
  reads, the generated `Parse(Stream)` and `ParseAsync`) can consume more than `MaxTotalBytesRead` plus one byte when
  the value addresses bytes past them - through alignment padding, a pointer target, or a `T v[EOF]` count - because the
  read now goes on until it gives the span result (#52). The buffer doubles as it grows, so the read takes at most about
  twice the bytes the value addresses (a `T v[EOF]` count reads to the stream's end), and one buffer holds at most about
  2 GiB (`CStructReadLimitException` beyond). Migration: to cap what a non-seekable source may give up, wrap it in a
  stream that ends at your limit.
- **Breaking (generated-code helpers):** the generated-code helpers `ReadCursor.BufferStream`,
  `ReadCursor.BufferStreamAsync`, `ReadCursor.CopySequence`, and `ReadCursor.WithCancellation` are replaced by
  `ReadCursor.ReadSequence`, `ReadCursor.ReadStream`, and `ReadCursor.ReadStreamAsync`, which take the span reader as a
  struct implementing `IBufferedReader<TResult>` (#52), so each run is a direct call that allocates nothing. Code
  generated by this version calls the new helpers. Migration: a hand-written caller wraps its span reader and state in
  such a struct and passes it to the matching new helper instead of buffering and parsing itself.

### Fixed

- A `MemorySchema` (and a BTF or ISF import) accepts a struct or union member placed more than 1,000,000 bytes from
  the start of its container. Such metadata used to fail with a `CStructReadLimitException` about
  `MaxArrayElements` from an internal placement check (#57).
- In the npm package, a second very large parse in the same process no longer fails because an earlier one grew the
  WebAssembly memory, which never shrinks. A source worker is replaced after a parse result of 64 MiB or more, or after
  running out of memory; the next request starts a fresh worker, and a `compile()` handle compiles its layout into it
  again. The calling thread's runtime cannot be replaced and keeps its largest size; pass `signal` to send very large
  debug parses to the worker (#51).
- The browser bridge writes a result larger than 4 MiB in 4 MiB segments instead of doubling one array, so a large
  parse result needs about twice its size in WebAssembly memory instead of up to three times. Smaller results use the
  same single buffer as before (#51).
- A multi-segment `ReadOnlySequence<byte>`, every `*Async` read, the generated `Parse(Stream)`, `ParseAsync` and
  multi-segment `Parse`, and `ParseManyAsync` of a runtime-sized root now give exactly the span result at every read
  budget (#52). They copied only `MaxTotalBytesRead` plus one byte, but padding, pointer targets and `T v[EOF]` counts
  move past bytes without charging the budget. An aligned layout at its smallest budget failed with a short read, and
  `uint8 a; uint32 v[EOF];` could return a truncated array. The copy now grows and the read runs again when the value
  needs bytes past it, and a custom codec again sees the whole remaining input; a read inside the first copy costs
  nothing more.

### Performance

- Constructing a `MemorySchema`, including every BTF and ISF import, no longer compiles an internal layout of the
  whole type graph to re-check placement that validation has already checked. Importing the one-struct ISF profile of
  `MemoryAnalysisBenchmarks.ImportIsf` now allocates about 21 KB instead of 67 KB (v0.10.0: 53 KB) (#57).
- Bulk-decoded arrays of fixed-width numbers (integers, floats, `bool`, `int24`/`uint24`) are allocated without
  the zeroing pass that every element then overwrote, in the runtime reader and in generated code (the
  member-by-member and fixed readers). This removes one full memory pass from parsing a large array, such as a
  1 MiB `uint32` array. Generated readers now call `GC.AllocateUninitializedArray`; results are unchanged. (#56)
- The total read-budget check on in-memory and budget-stream reads is a single comparison again, with the failure
  handling moved out of line, so the hot path no longer carries a `try`/`checked` block. Scalar path reads
  (`ReadValue`) measure the same or up to 2 % faster; limits, failure messages and the bytes charged are unchanged (#53).

### Documentation and tooling

- The engine golden dump mode (`CSTRUCTSHARP_ENGINE_GOLDEN_DUMP`) gives each test and group a unique file name (a
  sanitized id plus a short hash of the full id), so parallel tests whose ids differ only in punctuation or case no
  longer share a file or fail with an `IOException` on Windows. Dumps made before this change use different names;
  make the before and after dumps with the same version (#54).
- The `Impact` benchmark category now includes the generated and runtime parse of a 1 MiB `uint32` array (55 cases),
  so the quick before/after check covers large numeric arrays. (#56)
- The large-data guide explains how WebAssembly memory grows after a large parse, which runtime keeps it, and when to
  pass `signal`; the browser API guide explains `resource-exhausted` (#51).
- The large-output stress test's worker scenario now really runs in the worker and checks that it did, and a new
  scenario runs several large parses in one process. The package consumer check covers worker recycling (#51).
- The async, reading, sequence, and error guides explain why a buffered read can need bytes past its first copy, with
  a worked padded-struct example. The engine byte-budget sweep checks that the sequence and async forms agree with the
  span at every budget (#52).
- The documentation gate and the weekly dependency check run `tools/quality/npm-audit.mjs`, which fails on a
  high-severity npm advisory unless `contracts/quality/npm-audit-exceptions.json` records it with a reason, and fails
  when a recorded exception no longer matches. The first entry accepts GHSA-vfj7-8cjw-p6xm in `braces`, which has no
  fixed release and reaches only the documentation Markdown linter.

## 0.11.1 — 2026-10-01

Volatility 3 ISF profiles of real Linux kernels now import. Before this release, importing `task_struct`,
`mm_struct`, `net` or `module` from a kernel profile failed with `Invalid ISF metadata: The given key was not present
in the dictionary`, even with `BestEffort`.

### Added

- `IsfMetadata.Symbols` (`IReadOnlyDictionary<string, ulong>`) and `IsfMetadata.TryGetSymbol(name, out address)`
  read the ISF `symbols` table. Addresses are returned as recorded, without relocation; a negative recorded number
  (some generators write top-half kernel addresses that way) is returned as its unsigned 64-bit pattern. A symbol
  without an integer address throws `CStructLayoutException` on first access.
- `IsfMetadata.UserTypeNames` lists the `user_types` names in ordinal order.

### Changed

- A struct, enum, or base type name that an ISF document references but does not define (a forward declaration)
  imports as an address-only `MemoryTypeKind.Incomplete` type with a diagnostic, in strict and best-effort imports.
  A pointer to it reads as an address. Embedding it by value still fails a strict import, now with a message that
  names the missing type; a best-effort import turns the embedding type into a raw-bytes placeholder. A root name
  missing from `user_types` throws `CStructLayoutException` naming it.
- ISF bitfields are placed in the storage unit a C compiler uses: an integer of the storage type's size at a
  multiple of that size, holding the same physical bits. Profiles that record the byte holding a slice's first bit
  no longer seem to overrun their struct, so types like `desc_struct` import instead of failing or
  becoming raw bytes. A packed struct's slice that crosses an aligned unit keeps its recorded place when that fits the
  struct and otherwise moves to a narrower aligned unsigned integer; a `_Bool` bitfield reads through an unsigned
  integer. `MemoryField.Offset` and `BitOffset` of an imported ISF bitfield can therefore differ from the profile's
  numbers.
- An ISF enum's storage width comes from its own `size`, and a negative constant makes it signed, so a packed enum
  over an `unsigned int` base and an enum with negative constants over an unsigned base import and read correctly.
- A by-value member of an incomplete type now fails `MemorySchema` validation with a message that names the
  incomplete type, rather than reporting that the member exceeds its containing extent.

### Performance

- `IsfMetadata` indexes its type tables once per document, so a lookup by name no longer scans the JSON object.

### Documentation and tooling

- The memory schema guide explains ISF symbols, forward declarations, and how ISF bitfields and enums are placed.
- The complete mutation check is no longer a release step. The maintainer starts it by hand when a change warrants
  it; the release process and mutation-testing guides say so.

## 0.11.0 — 2026-10-01

This release is about speed, for both the generated code (`[CStructLayout]`) and the runtime that reads and writes
layouts without generated code. Measured against 0.10.0 on one machine (.NET 10, BenchmarkDotNet's in-process Quick
job, median of 3 rounds):

| Generated code | 0.10.0 | 0.11.0 | Change |
| --- | --- | --- | --- |
| Parse a 256-element nested struct (`Nested256`) | 11.1 µs | 5.8 µs | 48 % faster, 55 % less memory |
| Serialize a fixed record | 25 ns | 13 ns | 47 % faster |
| Parse with debug ranges | 634 ns | 425 ns | 33 % faster |
| Parse a conditional layout | 1.0 µs | 787 ns | 24 % faster |
| Parse a fixed record | 14 ns | 11 ns | 22 % faster |
| Parse strings | 6.1 µs | 4.8 µs | 21 % faster |
| Zero-copy view over 256 nested structs / a PNG header | 413 ns / 6 ns | 193 ns / 1 ns | 53 % / 78 % faster |
| Write a record to a stream | 31 ns | 19 ns | 38 % faster |
| Parse 256 records in a loop | 3.3 µs | 2.5 µs | 25 % faster |

| Runtime (`CStruct`) | 0.10.0 | 0.11.0 | Change |
| --- | --- | --- | --- |
| Parse a conditional layout | 34.3 µs | 11.7 µs | 66 % faster, 58 % less memory |
| Parse a small root from memory | 483 ns | 180 ns | 63 % faster |
| Resolve an address in a runtime-sized nested array | 707 ns | 292 ns | 59 % faster, 92 % less memory |
| Parse a record sequence (`ParseMany`, 256 records) | 56.0 µs | 29.0 µs | 48 % faster, 65 % less memory |
| Parse a pointer graph | 645 ns | 364 ns | 44 % faster, 70 % less memory |
| `ParseAsync` from a memory stream | 339 ns | 198 ns | 42 % faster, 58 % less memory |
| Update a field in place | 697 ns | 448 ns | 36 % faster, 74 % less memory |
| Parse with debug ranges | 618 ns | 409 ns | 34 % faster |
| Read a typed small root | 977 ns | 663 ns | 32 % faster |
| Parse strings | 6.4 µs | 5.0 µs | 22 % faster, 57 % less memory |
| Memory analysis: cached or cross-page scalar read | 396–398 ns | 88–94 ns | 76–78 % faster, 82 % less memory |
| Memory analysis: follow 4,096 stored pointers | 2.06 ms | 1.05 ms | 49 % faster, 75 % less memory |

In the npm package, a parse that runs in the worker is 15–17 % faster (256 KiB–1 MiB inputs), and debug parses of
any size now complete (a 4 MiB input with 2.1 million debug records used to fail).

Of the 86 cases measured in both versions, 62 got faster and most of the rest are unchanged. Two got worse and are
tracked for the next release: parsing a 1 MiB `uint32` array is about 8 % slower in both the generated code and the
runtime (#56), and importing ISF memory metadata allocates 24 % more, at unchanged speed (#57).

### Breaking changes

- **Breaking (custom codecs):** a custom codec's `FixedSize` is authoritative: the value always occupies exactly its
  declared size. Reads place the next members at their declared offsets even when `Read` reports fewer bytes, an input
  that ends before the declared size is a short read, and writes pad a shorter encoding with zero bytes. A codec that
  consumes or asks for more than its `FixedSize` fails. Migration: return `null` from `FixedSize` for a codec whose
  encoded length varies; otherwise make `Read` consume, and `Write` produce, exactly the declared size.
- **Breaking (values):** a one-dimensional array of a fixed-width number or `bool` is a `PrimitiveArray<T>` wherever it
  is read, including union member views, empty arrays, debug parses, selected reads and pointer targets, which
  returned `List<object?>`; rows of multidimensional arrays stay lists. Its indexer throws
  `ArgumentOutOfRangeException` for an index outside the array (it threw `IndexOutOfRangeException`). Migration: read
  arrays through `IList<object?>` (or `PrimitiveArray<T>` and its `Span`) instead of casting to `List<object?>`.
- **Breaking (layout):** in an aligned layout a struct's members are aligned from the struct's own first byte, as C
  lays them out, instead of from stream position 0. A record or root value at a stream position that is not a
  multiple of its alignment, a pointer target at an unaligned address, and the elements of an array of structs whose
  field has a smaller `@align` override now read and write what the same bytes in a span give. Reported positions
  (`ResolveAddress`, debug ranges, failure offsets, pointer addresses) remain stream positions. Migration: if your
  data relied on alignment counted from the start of the stream, position the stream at a multiple of the struct's
  alignment or add the padding explicitly (an `@N` offset or a padding field).
- **Breaking (reading):** an aligned struct whose input ends inside its padding fails with `ReadFailed` from every
  source, as a span already did; a stream missing only the tail padding used to succeed. Migration: supply the padding
  bytes (a struct's size includes its tail padding, see `GetStructSizeInBytes`), or use a packed layout
  (`aligned: false`) when the format stores no padding.
- **Breaking (language):** layout expressions use exact 128-bit integers instead of 32-bit ones, so conditions,
  switches and counts can use any 64-bit field (`if (next != 0)` on a `uint64` kernel address,
  `case 0xFFFFFFFFFFFFFFFF:`). Arithmetic stays checked, shift counts are 0-127, and `/` and `%` truncate toward zero
  as in C. A count, offset, bit width or `@align` value is range-checked where it is used, and the failure names the
  value. A literal is its exact value: `0xFFFFFFFF` is 4294967295, as in C, where it used to be -1. The language
  contract is `portable-v1.json` revision 4. Generated code uses `Int128` in `CStructSharp.Generated.Expressions`
  (`RequireInt32`, `RequireInt32Wide` and `Overflow` are removed); caller variables stay
  `IReadOnlyDictionary<string, int>`. Migration: regenerate code with this version; write `-1` (or the intended
  positive value) where a hex literal meant -1, and compare a signed field with a signed literal or declare the field
  unsigned.
- **Breaking (language):** a layout expression can only use integer-valued fields: integers, characters, `bool`,
  enums, pointers (the stored address) and custom-codec values that decode to an integer. Naming text, an array, a
  struct or union, or a floating-point, fixed-point or UUID field is a layout error when the layout is built. Before,
  text named another variable, an array gave its last element, floats were rounded, and operations disagreed. An
  integer outside the 128-bit range, such as a large pointer address, fails with its exact value. Migration: read the
  field as an integer or an enum (a four-character tag as `enum chunk : uint32 { IHDR = 0x52444849 }` with
  `case chunk.IHDR:`), or name a numeric field.
- **Breaking (language):** an `@N` offset assertion is a constant, like `@align(N)`: it is evaluated once when the
  layout is built and can use numbers and `#define`s, but not fields or caller variables. It counts from the start of
  the field's own struct, as C's `offsetof` does; after a runtime-sized field it counted from the start of the input,
  so a nested struct failed on correct data. Generated writers for such layouts now compile. Migration: assert a
  constant offset, or define the value with `#define`.
- **Breaking (behavior):** a struct follows its pointers after its last field is read, in declaration order, instead
  of at each pointer field, in the runtime and in generated code. Values are unchanged, but `ParseWithDebug` lists a
  pointer's target records after the struct's own fields, and a bad field after a pointer is reported before an
  unreadable pointer target. Migration: look debug records up by path, not by position.
- **Breaking (browser bridge):** the interop contract is version 9: every managed export returns the same result
  envelope, and write results hand their bytes over through `TakeOutput`. The managed `ParseWithDebug`,
  `SerializeCompiled` and `UpdateCompiled` exports are removed. The public JavaScript API is unchanged; only the raw
  adapter from `loadCStructSharpWasm()` changes: its `serialize` and `updateStream` return an envelope instead of
  bytes or a thrown JSON message. Migration: read `result.data` when `result.success` is true and `result.error`
  otherwise, instead of catching.
- **Breaking (memory API):** the memory-analysis API uses the core library's value types, exceptions and limit names.
  A union reads as a `UnionValue` and is written from one (`FromRaw` copies exact bytes, `FromMember` encodes one
  member over zeroes); its read charges the byte budget once for the storage and once per member. An array reads as a
  `PrimitiveArray<T>` or a `List<object?>`. `MemoryAccessException` derives from `CStructReadException` (`Code` is
  `ReadLimitExceeded` for a budget failure), `MemoryPatchCommitException` from `CStructWriteException`, and bad
  paths, values and definitions throw `CStructPathException`, `CStructWriteException` and `CStructLayoutException`.
  `MemoryAccessContext` takes init properties: `MaxTotalBytes` (64 MiB), `MaxRequests` (100,000), `MaxNestingDepth`
  (256, was 128) and `MaxPointerDepth` (64). `MemoryTypeKind.Opaque` is renamed `RawBytes`. Migration:

  | Before | After |
  | --- | --- |
  | `new MemoryUnionSelection(member, value)` | `UnionValue.FromMember(unionName, member, value)` |
  | raw `byte[]` written to a union | `UnionValue.FromRaw(unionName, bytes)` |
  | `(StructValue)session.Read(...)` of a union | `(UnionValue)session.Read(...)` |
  | `(object?[])session.Read(...)` of an array | `(IList<object?>)`, or `PrimitiveArray<T>` for a typed `Span` |
  | `pointer.Bits` | `pointer.Address` |
  | `catch (ArgumentException)` / `catch (KeyNotFoundException)` around paths | `catch (CStructPathException)` |
  | `catch (ArgumentException)` around values or schemas | `catch (CStructWriteException)` / `catch (CStructLayoutException)` |
  | `ex.SourceId`, `ex.Address` | nullable `string?`, `ulong?` |
  | `new MemoryAccessContext(maxBytes: n, maxDepth: d, cancellationToken: t)` | `new MemoryAccessContext { MaxTotalBytes = n, MaxNestingDepth = d, CancellationToken = t }` |
  | `context.MaxBytes`, `context.MaxDepth` | `context.MaxTotalBytes`, `context.MaxNestingDepth` |
  | `MemoryTypeKind.Opaque` | `MemoryTypeKind.RawBytes` |

- **Breaking (API):** the BTF and ISF importers parse the metadata once and import a root with a
  `MetadataImportOptions` record (`PointerSize`, `BestEffort`, `MaxTypes`). `IsfMetadata` is a parsed document
  instead of a static class, so one document serves several roots, and ISF imports gain best-effort mode. Migration:

  | Before | After |
  | --- | --- |
  | `metadata.Import(id, pointerSize: 4, bestEffort: true)` | `metadata.Import(id, new MetadataImportOptions { PointerSize = 4, BestEffort = true })` |
  | `IsfMetadata.Import(json, "task", pointerSize, isLittleEndian, maxBytes, maxTypes)` | `new IsfMetadata(json, isLittleEndian, maxBytes).Import("task", new MetadataImportOptions { PointerSize = pointerSize, MaxTypes = maxTypes })` |

- **Breaking (API):** `Codec.ReadLeb128`, `ReadCursor.Align`, `ReadCursor.RequireTerminatedStringBytes`,
  `WriteCursor.Align` and `WriteCursor.FailUnwritable` are removed; `MemorySchema.CompiledLayout` and
  `MemorySchema.GetCompiledName` are internal; `PointerRequest.TargetTypeId` is non-nullable. Migration: decode LEB128
  with `ReadCursor.TakeLeb128`; for alignment, move `Position` to the padded offset (writers: `Pad` the gap); use
  `MemorySchema.Types` and `GetType` for metadata; drop null checks on `TargetTypeId`.
- **Breaking (npm raw adapter):** `RawWasmAdapter` in `index.d.ts` declares what the adapter from
  `loadCStructSharpWasm()` really has (`resolveAddressSource`, `collectBytes`, `getStaticPlan` and the `writers`
  argument of `compile`) and no longer has `exports`, which also left the runtime object because calling the managed
  exports directly bypassed the output handshake. The adapter checks at load that every managed export the page and the
  source worker call is present. Migration: call `serialize`, `updateStream`, `parseBytes` or `getStaticPlan` on the
  adapter instead of `exports.CStructSharpWeb.Wasm.CStructExports`, or use the public `parse`/`parseWithDebug`.
- **Breaking (npm raw adapter):** `parseSource(definition, source, options, debug)` requires `options` (or `null`) and
  `debug`; an omitted `debug` no longer means `true`. Migration: pass `null` and an explicit `true` or `false`.
- **Breaking (memory analysis):** `MemorySession` paths use the layout path grammar and its messages, relative to the
  type they name: an empty path is the value itself and a path may start with an array index (`[2].next`). Surrounding
  white space is ignored; `a.[1]`, a member name that is not an identifier (`bad-name`, `a b`) and an index with a
  trailing NUL character are rejected. A `MemorySchema` rejects a member whose name is not an identifier (a letter or
  underscore, then letters, digits and underscores). Migration: rename such members in the metadata (for example
  replace other characters with `_`) and write `a[1]` for `a.[1]`.
- **Breaking (generated-code support):** 16 members of `CStructSharp.Generated` that generated code never calls are
  internal: `Codec.DecodeBoundedText`, `FindTerminator`, `MergeBits`, `ToBitfieldValue`, `ToGuid` and
  `WriteUnsigned`; `ReadCursor.Remaining`, `Source`, `FailLimit`, `RequireBoundedTextBytes` and `TakeBoundedText`;
  `WriteCursor.IsGrowable`, `Written`, `FailLimit`, `RequireStringBytes` and `Unit`. The support types (`Codec`,
  `ReadCursor`, `WriteCursor`, `CompositeCursor`, `BitfieldSlot`, `Expressions`, `RecordSequence`, `RecordReader<T>`,
  `TerminatedTextEncoding`) are hidden from IntelliSense, and the WASM bridge's `CStructJsonContext` is internal.
  Generated code is unaffected. Migration: code that called one of these members directly uses the `CStruct`
  operations or the generated members instead.
- **Breaking (paths):** `Parse`, `ParseWithDebug` and their async and sequence forms reject a path that selects a whole
  struct array or a row of one (`root.items`), with the error that points to `ReadValue`; they returned the first
  element. A nested debug parse names an element's records with its index (`root.items[1].a`, as a whole-root debug
  parse does), where it gave `root.items.a`. Migration: select one element (`root.items[1]`), or read the array with
  `ReadValue` or `ReadValueWithDebug`; look element records up by their indexed path.

### Added

- `@count(N)` on a pointer declarator reads `N` consecutive elements at the target: `uint8 *iv @count(iv_len);` gives
  `Pointer.Value` a byte array (a string for `char`, a list for other types). `N` may name a field declared after the
  pointer, as in PKCS#11's `CK_GCM_MESSAGE_PARAMS`. `MaxArrayElements` and `MaxPointerTargetBytes` apply, and
  generated code reads counted targets as `Pointer<T[]>`. Writing stores the address only; a path cannot select a
  counted target, and the memory API does not project counted pointers.
- A syntax error's `CStructLayoutException` sets `Line` and `Column`, as a declaration error's does.

### Changed

- One compiled engine runs every runtime read, write and update of a layout that is not fixed-size, from a stream, a
  span or memory: parses (including debug and nested-path reads), `ResolveAddress`, `GetArrayLength`, `Serialize`,
  `Write`, `Update`, their async forms and the memory API. Each struct is compiled once into a flat program of steps;
  the fixed-layout fast paths still run in front of it. Results are unchanged apart from the breaking changes above.
- Inspector schemas name enum members in conditions (`dicom_vr.AE`, `glb_chunk_kind.Json`) instead of magic numbers,
  and the Zstandard schema reads its magic as `uint32`.
- Explorer lessons show what to know first, an exercise, the answer behind a disclosure, and a link to the guide.
- The explorer and the inspector share one layout editor and one "Operation settings" dialog from `apps/shared`, with
  the same wording in both apps (the inspector's "Schema settings" button is now "Operation settings"); both apps'
  production bundles are slightly smaller.
- npm package: `parseWithDebug` decides where to run by the rule `parse` uses: any byte buffer or view without a
  cancellation signal is parsed on the calling thread, up to 4 MiB for a debug parse (64 KiB for `parse`). An
  `ArrayBuffer` or `DataView` used to go to the worker; a 1 KiB one now parses 19-27 % faster.
- `ReadOptions.MaxTotalBytesRead` counts the bytes a read consumes, each byte once per read of it, in the runtime and
  the generated reader and on every input form, so smaller budgets can now succeed. A terminated array's scan for its
  terminator is no longer charged on top of its elements, and the terminator itself is charged once (the generated
  reader did not charge it); a terminated string is charged through its terminator instead of up to the end of its
  256-byte read chunk. `struct one { uint8 a[]; }` over `01 02 00` needs a budget of 3 (it needed 5, and 2 in generated
  code). A scan that would pass the budget fails with `CStructReadLimitException`; a generated `Parse(Stream)` reported
  it as a missing terminator. Regenerate generated code to pick up the terminator charge (`ReadCursor.TakeTerminator`).

### Fixed

- Browser package: a parse result longer than 2^27 characters (for example a debug parse of about 1.5 MiB of one-byte
  records) no longer rejects with "The encoded data was not valid for encoding utf-16le". The parse exports return
  their envelope as UTF-8 bytes, decoded with a UTF-8 `TextDecoder` on the calling thread and transferred as bytes
  from the worker. A result longer than 536,870,888 characters, the JavaScript string limit of V8, is a `read-budget`
  failure with an explanatory message instead of a runtime error.
- `ReadValueWithDebug` (span, memory, array, stream, sequence and async forms) reads every selection `ReadValue`
  reads: a scalar, an array, an element, a bitfield, a pointer, `.address`, a scalar `.value`, an enum, a string and a
  scalar or enum root, which failed with "does not resolve to a struct object". Each value read gets one record
  (`root.value [1,3)`, one per array element, a bitfield over its storage unit), named as a whole-root debug parse
  names it. The npm package's `parseWithDebug` with such a path as `root` works for the same reason.
- Browser package: a number `origin` option (`origin: 10`, as `index.d.ts` allows) failed as `invalid-json`; it is
  now read as its decimal text, so `10` and `"10"` give the same result, and a fraction or an out-of-range number is
  `invalid-input` with the origin message.
- Qualified names resolve on every operation: a field of an inline named struct (`struct { uint8 n; } hdr;
  uint8 v[hdr.n];`) no longer fails to parse, and a qualified name inside a nested named member resolves from the
  struct the expression is written in.
- Writers place an unsized wide-character array (`wchar name[]`) in an aligned layout where `Parse` reads it.
- A UTF-16 terminated string reads correctly from a stream that returns fewer bytes per read than asked.
- Address, array-length, selected-read and update operations use an enum or flag bitfield's own bits, not its whole
  storage unit.
- An anonymous promoted struct or union no longer counts toward `MaxNestingDepth`, on every operation.
- `UnknownMemberPolicy.Reject` accepts promoted members supplied on the parent value, and a mapped-class instance
  nested in a dictionary or `StructValue` root is written, on every write path.
- An update with `ClearUnionStorage = false` keeps the uncovered bytes of an anonymous union, as for a named union.
- Writing a string to a numeric field uses the invariant culture: `"1.5"` under de-DE stores 1.5, not 15.
- `CStruct.ToDefinition()` renders conditional members as their original `if`/`switch` groups.
- A `switch` with about 256 or more cases, and a generated layout with an array of pointers, compile.
- A mapped-class property binds to its layout member by the same rule in the generator and the runtime (`CSG102`
  reports an ambiguous match), and the analyzer's path check (`CSG200`) covers every method that takes a path, using
  the layout's own settings.
- On .NET 8, dividing a 64-bit or wider value by zero in an expression fails as on .NET 10.
- ISF import no longer stops about 42 pointer hops from the root; best-effort memory schemas give the same result in
  any definition order.
- Browser bridge and npm package: invalid `addressingMode` or `origin` values are `invalid-input`; `parse()` with an
  empty definition or invalid options resolves with a failure envelope; `update()` without options no longer throws.
- The explorer and inspector editors offer and highlight every word the language accepts, from the language
  contract's new `vocabulary` table; the explorer also completes the names a layout declares.
- A `[CStructMapped]` class nested in a partial interface compiles: the mapped generator no longer re-declares the
  interface as a class.
- The standalone ZIP entry (`cstructsharp-wasm.js`) rejects with the runtime's own startup error and tries again on the
  next call, instead of a generic message and a failure it kept.
- The explorer's editor offers "Format binary layout" when the CStruct language is passed explicitly, not only when it
  is left out.
- Path operations read and charge each byte before their target once. A terminated string, LEB128 value or
  variable-size custom-codec value before the target is no longer read again to find its end, and `ReadValue` of a
  whole terminated array (`uint8[]`, `one.a`) scans it once. Example: `ReadValue(data, "s.x")` for
  `struct s { cstring name; uint8 x; }` over `61 62 00 07` needs `MaxTotalBytesRead = 5` (was 9), the same as `Parse`.
  A smaller read budget can now succeed. When such an array has no terminator, the failure comes from the read's own
  scan, so on some inputs its reported offset is the end of the data (one byte later than before).

### Performance

- Runtime reads of data-dependent layouts are about twice as fast: the comparison benchmark's `packet` record parses
  and reads its fields in 352 ns instead of 745 ns, allocating 432 B instead of 1,544 B. Bitfield, union and pointer
  layouts parse 30-40 % faster, a 128-branch conditional record about 3 times faster, and `ResolveAddress` 30-55 %
  faster with about 90 % less allocation.
- Runtime writes and updates are faster: the `packet` record serializes in 235 ns instead of 496 ns and allocates only
  its result, and updates allocate 55-75 % less.
- Generated code is faster: the 79-byte `sensor` record parses in 16.1 ns instead of 27.3 ns and serializes in 8.5 ns
  instead of 26.3 ns; the `packet` record parses in 46.2 ns instead of 66 ns with 200 B instead of 800 B; 256 nested
  records parse in 3.8 µs instead of 8.9 µs. A fixed reader decodes a nested struct into the instance the property
  initializer created, unless your partial class declares a constructor.
- The async reads, `ResolveAddress` and `GetArrayLength` over a span, a nested memory parse and each record of a
  memory sequence run the engine straight over the bytes instead of a stream wrapped around them: `ParseAsync` of a
  small record from a `MemoryStream` is about 4 % faster and allocates 13 % less.
- Memory sessions decode a fixed-width number, enum or pointer, and a bit slice of one, straight from its bytes with
  the engine's codec instead of reading it through a one-member layout.

### Documentation and tooling

- The browser guides describe the parse result size limit. `tools/packaging/test-large-output.mjs`, run by
  `npm run test:npm` when `CSTRUCTSHARP_LARGE_OUTPUT_STRESS=1`, parses results beyond 2^27 characters on the calling
  thread and in the worker and checks the limit; managed tests check the limit with a lowered maximum.
- The performance guide explains the compiled engine; guides describe current behavior only, and *Differences from C*
  states which C forms are accepted and compares layouts with six compilers, including 32-bit x86.
- The repository is one npm workspace: run `npm ci` once at the root. The apps and the npm package share
  `apps/shared`. The explorer's entry bundle is 226 KB instead of 1.5 MB; the WASM publication is 46 KB smaller.
- The solution filter `CStructSharp.NonWeb.slnf` replaces `CStructSharp.NonWeb.sln`; the build command is unchanged.
- CI builds the WASM publication once in `web.yml`, runs workflows only for their area (plus weekly), reads Node from
  `.node-version`, and the documentation gate runs on Windows.
- `npm run build:wasm` publishes the same bytes from any checkout directory: it builds with `Deterministic` and
  `ContinuousIntegrationBuild`, so assembly module version IDs and boot integrity hashes no longer depend on the path.
  `npm run test:wasm-reproducibility` republishes from a copy at another path and compares every file hash.
- Benchmarks are one suite; `quick-perf-check.mjs --job Quick` compares the `Impact` cases in about 90 seconds.
- Every C# member and every JavaScript or TypeScript function and class needs a documentation comment; the build or
  the lint fails without one.
- Tests are organized by feature. Engine tests compare against golden outcomes; re-record them with
  `node tools/quality/engine-golden.mjs record` only for an intended, explained change (see `CONTRIBUTING.md`).
- `CONTRIBUTING.md` is the one contributing guide; API baselines live in `contracts/api/managed` and
  `contracts/api/browser`. Tools reject unknown options.
- Release: the publisher derives its required jobs and the Node matrix from the workflow files, and tests parse
  the real workflows, so a renamed job or a changed matrix can no longer leave the release waiting for jobs that
  do not exist.
- The architecture, operations and performance pages and the README describe the compiled engine (cached per-struct
  programs) instead of the pre-engine grammar and traversal; the Portable reference names revision 4, and the glossary
  covers more terms.
- The library no longer carries code the compiled engine replaced: the stream codec reader table and the stream
  readers behind it, the writers for numbers the engine encodes itself, test-only types and members, and the
  read-program eligibility reports (every layout compiles; a read compile that cannot finish is an internal error),
  and the interpreter-era names in code, tests and golden outcomes.
- Published numbers have one source each: the performance guide's cost tables (re-measured with the compiled
  engine), the accessor, view and mapped-class figures, the npm package and runtime sizes, and the recipe and scenario
  counts are written by `tools/documentation/sync-documentation-facts.mjs` from committed benchmark, comparison and
  pack records, and documentation validation fails when a page drifts from them.
- Pointers, layout reuse and concurrency, and the 128-bit expression rule each have one home page that the other pages
  link to, and the tested recipe catalog is the single entry point for recipes.
- Added `SECURITY.md`. The testing guide explains the engine golden outcomes and the compiler comparison fixtures with
  worked examples, custom codecs teach the authoritative `FixedSize` rule, and `tools/README.md`, `tests/README.md`
  and the API index are complete.
- The mutation testing guide moved to `docs/project/mutation-testing.md` and is published with the site; the
  inspector's detection, coverage and icon notes are part of its README.
- Generator snapshots cover the emitted types and one source per feature; the 48 language-fixture snapshots (4.4 MB)
  are gone. Every fixture must still generate without diagnostics and compile, and `CStructSharp.Generated.Parity`
  checks its behavior against the runtime.
- `tests/README.md` lists the four recorded-expectation mechanisms (engine golden outcomes, generator snapshots, the
  managed API baseline, benchmark fixture expectations) with their update commands and when updating is allowed.
- One package-consumer project checks the core, generator and memory-analysis APIs through the built NuGet package;
  the separate memory consumer and its runner are removed.
- A release reruns no check that the CI, web and documentation workflows it reuses already ran; its own verification
  covers only the versioned artifacts. The npm package is tested on the minimum Node version on every operating system
  and on the newest Node on Linux.
- The complete mutation run has no schedule; it is started by hand before a release and after changes to the mutation
  scope (see `docs/project/mutation-testing.md`).
- The advisory benchmark drift workflow and its machine-specific baselines are removed; performance changes are judged
  by same-machine before/after runs (`tools/quality/quick-perf-check.mjs`).
- The release budget file and tools that no release enforced (`release-gate.json`, `non-web-release-budgets.mjs`,
  `artifact-baseline.mjs`) are removed; the web size budget, which the explorer tests enforce, stays.
- CI keeps one documentation-workflow validator, runs each workflow only for the files it reads, starts the weekly runs
  from one `scheduled.yml` with a monthly external-link check, groups Dependabot updates for `docs/` and
  `benchmarks/js`, and drops a duplicate memory coverage run and two unused documentation tools.
- Engine golden manifests no longer record how many operations reached the engine, so a performance-only change no
  longer forces a re-record; each hashed group carries a summary that counts its outcomes by kind, and a failing
  group shows which kinds changed with an example of each.
- One data-driven test per corpus case, including every benchmark fixture, checks the recorded expectation, the static
  read plan, agreement between the fast paths and member-by-member reads, and every operation on the engine; it
  replaces nine tests that each swept the whole corpus. `CStructSharp.Generated.Parity` is the only generator parity
  suite over the fixtures.
- The read-engine tests are split by topic (codecs, arrays, shared storage, pointers, control flow).
- The npm pack script stages the package from its own file list and checks it against `package.json` `files`; the
  package loaders, `copyRuntime` and the Vite plugin are documented.
- The documentation examples project is in `CStructSharp.sln` under a `docs` folder, and `.claude/worktrees/` is
  ignored.
- The apps' build, lint, format and test tools are root workspace devDependencies with one Prettier config, and
  `apps/shared` provides the base ESLint and Playwright configs; the tools ESLint config no longer depends on
  `apps/explorer`.
- The inspector schema catalog is a folder, `apps/inspector/src/schema-catalog/`: one file per sample format plus files
  grouped by kind, behind one index.
- npm package: the JavaScript static-plan parse path was benchmarked against WASM (4–16× faster, about 9–14× on
  inputs under 1 KiB) and stays; its source comment now states the real routing: any option other than the compile
  options and `root` sends a parse to WASM, and NaN and infinities stay on the JavaScript path.
- Library source folders match their namespaces' roles: engine-only types live in `Engine/`, the codec table in
  `Codecs/`, and the value rules every write shares in `Writing/`; the permanent mutation scope covers 138 files.
- The path grammar documents leading zeros in an index as accepted (`[01]` is `[1]`), as the parser always did.
- The layout-expression evaluator has one session core: the name-based evaluator (layout compilation) and the
  slot-based one (the compiled engine) run the same validation, execution and failure rules over a name or slot
  resolver; the permanent mutation scope covers 139 files.
- CI checks that each `[CStructLayout]` class the generated-code benchmarks use still matches the fixture it copies
  (`tools/quality/benchmark-generated-layouts.test.mjs`).
- The benchmark suite no longer carries the unowned `IndexedArrayAccess`, `StringRead` and `CostModel` benchmarks;
  the two compile benchmarks are one, the `Gate` category is gone (its cases the `Impact` subset lacked joined it),
  and the conditional fixtures are declared in `generate-fixtures.mjs`.
- Dependency updates: DocFX 2.81.0, coverlet 10.1.0, PolySharp 1.16.0, monaco-editor 0.57.0, Prettier 3.9.9,
  typescript-eslint 8.70.1, eslint-plugin-vue 10.11.1, @iconify/vue 5.0.3, @iconify-icons/vscode-icons 2.0.9 and
  cspell 10.3.4. The generator keeps Microsoft.CodeAnalysis 4.8 (its supported floor), which Dependabot now ignores.

## 0.10.0 — 2026-09-26

### Performance

- A whole fixed-layout struct read from or written to memory (`Parse`, `ReadValue`, `ReadValue<T>`, and both
  `Serialize` forms, for a root without caller variables) runs its static plan directly over the caller's span. It
  no longer builds a stream wrapper, operation state, or root container. Values, bytes, failures, paths, and
  offsets are unchanged, and any other call takes the general reader or writer as before.
- Generated code reads and writes a struct whose every member has a fixed offset through new fixed readers and
  writers. They decode and encode each member at its constant offset, once the new `ReadCursor.TryTakeFixed` and
  `WriteCursor.TryReserveFixed` confirm that the member-by-member code would handle exactly those bytes without a
  failure. Every other input takes the member-by-member code and fails as before.
- `StructValue.Get<T>` and `TryGet<T>` walk a path without allocating. They read a numeric array element without
  boxing it, and read a mapped class through its registered reader without a type lookup. Mappers resolve each
  property name once per struct shape.
- The general reader and writer, used for layouts that are not fixed, read and write a `char[n]` buffer as one block
  instead of one boxed character at a time. The writer also encodes a numeric array of the field's own type as one
  block. Neither allocates a closure per field any more, and small captured counts reuse one expression object.
  `TryGet<T>` and `GetOrDefault<T>` no longer build a failure message they discard. On the benchmark machine, a
  62-byte record with a count-sized array, a length-prefixed name, a conditional member and a terminated string now
  parses in about 850 ns instead of 1,130 ns (1.5 KB instead of 3.2 KB), and serializes in about 520 ns instead of
  680 ns. Values, bytes and failures are unchanged.
- The static write plan encodes a plain `T[]` (such as a mapped class's `int[]`) in one step, and swaps byte order
  with the vectorized `BinaryPrimitives.ReverseEndianness` instead of element by element. A write without options
  shares one default `WriteOptions` instead of allocating two.

### Added

- `CStruct.GetAccessor<T>(path)` resolves a member path once into a `FieldAccessor<T>`. `accessor.Get(parsed)` reads
  the member from a parsed `StructValue` without parsing the path again, and `accessor.Read(bytes)` reads it from
  bytes, decoded at a constant offset when the member is a fixed-width number in a fixed-layout struct.
  `CStruct.CreateView(bytes, root)` returns a `StructView` that reads members on demand
  (`view.Get(accessor)`, `view.Get<T>("pos.x")`) without building a `StructValue`. Every read returns the value and
  failure of the path-string read it replaces (`Get<T>` or `ReadValue<T>`).
- A `[CStructMapped(Layout = "...")]` class bound to a struct whose members all have fixed offsets implements the
  new `ICStructFixedMapped<T>`. The generator emits `TryReadFixed`, `TryWriteFixed` and a `FixedLayoutFingerprint`
  of the struct. `ReadValue<T>` and `Serialize` of a whole struct in memory use them when the runtime layout has the
  same fingerprint (on the benchmark machine, 280 ns to 25 ns for a read and 240 ns to 25 ns for a write).
  `MappedTypes.RegisterFixed<T>`, `TryReadFixed<T>` and `TryWriteFixed<T>` support the generated code. A class whose
  properties need conversions, or a layout compiled with other options, keeps the property-by-property route.
- `ReadCursor.TryTakeFixed` and `WriteCursor.TryReserveFixed`, the cursor steps the generated fixed readers and
  writers use. Code generated by earlier versions does not call them.

### Documentation and tooling

- The README opens with a complete example layout (a data-logger file) that uses constants, enums, typedefs,
  bitfields, an offset assertion, mixed byte order, length fields, arithmetic, a union, a `switch` over record
  kinds, text, a pointer, a two-dimensional array, an optional member and an `EOF` array. It shows the resulting
  bytes and C# calls, and explains what a `[StructLayout]` struct cannot express.
- The README compares serialize and deserialize speed and allocation in three tables, each sorted fastest first.
  The first reads and writes one 79-byte C layout with CStructSharp (generated view, generated code, layout-bound
  mapped class, runtime view, `Parse`), hand-written `BinaryPrimitives`, `MemoryMarshal`,
  `BinaryReader`/`BinaryWriter`, `Marshal`, and Kaitai Struct. The second shows MemoryPack, MessagePack-CSharp,
  protobuf-net, FlatSharp, and System.Text.Json with their own formats and encoded sizes. The third reads and
  writes a record whose shape depends on its data, with generated code, the runtime, a mapped class, and
  hand-written code. The cases live in `benchmarks/CStructSharp.Comparison`, which stays outside both solutions
  so that its third-party packages never enter the library build. Before measuring,
  `node tools/quality/comparison-benchmarks.mjs` checks that every case reads and writes the same record. It
  then measures, commits the summary as `results.json`, and renders the README tables; `--check` detects a
  stale table. `benchmarks/README.md` explains what the comparison measures, what it leaves out, and how to read
  it.

## 0.9.1 — 2026-09-25

### Fixed

- Generated signed-byte array readers compile under C# 14 by explicitly selecting a writable span, while
  retaining Roslyn 4.8 compatibility. Shared regression tests cover Roslyn 4.8/C# 12 and Roslyn 5.9/C# 12 and 14
  in CI and release verification.

## 0.9.0 — 2026-09-24

### Added

- `BtfMetadata.Describe(id)` reports one BTF type record's own kind, size, and (for a struct or union) direct
  members, without importing or validating any type it refers to. `Import` compiles a type's entire
  transitively-reachable graph before returning anything, so one bad type anywhere in a large graph (thousands of
  types, for a real kernel) blocks the whole import; `Describe` lets a caller inspect what a specific ID actually
  is - including a struct whose *own* shape is perfectly fine - without needing every type reachable from it to
  also validate. Adds the `BtfKind` enum and the `BtfTypeDescription`/`BtfMemberDescription` records.
- `MemorySchema` and `BtfMetadata.Import` accept a new `bestEffort` flag. With it set, a definition whose recorded
  placement does not hold up (a member that does not fit its container, an inconsistent bitfield, and similar
  defects) is demoted in place to a same-sized `MemoryTypeKind.Opaque` placeholder and noted as a diagnostic,
  instead of failing the whole import. A placeholder keeps its real, validated size, so every other definition
  that embeds it - by pointer or directly by value - still places its own members correctly; only the
  placeholder's own contents become unreadable, as raw bytes rather than a decoded value. This targets a torn or
  partial forensic capture, where one subsystem's metadata can be locally corrupt while the rest of a large graph
  (a real kernel's `task_struct` alone reaches several thousand types) remains perfectly readable. The default is
  unchanged: without `bestEffort`, any such inconsistency anywhere in the graph still fails the whole import.

### Fixed

- `BtfMetadata.Import` no longer rejects a legitimate type graph that nests more than 128 pointer or struct-member
  hops deep. A real kernel's type graph routinely nests this deep, purely from how densely subsystems like
  `cred`, `file`, `net_device`, and `module` reference each other and the rest of the kernel - not from anything
  wrong with the metadata - so the walk is now iterative, with an explicit work stack instead of recursive calls,
  and no longer ties the .NET call stack's depth to the type graph's depth.

## 0.8.3 — 2026-09-24

### Fixed

- Allow an array element type with size zero when the array's own declared size is also zero, instead of
  rejecting every zero-size element outright. Kernel BTF genuinely declares empty marker structs (for example
  Linux's `lock_class_key`, used only for its address, never its contents) and arrays of them; the size-consistency
  check between an array and its element still rejects any real mismatch.

## 0.8.2 — 2026-09-23

### Changed

- Update DocFX to 2.80.1 and increase the documentation budgets to 50 MiB uncompressed and 16 MiB compressed
  for its bundled theme assets.

### Fixed

- Place a BTF bitfield at its storage word's own byte offset instead of the bit offset truncated to whole bytes.
  A struct with several bitfields packed into one storage word (for example Linux's `struct uclamp_bucket`, an
  eight-byte struct with an 11-bit and a 53-bit field sharing one `unsigned long`) previously failed to import:
  the second field's truncated offset, combined with its full storage size, appeared to overflow the struct.

## 0.8.1 — 2026-09-23

### Fixed

- Reject pointer-to-array typedefs through intermediate aliases, including declarations not used by a field.
- Validate literal array-typedef counts even when no field uses the alias; reject negative counts during construction.
- Resolve, read and update selected terminated-string array elements using their encoded extents, and locate
  following fields after every string's terminator.
- Preserve struct queries and fixed array dimensions through long typedef chains in runtime and generated layouts.
- Count pointer levels already followed by a selected path when reading a pointer field or pointer-array element,
  so `MaxPointerDepth` applies to the complete branch.
- Keep typedef-root debug paths consistent across inline, separate and chained declarations, without duplicating
  the requested alias name.
- Zero explicit unnamed padding when writing existing buffers and runtime-sized records, including fixed-size
  custom-codec padding without invoking its value encoder. Preserve implicit alignment gaps and enforce padding write limits.
  Clarify the existing enum and non-composite pointer padding support with executable boundary tests.
  Enforce padding-array read limits consistently in optimized, nested and promoted layouts.
  Keep unnamed padding out of general-read results and union member views while retaining its raw bytes and debug ranges.
- Preserve the field name and out-of-range value in conditional-expression diagnostics, including selected
  operands of `?:`, `&&`, and `||`.
- Keep continued text definitions intact with Windows CRLF line endings, including bodies that start with an
  integer token but are not complete integer expressions.
- Avoid overflow in optimized read preflight checks when the cursor, requested byte count or cumulative budget
  is very large.
- Publish nested enum values under their complete field path when writing runtime-sized records, so later array
  lengths can refer to them just as they can refer to ordinary integer fields.
- Read selected fields from their resolved address without applying parent alignment again. Scalar, enum and
  bitfield views of unaligned unions now agree with whole-value reads. Selected arrays retain their field start
  without adding per-element enum/pointer padding or moving the first nested record.
- Reject multiplication inside `sizeof`/`offsetof` type arguments instead of joining its operands into an
  unintended pointer type name. Multiword types and trailing pointer stars remain supported.
- Start a new packed SysV bitfield storage run after a zero-width separator. Wider fields following an ordinary
  prefix or an earlier bitfield now resolve, read, serialize and update at the aligned position in runtime and
  generated operations without reading outside their packed storage window.

- Correct the landing-page JavaScript starter and verify its exact success and error paths against the built npm
  package, including the assembled website before publication.
- Restore seekable stream origins when buffered runtime or generated reads and async updates fail during input
  acquisition. Preserve the original failure if restoring the stream position also fails.
- Correct forward-only stream guidance with executable record-iterator and retained-pipe examples; a single-value
  byte budget does not prevent consuming a byte from the next record.
- Clarify that inspector edits are temporary, without a download feature. Show desktop-use guidance below a
  1200-pixel browser width while preserving the current session when resizing.
- Keep MSVC compiler observations runnable by locally acknowledging the intentional two-byte packing warning;
  all other compiler warnings remain errors.
- Include generator-only and shared build/toolchain changes in pull-request performance reporting while keeping
  timing comparisons advisory.
- Enforce whole-library coverage using merged runtime, generated-parity and generator-consumer evidence, with
  explicit compile-time metadata qualification and regression tests for array, lookup and write-failure contracts.
- Partition the complete permanent mutation scope with checked report aggregation, independent memory mutation,
  retained diagnostics and measured execution times; preserve all reviewed files and score gates. Explicitly
  account for exact reviewed declarations with no mutation opportunities, without counting them as detected behavior.
  Run Stryker in project context so its configured core test scope is honored instead of rediscovering every test project.
  Report individually proven equivalent mutations with exact source/tool/operator identities while retaining their
  surviving status in the raw score and rejecting every unexplained survivor.
  Give the complete parser partition additional execution headroom while retaining bounded jobs and diagnostic uploads.
- Clarify composite alignment precedence and empty preprocessor directive boundaries, with regression checks for
  named, anonymous and typedef forms and precise frozen-parser comparison of line-scoped defines and empty
  alignment annotations with comments.
- Cover enum metadata, repeated flags, union conversions and record-sequence boundaries with focused regression
  tests, including short reads, original input offsets, cancellation between records, pooled-buffer returns and
  asynchronous continuation independence from the caller's synchronization context.
  Verify generated cursor array, text, identifier and pointer behavior at byte-budget, encoding and lifetime boundaries.
  Check writer padding, buffer growth, exact text limits, layout diagnostics, bitfield separators, size arithmetic
  and physical-I/O failures. Keep existing-buffer positioning independent of the write budget, and reject
  cumulative output overflow before writing another byte.
  Isolate allocation comparisons from parallel tests, compare repeated steady-state samples and verify borrowed
  sequence storage directly. Check exact temporary-buffer returns across segmented-input operations.
  Check failed sequence-copy buffer returns, negative-read budget accounting and exact declaration/literal diagnostics.
  Pin custom-codec zero-byte results, fixed windows, invalid byte counts and exact growth limits. Verify exact
  pool-buffer returns during writer/codec growth, failure, ownership transfer and disposal. Use an internal
  test buffer provider to verify sparse-update growth, clearing and one-time returns deterministically.
  Verify cancellation before buffer rental, async continuation independence and exact read-window boundaries.
  Check ordinary async/synchronous parse consistency when nested member alignment is lowered.
  Check layout-call arity, recursive size diagnostics, root capture plans, union padding and fixed-extent overflow;
  verify that text byte limits take precedence over invalid text later in the same chunk.
  Pin selected-path array/pointer diagnostics, total leaf-count limits and runtime offset assertions.
  Verify union-write diagnostics, selected bitfield updates and sparse staging growth, rental returns and
  repeated writes across chunk boundaries.
- Correct learning-path and dependency guidance, current inspector/JavaScript references, and benchmark fixture
  claims. Derive volatile fixture and executable-scenario counts from their owning definitions.
- Explain cursor ownership, generated reads and inspector invalidation at the relevant source boundaries, and
  check documentation on changed named declarations without requiring unrelated legacy rewrites.
- Reuse ordinary managed, frontend and documentation verification in releases on the exact source commit;
  require those gates before publication while retaining versioned-artifact tests and original-run recovery.
- Connect the existing starter guides into a complete learning journey with byte ranges, failure recovery,
  ownership and limit units; clarify inspector scope and keep its ready status compact with full build details.
- Document manual physical-file and repeated-operation qualification scenarios and their untested limits.
- Record the documentation artifact's remaining margin and growth-review trigger while retaining its existing size gate.

## 0.8.0 — 2026-09-21

### Breaking changes

- **Breaking (API, hand-written implementers only):** `ICStructGenerated<TSelf>` gains the static abstract
  `TryParse(ReadOnlySpan<byte> source, out TSelf value, out CStructException? failure, ReadOptions? options = null)`.
  Every generated root implements it on rebuild; a class that implemented the interface by hand adds the member.

### Added

- Awaitable reads: `ParseAsync`, `ParseWithDebugAsync`, `ReadValueAsync`, `ReadValueAsync<T>`, `ReadValueWithDebugAsync`,
  `TryReadValueAsync<T>` (returning the new `ReadAttempt<T>` - `Succeeded`, `Value`, `Failure` - since an `out`
  parameter cannot cross an `await`), `ResolveAddressAsync`, and `GetArrayLengthAsync`, each with a
  `CancellationToken` parameter linked with the options' token. The stream is read with `ReadAsync` into a pooled
  buffer (a seekable stream up to its remaining length, any stream up to `MaxTotalBytesRead`, plus one byte) and the
  synchronous span reader runs over it, so values, limits, and failure texts are the stream reader's; debug ranges,
  addresses, and failure offsets are stream coordinates for a seekable stream, which ends just after the value on
  success and at its origin on any failure (address and length queries always end at the origin); a non-seekable
  stream is accepted and consumed up to the budget. A `MemoryStream` that exposes its buffer is read in place and
  the `ValueTask` completes synchronously. The buffered region starts at the origin, so a stored absolute pointer
  address counts from the origin, as in the span and memory forms (the synchronous stream form counts from byte 0).
- Generated classes gain the same forms: `Parse<Name>Async`/`ParseAsync(Stream, options, cancellationToken)` and
  `Write<Name>Async`/`WriteAsync(Stream, value, options, cancellationToken)` (`ReadCursor.WithCancellation` and
  `WriteCursor.WithCancellation` link the token as the runtime does); the generated `Parse(Stream)` now leaves a
  seekable stream at its origin when the read fails, as the awaitable forms do.
- Awaitable writes: `WriteAsync` serializes the value first (a validation failure writes nothing) and writes the
  bytes with one `WriteAsync`; `UpdateAsync` reads the region from the current position of a seekable stream, runs
  the in-place update over it, and writes back only the byte runs that changed, leaving the position at the origin
  (a stream that cannot seek is rejected with the reason). Both take a `CancellationToken` linked with the options'
  token.
- `ReadCursor.BufferStreamAsync`, the awaitable form of the buffering every stream form that runs the span reader
  uses (a seekable stream up to its remaining length, any stream up to `MaxTotalBytesRead`, plus one byte so a
  value larger than the budget reports the budget failure rather than a short read); the generated `Parse(Stream)`
  and the runtime's async operations share the one implementation (`Streams/AsyncStreamBuffer`).
- `ReadOptions.CancellationToken`, `WriteOptions.CancellationToken`, and (through `WriteOptions`)
  `UpdateOptions.CancellationToken`: a read observes the token when it enters a struct or union, follows a pointer,
  starts a 64 KiB block of a numeric array, an element of an array of structs, or a 256-byte chunk of a terminated
  string; a write when it enters a composite or an element of a composite array. Cancellation is an
  `OperationCanceledException` - never a `CStructException`, never `false` from `TryReadValue<T>` (which restores the
  stream position and rethrows). An update stages before it commits, so a cancelled update leaves the destination
  unchanged. Generated readers and writers observe the same token through `ReadCursor`/`WriteCursor`.
- `ReadOnlySequence<byte>` overloads of `Parse`, `ParseWithDebug`, `ReadValue`, `ReadValue<T>`, `ReadValueWithDebug`,
  `TryReadValue<T>`, `ResolveAddress`, and `GetArrayLength`, and generated `Parse<Name>`/`Parse` overloads, for input
  that arrives in segments (a `PipeReader`'s buffer): a single-segment sequence is read in place with the span
  path's cost; a multi-segment one is copied into a pooled buffer bounded by `MaxTotalBytesRead` plus one byte, so
  a sequence longer than the budget fails with the budget text. `ReadCursor.CopySequence` is the copy the runtime
  and generated code share. Coordinates are zero-based at the sequence's start.
- `ParseMany(ReadOnlyMemory<byte> | ReadOnlySequence<byte> | Stream, path, variables, options)` returning
  `IEnumerable<StructValue>` and `ParseManyAsync(Stream, ..., cancellationToken)` returning
  `IAsyncEnumerable<StructValue>`: one root struct after another until the input ends, each parsed on the step that
  reaches it with the read limits applied per record. A fixed-size root advances by its size, a runtime-sized root
  by the previous record's end; trailing bytes shorter than one record fail on the step that meets them (a
  fixed-size root with the partial-element text of a `T v[EOF]` array); a failure names the record by its index
  before the path (`[3].header.length`). The awaitable form reads a fixed-size root exactly one record at a time
  (any readable stream, byte-exact) and a runtime-sized root through a pooled window that refills from the record
  it could not hold (a seekable stream). In the memory, sequence, and awaitable forms a stored absolute pointer
  address counts from the record's first byte; the synchronous stream form counts from the stream's first byte, as
  `Parse(Stream)` does. The analyzer's CSG200/CSG201 cover `ParseMany`, `ParseManyAsync`, and the awaitable forms.
- Generated `Records<Name>(ReadOnlyMemory<byte> | ReadOnlySequence<byte> | Stream, variables, options)` returning
  `IEnumerable<Name>` and `Records<Name>Async(Stream, ..., cancellationToken)` returning `IAsyncEnumerable<Name>`
  (root forms `Records`/`RecordsAsync`): the typed twin of `ParseMany`, with the same stride, trailing-bytes, record
  index, per-record limit, and pointer rules, driven by the new support type `CStructSharp.Generated.RecordSequence`
  over a generated `RecordReader<T>`; a composite whose size the layout fixes (including a count that is a
  `#define` or a constant expression, as `GetStructSizeInBytes` counts it) is read one record at a time from any
  stream. For a composite with a static size, `<Name>View.Enumerate(ReadOnlySpan<byte>, options)` returns a
  `foreach`-able `ref struct` enumeration of views over consecutive records that allocates nothing. `Records` and
  `RecordsAsync` join the reserved member names, and the derived `<Name>View`, `<Name>ViewEnumerable`, and
  `<Name>ViewEnumerator` type names join the CSG003 checks.
- Generated `TryParse<Name>`/`TryParse` for every input kind (`ReadOnlySpan<byte>`, `byte[]`, `ReadOnlyMemory<byte>`,
  `ReadOnlySequence<byte>`, `Stream`), each with and without an `out CStructException? failure`: a read, path, or
  limit failure becomes `false` with the exception the throwing form would have raised; cancellation and argument
  errors throw as before; a stream is left at its origin after a failure.
- `StructValue.TryGet<T>(path, out value, out CStructException? failure)` and `UnionValue.TryGet<T>(...)` hand back
  the path or read exception `Get<T>` would have thrown - so an absent member (a `CStructPathException`) and an
  unconvertible one (a `CStructReadException`) can be told apart without a `catch` - and `GetOrDefault<T>(path,
  fallback)` on both returns the fallback in either case.
- Generated `ReadValue<T>`/`TryReadValue<T>` on the layout class for the same five input kinds, forwarding to
  `Layout.ReadValue<T>(source, RootName, ...)`: a mapped class is read from the root without naming it
  (`Wire.ReadValue<HeaderRecord>(bytes)`). `ReadValue` and `TryReadValue` join the reserved member names (CSG003).

### Fixed

- An in-place update of a terminated value (`cstring` and the other terminated strings, an array ended by an all-zero
  element) with a replacement of another encoded length wrote it over the fields that follow. The update now
  captures the layout before and after the staged write, as it already did for conditional roots, and rejects a
  replacement that moves a later field: `Update changes the extent of a terminated value and would move the fields
  that follow; the replacement must have the same encoded length, or serialize a new buffer instead.` The
  destination keeps its bytes.

### Behaviour

- `ReadOptions` and `CStructCompilationOptions` are `sealed record`s, as `WriteOptions` and `UpdateOptions` already
  were: `options with { TrimFixedText = true }` copies every other member, and two option instances with the same
  members are equal (the collection members `Codecs` and `Defined` compare by reference). No signature changed.

### Performance

- The token checks cost the synchronous paths one field: every runtime read allocates 8 bytes more (the token on the
  budget stream), a write or update 16 bytes more, and the two-round A/B runs against the 0.7.0 tree stayed inside the
  noise floor on every read, write, update, and generated case (allocations otherwise unchanged; the single-round
  timings flip sign on identical code). Measured on the reference machine (Short job): the runtime record
  `ParseAsync` over a `MemoryStream` read in place 343 ns / 904 B against `Parse(Stream)` 307 ns / 728 B, through a
  hidden buffer 353 ns, from a `FileStream` 3.6 µs / 1,464 B; the generated `ParseAsync` 74 ns / 48 B against
  `Parse(Stream)` 42 ns; `WriteAsync` 233 ns / 784 B against `Write(Stream)` 199 ns / 384 B; `UpdateAsync` 1.18 µs /
  2,328 B against `Update(Stream)` 929 ns / 2,184 B; 256 fixed records through `ParseMany` 68 µs / 201 KB against a
  `Parse` loop 65 µs / 201 KB, through the generated `Records` 5.9 µs / 12.5 KB against a generated `Parse` loop
  10.7 µs / 12.3 KB, and through the view enumerator 251 ns / 0 B against the hand-written offset loop 247 ns / 0 B.
- Benchmarks: `AsyncBenchmarks` (category `Async`: every stream form against its awaitable twin, runtime and
  generated) and `SequenceBenchmarks` (category `Sequences`: segmented input, and 256 records through `ParseMany`,
  the generated `Records`, and the view enumerator against the loops a caller would write). The release gate
  (`contracts/performance/non-web-rc1.json`) gains `Runtime_PrimRecord_ParseAsync_MemoryStream` and
  `Generated_Records256_ViewEnumerator` (18 cases), and the performance page's rendered block gains an "async and
  sequences" table.

### Documentation

- New guide [async reads, cancellation, and pipelines](docs/guides/async-and-pipelines.md) (what `await` and a
  `ValueTask` do here, the buffer-then-span rule with the stream position before and after, where the token is
  checked and why cancellation is not a failure, awaitable writes, framing records from a `PipeReader`, `with` on
  the option records) and new lesson [sequences and TryParse](docs/guides/generated/sequences-and-try-parse.md)
  (`TryParse` and the failure it hands over, `ReadValue<T>` on the class, `Records`/`RecordsAsync`, the view
  enumerator, `ParseAsync`/`WriteAsync`), each with "Check yourself" and an exercise; four new tested recipes
  (`async-stream`, `pipe-reader`, `record-sequence`, `try-parse`; forty in all); the choose-an-API tables, reading,
  typed-values, errors, performance, trimming, and runtime-or-generated pages, the language manual's operations
  page, the operation matrix, the architecture and testing notes, the glossary, and the README cover the new forms.
- The generated API documentation validator understands generic positional records and delegates (their
  compiler-synthesized members).

## 0.7.0 — 2026-09-21

### Breaking changes

- **Breaking (API):** reflection-based mapping is gone. `ReadValue<T>`, `TryReadValue<T>`, `Get<T>`, and
  `TryGet<T>` map a struct to a class only when the class implements `ICStructMapped<T>` (a static `ReadFrom` and
  `WriteTo`) and is registered with `MappedTypes.Register<T>()` - which the `[CStructMapped]` source generator does
  for a `partial` class, and a hand-written class does from a module initializer. `Serialize`, `Write`, and
  `Update` accept a `StructValue`/`UnionValue`, a string-keyed dictionary (expando objects included), or a registered
  mapped class; anonymous objects and plain classes are rejected with a message that says what is writable.
  `PocoBindingMode`, `WriteOptions.BindingMode`, and `UpdateOptions.BindingMode` are removed, as are the
  `[DynamicallyAccessedMembers]` annotations on the typed-read generic parameters and the
  `CStructSharp.CompiledAccessors` feature switch. Collection-interface and `List<T>` targets are no longer
  converted: `Get<T>` hands out arrays (`T[]`), and a mapper copies them into whatever collection it wants. A
  failure inside a mapper is reported at the member's full path (`root.leaves[0].v`). The browser API's
  `bindingMode` option, which never had an observable effect through JavaScript, is removed from the option
  list.

### Added

- The `CStructSharp.Generators` source generator ships inside the package (`analyzers/dotnet/cs`, with
  `build/CStructSharp.props`/`.targets` and `THIRD-PARTY-NOTICES.md`; no new package and no runtime dependency):
  `[CStructLayout]` on a
  `static partial` class compiles the layout at build time with the same compiler the runtime uses and emits the
  layout's types and operations as C#; the runtime gains `CStructLayoutAttribute`, `CStructMappedAttribute`,
  `CStructMemberAttribute`, and `ICStructGenerated<TSelf>`. Diagnostics CSG001-CSG006 and CSG010 report a layout
  that does not compile (located inside a raw string literal at the runtime's line and column), a missing
  `.cstruct` additional file, a name collision after PascalCase conversion, an unknown `Root`, a class that is not
  `static partial`, an invalid custom codec declaration, and a C# language version below 12.
- `CStructSharp.Generated`, the runtime support the `[CStructLayout]` generator's output calls (an advanced
  surface; application code keeps using `CStruct` or a generated layout class): `Codec` - every byte-level rule
  as a span function (fixed-width integers in both byte orders, the 24- and 48-bit integers with their range
  checks, LEB128, fixed point, identifiers, bitfield slices, primitive arrays, bounded and fixed text, terminator
  search); `ReadCursor` and `WriteCursor` - position, options snapshot, the total byte budget, array/string
  limits, nesting and pointer depth, and failures carrying path and offset; `Pointer<T>`; `Expressions` - the
  layout expression operators. The runtime reader and writer now call the same `Codec` functions and the same
  diagnostic texts (`ReadFailures`/`WriteFailures`), so the two paths cannot drift; a cursor failure carries the
  runtime's context (the innermost field and its type, the operation path, the offset), and `FailExpression`/
  `FailUnwritable` reproduce the `Cannot evaluate ...` and `Value ... does not fit` texts.
- Generated readers: a `[CStructLayout]` class gets `Parse<Name>(ReadOnlySpan<byte> | byte[] | ReadOnlyMemory<byte>,
  variables, options)` for every named struct and union plus the root's plain `Parse`, reading straight into the
  generated classes with no `StructValue` in between - fixed and runtime-sized arrays (`[n]`, `[expr]`, `[]`,
  `[EOF]`, terminated), character arrays and tables, bounded and terminated text, bitfields with both packing
  rules, unions, promoted composites, offset assertions, and pointers to any depth with the runtime's addressing
  modes, cycle check, and target budget. Every failure carries the runtime's message, field, path, and offset:
  a parity suite in the generator tests parses every language-contract and benchmark fixture through both paths
  and compares the values member by member and every truncated prefix's exception. `ReadCursor` gains the
  per-kind `Take*` methods, `Seek`, union and composite bookkeeping, and `Complete`; `CompositeCursor` is the
  field placement rule (alignment, bitfield packing and allocation) as a struct the generated code drives.
- Generated conditionals: `if`/`else` and `switch` groups are emitted as C# with the runtime's rules - a group is
  decided once per instance when its first field is reached, an inner group is never evaluated while its outer
  arm is inactive, and a conditional composite's own member names hide caller and outer values until the member is
  read. A conditional member gets a `Has<Member>` flag; an unselected arm leaves it `false` with the property
  `null` (reference types) or default. Caller variables override the layout's defines, and a define that depends
  on an overridden name is re-evaluated where it is used, as at runtime. `Expressions` gains `Variable(variables,
  name, value)`, `TryVariable`, `Undefined`, and `Overflow` for these rules.
- Generated custom codecs: `[CStructLayout(Codecs = new[] { "blob", "rgb:3:1" })]` declares each `ICustomCodec`'s
  name, fixed size (`*` for variable length), and alignment, which is what the compiler places fields with; the
  class supplies the instances from `static partial IReadOnlyList<ICustomCodec> CreateCodecs()`, checked against
  the declaration on first use. The generated reader hands each value to the codec as the runtime's memory path
  does (`ReadCursor.TakeCustom`): the whole remaining input as the window, the consumed bytes charged to the
  budget, and the runtime's texts for a short read, a rejected value, a codec that throws, or an impossible length.
- Generated writers and operations: `Serialize<Name>(value)` → `byte[]`, `Serialize<Name>(value, Span<byte>)`,
  and `Write<Name>(Stream, value)` per composite plus the root's plain `Serialize`/`Write`, at parity with the
  runtime writer on every fixture (the same bytes for a value both readers produced; the same validation texts
  for a fixed array of the wrong length, a string past its buffer, a value outside its type's range, a bitfield
  past its width, a terminator inside a string, an inactive conditional arm supplied, a union without
  `SelectedMember` or `RawStorage`; and a destination too small fails with the runtime's capacity text). The root
  class implements `ICStructGenerated<Root>`; `Sizes.<Composite>` and `Offsets.<Member>` constants and typed
  `Update.<Member>(Span<byte>, value)` setters (nested by struct member; fixed arrays take an index) cover every
  statically placed scalar; `ParseWithDebug`, `ResolveAddress`, `GetArrayLength`, and `UpdatePath` run on the
  runtime layout with its path grammar. `WriteCursor` gains a growable mode and the per-kind `Write*` helpers.
- Generated views and stream parsing: `readonly ref struct <Name>View` per composite (`Views = false` skips them)
  decodes every statically placed scalar, bitfield, enum, pointer address, fixed numeric array element, and fixed
  text straight from the span with no allocation, exposes a nested static struct as a nested view and the value's
  `Bytes`, and reaches everything else through `ToObject()`; a source shorter than the value fails with the
  runtime's short-read text. `Parse<Name>(Stream)` buffers the stream up to the total read budget (or its remaining
  length) and takes the span path, leaving a seekable stream after the value - unlike the runtime's incremental
  stream reads, a non-seekable stream is consumed up to that budget.
- Layout files: `[CStructLayout(File = "layouts/png.cstruct")]` reads the layout from an `AdditionalFiles` entry;
  the package's `build/CStructSharp.props` and `.targets` (shipped from 0.7.0) add every `**/*.cstruct` file of a
  project as an additional file marked `CStructSharpLayout="true"` (a file with another extension can be marked
  the same way), and `<DisableCStructSharpGenerator>true</DisableCStructSharpGenerator>` keeps the runtime and skips
  generation. A class named like a generated member (`Layout`, `Parse`, `Sizes`, ...) is reported as CSG003.
- `[CStructMapped]` generator: a `partial` class or struct with public settable properties gains
  `ICStructMapped<TSelf>` - `ReadFrom` assigns every property by name with the conversions of `Get<T>` (scalars,
  strings, enums by value, nested mapped classes, arrays, `List<T>`/`IList<T>`/`ICollection<T>`, read-only
  collections, `Pointer<T>`, `StructValue`/`UnionValue`/`Pointer`/`object`, and `T?` for a member a conditional arm
  may leave out), `WriteTo` copies them back, and a module initializer registers the type. Names match the layout
  member exactly, then case-insensitively, then ignoring underscores (`bit_depth` ↔ `BitDepth`); `[CStructMember]`
  names one explicitly, and `[CStructMapped(Layout = "root")]` resolves the names at build time against a
  `[CStructLayout]` of the same compilation (CSG102 warns about a property without a counterpart). CSG100 (not
  `partial`, or no parameterless constructor) and CSG101 (a property whose class is not mapped) are errors. A CLR
  enum value is accepted wherever a layout enum is written (matched by value).
- The mapped bridge: `StructValue.ToMapped<T>()` maps a parsed struct through a mapped class's `ReadFrom`; a
  generated layout class gains `ToStructValue(value)` (the value's bytes parsed by the runtime layout; pointers keep
  their addresses and are not followed), `ToMapped<T>(value)`, `ParseMapped<T>(bytes)`, and
  `SerializeMapped<T>(value)` for any `ICStructMapped<T>` class over the same layout.
- Analyzer (in the same package): CSG200 warns when a constant path in a `CStruct` call (`Parse`, `ReadValue`,
  `ResolveAddress`, `GetArrayLength`, `Serialize`, `Write`, `Update`, ...) names a declaration or member the
  receiver's layout does not have - the layout is resolved only when it is plainly visible (`new CStruct("...")`
  or `CStruct.GetOrCompile("...")` initializing the local or field the call uses, an inline construction, or a
  `[CStructLayout]` class's `Layout`), and stays silent otherwise; CSG201 (info) notes `Parse` on a union or scalar
  root; CSG300 warns about `dynamic` over a `StructValue`/`UnionValue` in a project that publishes trimmed or AOT.

### Fixed

- `CStruct.Update(Span<byte>, path, value)` zeroed every byte of the region except the updated field: the fixed
  buffer stream it wrote through started with a zero length and cleared the rest when its length was set. The
  span form now keeps the region's bytes, like the stream form (`MemoryIoTests.SpanUpdate_KeepsTheOtherBytesOfTheRegion`).

### Performance

- Generated code against the runtime on the same bytes (Short job, this devbox, `GeneratedBenchmarks`; the
  [performance page](docs/guides/performance.md#typical-costs) has the full table): the 28-byte primitives record
  parses in 33 ns / 48 B generated against 249 ns / 776 B at run time, and a generated view reads every member in
  1.6 ns with no allocation (hand-written `BinaryPrimitives`: 1.9 ns); 256 nested records parse in 38.8 µs / 124 KiB
  against 78.2 µs / 243 KiB, and the view walks them in 738 ns; the record serializes in 79 ns / 168 B against
  188 ns / 768 B; a typed setter replaces one field in 16 ns / 112 B against 704 ns / 2,224 B for the path update;
  a conditional record with 128 arms parses in 1.7 µs / 5 KiB against 48 µs / 69 KiB; the pointer graph in 170 ns
  against 674 ns. `ParseWithDebug` on a generated class costs a runtime read on top (920 ns against 731 ns).
- Runtime paths against 0.6.0 (two-round A/B, allocations first): `ReadValue<T>` into a mapped class −31 % time
  and −35 % allocations (the hand-written or generated mapper over `StructValue` replaces the expression-tree plan),
  selected typed reads −7…−23 %, address resolution −5…−9 % allocations, every `Update` −5…−8 % allocations,
  `Parse` of a 16 MiB stream −15 %, dictionary serialization −11 %, compile allocations −3…−4 %; a mapped-class
  write allocates +192 B (the value is materialized as a `StructValue` before the one write path; the reflection
  binder read properties in place). The WASM publication shrinks from 4,829,857 to 4,338,990 bytes (−10.2 %) and
  the package grows from 689,036 to 909,142 bytes with the generator inside.

### Internal

- Runtime allocation trims, each measured: a plain parse no longer allocates its unused debug list (−32 B per
  operation); an address resolution keeps the traversal's own arrays instead of copying them twice (−150…−180 B,
  `ResolveFixedNestedArray` −9 %); `Get<T>` of a `T[]` copies a parsed primitive array's typed storage directly
  and formats an element's path only when a conversion fails, and a parsed list is converted in place instead of
  being copied first (`ReadValue<T>` of a small root −36 % allocations, −27 % time against 0.6.0).
- The primitive vocabulary is split into a compile-time catalog (`PrimitiveCatalog`: names, aliases, alignments,
  sizes, symbols, and a codec id per readable name) and a runtime delegate table (`CodecTable`, indexed by codec
  id). The compiled model carries ids instead of reader/writer delegates, so it can compile without any I/O - the
  prerequisite for hosting the layout compiler inside the source generator. Per-field reads index an array
  instead of holding a delegate; measured neutral (allocations identical, timings inside the noise floor).

### Documentation and tooling

- Documentation: a twelve-lesson [generated code series](docs/guides/generated/index.md) (what a source generator
  is and where the files live, the first generated layout, views and zero allocation, arrays/strings/enums,
  unions/bitfields/nested structs, pointers and budgets, conditionals, writing and updating, mapped classes, the
  diagnostics catalogue, how the generator works, and a runtime-or-generated decision table), each with a
  "check yourself" and an exercise; every code block runs in `docs/examples/GeneratedExamples.cs`. The
  diagnostics page's table is generated from `AnalyzerReleases.Unshipped.md` by
  `tools/documentation/validate-generator-diagnostics.mjs`, which the documentation gate runs with `--check`.
  [Typed values](docs/guides/typed-values.md) is written around `[CStructMapped]`,
  [trimming and Native AOT](docs/guides/trimming-and-native-aot.md) covers generated layouts, and the reading,
  choosing-an-api, install, performance, language, project (architecture, repository map, testing with the
  snapshot and parity workflow), and README pages point at the generated path. Three generated recipes
  (`generated-first-layout`, `generated-views`, `generated-mapped-classes`) join the exported set (36), and the
  starter gains `Generated.cs`.
- Documentation: every C# example, recipe, and guide snippet reads results as `StructValue` with `Get<T>` instead
  of `dynamic`; [Read values and paths](docs/guides/reading-values.md) gained a "Dynamic access" section that
  states what `dynamic` trades away, and a new guide, [Trimming and Native AOT](docs/guides/trimming-and-native-aot.md),
  covers a trimmed or AOT publish end to end: the package's claims per target, how mapped classes take part
  without reflection (and why they register from a module initializer), and the fact that `dynamic` is JIT-only (the C# runtime binder needs
  runtime code generation - `IL2026`/`IL3050` at publish, a binder failure if suppressed). The README and the
  typed-values guide link to it.
- The release workflow's npm publication check polls the registry (every 10 s, up to five minutes) instead of
  looking once: npm now processes an upload asynchronously, and the 0.6.0 release needed a recovery run because
  the version became visible about a minute after the publish.

## 0.6.0 — 2026-09-19

### Breaking changes

- **Breaking (API):** one operation vocabulary for every input kind. Each operation takes the input first
  (`Stream`, `ReadOnlySpan<byte>`, `ReadOnlyMemory<byte>`, or `byte[]`), then the path, then optional `variables`
  and options, and has the same name for every input:

  | Was | Now |
  | --- | --- |
  | `ParseStream`, `ParseMemory`, `Parse` (returning `dynamic`) | `StructValue Parse(input, string? path = null, ...)` - struct roots only; a union or scalar path throws `CStructPathException` pointing to `ReadValue` |
  | `ParseStreamWithDebug` (returning `(List<DebugData>, dynamic)` with a root wrapper) | `ParseResult ParseWithDebug(...)` - `Value` is the same `StructValue` that `Parse` returns, `Debug` the records; deconstructs as `(value, debug)` |
  | - | `ReadResult ReadValueWithDebug(...)` - any selection (union, array, scalar) plus its debug records |
  | `ReadMemoryValue`, `ReadStreamValue`, `ReadValue` | `ReadValue(input, string? path = null, ...)` and `ReadValue<T>` |
  | `TryReadValue(input, out T, path, ...)` | `TryReadValue<T>(input, string? path, out T value, ...)` |
  | `GetDynamicArrayLength` | `GetArrayLength(input, path, ...)` |
  | `ResolveAddress`, `ResolveMemoryAddress` | `ResolveAddress(input, path, ...)` |
  | `SerializeToMemory`, `SerializeToBufferWriter` | `Serialize(Span<byte>, path, value, ...)`, `Serialize(IBufferWriter<byte>, path, value, ...)` |
  | `WriteStream` | `Write(Stream, path, value, ...)` |
  | `UpdateStream` | `Update(Stream, path, value, ...)` and `Update(Span<byte>, path, value, ...)` |

  `CStruct.DefaultRoot` names the first declared struct - the root every read selects when `path` is `null`
  and the name to pass to `Serialize` for a whole record. Debug and non-debug results now have the same shape
  (the declaration-name wrapper around debug results is gone). The generated C# in the Explorer and the docs use
  the new names.
- **Breaking (API):** the library source is organized into folders whose names match their namespaces, and the
  public types outside the `CStruct` facade moved with their folders. `CStruct`, `CStructCompilationOptions`,
  `ReadOptions`, `WriteOptions`, `UpdateOptions`, `BitfieldAllocation`, and `StaticHelpers` stay in `CStructSharp`;
  the memory namespaces are unchanged. No member signature or behavior changed. Add the matching `using` directives:

  | Types | New namespace |
  | --- | --- |
  | `StructValue`, `UnionValue`, `EnumValueResult`, `FlagValueResult`, `Pointer`, `PrimitiveArray<T>` | `CStructSharp.Values` |
  | `CStructException` and its subclasses, `CStructErrorCode`, `DebugData` | `CStructSharp.Diagnostics` |
  | `LayoutInfo`, `LayoutDeclarationInfo`, `LayoutFieldInfo`, `LayoutEnumMemberInfo`, `LayoutConstant`, and their kind enums | `CStructSharp.Introspection` |
  | `ICustomCodec` | `CStructSharp.Codecs` |

  Internal code moved into `Syntax` (formerly `Structure`), `Parsing`, `Expressions`, `Compilation`, `Codecs`,
  `Streams`, `Addressing`, `Reading`, and `Writing`; `src/CStructSharp/README.md` maps every folder to its role.
- **Breaking (API):** `ICustomCodec` is span-based. `OperationStatus Read(ReadOnlySpan<byte> source, out object?
  value, out int bytesConsumed)` sees the bytes from the value's start (the whole remaining input for memory
  sources; a window that grows on `NeedMoreData` for other streams, bounded by `MaxStringBytes`) and reports the
  encoded length; `OperationStatus Write(Span<byte> destination, object value, out int bytesWritten)` fills a
  window and answers `DestinationTooSmall` for a larger one. `InvalidData`, a thrown exception, or an impossible
  byte count become the operation's read or write error naming the codec and the field. The custom-codec recipe
  and the dissect migration guide show the new shape.
- **Breaking (behaviour):** `CStructCompilationOptions.BitfieldPacking` chooses how adjacent bitfields of
  different declared sizes share storage, and the default is now the GCC/Clang rule. `BitfieldPacking.SysV` (the
  default) allocates bits contiguously from the struct start - with aligned placement a field joins the run while
  it stays inside one type-aligned cell of its own size, packed placement never splits - so `uint8 a:4; uint16
  b:4;` is two bytes aligned and one byte packed, exactly as `gcc` lays it out. `BitfieldPacking.Msvc` starts a
  new unit of the declared size on every size change and keeps whole units (Visual C++ and dissect.cstruct).
  Previously the library always kept whole units and additionally split on a *type* change, which matched neither
  compiler (`uint16 a:4; int16 b:4;` took two units). An unnamed zero-width declarator, `uint16 : 0;`, is now
  accepted as a storage-unit separator. The bitfields reference documents both rules; `BitfieldPackingTests`
  checks twenty-three shapes against bytes recorded from GCC in both placements. The option is part of the
  compiled-layout cache key and is exposed to JavaScript as `bitfieldPacking`.
- **Breaking (JavaScript, contract v8):** every operation returns one camelCase envelope - `contractVersion` (8),
  `operation`, `success`, `root`, `data`, `debug`, `error` - and a parse's `data` is the selected value itself
  (`result.data.kind`, no `Data.header` wrapper), exactly what C# `Parse` returns; `root` names the root or path
  the operation selected. Debug items are `{ start, end, path, type, value }`, errors are `{ code, message, path,
  offset, member, memberType, line, column }`, and `error.message` is the library's own diagnostic verbatim; the
  new `redactDiagnostics` option keeps only the category text. Tagged values carry a `kind`: `{ kind: "enum",
  enum, name, value, names?, remainder? }`, `{ kind: "union", union, rawStorage, members, selectedMember }`, and
  `{ kind: "pointer", address, depth, dereferenced, value }`. Options are one camelCase object per call: `root`
  replaces `rootTypeName`, and `bitfieldPacking`, `bitfieldAllocation`, `cLongWidth`, `trimFixedText`, and
  `unknownMembers` are exposed. New `resolveAddress(definition, source, path, options)`; `update` accepts any
  binary source; a compiled layout reports its `root` and gains `serialize`, `update`, and `resolveAddress`. The
  canonical TypeScript declarations live in `packages/cstructsharp/index.d.ts` (the ZIP and both apps re-export
  them), `node tools/quality/browser-contract.mjs` replaces `Validate-BrowserContract.ps1`, and the benchmark
  fixture tool writes the same tagged shapes (fixtures re-recorded; the primitive-root fixture now reads through
  `ReadValue`). The Explorer and Inspector apps, the starters, the npm/ZIP consumer checks, and the browser guides
  use the new envelope. The JavaScript fast path formats a float32 with a bisection over the decimal precision
  (2.6-3.6x faster than the exact formatter introduced with the parity fix, same output).
- **Breaking (repository layout):** the lesson app is the **Explorer** everywhere: `apps/workshop` is now
  `apps/explorer` (package `cstructsharp-explorer`; the inspector package is `cstructsharp-inspector`), its
  operation form is the "Operation panel" (`OperationPanel.vue`, "Operation settings"), and every workflow,
  script, contract, and guide points at the new path.

### Added and improved

- `StructValue.Get<T>(path)` / `TryGet<T>(path, out value)` (and the same on `UnionValue`) read one member - or a
  nested value through a dotted, indexed, or pointer path such as `"items[2].tag"` or `"next.value.id"` - with the
  checked conversion `ReadValue<T>` uses, so a parsed struct can stay typed without `dynamic`:
  `header.Get<ushort>("kind")`. A path that selects nothing throws `CStructPathException` naming the failing segment
  and the members that exist. `UnionValue.ToString()` now prints the union name, the selected member, every decoded
  member, and the raw storage length. The README and starters use `StructValue` with `Get<T>`.
- `ReadOptions.TrimFixedText` (default `false`) drops the trailing NUL padding from fixed-capacity text - `char[N]`,
  `wchar[N]`, bounded `utf8 name[N]` buffers, and string tables - so `61 62 00 00` reads as `"ab"`; embedded NULs
  stay and writing still zero-pads. `WriteOptions.UnknownMembers` (`UnknownMemberPolicy.Ignore`, the default, or
  `Reject`) makes a supplied member the struct does not declare fail the write before any byte is written, naming
  the member and the declared ones; it checks dictionaries, `StructValue`s, and .NET objects, nested structs
  included, and applies to `UpdateOptions`. The errors guide gained a "What is not an error" table listing the
  quiet behaviours (trailing bytes, unknown members, NUL padding, unnamed enum values, undereferenced pointers)
  and how to opt into strictness for each.
- Diagnostics: read, write, and path failures now say what failed and where in the message itself -
  `Not enough bytes: needed 4, available 1 (field 'length' (uint32), in 'header', offset 3).`,
  `Value 70000 does not fit: uint16 accepts 0 to 65535 (...)`, `No value was supplied for 'length' (...)`,
  `Unknown root 'Header'. Names are case-sensitive; did you mean 'header'?`,
  `Array length 2147483647 exceeds MaxArrayElements (1000000) (...)`. `CStructException` exposes the innermost
  field as `Member`/`MemberType` next to `Path` and `Offset`; the message is composed from them, so a caller that
  only logs the message sees the same facts.
- Diagnostics: a layout error about a declaration now names the field and its struct and reports the source
  position - `Unknown type 'foo' for field 'z' in struct 'c'. (line 3, column 12)` - through the new
  `CStructLayoutException.Line`/`Column` properties and the message. A multi-word type spelling that starts with a
  known type is reported as a probable missing `;` (`a ';' may be missing after 'kind'`). Duplicate names,
  built-in name collisions, and by-value recursion carry positions as well; parser errors keep their own text.
- Trimming and Native AOT: the package declares `IsTrimmable` (both targets) and `IsAotCompatible` (.NET 10),
  and publishes with zero trim/AOT warnings. `StructValue` and `UnionValue` implement `IDynamicMetaObjectProvider`
  directly instead of deriving from `DynamicObject` (which requires dynamic code); `dynamic` member access works as
  before, `GetDynamicMemberNames`/`TryGetMember` overrides are gone. Typed reads and POCO writes carry
  `[DynamicallyAccessedMembers]` annotations; nested mapped classes and objects handed to a write are preserved
  by the application (one attribute on the class - see the typed-values guide, "Trimming and Native AOT"). A
  collection-interface member (`IList<T>`) needs a run-time `List<T>` and fails under Native AOT with a message
  naming the `List<T>`/`T[]` declaration to use. `tests/CStructSharp.AotConsumer` publishes with
  `PublishAot=true` and runs the starter, nested POCO reads, `Get<T>`, writes, and diagnostics in CI. The WASM
  bridge no longer suppresses trim-analysis warnings.
- Performance: `ReadValue`/`ReadValue<T>` of a runtime-sized root (a struct with a `count`-sized or otherwise
  data-dependent member) no longer throws and catches three layout exceptions per call while resolving the root's
  extent: the compiled type already knows it has none. The typed read into a POCO drops from about 8 µs to about
  1.3 µs and allocates 45 % less; the untyped `ReadValue(bytes, "root")` gains the same. The performance guide
  has a "Typical costs" section with measured medians and allocations for thirteen managed operations, the
  JavaScript fast path against a WebAssembly call, and the runtime size, rendered by
  `tools/quality/render-performance-table.mjs` from the benchmark summaries with machine, runtime, date, and
  revision in the caption.
- Compiler comparison fixture: `tools/compiler-fixtures/portable-host-facts.c` now records twenty-two layout shapes
  (the bitfield shapes where compiler families diverge, zero-width separators, a signed bitfield, `uint64`/`double`
  after a byte, native `long`, a large enum, `_Bool`, `#pragma pack(2)` with an array, nested-struct alignment, union
  size, and `#pragma pack(1)` bitfields). `node tools/quality/compiler-fixture.mjs record|validate|table` replaces
  the two PowerShell scripts and also drives `cl`/`clang-cl`; the new `compiler-fixtures` workflow (weekly, manual)
  records GCC and Clang on Linux (x64 and 32-bit), Clang on macOS, and MSVC and clang-cl on Windows. The checked-in
  baseline is GCC 15.2 on Linux x64; `CompilerDifferentialFixtureTests` verifies, for every baseline, that the
  library in the `BitfieldPacking` mode of the baseline's ABI family reproduces every shape byte for byte, and
  `differences-from-c.md` carries a generated "Portable versus real compilers" table.
- The browser large-data guide documents parsing many records in one call (`record records[EOF]` or a fixed
  count, which keeps the JavaScript fast path) with measured per-record costs against one call per record; the
  layout is the batch, so no separate batch API was added.
- npm package polish: the README lists every public function, states the 4 MiB in-memory limit of `update` and
  the raw byte-array exports (parse and resolveAddress page larger sources through the worker), and gives the
  package and runtime sizes with how a browser caches the runtime; both apps require Node 22.14 like the package.
- A [learning path](docs/guides/learning-path.md) page (nine steps, one page each, and the three examples to read
  first: `starter/Program.cs`, `starter/Next.cs`, the runtime-payload recipe, and `app.js` for JavaScript) linked
  from the README, the docs home, and the guides index; the guides TOC follows that order with the background
  primers and the memory-image series grouped at the end; the "common mistakes" checklist moved into the errors
  guide and "reuse layouts safely" into the performance guide (the two standalone pages are gone); the repository
  map lists every project of the current tree.
- Five inline byte-grid diagrams in the docs: packed versus aligned placement (layout page), union overlap, bitfield
  allocation (`LowBitFirst`/`HighBitFirst`) and packing (`SysV`/`Msvc` units), and pointer `Absolute` versus
  `Relative` with an `Origin`. They are plain SVG that follows the site theme (`currentColor` and the accent
  variables) and scales to narrow screens.
- Documentation correctness sweep: the README and AGENTS.md no longer call the project pre-publication (both
  packages are on their registries), the README links are absolute for nuget.org, memory images are a feature
  bullet, a "Why CStructSharp instead of …" table positions the library, and a "Versioning and support" section
  states the 0.x semantics, the browser contract policy, and the .NET/Node support windows; the language landing
  page describes the directives, header vocabulary, and function-pointer support 0.5 added instead of listing
  them as unsupported; every quick start leads with `parse`/`Parse(bytes, "header")` (the starter continuation
  and two guides drop `AsSpan()`); the npm README states the NaN/Infinity convention and the error location
  fields; `MUTATION_TESTING.md` is no longer packed into the NuGet package.

### Fixed

- Fix: a count, offset, or conditional selector that cannot be evaluated because of the *data* now fails as that
  operation - `CStructReadException` for reads (`CStructWriteException` for writes) - and names the value:
  `Cannot evaluate array length for data: 'n' is 4294967295, which is outside the 32-bit range that layout
  expressions support.` Previously a decoded `uint32` at or above 2^31, any wide `uint64`, or an overflowing
  `a * b` surfaced as `CStructLayoutException` with "Undefined expression identifier" or a bare overflow message.
  `CStructLayoutException` is now raised only for the layout text itself.
- Browser/WASM: a float that is NaN or infinite no longer fails the whole parse with `invalid-input`; it arrives
  as the string `"NaN"`, `"Infinity"`, or `"-Infinity"` (the convention already used for integers beyond
  `Number`'s exact range), and `serialize`/`update` accept those strings for float fields.
- Browser/WASM: the JavaScript static plan formats `float32` values with the same tie-to-even shortest round-trip
  rule as the managed projection, so the fast path and the WASM path return identical numbers for every input. A
  differential test in the npm package checks (benchmark fixtures plus seeded random inputs) now guards the two paths.

### Tooling, CI, and repository

- `Microsoft.SourceLink.GitHub` 8.0.0 → 10.0.401 (CI builds only): its `Microsoft.Build.Tasks.Git` 8.0.0 carries
  the CVE-2026-62900 advisory, which the warnings-as-errors restore rejects.
- **Tooling is Node only.** The 29 PowerShell scripts, the shared module, and the Python corpus extractor are
  replaced by Node scripts under `tools/` with the same checks, messages, and exit codes (`node tools/<area>/<name>.mjs
  --option value`; `--self-test` where a tool has fail-first fixtures): the quality validators (solution parity,
  README badges, coverage risk, fuzz corpus, mutation report, release budgets, artifact baseline, feature matrix,
  dissect corpus), the packaging checks (package validation, package/memory/onboarding consumers, browser
  onboarding), and the documentation family (build, API, language, canonical reference, quality, external links,
  workflow, Pages artifact, source snapshot, and the `validate-documentation.mjs` gate). Shared helpers live in
  `tools/lib/` (assertions, a logged `dotnet` runner, argument parsing, and small XML, ZIP, and NuGet readers), so
  the tools need no dependencies beyond Node. PowerShell 7 and `ripgrep` are no longer prerequisites; the workflows
  and guides run the Node commands. The managed API baseline tool builds the generator's scratch project outside
  the repository, so the repository's analyzers and warnings-as-errors do not apply to generated code. The historical `benchmarks/ConditionalComparison` harness is retired (its case
  definitions moved to `benchmarks/fixtures/conditional-cases.json`), and the fixture generator reads the inspector's
  format registry again.
- The npm package owns the JavaScript it ships: the adapter sources (`main.js`, `bootstrap.js`,
  `large-source.js`, `source-worker.js`, `cstructsharp-api.js`, the ZIP entry `cstructsharp-wasm.js`) and their
  unit tests live in `packages/cstructsharp/src/`, the standalone bundle's README, starter pages, and `serve.mjs`
  in `packages/cstructsharp/standalone/`, and a root `package.json` carries `build:wasm`, `pack:npm`, `pack:zip`,
  `test:npm`, `test:bootstrap`, `test:parity`, `bench:js`, and the other packaging checks (the explorer keeps only
  its own scripts). The packaging tools locate npm from PATH when not started through `npm run`, and a successful
  pack or tarball test removes its staging directory.
- Hygiene: `TreatWarningsAsErrors` in every project and a `dotnet format --verify-no-changes --severity warn` CI
  step (the `.editorconfig` now mirrors the library's documentation-rule exclusions so build and format agree);
  the dissect corpus sweep is an `OptIn` test category excluded by `tests/CStructSharpTests/default.runsettings`
  (run it with `opt-in.runsettings`), so the default run has no skipped tests; the stale performance contracts
  are re-baselined (`web-rc1.json` without its old package version and with the explorer's real dist size,
  `non-web-rc1.json` with the 0.5 package sizes); work-item codes are gone from source comments and guides
  (the contracts keep them, explained on the new "Traceability codes" project page) and project-history
  narrative in the library comments is trimmed to the invariant.
- CI runs the managed test suite on Windows and macOS as well as Linux (build and `dotnet test` only; Linux stays
  the full gate), and a weekly `dependency-check` workflow reports known vulnerabilities in the locked managed
  and Node dependency graphs (`dotnet list package --vulnerable`, `npm audit --audit-level=high`).
- The release workflow smokes the packaged starter page and one inspector flow in Firefox and WebKit
  (`CSTRUCT_BROWSERS` selects the Playwright engines); PR CI stays Chromium-only. Two inspector tests that drive
  Monaco through keyboard chords (`Ctrl+End`, `Ctrl+K Ctrl+I`) skip themselves in WebKit, where Playwright does
  not deliver the chords.

## 0.5.0 — 2026-09-17

- Memory: new `CStructSharp.Memory` namespace for analyzing memory images with unsigned 64-bit addresses.
  `IMemorySource`/`IWritableMemorySource` define caller-owned address spaces, with `ByteArrayMemorySource`,
  `StreamMemorySource`, `MappedMemorySource` (logical-to-backing translation with reads split across mappings),
  `CachedMemorySource` (generation-invalidated exact-range cache), and `OverlayMemorySource` (copy-on-write edits
  over an unchanged image). `MemorySchema` takes explicit sizes, offsets, and bit slices from metadata rather than
  inferring a host ABI; `PortableMemorySchema.Create` projects a fixed compiled layout, and
  `CStructSharp.Memory.Metadata` imports BTF v1 (including split tables) and Volatility ISF 6.2.0 into schemas.
  `MemorySession` resolves, reads, inspects (with backing-range provenance), serializes, and plans updates; pointers
  are returned as `StoredPointer` bits and followed only through explicit `.value` paths via a caller resolver.
  `MemoryWalker` walks sentinel lists and trees with node limits and identity tracking; `MemoryPatch` previews
  physical fragments, validates generations and expected bytes before writing, and reports uncertain fragments
  through `MemoryPatchCommitException`. `MemoryAccessContext` bounds bytes, requests, depth, and cancellation
  across all layers, and `MemoryAccessException` carries stable `MemoryFailure` categories. The `contracts/memory`
  contract, a package-consumer test, a mutation-testing configuration, and benchmarks accompany the namespace.
- Documentation: add a worked memory-analysis guide series with executable examples for address translation,
  metadata import, pointer traversal, offline patches, budgets, and caching. The overview introduces memory images,
  address spaces, and the layered object model before the API; each guide explains its concepts before showing
  syntax and ends with exercises and answers. The memory source files carry expanded XML documentation and
  algorithm comments, including the BTF record layout and the compiled-view construction in `MemorySchema`.
- Fix directive whitespace handling so non-breaking spaces after `#define` agree with ordinary layout whitespace;
  physical CR/LF line boundaries remain significant.
- Language: the C, C99, Windows SDK, Linux kernel, IDA, and dissect primitive spellings (`DWORD`, `BYTE`, `WCHAR`,
  `__u32`, `u8`, `wchar_t`, `unsigned __int64`, `uleb128`, ...) are built in and resolve to their canonical codecs
  at construction time; a compiled field never sees the alias, so nothing changes at read or write time. Aliases of
  one codec now share a bitfield storage unit (`DWORD a : 4; unsigned int b : 4;` is one unit, as in C), an enum's
  backing type and a bitfield's storage may be any accepted integer spelling or a typedef of one, and `size_t`,
  `ssize_t`, `intptr_t`, `uintptr_t`, `ptrdiff_t`, and their Windows spellings are as wide as the layout's pointer
  size. A layout may redeclare an alias spelling (`typedef uint16 DWORD;`) and its declaration wins.
  `tools/documentation/sync-primitive-spellings.mjs` regenerates the contract, matrix, and documentation views of
  the one source table. Debug records and `EnumValueResult.StorageType` now report the canonical name for a field
  declared with an alias (`short` reads as `int16`).
- Language: `CStructCompilationOptions.CLongWidth` selects the width of the C `long` family (64 by default, the
  LP64 reading; 32 for ILP32/LLP64 headers and dissect definitions). Windows `LONG`/`ULONG` are always 32 bits.
- Language: typedef forms from real headers - `typedef struct _X { ... } X, *PX;` declarator lists, a typedef body
  with no alias (`typedef struct NAME { ... };`), the tag of a tagged typedef usable as a type (a duplicate tag is
  now an error, as in C), `typedef struct tag alias;`, `typedef T name[N];` array typedefs, multi-word plain typedefs
  (`typedef unsigned long long ticks;`), and `typedef uint8 byte_t, *pbyte_t;`.
- Language: top-level `struct { ... } name;` declares `name` as the type, `struct X { ... } variable;` declares `X`
  and ignores the variable, and a forward declaration (`struct node;`) is accepted.
- Language: preprocessor lines - `#define` with a text, byte (`b"..."`), bare, or function-like value (published on
  the new `CStruct.Constants` as `LayoutConstant`), `#undef`, `#include` (recorded on `CStruct.Includes`, never
  read), `#pragma pack(push|pop|N)` as a composite alignment clamp, other pragmas ignored, and
  `#ifdef`/`#ifndef`/`#else`/`#endif` over defined names plus `CStructCompilationOptions.Defined`. A backslash
  before a line end joins the lines anywhere.
- Language: an enum member name may start with, or consist of, digits (`32BIT_MACHINE`, `0 = 0x30`), the comma
  between members is optional (members separated by line breaks alone are unambiguous), and a body may end with a
  trailing comma. `typedef enum|flag [Tag] [: type] { ... } Alias [, *Alias2];` and `typedef enum Tag Alias;`
  mirror the struct typedef forms.
- **Breaking (language):** an enum or flag declared without a backing type is 32 bits wide - `uint32`, or `int32`
  when a member is written as a negative number (the rule C compilers apply; dissect.cstruct assumes `uint32`) -
  instead of one unsigned byte. `CStructCompilationOptions.DefaultEnumStorage` pins any spelling (`"byte"` restores
  the old default) and is part of the compiled-layout cache key.
- **Breaking (language):** a field named `_` is unnamed padding, like an anonymous bitfield: read and skipped,
  written as zeroes, absent from results, and free to repeat (`uint32 _; uint64 base; uint32 _;`). It must be a
  fixed-size primitive or primitive array.
- Language: a tagged inline body (`struct gen { ... } gen;`, `union version_information { ... };` inside another
  body) declares its tag as a global type, as C and dissect do; without a member name the body is promoted.
- Language: `#define` keeps a value that is not an integer expression as a text constant instead of failing, a
  definition beyond the 32-bit domain (`(1 << 63)`) is published on `CStruct.Constants` with its exact value and
  fails only where a count selects it, a definition naming an unknown identifier fails only when used, and a
  quoted literal may span lines. Keywords are recognized only as whole tokens (`structX` is an identifier) and the
  semicolon after `typedef struct NAME { ... }` is optional before the next declaration.
- Language: `PSTR`/`LPSTR`/`PCSTR`/`LPCSTR` (`char *`), `PWSTR`/`LPWSTR`/`PCWSTR`/`LPCWSTR` (`wchar *`), and
  `time_t`/`off_t` (the `long` family) are built in.
- Language: inline unions inside structs (`union { ... } u;`), inline structs and unions inside unions, and
  anonymous unions whose members (and the members of anonymous structs inside them) are promoted into the
  containing struct - the NTFS/PE header shape. A promoted union reads as its decoded member values and writes back
  through the widest member the data supplies, clearing the rest of the extent.
- Language: `flag` declarations (bitmask enums: an omitted value is the next unused bit) read as
  `FlagValueResult` - an `EnumValueResult` with `Names`, `Remainder`, and `Has(name)` - and write from a result,
  a member name, `"A|B"`, a name sequence, or a number; typed reads map to `[Flags]` CLR enums. Enums and flags
  may be bitfield storage (`kind type : 2;`), sharing the storage unit of their backing type. An anonymous
  `enum { ... };` or `flag { ... };` declares constants, as in C.
- Language: data-sized arrays - `T values[EOF]` reads every whole element to the end of the input and
  `T values[]` on a non-character type reads until an all-zero element (consumed) - through parse, debug, address,
  length, serialize, write, and update.
- Language: expressions gain `%`, `^`, the conditional operator `c ? a : b` (only the selected arm is evaluated),
  `sizeof(type)` and `offsetof(type, field)` in array dimensions (folded at construction), qualified enum
  members (`kind.Max`) as constants, and dotted references to a nested struct's field (`uint8 v[hdr.n]`,
  `a.b.n`) whose value is published under the path while the struct field is read, written, or measured.
- Language: `int48`/`uint48`, `int128`/`uint128` (with `OWORD`, `__int128`, `u128` spellings; `Int128`/`UInt128`
  results), `float16` (`Half`), `void *` (and `PVOID`/`LPVOID`/`HANDLE`) as an opaque pointer that is never
  dereferenced, and function-pointer declarators (`uint8 (*callback)(uint8)`) stored the same way.
- Browser/WASM: a flag value adds `Names` and `Remainder` to the enum envelope; wide integers render like
  `uint64` (safe integers or decimal strings). Structs containing a flag or a wide primitive take the managed
  parse path, never the JavaScript static plan.
- Contract: `contracts/language/portable-v1.json` revision 2 - alias spellings move to `aliasSpellings`,
  `include-directive`, `packing-pragma`, `forward-declaration`, `typedef-array`, `typedef-tag-alias`,
  `inline-union`, `general-flexible-array`, and `function-pointer` are no longer rejected constructs, and new
  rejected constructs document the remaining limits.
- Tests: `ParserDifferentialTests` is a one-way oracle - everything the frozen Pidgin reference grammar accepts must
  parse identically, while the extended language may accept what the reference rejects.

## 0.4.3 — 2026-09-15

- Highlighted the core .NET library's zero runtime package dependencies in the README and website landing page.
- Added repository-wide agent guidance for source documentation, current-API teaching material, changelog upkeep,
  and focused validation.
- Added centered README badges for license, package versions and sizes, CI status, managed coverage, and test
  totals. Custom badge data and measurement details are hosted on GitHub Pages and refreshed on site/release builds.
- Consolidated API guidance into current-state reading and JavaScript guides, corrected inspector schema coverage
  and contributor procedures, and kept project migration notes in this changelog.

## 0.4.2 — 2026-09-15

- Allowed larger configurable browser read budgets and distant pointers without treating file size or pointer
  distance as decoded work. Added regression coverage for sparse sources and pointers beyond 4 GiB.
- Consolidated the binary inspector's format definitions, extension matching, and teaching samples into one schema
  catalog. Detected schemas are self-contained CStruct definitions, with conditions and stored offsets interpreted
  by the library. Format discovery no longer generates layouts or combines separate parse results.
- Expanded CAB file tables and paths, LHA first-entry names, RAR first-header metadata, LZ4 and Zstandard frame
  fields, ISO primary-volume metadata, MIDI track chunks, and ASF child objects. Compressed payloads remain opaque.
- Simplified inspector component and state responsibilities, grouped related helpers, and clarified source comments.
- Added native C memory-layout teaching material and current-API examples; documented the parser's intentional
  empty-alignment difference from its reference grammar and refreshed the workshop catalog baseline.

## 0.4.1 — 2026-09-14

- Rebuilt and published NuGet, npm, standalone WASM, and website artifacts from the reset repository history.
- Replaced the historical changelog with concise release entries and migration notes. No library behavior changes.

## 0.4.0 — 2026-09-14

### Breaking changes

- Parsed structs now use `StructValue` instead of `ExpandoObject`. Dynamic member access and dictionary access
  remain supported; replace explicit `ExpandoObject` casts with `StructValue` or a dictionary interface.
- One-dimensional fixed-width numeric arrays now use `PrimitiveArray<T>` instead of `List<object?>`. They still
  implement `IList<object?>`, but have a fixed size. Replace explicit list casts; use `Span` or `ToArray()` for
  access to typed elements without boxing.
- Browser contract version 7 returns the parsed object directly in `Data`. Replace `JSON.parse(result.Data)`
  with `result.Data`. Serialization and update results are `Uint8Array` values; remove `atob(result.Data)` from older wrappers.
  Keep the parse root wrapper (`result.Data.header`), but pass only the selected root's fields to serialization.
  Deploy the wrapper, declarations, and runtime assets from the same package or release ZIP.
- Browser debug records no longer include `Buffer`. Use `CurPos` and `EndPos` to select bytes from the original
  input. This change was introduced in contract version 6 and remains in version 7.

### Added and improved

- Added `CStruct.GetOrCompile` and `CStruct.ClearCompiledCache` for bounded compiled-layout caching. The WASM
  bridge also reuses compiled layouts across operations.
- Replaced the Pidgin grammar with a dedicated layout parser, improving compilation speed and removing the
  library's final runtime package dependency. Syntax errors now include line, column, and expected-token details.
- Added optimized read and write plans for fixed layouts, direct typed reads into C# objects, and faster reads
  of runtime-sized arrays whose struct elements have fixed layouts.
- Improved numeric-array decoding, terminated-string scanning, layout-variable capture, object-member access,
  and update staging to reduce operation time and allocations.
- Added a JavaScript parsing path for eligible fixed layouts and byte inputs up to 64 KiB. Other inputs and
  options continue through the managed parser.
- Reduced browser startup and payload overhead through bundle trimming, removal of the runtime binder,
  more efficient JSON projection, and improved small-input and worker handling.
- Added interactive lessons explaining conditional field decisions and variable scope.

### Fixed

- Corrected pointer-to-struct field sizing during address resolution, including sibling offsets and updates
  through self-referential pointers.
- Allowed lone `*` characters inside block comments, as specified by the layout grammar.
- Updated the standalone starter and inspector pages to consume the parsed `Data` object directly.

### Behavior notes

- Errors from compiled C# object getters and constructors now surface the original exception rather than a
  `TargetInvocationException` wrapper.
- Value validation failures in the optimized fixed-struct writer leave the destination untouched.
- A read-budget failure inside a block-decoded numeric array may report a position up to 64 KiB later than before.

## 0.3.4 — 2026-09-12

- Added conditional fields using `if`/`else` and `switch`, with comparison and logical expressions. Reading and
  writing select the active fields; in-place updates cannot change the active storage plan.
- Added 24-bit integers, bounded UTF-8/Latin-1/CP437/UTF-16 text, signed and unsigned LEB128 integers,
  fixed-point numbers, and UUID/GUID fields.
- Added large-input support to the JavaScript/WASM API, including paging and worker-backed reads.
- Added reusable JavaScript compiled layouts with cancellable workers. Fixed cancellation during initialization,
  queued input ownership, and preservation of compiled root defaults.
- Expanded the binary inspector's schemas, file detection, and support for binary metadata types.
- Reduced compilation, conditional-field, primitive-codec, and debug-path overhead.
- Fixed root-union debug paths and byte ranges.

## 0.3.3 — 2026-09-10

- Reorganized the repository into `src`, `apps`, `tests`, `benchmarks`, `contracts`, and focused tooling directories.
- Updated website documentation with npm onboarding instructions.
- Softened the binary inspector's byte-field and selection highlighting.
- Fixed CI project paths and missing Node.js type declarations on clean workshop builds.

## 0.3.2 — 2026-09-10

- Added an npm package with Node.js and browser support, including the JavaScript adapter and WASM assets.
- Fixed managed API baseline checks across package version changes.

## 0.3.1 — 2026-09-09

- Added the binary inspector example app with a dockable workspace, schema-editor completion, and parsed-field
  highlighting in the hex view.
- Fixed whole-array highlighting and selection so clicking an array activates all its elements.
- Redesigned the GitHub Pages landing page and corrected the inspector's browser-test setup for releases.

## 0.3.0 — 2026-09-09

### Breaking changes

- Renamed `UpdateOptions.AllowPointerDereference` to `DereferencePointers`.
- Converted `WriteOptions` and `UpdateOptions` to records, supporting copies with `with` expressions.
- Replaced Base64 payloads at the WASM boundary with native byte-array marshaling. Consumers of the raw bridge
  must use the updated binary contract.
- Normalized buffer-boundary and insufficient-destination failures to `CStructReadException` or
  `CStructWriteException`, replacing the previous `IOException`/`InvalidOperationException` behavior on those paths.

### Added and improved

- Added fixed multidimensional arrays across reading, writing, size queries, and indexed paths.
- Added `bool`, `float32`, and `float64`, with `float` and `double` aliases.
- Added anonymous promoted struct members and unnamed nonzero-width bitfields for padding.
- Added explicit field offsets with `@N` and field/struct/union alignment overrides with `@align(N)`.
- Expanded accepted C-style syntax: tagged type references, anonymous typedef structs/unions, multiple declarators,
  wider integer type spellings, integer literal suffixes, and ignored `const`/`volatile`/`restrict` qualifiers.
- Added `UpdateOptions.MaxTraversalArrayElements` to control update-path traversal independently of the write
  array limit. Use this property where `MaxArrayElements` previously served both purposes.
- Improved fixed-array address lookup, primitive I/O, terminated-string reads, C# object mapping, and union storage
  allocations.

### Fixed

- Corrected root selection for typedef structs and binary marshaling in the browser bridge.
- Corrected a construction-time issue in compiled size queries.

## 0.2.12 — 2026-09-07

- Added explicit `byte[]` overloads for `Parse`, `ReadValue`, `ReadValue<T>`, and `TryReadValue<T>`.
- Strengthened browser integration and TypeScript compatibility checks.

## 0.2.11 — 2026-09-06

- Fixed mobile workbench panels overflowing the viewport when fallback fonts are used.

## 0.2.10 — 2026-09-06

- Stabilized the mobile layout browser check by waiting for the editor to finish resizing. No library API changes.

## 0.2.9 — 2026-09-06

- Expanded onboarding documentation, runnable examples, and interactive workbench lessons.
- Added generated C# and JavaScript examples, editor improvements, and clearer operation controls and results.
- Added standalone browser starter and inspector examples with package-consumer verification.

## 0.2.8 — 2026-09-03

- Added a standalone WASM library bundle for use outside the workshop app.

## 0.2.7 — 2026-09-02

- Fixed duplicate NuGet symbol uploads in the release workflow.

## 0.2.6 — 2026-09-02

- Updated package versions only; no functional changes from 0.2.5.

## 0.2.5 — 2026-09-02

- Switched NuGet releases to trusted publishing and repaired documentation validation in CI.

## 0.2.4 — 2026-09-02

- Adjusted documentation CI checks to tolerate normal build variance.

## 0.2.3 — 2026-09-02

- Corrected published documentation links to use the canonical GitHub Pages URLs.

## 0.2.2 — 2026-09-02

- Corrected GitHub Pages paths used by the project sites.

## 0.2.1 — 2026-09-02

- First tagged release in the preserved history, with automated release artifacts and project-site publication.
- Included the existing .NET 8/.NET 10 binary parsing and writing library: structs, unions, enums, typedefs,
  arrays, strings, bitfields, expressions, and pointers; dynamic and typed reads; serialization and path-based
  updates; stream and memory APIs; configurable operation limits; and reusable compiled layouts.
- Included the browser workbench, documentation, examples, tests, fuzz harness, and benchmarks.
