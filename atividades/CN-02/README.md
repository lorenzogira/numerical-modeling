# CN-02 — Atividade Prática II: estabilidade numérica e overflow (Couette transiente)

**Aluno:** Lorenzo Faria Girardi — RA 188.195
**Disciplina:** Cálculo Numérico — UNIFESP SJC · Profª. Raquel J. Lobosco

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-02/calculo_numerico_atividade_II.ipynb)

## Problema

Fluido entre placas ($H=0{,}01$ m, $\nu=10^{-4}$ m²/s); a placa inferior passa a se mover com $U=1$ m/s. A equação
$\partial_t u=\nu\,\partial_{yy}u$ é resolvida com FTCS:

$$u_i^{n+1}=u_i^n+r\,(u_{i+1}^n-2u_i^n+u_{i-1}^n),\qquad r=\frac{\nu\Delta t}{\Delta y^2}\le\frac12 .$$

## Resultados

**Quatro testes (21 pontos, $\Delta t_{\max}=1{,}25\times10^{-3}$ s):**

| tipo | $\Delta t$ (s) | $r$ | overflow? | passo da falha | 1º passo fora de $[0,U]$ |
|---|---|---|---|---|---|
| float32 | 0,001 | 0,4 | não | — | — |
| float32 | 0,002 | 0,8 | sim | 121 ($t=0{,}242$ s) | 3 |
| float64 | 0,001 | 0,4 | não | — | — |
| float64 | 0,002 | 0,8 | sim | 917 ($t=1{,}834$ s) | 3 |

* **Previsão do passo de falha** pela análise de von Neumann, $n\approx\ln(x_{\max})/\ln|G|$ com $|G|=|1-4r|$: ≈ 114
  (float32) e ≈ 911 (float64), muito perto do observado. `float64` só adia a falha (≈ 8× mais passos).
* **Malha com 41 pontos:** $\Delta t_{\max}$ cai 4× (para $3{,}125\times10^{-4}$ s). Com $\Delta t=0{,}001$ s ($r=1{,}6$) há
  overflow no passo 56; com $\Delta t=2{,}5\times10^{-4}$ s ($r=0{,}4$) a simulação é estável.
* **Perfil estacionário:** $E_\infty$ em relação a $U(1-y/H)$ cai como $e^{-t/\tau_1}$ ($\tau_1=H^2/\pi^2\nu\approx0{,}10$ s)
  e chega a $8\times10^{-14}$ m/s em $t=3$ s. A comparação com a solução analítica transiente (série de Fourier)
  separa o erro do método (≈ $10^{-3}$ m/s no início) do transiente ainda não concluído.

| Crescimento de max\|u\| | Modo serrilhado no caso instável | Convergência ao estacionário |
|---|---|---|
| ![](fig1_maximo_velocidade.png) | ![](fig2_perfil_instavel.png) | ![](fig3_perfil_estacionario.png) |

**Conclusão:** instabilidade é propriedade do esquema ($|G|>1$); overflow é só o sintoma final. O que corrige a falha é
escolher $\Delta t\le\Delta y^2/2\nu$ — não trocar o tipo numérico.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `calculo_numerico_atividade_II.ipynb` | notebook com os itens 1–7 do enunciado e os extras |
| `enunciado_atividade_II.pdf` | enunciado |
| `fig*.png` | figuras geradas pelo notebook |
