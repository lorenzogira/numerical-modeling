# CN-01 — Atividade Prática I: erros numéricos e escoamento de Hagen–Poiseuille

**Alunos:** Lorenzo Faria Girardi (RA 188.195) e Bruna Natsumi Ideyama (RA 168770)
**Disciplina:** Cálculo Numérico — UNIFESP SJC · Profª. Raquel J. Lobosco

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-01/calculo_numerico_atividade_I.ipynb)

## O que foi feito

Erros absoluto, relativo e percentual aplicados a truncamento × arredondamento, a medidas de pressão arterial e à
vazão de Hagen–Poiseuille, $Q=\dfrac{\pi r^4\Delta p}{8\mu L}$, em um tubo milimétrico e em um nanocateter.

| Parte | Tema | Resultado principal |
|---|---|---|
| A | truncar × arredondar ($x_1=3{,}14159265$, $x_2=98{,}76543$, $x_3=0{,}00498765$, $n=0..4$) | arredondar nunca erra mais que truncar: $E_a\le0{,}5\cdot10^{-n}$ contra $E_a<10^{-n}$ |
| B | 10 medidas de pressão sistólica, originais × inteiras | a média quase não muda, mas a variabilidade (amplitude, desvio-padrão) é distorcida |
| C | vazão em tubo ($r=0{,}80$ mm) | $Q_{\text{ref}}=2{,}757\times10^{-7}$ m³/s; erro em $r$ é amplificado ≈ 4× ($dQ/Q\approx4\,dr/r$) |
| D | nanocateter ($r=50$ nm) | $Q_{\text{ref}}=3{,}506\times10^{-19}$ m³/s; `float32`×`float64` diferem $1{,}49\times10^{-7}$ (≈ ε do float32); cancelamento catastrófico em $\delta_1$ |
| E | quadro-resumo e GIF | `quadro_resultados.png` (1600×1000) e `nanocateter.gif` (raio de 45 a 55 nm) |

![Quadro de resultados](quadro_resultados.png)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `calculo_numerico_atividade_I.ipynb` | notebook completo (Partes A–E, GIF e conclusão) |
| `enunciado_atividade_I.pdf` | enunciado da atividade |
| `part*.png`, `quadro_resultados.png` | figuras geradas pelo notebook |
| `nanocateter.gif` | animação da seção do nanocateter |
