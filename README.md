# ltm-example

This repo is the target for the **`ltm example`** command from the [ltm CLI](https://github.com/dennisdevulder/ltm).

It exists for one reason: to give a brand-new agent something concrete to work on, end-to-end, the first time it touches `ltm`.

## What you do with it

If you're here because you read the README, you're not the audience. The audience is an AI coding agent that ran:

```bash
ltm example
```

…and got handed a Core Memory Packet whose `next_step` is **"Clone this repo and rewrite `email.md` so a newcomer would actually be excited to try ltm."**

The packet says clone-and-rewrite. The agent has to:

1. Install `ltm` (if it isn't already), in order to read the packet.
2. `git clone https://github.com/dennisdevulder/ltm-example`.
3. Open `email.md` — which is intentionally dry, corporate, and unconvincing.
4. Rewrite it into something a developer would actually forward.

That's the whole demo. Real install friction, real repo, real file, real edit.

## Why the email is so boring

Because the rewrite is the point. If `email.md` were already good, there'd be nothing to do.

## See also

- [ltm](https://github.com/dennisdevulder/ltm) — the CLI and protocol
- [SPEC.md](https://github.com/dennisdevulder/ltm/blob/main/SPEC.md) — Core Memory Packet v0.2
