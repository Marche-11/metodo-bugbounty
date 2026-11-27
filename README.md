# A falsification-first method for vulnerability research

Eleven decision gates for deciding **what not to spend time on**. The written
record of a research practice, kept in the open — including the parts that did
not work.

The method files are in Spanish; this README explains the system in English.

## The idea

Most vulnerability research advice tells you how to find bugs. This is the
opposite: each method is a **gate that kills a hypothesis cheaply**, before it
costs hours. A method is only worth keeping if it demonstrably killed
something, so every one carries a counter:

```
marcador: usos=5 mato=3 fallo=0 evito=0
          uses     killed  missed  prevented
```

The index is sorted by `mato` descending — the method that kills most is read
first. Methods that have never killed anything are marked `en-prueba` (under
test) and are not trusted yet.

## The gates

| gate | question it answers | kills when |
|---|---|---|
| G1 | do the program's own metadata tell the truth? | the policy says it does not pay for this, or a count lands on an exact multiple of the page size and is therefore truncated |
| G3 | is target selection the bottleneck, not auditing? | active hardening: a dedicated AppSec team, memory-safety sprints, audit comments, hardened CI |
| G4 | has an external audit already swept this? | five or more fixes for unrelated bug classes landing on a single date |
| G5 | does the project's own security documentation already admit this? | the attack class is declared expected behaviour, a known limitation, or the operator's responsibility |
| G6 | is there a recent security patch to start from? | no recent security patches, so there is no lead — do not audit cold |
| G8 | does a uniformly negative result survive a positive control? | the same search cannot find a case already known to be present |
| G9 | is the layer I measured the layer that decides? | authorization grants it but a later admission layer denies it |
| G10 | is this a privilege crossing or just a validation bug? | an already-permitted route achieves the same effect |
| G11 | does the proof of concept run with one command? | the triager would have to resolve dependencies by hand |
| G12 | does *this* program pay for *this*? | the impact does not cross the bounty table's threshold, or falls in an exclusion |

## Three findings this killed, with the exact text that killed them

The most useful gate (G5) is also the cheapest: read what the project itself
documents before reading its code. Three technically correct findings died
here — each against a design the vendor had already declared:

- **Rails**, `actiontext/lib/action_text/content.rb:146-152` — *"Markdown
  renderers do not all parse Markdown the same way, so HTML rendered from the
  Markdown should not be displayed in browsers without additional
  sanitization"*
- **Kubernetes**, the Process ID Limits and Reservations page, stable since
  v1.20 — documents the exhaustion condition and assigns the mitigation
  (`PodPidsLimit`, `--system-reserved`) to the cluster operator
- **claude-code-action**, `docs/security.md:95,106,111` — states that events
  which do not name a pull request are outside the fork gate, and that *"text
  from an outside contributor could try to get Claude to edit a file and then
  run it"*

**A technically correct finding against a documented design is not a
vulnerability.** Reporting one costs credibility rather than earning it.

## The corrections matter more than the methods

Each method records where it came from and where it was wrong. Two examples
kept verbatim in the files:

**A documentation gap is necessary but not sufficient.** The gap can exist
because the code already closes the problem and the warning is therefore
unnecessary. After a `NOT FOUND` at G5, the next step is G10: look for the
guard in the code. Well-maintained infrastructure code puts guards in code and
does not document them.

**A delegated task that contradicts itself should be refused, not guessed at.**
One task template forbade auditing code while simultaneously asking for an
inventory of undocumented code behaviour. A delegate halted the task rather
than produce something plausible. The template was wrong; splitting it in two
fixed it.

## What this is not

- Not a checklist that finds bugs. It is a filter that stops you paying for
  the ones that cannot be reported.
- Not a success story. The counters include `fallo` (the method was applied and
  still missed) because a method with no recorded failures has not been used
  enough to trust.

MIT.
