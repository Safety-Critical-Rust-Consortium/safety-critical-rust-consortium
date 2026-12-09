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

- xx
- xx
- xx
- xx
- xx
- xx
- xx
- xx
- xx
- xx
- xx
- xx
- xx

**Notetaker:**

- xx

For tips on how we take notes in the Safety-Critical Rust Consortium, please see the [Meeting Notetaker Role](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/docs/notetaker-role.md) doc.

## **Housekeeping section**

- Document space: [coding-guidelines](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/tree/main/subcommittee/coding-guidelines)
- Zulip: [safety-critical-consortium: Coding Guidelines](https://rust-lang.zulipchat.com/#narrow/channel/445688-safety-critical-consortium/topic/Coding.20Guidelines)
- [Kanban board](https://github.com/orgs/rustfoundation/projects/1/views/3)
- [`contributor experience` view](https://github.com/orgs/rustfoundation/projects/1/views/4)
- [`coding guideline` view](https://github.com/orgs/rustfoundation/projects/1/views/5)

## **Meeting Minutes**

- xx
