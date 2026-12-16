# **Coding Guidelines Subcommittee Meeting on 2026-12-09 @ 1600 CET / 1000 EST**

[Link](https://www.worldtimebuddy.com/?qm=1&lid=5,12,2643743,8,1850147,100,14,14,1835848,1816670&h=5&date=2026-12-09&sln=10-11&hf=1) to meeting time in common time zones.

| Search Key | Description |
| :---- | :---- |
| todo | Action Item |
| decision | Something decided on |
| important | Key information |

## **Agenda**

1. Solicitation of notetaker
2. Acceptance of [Previous Meeting Minutes](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/subcommittee/coding-guidelines/meetings/2026-12-02/minutes.md)
3. Introduction of new members
4. FLS study group
   - Please add your availability for the December session in the [LettuceMeet](https://lettucemeet.com/l/aZnbo). We’re working out the date in the [Zulip discussion](https://rust-lang.zulipchat.com/#narrow/channel/579369-safety-critical-consortium.2Fcoding-guidelines/topic/FLS.20Study.20Group.20-.20updating.20guidelines/with/634982556).
   - If you’d like to get involved, see the [FLS Audit Guide](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/blob/main/docs/fls-audit.md) for how the audit works.
5. Traceability items per coding guideline (Sam)
   - Sam will walk through his proposal for how a coding guideline can have 0-to-N traceability items, with discussion on whether the approach makes sense.
   - Related background: [#147](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/147), [PR #422](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/pull/422), and [#583](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/583).
6. Rule of Two follow-up (Mira, Alex)
   - Review Mira’s updated draft in [#1253](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1253) (generic-bounds exception, rationale, and `MyBox` examples) alongside [#1259](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1259).
   - Hear back from Alex on whether the Rust Rule of Two captures the same concern as the C++ Rule of 0/3/5, including how `clone_from` compares with `Clone::clone`.
7. FFI and MISRA C++ mapping follow-ups (Mira, Achim)
   - Review Mira’s [PR #1270](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/pull/1270) moving 25.5.1–25.5.3 to non-applicable following [#1256](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1256).
   - Hear Achim’s proposals on grouping `extern` declarations / `-sys` crate splits ([#1256](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1256), Rule 6.5.1).
   - Revisit Rule 19.3.1 `stringify!` with Achim ([#1248](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1248)).
8. Round table
   - If time permits, check in on the remaining [PR #1226](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/pull/1226) follow-ons: [function-local statics](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1257), [`Deref` coercions](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1258) ([11.3.2](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1268)), [copies hidden by generic conversions](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1260), [stable Rust scope and version](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1243), and [non-rendered source rationales](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1238).
   - Remaining work toward coding guidelines v0.2.0.

## **Check-in area**

**Please add your name, and an emoji that describes your day.**

- Samuel Wright 📦📦📦
- Mira Baumann 🌚
- Pete LeVasseur 👁️
- Douglas Deslauriers 💐
- Alex Celeste ☕
- K Wayne Lee 🤖
- Achim Kriso 🦆

**Notetaker:**

- Alex Celeste

For tips on how we take notes in the Safety-Critical Rust Consortium, please see the [Meeting Notetaker Role](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/docs/notetaker-role.md) doc.

## **Housekeeping section**

- Document space: [coding-guidelines](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/tree/main/subcommittee/coding-guidelines)
- Zulip: [safety-critical-consortium: Coding Guidelines](https://rust-lang.zulipchat.com/#narrow/channel/445688-safety-critical-consortium/topic/Coding.20Guidelines)
- [Kanban board](https://github.com/orgs/rustfoundation/projects/1/views/3)
- [`contributor experience` view](https://github.com/orgs/rustfoundation/projects/1/views/4)
- [`coding guideline` view](https://github.com/orgs/rustfoundation/projects/1/views/5)

## **Meeting Minutes**

- Acceptance of previous minutes
- Admin for the FLS study group, accepting timeslot 1630 EST
- Traceability
  - Current guidelines require an FLS id; not all guidelines will map this way, maybe to other documents
    1. Doesn’t cover user, library, etc (not even `core`)
    2. This links to an ongoing discussion in the FLS team about expanding its scope (i.e. `core` and friends)
       - Oreste to open issue on [rust-lang/fls: The FLS](https://github.com/rust-lang/fls) as we in the FLS team are discussing the *scope* of the FLS and what things in the core library that might be compiler magic or fundamental to description of the language
    3. In some cases the relevant section may exist but be too broad
  - Cannot submit *at all* r/n without linking to it
    1. In some cases the answer is to expand the FLS, but not all
    2. In other cases we could have other acceptable sources (canonical list), but not zero sources
    3. (work required to enable this: [todo] Sam to handle this)
- Rule of Two
  - Initial discussion with one MISRA C++ person: suggested to encode the principles of *unique manager*, *scoped manager* and *general manager* (defined in MISRA C++ in terms of available methods) rather than counting the special member functions, which are simply a different concept; the manager concept encodes the *intent* and should form the model of what we actually want to achieve
    1. MISRA C++ to discuss again on Friday
  - Valid use case for not following the rule: where hand-written `clone` is used to improve performance over the default, when `Copy` could be used instead
    1. This does appear to work around a real compiler issue though (the compiler should not be emitting the naive form, for a perfect-derive)
    2. This may provide an exception: if the hand-written form matches the semantics of the compiler-generated form, the rule does not apply?
    3. Second possible exception: `clone` should be able to notice and make use of `copy` but falls outside of current compiler guarantees
  - Current rule is to *keep the implementations consistent*
    1. Not symmetric (`drop` does not require `clone`)
    2. Currently captures the first exception above (w/o rationale)
    3. Derived `clone` is handled intuitively
    4. `drop` here refers to the method, not to the compiler-generated glue/destructor
    5. Examples show use-after-free and aim to have similar
    6. The C++ equivalent also considers constructors; these are not first-class in Rust and can’t be enforced easily (what Rust calls a constructor is unrelated)
       - `default` may be worth considering here but isn’t enforced the same way as C++ construction
  - Scope for a more general rule about drop-coherency, regardless of how instances of the type are created?
    1. Not limited to `clone` or copies
    2. `new` is only a convention
  - Consider whether to take anything from the *manager* concepts in the C++ rule (need not be the same three kinds)
  - Is this rule relevant generally or only to unsafe usage in `drop`?
    1. Yes it is generally relevant, more examples of safe but inconsistent `drop` to come (e.g. database)
    2. Not limited to the in-language UB case (though mostly)
- FFI and MISRA C++ mappings
  - PR 1270 approved
  - C++ rule 6.5.1 isn’t an exact match because we don’t have headers, but we can potentially have the same kind of readability concerns esp. with `extern`
    1. Should we emulate header organization?
    2. There are existing conventions i.e. `-sys` crates introduce external names into the module system
    3. What risk is being addressed? Decl may be different from definition, but this isn’t enough to solve that. Ensuring the use of something like `bindgen` could automate this, as could sticking to a very stable API such as POSIX.
    4. Useful rule should focus less on prescribing the form of declarations and more on checking that they’re consistent and correct
    5. The original rule is about readability, but the C++ group made this a rule rather than directive because it’s still perfectly decidable
    6. Checking linker name consistency is also automatable and can be a rule if desired
  - In general the boundary between undecidable and directive status is unclear: directives are not fully specified/specifiable and require some subjective review; an undecidable rule for analysis can still be fully specified (i.e. may need runtime information)
    1. Definitely want a declaration-consistency check as part of the guidelines, in either category
    2. Unclear value of a readability-oriented rule (exact match for 6.5.1)
    3. Don’t want to add a rule that *contradicts* the existing language feature (module system) and encourages writing something worse in a C++ style; instead things should be declared once, in the module system, in preference to using `extern`
  - Is the concern about multiple declarations of the same identifier applicable?
    1. Multiple instances of `extern` for the same identifier *should* work ….
    2. Comment that in C, there “really are” two distinct declarations, whereas the Rust module system avoids this if used properly
  - No consensus for a rule requiring declaration grouping atm
  - [todo] Achim to draft a consistency rule
- No time for AOB
- Adjourned.
