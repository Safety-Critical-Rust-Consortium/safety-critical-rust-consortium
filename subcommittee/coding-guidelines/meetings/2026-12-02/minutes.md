# **Coding Guidelines Subcommittee Meeting on 2026-12-02 @ 1600 CET / 1000 EST**

[Link](https://www.worldtimebuddy.com/?qm=1&lid=5,12,2643743,8,1850147,100,14,14,1835848,1816670&h=5&date=2026-12-02&sln=10-11&hf=1) to meeting time in common time zones.

| Search Key | Description |
| :---- | :---- |
| todo | Action Item |
| decision | Something decided on |
| important | Key information |

## **Agenda**

1. Solicitation of notetaker
2. Acceptance of [Previous Meeting Minutes](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/subcommittee/coding-guidelines/meetings/2026-11-25/minutes.md)
3. Introduction of new members
4. Seek next FLS study group meeting next week, week of Dec 7, 2026
   - Happening in discussion over on [https://rust-lang.zulipchat.com/#narrow/channel/579369-safety-critical-consortium.2Fcoding-guidelines/topic/FLS.20Study.20Group.20-.20updating.20guidelines/with/634982556](https://rust-lang.zulipchat.com/#narrow/channel/579369-safety-critical-consortium.2Fcoding-guidelines/topic/FLS.20Study.20Group.20-.20updating.20guidelines/with/634982556)
   - LettuceMeet is here: [FLS Study Group - Dec 2026 - LettuceMeet](https://lettucemeet.com/l/aZnbo)
5. FFI scope in standards mappings ([#1256](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1256))
   - Align on where Rust’s scope ends at an FFI boundary so MISRA C++, MISRA C, and CERT are consistent.
   - Quick check on [#1243](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1243): pin a specific stable Rust version per mapping?
6. `Clone`, `Drop`, and the Rust Rule of Two ([#1259](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1259), [#1253](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1253))
   - Align on framing the guideline around managed resources vs. requiring `Drop` for any manual `Clone` impl.
   - Decide whether to split `Pin`/`MaybeUninit`/`ManuallyDrop` into separate unsafe-lifetime guidance.
7. Round table
   - Solicit owners to prepare examples/proposals for upcoming meetings: [#1257](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1257) (function-local statics), [#1258](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1258)/[#1268](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1268) (`Deref`), and [#1260](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1260) (hidden generic copies).
   - If time permits: open design questions on [#1264](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1264)–[#1266](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1266) (Directive 0.3.2) or [#1249](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1249) (FLS terminology).

## **Check-in area**

**Please add your name, and an emoji that describes your day.**

- Mira Baumann 📧
- Pete LeVasseur 🏄
- K Wayne Lee 🤖
- Jeongsoo Lee 🎸
- Alex Celeste ☕
- Achim Kriso 🦆

**Notetaker:**

- Alex Celeste

For tips on how we take notes in the Safety-Critical Rust Consortium, please see the [Meeting Notetaker Role](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/docs/notetaker-role.md) doc.

## **Housekeeping section**

- Document space: [coding-guidelines](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/tree/main/subcommittee/coding-guidelines)
- Zulip: [safety-critical-consortium: Coding Guidelines](https://rust-lang.zulipchat.org/#narrow/channel/445688-safety-critical-consortium/topic/Coding.20Guidelines)
- [Kanban board](https://github.com/orgs/rustfoundation/projects/1/views/3)
- [`contributor experience` view](https://github.com/orgs/rustfoundation/projects/1/views/4)
- [`coding guideline` view](https://github.com/orgs/rustfoundation/projects/1/views/5)

## **Meeting Minutes**

- Previous minutes accepted.
- Script comparing local FLS guidelines to upstream FLS did not reveal any need for changes
- Call to action / call for participation the the FLS study group meeting and discussion
- Items extracted from PR 1256 (after some time for review):
  - Seeking the original rationale for ADD6’s classification of the MISRA C Rule 21.x series as “unsafe only”
    1. “It depends whether you want the document to be freestanding or to explicitly refer to MISRA C as a supporting document for the other side of the FFI”
    2. Eventual goal to *not* lean on external documents, though it is necessary to refer to them for now
    3. Assuming the use of Clippy-based enforcements (which may need to become aware of C-isms if it is to enforce 21.x style rules)
  - Someone seeking a mapping from MISRA C++ (or C) to Rust is probably coming from a position of already having access to MISRA C++ or MISRA C for their other-language code, would be OK to expect them to comply with those
  - 25.5.1-3 to be move to not applicable, were not re-reviewed in this context
  - `VaList` is a Rust standard library defined feature, and therefore does need to be mapped
    1. (language feature?) yes language feature in that it is defined to be ABI compatible with C variadics, which would not be possible without compiler support
  - Expressing district of the linker as an enforcement mechanism; if the linker could catch things, C++ wouldn’t need ODR anyway; and people rely on unexpected and odd behaviours at the linker level
    1. This *is* applicable because `#[no_mangle]` exposes the same ability to artificially create name conflicts
    2. C++ has a lot more rules/detail about how ODR works that aren’t needed because no header files; general C++ rule 6.2.1is applicable but not subsequent detailed rules
    3. 6.2.2 should also be applicable as external declarations are possible
  - General principle: applicability is to things that can be expressed in *pure* Rust, so multiple extern declarations is expressible but calling a C Standard Library function depends on non-Rust content
  - W.r.t grouping externs: readability rule and whether that’s a priority for the group or allowed for the group
    1. C++ has fewer such rules because of limitations on the C++ group’s time
    2. Such a rule may also not necessarily be an improvement or might not be practical
    3. May consider recommendations to split crates into wrappers, FFI import definitions, etc (so-called `-sys` crates)
    4. [todo] Achim Kriso to research this further and propose some approaches
  - [todo] Pete to add ability to have expanded rationales in the source text that don’t get rendered as a reminder to us as the editors and authors of the guidelines [https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1238](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1238)
  - Issue 1256 handled, to leave open as a tracking issue
- Rule of Two (issues 1259, 1253)
  - Defer most of the discussion to next time
  - [todo] Alex to get the C++ folks’ opinion on this and whether it actually captures the same concern
    1. (transient thoughts: the C++ rules of 0/3/5 are about maintaining internal consistency of a `this` object, where copy-construction is a “from” operation whereas `Clone::clone` is a “to” operation; `clone_from` might be a more targeted area of equivalence)
  - Seems valuable to survey existing “prominent” types to see how they do and don’t follow the rule as-proposed, and why they make the decision they do
- No other business.

## **Material**

Meeting-specific reading:

- [November 25 meeting minutes](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/subcommittee/coding-guidelines/meetings/2026-11-25/minutes.md)
- [#1256 FFI scope in the standards mappings](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1256)
- [#1243 Stable-only scope for coding guidelines](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1243)
- [#1259 Clone, Drop, and the proposed Rust Rule of Two](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1259)
- [#1253 Coding Guideline: Rule of 2](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1253)
- [FLS Audit Guide](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/blob/main/docs/fls-audit.md)
