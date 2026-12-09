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
- **Upstream only.** The fork carries only fixes upstream has merged,
  backported with their author and message unchanged, each followed by the
  commit that adds its marker. A patch is dropped when upstream releases it:
  the fork as a whole goes at the first crates.io release after 1.1.0.
- **Licences.** rav1d is BSD-2-Clause (`COPYING`, copyright VideoLAN, the
  dav1d authors and the Internet Security Research Group); patched files
  keep their notices and the licence file is unchanged.

## Ledger

| Id | Upstream | Files | Viper proof |
|---|---|---|---|
| on-error-frame-hdr | commit 6c6f463785a546dea18fd9ca0f14634c2ee0557c (pull request 1503, merged 2026-10-12) | `src/decode.rs` | `viper-avif` `a_frame_whose_decode_fails_is_a_decode_error` |

## on-error-frame-hdr

With one frame context (one thread, a frame delay of 1), a frame whose
headers parse but whose decode fails has `rav1d_decode_frame_exit` clear the
frame's header before `rav1d_submit_frame` calls its `on_error`, which then
unwrapped the header: a panic inside the `extern "C"` `dav1d_send_data`,
which cannot unwind, so the process aborted on a few hundred bytes of
corrupt AV1 data. Upstream's fix reads the header only when it is still
there. Licence: BSD-2-Clause, upstream's own change.
