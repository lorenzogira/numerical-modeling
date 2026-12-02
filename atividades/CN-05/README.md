# CN-05 — Atividade V: sistemas lineares e eliminação de Gauss

**Aluno:** Lorenzo Faria Girardi — RA 188.195
**Disciplina:** Cálculo Numérico — UNIFESP SJC · Profª. Raquel J. Lobosco

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-05/calculo_numerico_atividade_V.ipynb)

A resolução manual está em LaTeX no notebook; cada passo é conferido em seguida com **frações exatas**
(`fractions.Fraction`), sem arredondamento.

| Exercício | Tema | Resultado |
|---|---|---|
| 1 | forma matricial $A\mathbf x=\mathbf b$ de um sistema 2×2 e um 3×3 | matrizes identificadas (e, como conferência, $x=(16/7,\,17/7)$ e $x=(2,1,2)$) |
| 2 | eliminação de Gauss à mão | multiplicadores $-3/2$, $-1$ e $4$; $(x,y,z)=(2,\ 3,\ -1)$ |
| 3 | número de soluções (Rouché–Capelli) | a) SPI (retas coincidentes) · b) SI (paralelas) · c) SPD em $(1,2)$ |
| 4 | `gauss_sem_pivoteamento(A, b, verbose)` | igual a `numpy.linalg.solve` (diferença $\sim10^{-16}$); testado até $n=200$; falha corretamente com pivô nulo |
| 5 | balanço térmico (3 nós) | $T_1=T_2=T_3=5$ °C (manual e em Python) |

![Interpretação geométrica do exercício 3](ex3_interpretacao_geometrica.png)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `calculo_numerico_atividade_V.ipynb` | resolução manual + implementação + testes |
| `enunciado_atividade_V.pdf` | lista de exercícios |
| `ex3_interpretacao_geometrica.png` | retas dos três sistemas do exercício 3 |
