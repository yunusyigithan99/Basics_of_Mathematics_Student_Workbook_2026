# Exercise 7: Choosing a Method Deliberately

## 1. Original Problem
Do not solve all of the following systems completely. For each situation, choose the method that best uses its structure and justify your choice:

1. One system with a triangular coefficient matrix:
   $$\begin{cases} 2x - y = 3 \\ 4y = 8 \end{cases}$$
2. Three systems $Ax = b_i$ ($i = 1, 2, 3$) with the same invertible matrix $A$, when $A^{-1}$ is already known.
3. One $3\times3$ system for which the inverse matrix is not given and the goal is only to find one solution vector.

For case 1, carry out the chosen method completely. For cases 2 and 3, describe the plan and indicate which part of the computation would be reusable or unnecessary. Do not judge a method by its name alone — refer to the number of right-hand sides and the structure of the matrix.

---

## 2. What We Are Trying to Find
We need to:
- Select the mathematically optimal solution method for three distinct computational scenarios based on matrix structure and problem parameters.
- Justify each selection in terms of computational efficiency (avoiding wasted operations).
- Completely execute the chosen method for Case 1.
- Detail the solution plan for Case 2, explaining how precomputed data ($A^{-1}$) is reused across multiple right-hand sides.
- Detail the solution plan for Case 3, explaining why computing a full inverse matrix is wasteful when only a single solution vector is desired.

---

## 3. Key Concepts and Theorems
1. **Structural Efficiency in Linear Systems:**
   - **Back-substitution on an upper triangular system:** Forward elimination is already complete; unknowns are recovered directly from the bottom equation upward.
   - **Matrix-vector product $A^{-1}b$:** Once $A^{-1}$ is known, each $n \times n$ matrix-vector multiplication requires $n^2$ multiplications and $n(n - 1)$ additions, with no row reductions needed.
   - **Gaussian elimination on $[A \mid b]$:** Solves for a single unknown vector $x$ directly via row reduction and back-substitution without computing the $n^2$ entries of $A^{-1}$.
2. **Structural Decision Criteria:**
   - If the matrix is already triangular $\implies$ **Direct Back-Substitution**.
   - If solving for multiple right-hand sides with $A^{-1}$ already known $\implies$ **Matrix Multiplication ($x_i = A^{-1}b_i$)**.
   - If solving for a single right-hand side with no precomputed inverse $\implies$ **Gaussian Elimination**.

---

## 4. Detailed Step-by-Step Solution

### Case 1: Triangular Coefficient Matrix
$$\begin{cases} 2x - y = 3 \\ 4y = 8 \end{cases}$$

- **Chosen Method:** **Direct Back-Substitution**.
- **Justification:**
  The coefficient matrix is $A = \begin{pmatrix} 2 & -1 \\ 0 & 4 \end{pmatrix}$, which is already upper triangular (echelon form).
  Forward elimination has already been done for us! Applying Gaussian elimination from scratch would perform redundant checks, while computing an inverse would require calculating four entries unnecessarily. We can solve from the bottom up immediately.
- **Complete Execution:**
  1. Solve Equation 2 directly for $y$:
     $$4y = 8 \implies y = \frac{8}{4} = 2$$
  2. Substitute $y = 2$ upward into Equation 1:
     $$2x - 2 = 3 \implies 2x = 5 \implies x = \frac{5}{2} = 2.5$$
- **Solution:** $(x, y) = \left(\frac{5}{2}, 2\right)$.

---

### Case 2: Three Systems $Ax = b_i$ with the Same Matrix $A$, and $A^{-1}$ Already Known
- **Chosen Method:** **Matrix-Vector Multiplication ($x_i = A^{-1}b_i$)**.
- **Justification:**
  Because the inverse matrix $A^{-1}$ is **already provided**, the inversion work does not need to be performed.
  - **What is reusable:** The matrix $A^{-1}$ is reusable for all three systems.
  - **Cost per system:** Multiplying $A^{-1}$ by each right-hand side $b_i$ requires only a single matrix-vector product ($n^2$ multiplications and $n(n - 1)$ additions).
  - **Why not Gaussian elimination:** Running Gaussian elimination independently on three separate systems (without batching them) would repeat the forward elimination work on $A$ three times, ignoring the already available $A^{-1}$.
- **Plan:**
  Compute $x_1 = A^{-1}b_1$, $x_2 = A^{-1}b_2$, and $x_3 = A^{-1}b_3$ independently through direct matrix-vector multiplication.

---

### Case 3: One $3 \times 3$ System with No Inverse Given, Finding One Solution
- **Chosen Method:** **Gaussian Elimination on the Augmented Matrix $[A \mid b]$**.
- **Justification:**
  We only need to find a single vector $x$ for a single right-hand side $b$.
  - **What would be unnecessary (wasteful):** Computing the full matrix inverse $A^{-1}$. Inverting a $3 \times 3$ matrix requires solving $A X = I$ for all 3 columns of the identity, computing 9 separate entries (and then still multiplying $A^{-1}b$). We do not need the matrix $A^{-1}$; we only need the single $3$-component vector $x$.
  - **Structural comparison:** Gaussian elimination directly on the $3 \times 4$ augmented matrix $[A \mid b]$ reduces only 1 right-hand side column alongside $A$ and finishes with one back-substitution, avoiding the extra reduction of 3 identity columns and the subsequent matrix-vector product.
- **Plan:**
  Set up the $3 \times 4$ augmented matrix $[A \mid b]$, perform row operations to reach upper triangular form, and find the solution vector $x$ via back-substitution.

---

## 5. Why Each Step Is Valid
- **Structure-Driven Method Selection:** Exploiting triangular structure (Case 1) or precomputed data $A^{-1}$ (Case 2) avoids redundant elimination steps, while direct elimination (Case 3) avoids solving for unused matrix entries.
- **Information Parity:** In Case 3, solving for $n$ numbers (vector $x$) requires less information than solving for $n^2$ numbers (matrix $A^{-1}$). Computing unused parameters is structurally unnecessary.

---

## 6. Final Answer in Words
For Case 1, direct back-substitution is optimal because the matrix is already triangular; solving gives $y = 2$ and $x = 5/2$. For Case 2, matrix-vector multiplication $x_i = A^{-1}b_i$ is optimal because $A^{-1}$ is already known and can be reused three times, avoiding repeated row reductions. For Case 3, Gaussian elimination on $[A \mid b]$ is optimal because it directly finds the single solution vector $x$ without the unnecessary work of computing all 9 entries of an unused inverse matrix $A^{-1}$.

---

## 7. Quick Verification
- **Verification of Case 1:**
  - Eq 1: $2(5/2) - 2 = 5 - 2 = 3 \checkmark$
  - Eq 2: $4(2) = 8 \checkmark$
- **Verification of reusable vs. unnecessary work:**
  - Case 2 reuses $A^{-1}$ across $b_1, b_2, b_3$, requiring only 3 matrix-vector products ($3n^2$ multiplications and $3n(n - 1)$ additions). $\checkmark$
  - Case 3 avoids reducing $[A \mid I_3]$ (a $3 \times 6$ system) when only $[A \mid b]$ (a $3 \times 4$ system) is needed. $\checkmark$

---

## 8. Common Mistakes to Avoid
- **Using a Single Preferred Method Everywhere:** Applying Gaussian elimination to an already-triangular matrix, or computing $A^{-1}$ when only one vector is needed.
- **Ignoring the Number of Right-Hand Sides:** Failing to distinguish between solving 1 system versus solving multiple systems with the same coefficient matrix.
- **Inverting $A$ in Case 3:** Spending time computing a full inverse matrix for a single calculation.

---

## 9. Classroom Presentation (3-Sentence Summary)
"For the first system, the matrix is already upper triangular, so direct back-substitution immediately yields $y = 2$ and $x = 5/2$ without any forward elimination. For the second scenario, since $A^{-1}$ is already known, computing $x_i = A^{-1}b_i$ reuses the inverse across all three right-hand sides via simple matrix-vector multiplications. For the third scenario, Gaussian elimination is superior because it directly finds the single solution vector without wasting work on computing an unneeded $3 \times 3$ inverse matrix."

