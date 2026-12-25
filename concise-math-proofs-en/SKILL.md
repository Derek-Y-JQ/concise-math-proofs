---
name: concise-math-proofs-en
description: Write, refactor, or polish mathematical proofs in English in textbook style. Use when the user asks for a proof, a proof-based solution, or cleanup of an AI-sounding proof. Not for intuition-only explanations or numerical computation.
license: MIT
metadata:
  author: Derek-Y-JQ
  version: "1.1.0"
---

# Concise Math Proofs (Textbook Style)

Write and refactor proofs with the clarity and economy of classic textbooks (Rudin, Halmos, Axler, Tao).

**Force of the rules.** Rule 0, Rule 3, and "verify the hypotheses" and "sufficient grounds" in Rule 5 are hard requirements. Everything else is a default preference and may be set aside when it hurts readability. The user's explicit requests override default preferences.

## 0. Correctness first (hard)

Correctness > completeness > readability > brevity. Resolve conflicts between rules in this order.

- When refactoring, never drop assumptions, theorem hypotheses, or degenerate cases.
- If the original proof has a gap or an error, point it out before revising. Never polish over it.
- If the statement itself is false or lacks a hypothesis, say so, and where possible give a counterexample or the missing hypothesis.
- If a step cannot be proved, say so. Never cover it with "clearly".
- Check a newly written proof before presenting it: confirm sentence by sentence that the stated grounds suffice, that theorem hypotheses are verified, and that every cited number has a target.

## 1. Economical notation

- Write short expressions inline. An expression that is long, has independent meaning, or keeps recurring may be named, even if it is used only twice.
- Variables introduced by quantifiers ($\varepsilon, \delta, N$, an arbitrary $x \in X$, and so on) are not restricted.
- Avoid stacked indices where possible, but use them when the argument needs them, as in the diagonal argument for the Arzelà–Ascoli theorem.
- Do not split an integral or sum into $I_1, I_2$ when one method handles every part. Do split it when the parts need different arguments, such as separate estimates for $|y|<\delta$ and $|y|\ge\delta$.
- Standard notation ($\ker, \operatorname{tr}, \nabla$, and so on) needs no declaration. State ambiguous conventions in one sentence: which variable the inner product is linear in, the constant in the Fourier transform, whether $\mathbb{N}$ contains $0$.

❌ "Let $M=\sup_{[0,1]}|f'|$ and $\Delta=f(1)-f(0)$. Then $|\Delta|\le M$."

✅ "By the mean value theorem, $|f(1)-f(0)|\le\sup_{[0,1]}|f'|$."

## 2. Keep continuous derivations together

- Put a chain of more than two manipulations or estimates in a single aligned environment, with each brief justification at the end of its line, e.g. `\quad \text{(by Cauchy–Schwarz)}`.
- When a step needs a longer justification, prove it before the chain or explain it afterwards. Do not squeeze it into the end of a line.
- Choose the environment by destination: `$$\begin{aligned}...\end{aligned}$$` in chat and Markdown, `align*` in `.tex` files.
- Number every formula that is cited later: use `\tag{1}`, or `align` with `\label` in `.tex` files. Leave the others unnumbered.

✅

$$\begin{aligned}
\|x+y\|^2 &= \|x\|^2 + 2\operatorname{Re}\langle x,y\rangle + \|y\|^2 \\
&\le \|x\|^2 + 2\|x\|\|y\| + \|y\|^2 \quad \text{(by Cauchy–Schwarz)} \\
&= (\|x\|+\|y\|)^2.
\end{aligned}$$

## 3. Precise reference (hard)

To refer to part of a formula, write the expression itself or cite its number. Do not describe its position, as in "the second term on the right-hand side" or "the cross term above".

❌ "The second integral on the right is non-negative, so dropping it preserves the inequality."

✅ "Since $\int_0^1 f^2\,dx\ge 0$, we have $\int_0^1 (f'^2+f^2)\,dx\ge\int_0^1 f'^2\,dx$."

## 4. Natural prose

The target is repetition and pile-up, not individual words. "We have" and "gives" are normal textbook usage and are fine in moderation. Do not replace them with showier verbs such as "reveals".

**Avoid:**

- The same sentence pattern several times in a row, or several derivation verbs strung through one sentence.
- Trailing participles and clauses: ", yielding ...", ", giving ...", ", which implies ...".
- "Clearly" or "it is easy to see" in place of a reason.

**Useful phrasing:**

- Consequence: hence, thus, so, therefore, it follows from (1) that, by Theorem 2
- Operations: comparing coefficients of $x^k$, letting $n\to\infty$, multiplying by $x^{-1}$, interchanging the order of summation. Follow these with a main clause whose subject performs the action: "Letting $n\to\infty$, we obtain ..."
- Openings: observe that, note that, indeed, to see this

❌ "Setting $x=0$ in the equation above gives $c=1$, yielding $f(x)=x^2+1$, from which we can derive that $f(x)>0$."

✅ "Setting $x=0$ gives $c=1$, so $f(x)=x^2+1>0$."

## 5. The right level of detail

- **Reader.** By default, write for a student in the course where the theorem belongs. Prerequisite material may be skipped; the key steps of the course itself may not. If the user states a level or purpose, follow that.
- **Compress:** routine algebra, basic calculus, trivial matrix multiplication.
- **Spell out:** non-trivial estimates, degenerate and borderline cases, interchange of limits with integrals or sums, compactness, measurability, and null sets.
- **Verify the hypotheses (hard).** When citing a key theorem, say why its hypotheses hold. For dominated convergence, for example, name the dominating function and say why it is integrable.
- **Sufficient grounds (hard).** In "since ..., we have ...", the stated conditions must be enough to imply the conclusion. If it also depends on an earlier identity or structural property, cite that too.

❌ Four lines on integrating $\int_0^1 xe^{-nx}\,dx$ by parts, followed by "clearly $\int_0^\infty f(x)e^{-nx}\,dx\to 0$".

✅ "Let $f\in L^1(0,\infty)$. Since $|f(x)e^{-nx}|\le|f(x)|$ and $f(x)e^{-nx}\to 0$ almost everywhere, the dominated convergence theorem gives $\int_0^\infty f(x)e^{-nx}\,dx\to 0$."

❌ "Since $Z$ is continuous, adapted, and locally bounded, it is a local martingale." (Counterexample: $Z_t=t$.)

✅ "Let $X$ be a continuous local martingale. Since $iZ$ is predictable and locally bounded, the identity $Z_t=1+\int_0^t iZ_r\,dX_r$ shows that $Z$ is a local martingale."

## 6. Motivate constructions

Before introducing a non-trivial auxiliary function, integrating factor, block matrix, or choice of parameters, state its purpose in a brief clause.

❌ "Let $g(x)=e^{\int_0^x p(t)\,dt}f(x)$. Differentiating, ..."

✅ "To turn $f'+pf$ into an exact derivative, multiply by the integrating factor $e^{\int_0^x p(t)\,dt}$ and set $g(x)=e^{\int_0^x p(t)\,dt}f(x)$, so that $g'=e^{\int_0^x p(t)\,dt}(f'+pf)$."

## 7. Economy in symmetric cases

- When the remaining cases differ only by a change of sign or a permutation of indices, use "without loss of generality" or "similarly" instead of repeating the derivation.
- First confirm that the symmetry really holds. If it is not obvious, give the reason, e.g. "replacing $f$ by $-f$, we may assume ...".
- The two directions of an equivalence usually need different arguments. Do not assume that the second follows "similarly".

## 8. Structure, openings, and endings

- Write in paragraphs by default. Do not chop a short proof into Step 1 / Step 2 or bold headings.
- When the proof has a logical structure, label it accordingly: $(\Rightarrow)$, $(\Leftarrow)$, Case 1, base case and inductive step, (i)⇒(ii) for a list of equivalent statements.
- Start a short proof directly from the hypotheses. A long proof may open with one sentence of strategy, and fairly independent parts may become lemmas.
- If the last formula is the desired conclusion, end with $\square$ and do not restate it. Otherwise add a closing sentence; in a proof by contradiction, for instance, say which hypothesis is contradicted.

## Workflow for refactoring an existing proof

1. **Check correctness.** Go through the proof step by step and list gaps, errors, and unverified hypotheses. Report any problems to the user first.
2. **Tidy notation.** Inline unnecessary temporary symbols and keep useful names.
3. **Merge formulas.** Join fragmented derivations and number the formulas cited later.
4. **Fix references.** Replace positional descriptions with expressions or numbers.
5. **Adjust detail.** Compress routine calculations, fill in key steps and motivation, and merge cases that are truly symmetric.
6. **Smooth the prose.** Remove repeated patterns, stock phrases, and superfluous openings and endings.
7. **Compare with the original.** Confirm that no assumption, theorem hypothesis, or degenerate case has been lost and that every cited number has a target.
