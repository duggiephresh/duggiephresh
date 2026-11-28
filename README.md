### Doug Phillips

I'm not a mathematician. I'm interested in how far AI can be pushed on real work, and I use open math problems as the
test bed because the results can be checked objectively.

I run a small team of AI agents (Claude, Gemini and others): they propose ideas, run the searches, write the proofs and
check each other's work. I pick the problems, direct the work and decide what gets published. Nothing goes out unless a
machine has verified it: proofs are checked by the Lean proof assistant, and every claim is re-verified independently
before release.

**What the setup has produced so far**
- **Six open problems on Egyptian fractions solved and machine-checked**, registered on the
  [Palomar registry](https://palomar-registry.org/):
  [PALOMAR-2026-11-26-000045](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-26-000045) (the coprime variant
  of Erdős Problem #307; an odd solution of Znám's problem) and
  [PALOMAR-2026-11-27-000035](https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-27-000035) (an odd Giuga
  sequence; value-2 Giuga sequences; Brenton–Hill's equation with n₀ = 2; Borwein et al.'s Problems 7 and 8).
  Code and certificates: [unit-fraction-solutions](https://github.com/duggiephresh/unit-fraction-solutions).
- **[nine-prime-classification](https://github.com/duggiephresh/nine-prime-classification):** a validated, resumable
  search that would settle whether exactly one primary pseudoperfect number has nine prime factors (Sondow–MacMillan).
  Compute contributions welcome.
- **Borwein et al.'s Problem 9:** every integer from 2 to 200 lies in a Giuga sequence, all checked in Lean.
- **Written on the Wall II #189:** [two families](https://github.com/duggiephresh/unit-fraction-solutions/tree/main/wowii-189-notes)
  that rule out natural proof strategies.

**A note on credit.** The mathematics, code and proofs are the AI agents' work. My part is the setup, the direction and
the checking. No human mathematician has reviewed these results yet. If you're a mathematician and something here
interests you, or looks wrong, I'd love to hear from you.
