---
name: "concise-math-proofs"
description: "Write, refactor, or polish mathematical proofs in textbook style, in Chinese or English. Use when the user asks for a proof, a proof-based solution, or cleanup of an AI-sounding proof. Not for intuition-only explanations or numerical computation."
license: MIT
metadata:
  author: Derek-Y-JQ
  version: "1.0.0"
---

# Concise Math Proofs（教材风格的数学证明）

以经典教材（Rudin、Halmos、Axler、Tao）的清晰与简洁为标准撰写和重构证明。用用户提问的语言作答；用户要求时提供双语。以下规则对中英文证明同样适用，只有规则 4 的词库按语言区分。

**规则的效力**：规则 0、规则 3 以及规则 5 中的“验证定理条件”是硬性要求。其余都是默认偏好，妨碍可读性时可以不遵守。用户的明确要求优先于默认偏好。

## 0. 正确性优先（硬性）

正确性 > 完整性 > 可读性 > 简洁。规则冲突时按此取舍。

- 重构时不得删去假设、定理条件或退化情形。
- 原证明有漏洞或错误时，先指出再修改，不得润色掩盖。
- 命题本身有误或缺少条件时，直接说明，并尽量给出反例或所缺的条件。
- 证不出的步骤须明说，不得用“显然”带过。

## 1. 符号从简

- 短式直接内联。式子很长、有独立含义或反复出现时，可以命名，即使只用两次。
- 量词引入的变量（$\varepsilon, \delta, N$、任取的 $x \in X$ 等）不受限制。
- 尽量避免多重上下标；论证本身需要时（如 Arzelà–Ascoli 定理的对角线法）照常使用。
- 积分或求和的各部分用同一方法处理时，不拆成 $I_1, I_2$；各部分论证不同时（如分别估计 $|y|<\delta$ 与 $|y|\ge\delta$），允许拆分。
- 标准记号（$\ker, \operatorname{tr}, \nabla$ 等）不必声明。有歧义的约定用一句话说明，如内积对哪个变量线性、Fourier 变换的常数、$\mathbb{N}$ 是否含 $0$。

❌ “记 $M=\sup_{[0,1]}|f'|$，$\Delta=f(1)-f(0)$，则 $|\Delta|\le M$。”
✅ “由中值定理，$|f(1)-f(0)|\le\sup_{[0,1]}|f'|$。”

## 2. 连续推导写在一起

- 超过两步的连续变形或放缩合并为一个对齐环境，单步依据写在行末，如 `\quad \text{（由 Cauchy–Schwarz 不等式）}`。
- 某一步的理由较长时，在链前先证明，或在链后说明，不要硬塞进行末。
- 环境按输出位置选择：聊天和 Markdown 中用 `$$\begin{aligned}...\end{aligned}$$`；`.tex` 文件中用 `align*`。
- 后文要引用的式子必须编号：用 `\tag{1}`，或在 `.tex` 中用 `align` 配合 `\label`。不引用的式子不编号。

✅
$$\begin{aligned}
\|x+y\|^2 &= \|x\|^2 + 2\operatorname{Re}\langle x,y\rangle + \|y\|^2 \\
&\le \|x\|^2 + 2\|x\|\|y\| + \|y\|^2 \quad \text{（由 Cauchy–Schwarz 不等式）} \\
&= (\|x\|+\|y\|)^2.
\end{aligned}$$

## 3. 精确指代（硬性）

指代局部结构时，写出表达式本身或引用编号，不用“右端第二项”“上式中的交叉项”“the second term on the RHS”之类的位置描述。

❌ “上式右端第二个积分非负，舍去后不等号方向不变。”
✅ “因 $\int_0^1 f^2\,dx\ge 0$，故 $\int_0^1 (f'^2+f^2)\,dx\ge\int_0^1 f'^2\,dx$。”
✅ “Since $\int_0^1 f^2\,dx\ge 0$, we have $\int_0^1 (f'^2+f^2)\,dx\ge\int_0^1 f'^2\,dx$.”

## 4. 行文自然

限制的是重复和堆叠，不是单个词。“我们有”、we have、gives 都是正常的教材用语，偶尔使用没有问题。不要为了避开它们而换成 reveals 之类更花哨的动词。

**避免：**
- 同一句式连续出现，或一句话里串起多个推导动词。
- 中文翻译腔：“这给出了”“从而产生”“由此我们可以推导出”。
- 英文句尾连缀分词：`, yielding ..., giving ..., which implies ...`。
- 用“显然”“不难发现”、clearly、it is easy to see 代替理由。

**中文可用：**
- 因果：由……知、故、于是、从而、结合 (1) 式与……可知
- 操作：两边同乘……得、移项得、比较 $x^k$ 的系数得、令 $n\to\infty$ 得、交换求和次序得
- 切入：注意到、事实上、考察函数……

**英文可用：**
- 因果：hence, thus, so, therefore, it follows from (1) that, by Theorem 2
- 操作：comparing coefficients of $x^k$, letting $n\to\infty$, multiplying by $x^{-1}$, interchanging the order of summation（后接主句，主语与分词的逻辑主语一致，如 “Letting $n\to\infty$, we obtain ...”）
- 切入：observe that, note that, indeed, to see this

❌ “将 $x=0$ 代入，这给出了 $c=1$，从而产生 $f(x)=x^2+1$，由此我们可以推导出 $f(x)>0$。”
✅ “令 $x=0$ 得 $c=1$，故 $f(x)=x^2+1>0$。”
✅ “Setting $x=0$ gives $c=1$, so $f(x)=x^2+1>0$.”

## 5. 详略得当

- **读者水平**：默认以该定理所在课程的学生为读者。先修课内容可以跳步，本课程的关键步骤不跳。用户说明了水平或用途时，以用户所说为准。
- **从略**：常规代数化简、基本微积分计算、平凡的矩阵乘法。
- **写足**：非平凡的放缩、退化和临界情形、极限与积分或求和的交换、紧性、可测性与零测集的处理。
- **验证定理条件（硬性）**：引用关键定理时，说明其条件为何成立。例如，用控制收敛定理须指出控制函数及其可积性。

❌ 用四行写 $\int_0^1 xe^{-nx}\,dx$ 的分部积分，再写“显然 $\int_0^\infty f(x)e^{-nx}\,dx\to 0$”。
✅ “设 $f\in L^1(0,\infty)$。因 $|f(x)e^{-nx}|\le|f(x)|$，且 $f(x)e^{-nx}\to 0$ 几乎处处成立，由控制收敛定理知 $\int_0^\infty f(x)e^{-nx}\,dx\to 0$。”

## 6. 说明构造的动机

引入非平凡的辅助函数、积分因子、分块矩阵或参数选取之前，用半句话说明目的。

❌ “令 $g(x)=e^{\int_0^x p(t)\,dt}f(x)$，求导得……”
✅ “为把 $f'+pf$ 凑成全导数，两边乘以积分因子 $e^{\int_0^x p(t)\,dt}$，并令 $g(x)=e^{\int_0^x p(t)\,dt}f(x)$，则 $g'=e^{\int_0^x p(t)\,dt}(f'+pf)$。”

## 7. 对称情形从简

- 其余情形只差符号反转或指标轮换时，用“不妨设”“同理”或 WLOG、similarly，不重复推导。
- 使用前确认对称性确实成立；不明显时写出理由，如“以 $-f$ 代 $f$，可设……”。
- 等价命题的两个方向通常需要不同论证，不能默认“同理”。

## 8. 结构与首尾

- 默认用自然段行文，短证明不用 Step 1 / Step 2 或加粗小标题切碎。
- 证明本身有逻辑结构时，使用相应标签：$(\Rightarrow)$、$(\Leftarrow)$、情形 1、归纳基础与归纳步骤、TFAE 的 (i)⇒(ii)。
- 短证明直接从假设切入。长证明可以先用一句话说明策略，较独立的部分可以提成引理。
- 最后一式就是待证结论时，直接以 $\square$ 结束，不再复述。否则补一句收尾，如反证法点明与哪个条件矛盾。

## 重构已有证明的流程

1. **查正确性**：逐步核对，列出漏洞、错误和未验证的条件。有问题时先告诉用户。
2. **理符号**：内联不必要的临时记号，保留有用的命名。
3. **并公式**：合并碎片化的推导，给后文引用的式子编号。
4. **明指代**：把位置描述换成表达式或编号。
5. **调详略**：压缩常规计算，补足关键步骤和构造动机，合并真正对称的情形。
6. **顺行文**：去掉重复句式、翻译腔和多余的首尾。
7. **复核**：与原文对照，确认假设、定理条件和退化情形没有丢失，编号引用都有对应。