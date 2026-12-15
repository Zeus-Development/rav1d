# Viper's rav1d fork: patch ledger

This repository is a fork of [rav1d](https://github.com/memorysafety/rav1d)
kept by the Viper project. Its `viper/*` branches carry a small set of
patches on top of exact rav1d release commits; `main` and every other branch
are not Viper's and follow their own history. Viper builds `rav1d` from one
exact commit of a `viper/*` branch, through a Cargo `[patch.crates-io]`
entry.

This file is the canonical ledger of those patches. Viper's own record of
the fork (how the pin moves, the gate step that checks it, the cargo-deny
source and the licence obligations) is its ADR 0067, "AVIF decoding".

Base: 782dab2135ea64a057c097088a13eb8ed3cc3320
Branch: viper/rav1d-1.1.0

## Rules

- **Branches.** One long-lived branch per rav1d release,
  `viper/rav1d-<version>`, created at the commit of the release's tag. A
  `viper/*` branch is never force-pushed, and never deleted while any Viper
  revision pins a commit on it.
- **Markers.** Every changed hunk carries `VIPER-PATCH(<id>)` in a comment,
  with `<id>` matching `[a-z0-9-]+` and naming a row of the ledger below.
  Every file that differs from the base, apart from this one, carries a
  marker. Viper's gate step `rav1d-fork` fails when the marker ids in the
  pinned commit differ from the ledger ids, or when a changed file carries no
  marker.
- **Upstream's fixes, or Viper's own reported upstream.** The fork carries
  fixes upstream has merged, backported with their author and message
  unchanged, each followed by the commit that adds its marker, and fixes of
  Viper's own for defects reported upstream, each one commit whose message
  starts with its marker and whose ledger row names the report (or says
  "report pending (owner)" while the report waits for the owner's
  decision). A patch is
  dropped when a crates.io release has its fix (or upstream's own fix of
  the same defect), and the fork goes with the last of them.
- **Licences.** rav1d is BSD-2-Clause (`COPYING`, copyright VideoLAN, the
  dav1d authors and the Internet Security Research Group); patched files
  keep their notices and the licence file is unchanged.

## Ledger

| Id | Upstream | Files | Viper proof |
|---|---|---|---|
| on-error-frame-hdr | commit 6c6f463785a546dea18fd9ca0f14634c2ee0557c (pull request 1503, merged 2026-10-12) | `src/decode.rs` | `viper-avif` `a_frame_whose_decode_fails_is_a_decode_error` |
| data-wrap-provenance | Viper's own; reported as https://github.com/memorysafety/rav1d/issues/1528 | `src/lib.rs` | `viper-avif`'s library tests under Miri's Stacked Borrows |
| ipred-topleft-provenance | Viper's own; reported as https://github.com/memorysafety/rav1d/issues/1529 | `src/ipred.rs` | `viper-avif`'s library tests under Miri's Stacked Borrows |
| golomb-wrapping | Viper's own; report pending (owner) | `src/recon.rs` | `viper-avif` `a_golomb_code_of_32_zero_bits_is_no_panic` |

## on-error-frame-hdr

With one frame context (one thread, a frame delay of 1), a frame whose
headers parse but whose decode fails has `rav1d_decode_frame_exit` clear the
frame's header before `rav1d_submit_frame` calls its `on_error`, which then
unwrapped the header: a panic inside the `extern "C"` `dav1d_send_data`,
which cannot unwind, so the process aborted on a few hundred bytes of
corrupt AV1 data. Upstream's fix reads the header only when it is still
there. Licence: BSD-2-Clause, upstream's own change.

## data-wrap-provenance

`dav1d_data_wrap` made the caller's buffer a `&[u8]` with
`slice::from_raw_parts` and wrapped that, so the `CBox` it built held a
pointer with shared, read-only permission, and `CBox`'s `Drop` then runs
`drop_in_place` through it: undefined behaviour under Miri's Stacked
Borrows on every wrapped buffer (Tree Borrows accepts it). The `CBox` now
gets the caller's pointer itself (`NonNull::slice_from_raw_parts`).
Licence: BSD-2-Clause, Viper's change to an upstream file.

## ipred-topleft-provenance

`angular_ipred::Fn::call` and `cfl_pred::Fn::call` passed
`topleft[topleft_off..].as_ptr()`, a pointer derived from the tail of the
edge array, and `reconstruct_topleft` steps back `topleft_off` pixels from
it to the array's start, outside that pointer's provenance: undefined
behaviour under Miri's Stacked Borrows on every intra-predicted block (Tree
Borrows accepts it). Both now pass `topleft.as_ptr().wrapping_add(topleft_off)`,
with the bounds check kept. Licence: BSD-2-Clause, Viper's change to an
upstream file.

## golomb-wrapping

`read_golomb` reads up to 32 zero bits, then as many bits again into `val`,
which starts at 1, and returns `val - 1`. After 32 zero bits the leading 1
has been shifted out of the `u32`, so `val` is 0 when the bits read are all
zero, and `val - 1` underflows. dav1d's C does this in unsigned arithmetic,
which wraps to `UINT_MAX`, and so does a build of rav1d without overflow
checks. A build with them (Viper's fuzz builds, and debug and test builds)
panicked inside the `extern "C"` `dav1d_send_data` and `dav1d_get_picture`,
which cannot unwind, so the process aborted on corrupt AV1 data: Viper's
`av1_stream` fuzz target found 12 such inputs in 30 minutes
(FUZZ-AV1-STREAM-1). The patch is `val.wrapping_sub(1)`, dav1d's semantics,
so a build without overflow checks compiles to the same code. Its upstream
report waits for the owner's decision. Licence: BSD-2-Clause, Viper's change
to an upstream file.
