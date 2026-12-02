# Dashboard — Atividade Prática III (zeros de funções)

**Cálculo Numérico — UNIFESP SJC** · Aluno: **Lorenzo Faria Girardi — RA 188.195**

## 1. Notebook no Google Colab

[Abrir no Colab](https://colab.research.google.com/github/lorenzogira/numerical-modeling/blob/main/atividades/CN-03/calculo_numerico_atividade_III.ipynb)

Tolerância `1e-6`, máximo de 100 iterações; parada quando o passo **e** o resíduo ficam abaixo da tolerância.

## 2. Tabela de resultados

| Função | Método | Valores iniciais | Raiz aproximada | \|f(x)\| final | Iterações/resultado |
| --- | --- | --- | ---: | ---: | --- |
| f1(x) = x² − 2 | Bisseção | [1, 2] | 1.4142136574 | 2.687e-07 | 21 — convergiu |
| f1(x) = x² − 2 | Newton | 1.5 | 1.4142135624 | 4.441e-16 | 4 — convergiu |
| f1(x) = x² − 2 | Secante | (1, 2) | 1.4142135624 | 8.882e-16 | 6 — convergiu |
| f2(x) = x³ − x − 2 | Bisseção | [1, 2] | 1.5213797092 | 1.450e-08 | 22 — convergiu |
| f2(x) = x³ − x − 2 | Newton | 1.5 | 1.5213797068 | 4.530e-14 | 3 — convergiu |
| f2(x) = x³ − x − 2 | Secante | (1, 2) | 1.5213797068 | 1.843e-14 | 7 — convergiu |
| f3(x) = e^(−x) − x | Bisseção | [0, 1] | 0.5671434402 | 2.348e-07 | 20 — convergiu |
| f3(x) = e^(−x) − x | Newton | 0.5 | 0.5671432904 | 4.441e-15 | 3 — convergiu |
| f3(x) = e^(−x) − x | Secante | (0, 1) | 0.5671432904 | 1.242e-13 | 5 — convergiu |
| f4(x) = x³ − 2x + 2 | Bisseção | [−2, −1] | −1.7692923546 | 2.551e-09 | 21 — convergiu |
| f4(x) = x³ − 2x + 2 | Newton | −2 | −1.7692923542 | 5.054e-13 | 4 — convergiu |
| f4(x) = x³ − 2x + 2 | Secante | (−2, −1) | −1.7692923542 | 1.637e-11 | 7 — convergiu |

## 3. Animações (GIF)

1. **Bisseção em f3** — intervalo [a, b] encolhendo e ponto médio a cada iteração.
   Arquivo: `gif_bissecao_f3.gif` · [ver no GitHub](https://github.com/lorenzogira/numerical-modeling/blob/main/atividades/CN-03/gif_bissecao_f3.gif)
2. **Newton em f4 (x0 = −2)** — retas tangentes e o corte com o eixo x.
   Arquivo: `gif_newton_f4.gif` · [ver no GitHub](https://github.com/lorenzogira/numerical-modeling/blob/main/atividades/CN-03/gif_newton_f4.gif)
3. **Secante em f2** — reta pelos dois últimos pontos.
   Arquivo: `gif_secante_f2.gif` · [ver no GitHub](https://github.com/lorenzogira/numerical-modeling/blob/main/atividades/CN-03/gif_secante_f2.gif)
4. **Extra: Newton em f4 com x0 = 0** — o método fica preso no ciclo 0 → 1 → 0 (falha detectada pelo limite de iterações).
   Arquivo: `gif_newton_f4_ciclo.gif` · [ver no GitHub](https://github.com/lorenzogira/numerical-modeling/blob/main/atividades/CN-03/gif_newton_f4_ciclo.gif)

## 4. Conclusão

A bisseção é a mais lenta (20–22 iterações, ordem 1), mas é a única com convergência garantida quando há troca de
sinal. Newton foi o mais rápido (3–4 iterações, ordem 2), porém depende da derivada e do chute inicial. A secante
(5–7 iterações, ordem ≈ 1,6) dispensa a derivada e é a melhor relação custo/benefício quando f' é difícil de obter.

---
*Como montar no Mathcha:* criar um documento em https://www.mathcha.io/, colar as seções acima, inserir os GIFs por
upload nos espaços indicados (mantendo os links do GitHub como alternativa clicável) e conferir que o link do Colab abre o notebook.
