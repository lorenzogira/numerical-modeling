# CN-GS — Atividade: método de Gauss-Seidel

**Aluno:** Lorenzo Faria Girardi — RA 188.195
**Disciplina:** Cálculo Numérico — UNIFESP SJC · Profª. Raquel J. Lobosco

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-GS/calculo_numerico_gauss_seidel.ipynb)

$$\begin{bmatrix}10&-1&2\\-1&11&-1\\2&-1&10\end{bmatrix}\begin{bmatrix}x\\y\\z\end{bmatrix}=\begin{bmatrix}6\\22\\-10\end{bmatrix},\qquad \mathbf x^*=(1,\,2,\,-1)$$

* **Q1–Q2:** forma matricial e critério das linhas ($\max_i\alpha_i=0{,}3<1$ → convergência garantida para qualquer $\mathbf x^{(0)}$).
* **Q3–Q4:** equações iterativas e três iterações à mão (em LaTeX, conferidas com frações exatas).
* **Q5:** implementação genérica; com $\varepsilon=10^{-5}$ convergiu em **6 iterações**:
  $x\approx1{,}00000003$, $y\approx1{,}99999998$, $z\approx-1{,}00000001$.
* **Q6–Q7:** tabela de iterações e gráficos (evolução das incógnitas e erro em escala log).
* **Extra:** comparação com Jacobi (10 iterações) e raios espectrais $\rho(T_{GS})\approx0{,}043$ × $\rho(T_J)\approx0{,}27$.

| $k$ | $x^{(k)}$ | $y^{(k)}$ | $z^{(k)}$ | $\lVert x^{(k)}-x^{(k-1)}\rVert_\infty$ |
|:-:|---:|---:|---:|---:|
| 0 | 0.00000000 | 0.00000000 | 0.00000000 | — |
| 1 | 0.60000000 | 2.05454545 | −0.91454545 | 2.055e+00 |
| 2 | 0.98836364 | 2.00671074 | −0.99700165 | 3.884e−01 |
| 3 | 1.00007140 | 2.00027907 | −0.99998637 | 1.171e−02 |
| 4 | 1.00002518 | 2.00000353 | −1.00000468 | 2.755e−04 |
| 5 | 1.00000129 | 1.99999969 | −1.00000029 | 2.389e−05 |
| 6 | 1.00000003 | 1.99999998 | −1.00000001 | 1.263e−06 |

![Convergência](convergencia_gauss_seidel.png)
