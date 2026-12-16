# Erdős Problem #507 (variant lower_power): the Heilbronn lower bound α(n) ≫ n^(-2+η)

Lean-checked proof of the formal-conjectures statement `Erdos507.erdos_507.variants.lower_power`, with no hypothesis, 12 Dec 2026. The result is OpenAI's: [OAI26, Theorem 1.1], *A power improvement in the Heilbronn triangle lower bound*, with its Lean construction in openai/math (commit `0a7d702`, `lean/OAI/Geometry/HeilbronnTriangle`). The Lean here moves that construction from the unit square to the unit disk and from prime-indexed sizes to all n.

**Statement.** α(n) is the supremum, over sets S of n points in the closed unit disk that are not collinear, of the minimum area of a triangle with vertices in S.
- `erdos_507.variants.lower_power`: there is η > 0 with α ≫ (n ↦ n^(-2+η)).

**Not claimed.** The files also state and prove `erdos_507.lower`: (n ↦ log n / n²) = o(answer) and answer ≪ α, with the answer slot `erdos_507.lower.answer` filled with n ↦ n^(-2+η). An [earlier Lean proof](https://github.com/pw/erdosproblemaday-verification/blob/fc14c82ce5ab736fefe3cb6c79bebc54cde77e1c/507/openai-heilbronn-power-lower-bound-refereed/bridge/Bridge507.lean) of that statement is public (pw/erdosproblemaday-verification, 25 October 2026), from the same OpenAI result; with its explicit exponent it implies `lower_power`, which that file does not state. `comparator.json` compares `lower_power` only.

Here η = 2/E, E = 15(3029k + 1) + 1, k = `OAI.Problem355.heilbronnK`; η is explicit and very small. `Challenge.lean` copies the statements and the definitions `minTriangleArea`, `α`, `lowerBest` verbatim from formal-conjectures (commit `80b5e12`, `ErdosProblems/507.lean`), without attributes. It also copies `ℝ²`, two instances and `EuclideanGeometry.triangle_area` from `FormalConjecturesForMathlib/Geometry/2d.lean`, and the notation `≫`, `≪` from `FormalConjecturesForMathlib/Analysis/Asymptotics/Basic.lean`. `Defs507.lean` repeats those definitions with the same text for the Solution side.

**Proof** (`Solution.lean`, `Final507.lean`).
1. `Erdos507.primeConfigurations`: for every large prime r there are r^E points in the unit square with every triangle of area at least C r² / r^(2E). This is OpenAI's construction: `OAI.Problem355.Parameters.exists_primeParameterData`, `OAI.Problem355.ParameterSampling.configuration_of_law`, `OAI.Problem355.ActualPointLaw` (`pointLaw`, `pairProbability_le`, `tripleProbability_le_of_count`, `weightedFiberBound_of_matrix_count`) and `OAI.Problem355.UniformFixedFiberCount.matrix_fiber_le`, as in the proof of `OAI.Problem355.heilbronn_power_lower_bound`.
2. `Erdos507.square_to_disk`: the translate of the unit square by (−1/2, −1/2) lies in the unit disk and keeps triangle areas.
3. `Erdos507.interpolate`: for each n take a prime r with n^(1/E) ≤ r ≤ 4 n^(1/E) (Bertrand) and keep n of the r^E points. This gives α ≫ n^(-2+2/E) for all n.
4. `Erdos507.heilbronn_lower`: log n / n² = o(n^(-2+η)) for every η > 0. Only `erdos_507.lower` uses this step.

**Axioms.** `Erdos507.erdos_507.variants.lower_power` depends on propext, Classical.choice and Quot.sound.

**OpenAI files.** `HeilbronnBase0.lean` to `HeilbronnBase6.lean` hold 192 modules of `lean/OAI/Geometry/HeilbronnTriangle` in import order, with the imports removed and a module header added. 188 are unchanged. Four carry proof-only changes for this Mathlib:
- `PlaneCovolume`: one `simpa … using` becomes `using!`.
- `DiagonalKernel`: one `exact Or.inl rfl` is removed.
- `NormEncoding`: one `rw […, neg_zero]` becomes `rw […]` and `exact neg_zero`.
- `TypedFixedFiberCount`: `set_option backward.isDefEq.respectTransparency true` is added at the end.

Each file also sets `autoImplicit false` and `backward.isDefEq.respectTransparency false`; the option is true from the end of `TypedFixedFiberCount` (Base4) on. Base4 to Base6 raise `maxHeartbeats` to 1250000 and `synthInstance.maxHeartbeats` to 120000.

**Credit.** The lower bound α(n) ≫ n^(-2+η) and its Lean construction are OpenAI's. Komlós, Pintz and Szemerédi (1982) proved α(n) ≫ log n / n². The Lean here connects OpenAI's construction to the formal-conjectures statement. Palomar entry PALOMAR-2026-12-04-000088 (ChironTheCentaur/formal-conjectures-proofs, 4 Dec 2026) proves two other #507 variants, `erdos_507.variants.upper_trivial` and `erdos_507.variants.lower_erdos`.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`.

**License.** Apache-2.0. `HeilbronnBase0.lean` to `HeilbronnBase6.lean` are from openai/math, Apache-2.0. The statements and definitions in `Challenge.lean` and `Defs507.lean` are from formal-conjectures, Apache-2.0.

AI systems (Codex, OpenAI; Claude, Anthropic) wrote the Lean argument in a research process run by CRX. No human mathematician has yet checked the proofs. Max Guillabert (CRX), 12 December 2026.
