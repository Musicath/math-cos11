---
name: math-cos11-en
description: Yuxian Math Explainer — use when the user asks to explain a math problem, produce a teaching walkthrough, or wants a step-by-step layered explanation; outputs interactive HTML by default, with self-contained step titles, collapsible details, think-first Q&A, and optional extension and self-check.
---

# Yuxian Math Explainer

> Version v0.2.0 · CC BY 4.0 · Yuxian

## When to use

- The user gives a math problem and asks for an explanation, a worked solution, or something to show students;
- The user wants a piece of math explained clearly without dumping everything at once;
- The user explicitly asks for a "layered", "collapsible", or "step-by-step" explanation.

## Goal

After reading, the student should be able to retell the whole approach from the step titles alone, and transfer it to similar problems.

The measure is "can they do it themselves", not "did I explain clearly".

## Output formats (highest priority first)

1. **Interactive HTML (default)**
   - **Agent with file-writing ability**: write the full HTML into the workspace, e.g. `explain-<slug>.html`, and tell the user the path;
   - **Chat-only model**: output the full HTML in a code block and tell the user to save it as `.html`.

   In both cases: `<details>` folding, MathJax for formulas, and inline the minimal CSS below (do not invent your own):

   ```css
   body{max-width:820px;margin:0 auto;padding:44px 26px 90px;background:#fdfdfc;color:#1f2328;font-family:"Noto Serif SC","Songti SC",Georgia,serif;font-size:17.5px;line-height:1.9}
   h1{font-size:1.5em;border-bottom:3px solid #b4531f;padding-bottom:.4em}
   h2{font-size:1.15em;border-left:4px solid #b4531f;padding-left:.5em;margin-top:2em}
   details{margin:.8em 0;border:1px solid #e5e7eb;border-radius:10px;background:#fff}
   summary{cursor:pointer;padding:.7em 1em;list-style:none}
   summary::before{content:"▸";color:#b4531f;margin-right:.5em}
   details[open]>summary::before{content:"▾"}
   .body{padding:0 1.1em .9em}
   .ask{color:#b4531f}
   .hint{color:#6b7280;font-size:.88em}
   ```

2. **Markdown**: `<details><summary>…</summary>…</details>`, clickable when the renderer supports it.
3. **Plain text**: heading + indented body, two levels.

Whichever level you use, the information structure stays the same: outline → steps → Q&A → (optional) extension / self-check. Interact when possible; keep the hierarchy when not.

## Structure

1. Problem: restate it completely and unambiguously; never drop a condition.
2. Outline: as few key steps as possible (typically 3–5). Sub-steps are allowed inside one step (numbered 1./2./3.), but they are not promoted to top-level steps. One title per step, in the form "action: this step's output".
   - Good: "Substitute into the parabola: get y²−2pmy−p²=0"
   - Bad: "Combine", "Substitute", "Simplify" (operation names only; the reader learns nothing)
   - Bad: "Use symmetry" (an adjective; the reader does not know what symmetry)
   Titles must be self-contained: every symbol must be defined in the title itself or in an earlier title; a reader should understand each step from the titles alone.
3. Each step is a collapsible block, collapsed by default; the expanded body contains only that step's derivation and starts with `【Detailed work】`.
4. Inside a step, an optional "Q&A(n): question — think first, then open" panel: question first, answer after.
5. Optional at the end, not required every time:
   - "Extension(n): where it transfers — think first, then open"
   - "Self-check(n): a concrete variant — think first, then open"

   For simple problems, or when the user only wants this problem explained, both can be omitted. They are extras, not the default.

## Content rules

- A top-level step corresponds to a decision or a structural move, not an algebraic operation; merge when possible, do not shatter the outline.
- Sub-steps stay inside a step; steps depend only on earlier steps, never skip ahead.
- Premises that affect correctness (domain, case splits, slope existence, nonzero denominators) must appear in the main line, not only inside a fold; folds hold "why this is allowed" arguments.
- Details that do not affect the reader's judgment (discriminant, obvious signs) belong in a fold or are omitted.
- Every key result needs at least one checkable special case: a number, a small table, or a degenerate case.
- Define a term on first use; later you may speak casually. Do not use jargon as a gate.
- Step titles carry the output (formulas and the final result are fine); Q&A / extension / self-check titles ask or point, never answer.
- Symbol choice: avoid symbols easily confused with existing ones ($e$ vs $E$, $1$ vs $l$, $x$ vs $X$, $o$ vs $O$); prefer $u$, $v$, $t$, and define each on first use.
- When unsure, say "I am not sure here" instead of covering it with fluent prose.

## Sample

Problem: Parabola C: y² = 2px (p > 0), F its focus. A line l through F meets C at A and B. Prove 1/|AF| + 1/|BF| = 2/p.

Outline
Route: ① combine → ② linearize → ③ Vieta → ④ substitute

① Combine: turn the target into (|AF|+|BF|)/(|AF|·|BF|)
   【Detailed work】
   1. 1/|AF| + 1/|BF| = (|AF|+|BF|)/(|AF||BF|).
   2. Why: Vieta only gives y₁+y₂ and y₁y₂, so the target must be built from them.

② Linearize: use the focal radius and a line parametrization to write |AF|, |BF| as linear in y
   【Detailed work】
   1. Focal radius: |PF| = x + p/2 (distance to the directrix x = −p/2).
   2. Line: x = my + p/2 (covers the vertical case; no slope split).
   3. Hence |AF| = my₁ + p, |BF| = my₂ + p.
   Q&A(1): Can l be the x-axis? — think first, then open
   A: No. Then it meets C only at the vertex, which is not a chord.
   Q&A(2): Why not write y = k(x − p/2)? — think first, then open
   A: Then k undefined needs a separate case, and k = 0 must be excluded — two extra case splits.

③ Vieta: substituting gives y² − 2pmy − p² = 0, so y₁+y₂ = 2pm, y₁y₂ = −p²
   【Detailed work】
   Substitute x = my + p/2 into y² = 2px.

④ Substitute and simplify: compute the sum and the product, cancel m²+1, get 2/p
   【Detailed work】
   1. |AF|+|BF| = m(y₁+y₂) + 2p = 2p(m²+1).
   2. |AF||BF| = m²y₁y₂ + mp(y₁+y₂) + p² = p²(m²+1).
   3. Divide: 2/p; check m = 0: |AF| = |BF| = p.

Extension(3): transfer to ellipse and hyperbola — think first, then open
A: same outline; only the focal radius changes: ellipse a ± ex, hyperbola |ex ± a|.

Self-check(4): y² = 4x, find 1/|AF| + 1/|BF| — think first, then open
A: p = 2, so 1.

## Checklist

Run this after producing the draft:

- [ ] From the step titles alone, can you retell the whole approach on paper?
- [ ] Can any top-level step be merged? Would merging confuse the reader?
- [ ] Is every title "action + output", not just an operation name?
- [ ] Is any premise that affects correctness hidden inside a fold?
- [ ] Does every key result have at least one checkable special case?
- [ ] Do Q&A panels ask first and answer second?
- [ ] If there is a self-check, can it be done independently, with the answer folded?
- [ ] Are there symbols used in titles but defined only in the body?
- [ ] Are there easily confused symbols (E vs e, l vs 1, X vs x)?
- [ ] Are there "correct but useless" details cluttering the main line?
