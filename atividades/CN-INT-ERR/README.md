# CN-INT-ERR — Tarefa investigativa: erros em métodos de interpolação

**Aluno:** Lorenzo Faria Girardi — RA 188.195
**Disciplina:** Cálculo Numérico — UNIFESP SJC · Profª. Raquel J. Lobosco

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-INT-ERR/interpolacao_erros.ipynb)

Reconstrução do perfil de temperatura de uma barra ($L=6$ m) com geração interna de calor,
$T(x)=18+2{,}4\,\xi+2{,}5\sin(\pi\xi)$, $\xi=x/L$, a partir de sensores. Métricas na malha fina de 2001 pontos:
$E_{\max}$, MAE e RMSE.

**Etapa 1 — 7 sensores exatos**

| Método | $E_{\max}$ (°C) | MAE (°C) | RMSE (°C) |
|---|---:|---:|---:|
| Lagrange global (baricêntrico) | 8,5e−05 | 1,9e−05 | 3,3e−05 |
| Spline cúbica natural | 5,1e−04 | 1,8e−04 | 2,4e−04 |
| Spline quadrática ($c_0=0$) | 2,4e−02 | 1,5e−02 | 1,6e−02 |
| Spline linear | 8,2e−02 | 3,7e−02 | 4,4e−02 |

**Etapa 2 — Lagrange: equiespaçados × Chebyshev-Lobatto** (erro máximo, °C)

| N | 5 | 9 | 13 | 17 |
|---|---:|---:|---:|---:|
| equiespaçados | 4,5e−03 | 1,0e−06 | 5,9e−11 | 2,0e−12 |
| Chebyshev | 2,3e−03 | 2,2e−07 | 3,6e−12 | 1,8e−14 |

**Etapa 3 — N de 4 a 40, com tempo de construção e de avaliação.** Lagrange equiespaçado atinge o mínimo
(~$10^{-12}$) em $N\approx15$ e depois piora até ~$10^{-5}$ (amplificação do arredondamento); Chebyshev fica no piso
de máquina; a spline cúbica cai como $N^{-4}$ e nunca oscila. Custos abaixo de 0,3 ms em todos os casos.

![Etapa 3](etapa3_erro_custo.png)

**Etapa 4 — experimento extra com ruído** ($\sigma=0{,}05$ °C, 300 sorteios, RMSE médio em °C):

| Método | N = 7 | N = 13 | N = 25 |
|---|---:|---:|---:|
| Lagrange equiespaçado | 0,058 | 0,40 | 337 |
| Spline cúbica natural | 0,043 | 0,046 | 0,046 |
| Mínimos quadrados (grau 4) | 0,036 | 0,028 | 0,020 |
| Spline de suavização (GCV) | 0,040 | 0,033 | 0,024 |

Também mostro que a validação cruzada *leave-one-out* (que usa só os dados) é uma estimativa conservadora do erro real.

**Recomendação (resumo):** poucos sensores exatos → spline cúbica (ou Lagrange se o perfil é sabidamente suave);
muitos sensores com posição livre → Lagrange em nós de Chebyshev; equiespaçados → spline cúbica; sensores com ruído →
ajuste (spline de suavização ou mínimos quadrados), nunca interpolação exata; não extrapolar fora de $[0,L]$; em
campo, estimar o erro por validação cruzada.

*(As figuras desta página foram exportadas do próprio notebook.)*
