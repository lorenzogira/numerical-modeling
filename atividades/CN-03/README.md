# CN-03 — Atividade Prática III: zeros de funções (bisseção, Newton e secante)

**Aluno:** Lorenzo Faria Girardi — RA 188.195
**Disciplina:** Cálculo Numérico — UNIFESP SJC · Profª. Raquel J. Lobosco

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-03/calculo_numerico_atividade_III.ipynb)

## Implementação

* `bissecao(f, a, b, tol, max_iter)`, `newton(f, df, x0, tol, max_iter)` e `secante(f, x0, x1, tol, max_iter)`
  devolvem o mesmo dicionário: `raiz`, `iteracoes`, `historico`, `convergiu`, `status`.
* **Critério de parada:** $|x_{k+1}-x_k|<10^{-6}$ **e** $|f(x_{k+1})|<10^{-6}$ (os dois juntos), com `max_iter = 100`.
* **Falhas detectadas:** $f(a)f(b)>0$, $|f'(x_k)|<10^{-14}$, denominador da secante $\approx0$, valores não finitos e
  limite de iterações (inclui o ciclo $0\to1\to0$ de Newton em $f_4$ com $x_0=0$).
* Funções, chutes iniciais, tolerância e limite de iterações ficam todos no dicionário `PROBLEMAS` do início.

## Resultados (tol = 1e−6)

| Função | Método | Iniciais | Raiz aproximada | $\lvert f(x)\rvert$ final | Iterações | ordem estimada |
|---|---|---|---|---|---|---|
| $x^2-2$ | Bisseção | [1, 2] | 1.4142136574 | 2.687e-07 | 21 | 1.00 |
| $x^2-2$ | Newton | 1.5 | 1.4142135624 | 4.441e-16 | 4 | 2.00 |
| $x^2-2$ | Secante | (1, 2) | 1.4142135624 | 8.882e-16 | 6 | 1.66 |
| $x^3-x-2$ | Bisseção | [1, 2] | 1.5213797092 | 1.450e-08 | 22 | 1.00 |
| $x^3-x-2$ | Newton | 1.5 | 1.5213797068 | 4.530e-14 | 3 | 2.00 |
| $x^3-x-2$ | Secante | (1, 2) | 1.5213797068 | 1.843e-14 | 7 | 1.63 |
| $e^{-x}-x$ | Bisseção | [0, 1] | 0.5671434402 | 2.348e-07 | 20 | 1.00 |
| $e^{-x}-x$ | Newton | 0.5 | 0.5671432904 | 4.441e-15 | 3 | 2.01 |
| $e^{-x}-x$ | Secante | (0, 1) | 0.5671432904 | 1.242e-13 | 5 | 1.54 |
| $x^3-2x+2$ | Bisseção | [−2, −1] | −1.7692923546 | 2.551e-09 | 21 | 1.00 |
| $x^3-2x+2$ | Newton | −2 | −1.7692923542 | 5.054e-13 | 4 | 2.00 |
| $x^3-2x+2$ | Secante | (−2, −1) | −1.7692923542 | 1.637e-11 | 7 | 1.51 |

Todas as 12 execuções convergiram, e as ordens observadas batem com a teoria (1, 2 e ≈ 1,618).

## Animações

| Bisseção em $e^{-x}-x$ | Newton em $x^3-2x+2$ |
|:---:|:---:|
| ![](gif_bissecao_f3.gif) | ![](gif_newton_f4.gif) |
| **Secante em $x^3-x-2$** | **Newton em $x^3-2x+2$, $x_0=0$ (falha por ciclo)** |
| ![](gif_secante_f2.gif) | ![](gif_newton_f4_ciclo.gif) |

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `calculo_numerico_atividade_III.ipynb` | implementação, tabela, testes de falha e geração dos GIFs |
| `dashboard_mathcha.md` | conteúdo para montar o dashboard no Mathcha (entregável) |
| `gif_*.gif` | animações |
| `convergencia_metodos.png` | erro por iteração dos três métodos nas quatro funções |
| `enunciado_atividade_III.pdf` | enunciado |
