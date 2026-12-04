# Thermodynamics Site — Completion Audit & Build Plan

**Project:** Class XI Chemistry — Thermodynamics (NCERT)  
**Live site:** https://thermodynamics-site.netlify.app/  
**Repository:** https://github.com/chemwithsam/thermodynamics  
**Audit date:** 4 December 2026

## Audit scope and limitation

The repository's current `index.html` was inspected section-by-section, including its CSS, content, calculator, quiz and game JavaScript. The live Netlify URL could not be loaded by the inspection browser, so live interaction, deployed asset status and Netlify deploy settings remain unverified. Treat this as a source-code and feature audit, not a claim that every deployed browser behavior was tested.

## What already exists

- Single-page responsive layout with sticky topic navigation.
- Basic thermodynamic terms and system classification.
- First law, sign convention and two PV-work equations.
- Enthalpy, heat capacity, enthalpy types and reaction enthalpy equations.
- Hess's law, entropy, spontaneity and Gibbs energy summary.
- Gibbs energy calculator.
- Theme toggle with system dark-mode awareness.
- Memory match, true/false blitz and spontaneity sorter.
- Seven-question multiple-choice practice quiz.

These features should be retained and improved rather than replaced wholesale.

## High-priority corrections

### P0 — Fix calculator correctness and validation

- Label the calculated value **standard Gibbs energy change, ΔG°** when using standard enthalpy/entropy data. Do not call the result simply “spontaneous” without explaining that spontaneity under actual conditions depends on **ΔG = ΔG° + RT ln Q**.
- Add an optional reaction quotient **Q** input and calculate actual ΔG when Q is supplied. Explain that Q is dimensionless and uses activities (ideal classroom approximation may use concentrations/partial pressures).
- Validate all fields: reject blank/non-finite values, temperature **T ≤ 0 K**, and invalid Q (Q must be positive). Show clear inline error messages.
- Avoid overflow/underflow when calculating K. Calculate `ln K = -ΔG°/(RT)` first; display ln K or a scientific-notation/limit message if exponentiation is outside the safe range.
- Keep units explicit: ΔH in kJ mol⁻¹, ΔS in J K⁻¹ mol⁻¹, T in K, ΔG in kJ mol⁻¹.
- Correctly handle ΔS = 0, ΔH = 0 and the boundary ΔG = 0. Show equilibrium temperature only when it is physically meaningful and positive.
- Do not infer DOM elements from global variable names such as `dh`, `ds`, `t`, `res`, `score`, `mmo`, `tf` or `tfo`. Use explicit `document.getElementById(...)` references.
- Use text output or safely constructed DOM nodes rather than building output with `innerHTML`.

### P0 — Check scientific accuracy and explain assumptions

- Clarify that `Cₚ − Cᵥ = R` applies to **one mole of an ideal gas**; for n moles, `Cₚ − Cᵥ = nR` if using total heat capacities.
- Explain that `ΔH = ΔU + Δn(g)RT` assumes ideal-gas behavior for the gaseous species at the stated temperature.
- Distinguish standard Gibbs energy `ΔG°` from actual `ΔG`; at equilibrium `ΔG = 0`, while `ΔG° = -RT ln K` generally is not zero.
- State that the lattice enthalpy sign depends on the convention. The current table uses formation of gaseous ions from an ionic solid (separation), which is positive; contrast it with lattice formation if needed.
- Explain entropy as a state function and use “dispersal of energy / number of accessible microstates” alongside the simplified “disorder” description.
- Verify every definition, equation, sign convention and example against the NCERT edition currently used. Add a brief “NCERT edition / syllabus checked” note.

## Content that is missing or needs substantial expansion

Organize content into a complete, navigable Class XI learning sequence rather than only short notes:

1. **Learning goals and prerequisites** — what students should know and be able to do.
2. **System, surroundings and boundary** — open/closed/isolated systems; homogeneous/heterogeneous systems; state variables; intensive/extensive properties; state vs path functions.
3. **Thermodynamic processes** — isothermal, adiabatic, isobaric, isochoric, cyclic and reversible/irreversible processes with simple PV diagrams and comparisons.
4. **First law and work** — sign convention, `ΔU=q+w`, expansion/compression, constant external pressure, reversible isothermal ideal-gas work, free expansion and worked numerical examples.
5. **Heat and calorimetry** — heat capacity, specific heat, molar heat capacity, bomb calorimeter, constant-pressure calorimetry and worked problems.
6. **Enthalpy** — `H=U+PV`, `ΔH` vs `ΔU`, `ΔH=ΔU+Δn(g)RT`, exothermic/endothermic profiles.
7. **Standard enthalpy changes** — formation, combustion, atomisation, bond dissociation, phase transitions, solution, dilution and lattice enthalpy, with careful definitions and examples.
8. **Hess's law** — step-by-step reaction manipulation and at least two worked calculations.
9. **Bond enthalpy calculations** — reactant bonds minus product bonds; emphasize average bond enthalpies and gas-phase approximation.
10. **Entropy and the second/third laws** — system/surroundings/total entropy, reversible definition, qualitative predictions and worked problems.
11. **Gibbs energy and spontaneity** — all four ΔH/ΔS sign combinations, temperature dependence, actual vs standard ΔG, equilibrium and `ΔG°=-RT ln K`.
12. **Worked examples** — fully explained numerical solutions with units, substitutions, sign checks and final interpretation.
13. **Common misconceptions** — e.g. exothermic does not always mean spontaneous; spontaneous does not mean fast; heat and temperature are different.
14. **Glossary and formula sheet** — searchable definitions and printable/downloadable one-page summary.

## Learning features to add

- Topic-by-topic progress tracking with a “continue learning” link.
- Short lesson checks after each major topic, with hints and explanations—not only correct/incorrect.
- A larger question bank covering conceptual MCQs, assertion-reason, case-based questions, short answers and numerical problems at appropriate CBSE difficulty.
- Randomized quiz versions, question navigation, unanswered-question warnings, score breakdown by topic and review mode.
- Worked-solution mode for numericals and a “try first” mode that hides the solution until requested.
- Flashcards for terms, equations, conditions and sign conventions.
- Formula reference with symbol definitions, units and conditions of use.
- A search box to find terms, equations and lesson sections.
- Optional challenge / exam practice section with a timer that can be disabled; no pressure-based streak or leaderboard required.
- Optional printable notes and formula sheet (print CSS / PDF export).

## Interaction bugs and robustness

- **True/false blitz:** rapid repeated clicks can advance multiple questions before the delayed `setTimeout` updates the display. Lock answers until the next statement is shown, disable answer buttons during the transition, and clear pending timers when restarting.
- **Memory match:** add a completion state, restart/reset behavior, accessible card names and a reduced-motion-friendly flip. Confirm keyboard operation and that restart resets every state.
- **Spontaneity sorter:** reset the streak on restart and provide brief explanation after each answer. Ensure a question is always initialized before a response can be accepted.
- **Quiz:** avoid revealing all answers unintentionally before the student chooses review mode; explain why each option is correct/incorrect; handle unanswered questions explicitly.
- **Theme:** optionally remember the user's choice with `localStorage` and provide a clear “System / Light / Dark” choice.
- Add graceful error handling so one failed feature does not break the whole page.

## Accessibility, design and mobile

- Add visible keyboard focus styles, semantic headings, landmarks, and descriptive accessible names.
- Use `aria-live="polite"` for calculator, quiz and game feedback; mark decorative icons appropriately.
- Ensure buttons can be operated by keyboard and have comfortable touch targets.
- Check color contrast in both themes; do not rely on color alone for correct/incorrect.
- Add `prefers-reduced-motion` support.
- Test at 320px, 375px, tablet and desktop widths; avoid clipped formulas and navigation.
- Improve readability with consistent spacing, equation formatting and responsive tables.
- Add a “Back to top” link and clear section progress/navigation.

## Technical and deployment checklist

- Keep the current lightweight static approach unless a framework is genuinely needed; this helps avoid unnecessary build complexity and hosting usage.
- Split the single large file into `index.html`, `styles.css` and `app.js` when convenient; if keeping one file, organize scripts and functions clearly.
- Add a concise README with local preview instructions, repository structure and Netlify deploy instructions.
- Add page metadata: description, theme color, favicon, Open Graph title/description/image, canonical URL if appropriate.
- Add a `404.html` and a `robots.txt` only if needed; ensure `index.html` is at the published root.
- Confirm Netlify's publish directory is the repository root for this plain HTML site, and verify the latest production deploy—not a deploy-preview URL.
- Add a basic automated check (HTML validation and JavaScript syntax check) before publishing.
- Test the live URL on desktop and mobile after each deployment, including every navigation link, calculator edge case, game restart and quiz review.

## Recommended order of work

### Phase 1 — Reliability and scientific correctness
- [ ] Fix calculator validation, units, ΔG°/ΔG distinction and numerical edge cases.
- [ ] Fix true/false timing race and quiz feedback.
- [ ] Audit equations and definitions against NCERT.
- [ ] Add keyboard focus, ARIA feedback and mobile overflow fixes.

### Phase 2 — Complete chapter teaching content
- [ ] Fill the missing lessons listed above.
- [ ] Add PV diagrams, energy profiles and clear visual explanations.
- [ ] Add worked numerical examples and common-mistake notes.
- [ ] Add glossary and printable formula sheet.

### Phase 3 — Student practice
- [ ] Expand and categorize question bank.
- [ ] Add topic checks, hints, explanations and review.
- [ ] Add flashcards, progress and search.

### Phase 4 — Release and verification
- [ ] Validate HTML/CSS/JS.
- [ ] Check all interactive controls on desktop and mobile.
- [ ] Confirm Netlify production deploy and root `index.html`.
- [ ] Update README and record the final verified release date.

## Definition of done

The site is complete when the full NCERT chapter sequence is covered accurately; every formula states its units and conditions; calculator outputs distinguish standard and actual Gibbs energy; every game/quiz works with mouse, keyboard and touch without timing glitches; students receive meaningful feedback; the page is accessible and responsive; and the production Netlify URL has been tested after deployment.
