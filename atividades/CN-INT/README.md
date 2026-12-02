# CN-INT — Atividade explanatória: interpolação polinomial

**Aluno:** Lorenzo Faria Girardi — RA 188.195
**Disciplina:** Cálculo Numérico — UNIFESP SJC · Profª. Raquel J. Lobosco

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-INT/interpolacao_polinomial.ipynb)

Notebook guiado da professora, com todas as respostas preenchidas e alguns experimentos a mais.

* **Conjunto A** $\{(-2,9),(-1,4),(0,1),(1,0)\}$: $P(x)=1-2x+x^2+(7{,}4\times10^{-16})x^3$ — o termo cúbico é
  arredondamento, o polinômio é $(x-1)^2$. Consultas: $P(-1{,}5)=6{,}25$, $P(0{,}5)=0{,}25$, $P(2)=1$ (extrapolação).
* **Ferramentas comparadas:** SymPy (interpolação **exata**: coeficiente de $x^3$ exatamente 0) e SciPy
  (interpolador baricêntrico) — concordam com o NumPy. Comando equivalente do GeoGebra incluído.
* **Conjunto B** e sensibilidade: $P_B(1{,}5)=2{,}3125$. Mudar só $y(2)$ em $\delta$ muda $P(1{,}5)$ em exatamente
  $\delta\,L_2(1{,}5)=0{,}5625\,\delta$ (testado com $+0{,}5$ e $-0{,}3$) — a interpolação é global.
* **Runge** ($1/(1+25x^2)$): com nós equiespaçados o erro máximo **cresce** com $n$ (0,44 → 1,05 → 7,19 para
  5, 9, 15 nós); com nós de Chebyshev **cai** (0,40 → 0,17 → 0,05).

| Bases de Lagrange do conjunto B | Runge: equiespaçados × Chebyshev |
|---|---|
| ![](bases_lagrange_conjunto_B.png) | ![](runge_equiespacado_vs_chebyshev.png) |

*(As figuras foram exportadas do próprio notebook.)*
