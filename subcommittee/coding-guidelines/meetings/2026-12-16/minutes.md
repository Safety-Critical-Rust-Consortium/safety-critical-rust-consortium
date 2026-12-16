# **Coding Guidelines Subcommittee Meeting on 2026-12-16 @ 1600 CET / 1000 EST**

[Link](https://www.worldtimebuddy.com/?qm=1&lid=5,12,2643743,8,1850147,100,14,14,1835848,1816670&h=5&date=2026-12-16&sln=10-11&hf=1) to meeting time in common time zones.

| Search Key | Description |
| :---- | :---- |
| todo | Action Item |
| decision | Something decided on |
| important | Key information |

## **Agenda**

1. Solicitation of notetaker
2. Acceptance of [Previous Meeting Minutes](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-consortium/blob/main/subcommittee/coding-guidelines/meetings/2026-12-09/minutes.md)
3. Introduction of new members
4. Holiday meeting schedule
   - The next two meetings (2026-12-23 and 2026-12-30) are canceled; we will resume on 2027-01-06.
5. FLS study group
   - Recap of our Dec 11 pre-work ahead of upcoming FLS 1.100 changes (expected this or next week) in the [FLS study group HackMD](https://hackmd.io/rzWbeADWQRCUK7bVJ9kRrQ); we will meet monthly going forward (starting 2027-01-22).
   - Interested in joining? Please voice your interest in the [coding-guidelines Zulip channel](https://rust-lang.zulipchat.com/#narrow/channel/579369-safety-critical-consortium.2Fcoding-guidelines/topic/FLS.20Study.20Group.20-.20updating.20guidelines), and see the [FLS Audit Guide](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/blob/main/docs/fls-audit.md) for how the audit works.
6. Consistent FFI declarations draft (Achim)
   - Review Achim’s new draft guideline in [#1272](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1272) (*External declarations shall be kept consistent*), following last week’s FFI discussion on [#1256](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1256).
   - Discuss how to handle cross-language (Rust + C) FFI code examples in the guideline preview/test tooling.
   - If time permits, check in on Rule 19.3.1 `stringify!` ([#1248](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1248)).
7. Rule of Two follow-up (Mira, Douglas)
   - Review Mira’s updated draft in [#1253](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1253) (`r.destructors.operation` wording and observable-behavior exception) alongside Douglas’s review comments (manual vs. derived wording, exception rationale/example, and *unique/general manager* framing) and [#1259](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1259).
   - Hear back from Douglas on MISRA C++’s Friday discussion of the *unique/scoped/general manager* model.
8. Pointer conversion limits update (Mira)
   - Review [#1273](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1273) (from the FLS 1.100 pre-work on [rust-lang/fls#723](https://github.com/rust-lang/fls/pull/723)) on adding object size and address limits to [`gui_iv9yCMHRgpE0`](https://coding-guidelines.arewesafetycriticalyet.org/coding-guidelines/expressions/gui_iv9yCMHRgpE0.html).
   - Call to action: solicit a volunteer to submit this small prose update (and coordinate with [PR #1227](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/pull/1227), which also edits `gui_iv9yCMHRgpE0`).
9. Traceability references and infra follow-up (Pete)
   - Recap Sam’s proposal in [#583](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/583) (requiring 1+ authoritative references across FLS, `rustdoc`/`std`, etc., and settling the canonical source list / pinning).
   - Offer infra support to update the guideline issue form, RST guideline format, and FLS-checking/audit tooling once the reference schema is agreed.
10. Round table
    - Quick check-ins: FLS scope issue on [`rust-lang/fls`](https://github.com/rust-lang/fls) (Oreste) and the Dec 15 FLS `spec.lock` drift audit in [#1274](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1274) (0 guidelines affected).
    - If time permits, remaining [PR #1226](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/pull/1226) follow-ons ([function-local statics](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1257), [`Deref` coercions](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1258) / [11.3.2](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1268), [copies hidden by generic conversions](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1260), [stable Rust scope and version](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1243), [non-rendered source rationales](https://github.com/Safety-Critical-Rust-Consortium/safety-critical-rust-coding-guidelines/issues/1238)) and remaining work toward coding guidelines v0.2.0.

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
