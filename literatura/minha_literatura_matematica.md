# Minha Literatura Matemática

**Disciplina:** Cálculo Numérico — UNIFESP SJC
**Docente:** Profª. Raquel J. Lobosco
**Aluno:** Lorenzo Faria Girardi — RA: 188.195

---

## A obra escolhida

Escolhi ***O Homem que Calculava***, de **Malba Tahan** — pseudônimo do professor de matemática brasileiro
**Júlio César de Mello e Souza** (1895–1974). O livro, publicado em 1938, acompanha as viagens de Beremiz Samir, um
pastor persa com um talento fora do comum para cálculos, que vai resolvendo disputas, enigmas e problemas do dia a
dia usando aritmética, geometria e muito raciocínio. É provavelmente o livro de divulgação matemática mais lido no
Brasil, e o dia do nascimento do autor (6 de maio) virou o Dia Nacional da Matemática.

> A obra ainda está protegida por direitos autorais, então não incluí o texto nesta pasta; ela é fácil de achar em
> bibliotecas e livrarias. Abaixo conto o episódio com minhas palavras.

---

## O episódio: a herança dos 35 camelos

Logo no começo do livro, Beremiz e o narrador encontram três irmãos brigando por uma herança. O pai deixou **35
camelos** e determinou que o mais velho ficasse com **metade**, o do meio com **um terço** e o mais novo com **um
nono**. O problema é que 35 não se divide por 2, nem por 3, nem por 9 — e ninguém queria um camelo cortado ao meio.

Beremiz então junta o camelo do narrador ao rebanho, ficando com 36. Agora tudo fecha: metade de 36 é **18**, um terço
é **12** e um nono é **4**. Cada irmão recebe **mais** do que receberia na divisão "exata" e fica satisfeito. A
surpresa é que $18+12+4=34$: sobram dois camelos — o do narrador, que é devolvido, e mais um, que Beremiz recebe como
pagamento.

---

## A matemática por trás do truque

O "milagre" está no testamento, não na conta de Beremiz. As frações deixadas pelo pai **não somam 1**:

$$
\frac12+\frac13+\frac19=\frac{9+6+2}{18}=\frac{17}{18}.
$$

Ou seja, o testamento só distribuía $17/18$ da herança: $\tfrac{1}{18}$ de 35 camelos ($\approx1{,}94$ camelo) não
tinha dono. Com 36 camelos essa "sobra" vira exatamente $36/18 = 2$ camelos inteiros — justamente os dois que voltam
para o narrador e para Beremiz.

---

## Relação com Cálculo Numérico

O que me chamou atenção é que o episódio é, no fundo, um problema de **representação** e de **arredondamento** — o
tema das primeiras aulas e da Atividade I.

**1. Não dá para representar o valor exato.** A divisão "certa" daria $17{,}5$, $11{,}\overline{6}$ e $3{,}\overline{8}$
camelos. Assim como $0{,}1$ não tem representação finita em binário, esses valores não têm representação no
"sistema numérico" dos camelos, que só aceita inteiros. Alguma aproximação é inevitável.

**2. A escolha da aproximação importa.** Com os erros da Atividade I:

| Irmão | Parte "exata" ($35\times$fração) | Recebeu | Erro absoluto | Erro relativo |
| :--- | :---: | :---: | :---: | :---: |
| Mais velho ($1/2$) | $17{,}500$ | 18 | $+0{,}500$ | $+2{,}86\%$ |
| Do meio ($1/3$) | $11{,}667$ | 12 | $+0{,}333$ | $+2{,}86\%$ |
| Mais novo ($1/9$) | $3{,}889$ | 4 | $+0{,}111$ | $+2{,}86\%$ |

Os erros absolutos são bem diferentes, mas o **erro relativo é idêntico** para os três: a solução de Beremiz equivale
a trocar 35 por 36 em todas as contas, isto é, multiplicar tudo por $36/35$. É exatamente o argumento das aulas de que
o erro relativo é a medida "justa" para comparar grandezas de tamanhos diferentes. Se a divisão tivesse sido feita
**truncando** (17, 11 e 3), todos sairiam perdendo, com erros relativos diferentes (−2,9%, −5,7% e −22,9%) — o
caçula seria o mais prejudicado, o mesmo tipo de viés sistemático do truncamento que vimos na Parte B da Atividade I.

**3. Resíduo.** Na linguagem de sistemas lineares, o testamento é um "sistema" cujas partes deveriam somar o total,
mas o **resíduo** $1-\tfrac{17}{18}=\tfrac{1}{18}$ não é zero. Beremiz não errou nenhuma conta: ele só percebeu que o
modelo (o testamento) era inconsistente e aproveitou o resíduo. Conferir o resíduo antes de confiar em uma solução é
uma das ideias que mais se repetiram na disciplina.

```python
from fractions import Fraction as F

partes = [F(1, 2), F(1, 3), F(1, 9)]
print("soma das frações:", sum(partes))                  # 17/18
for total in (35, 36):
    print(total, [p * total for p in partes], "-> soma", sum(p * total for p in partes))
```

---

## Por que escolhi este livro

*O Homem que Calculava* costuma ser lembrado como um livro de "charadas" para a escola. Lido depois de Cálculo
Numérico, fica claro que vários episódios tratam de coisas que na disciplina chamamos de erro de representação,
aproximação e verificação de resultados — só que contadas como histórias. Gosto da ideia de que a matemática aparece ali como
ferramenta para resolver problemas reais de pessoas, com astúcia, e não como uma lista de fórmulas.

---

## Referências

- TAHAN, Malba. *O Homem que Calculava*. Rio de Janeiro: Record (diversas edições; 1ª ed. 1938).
- BURDEN, R. L.; FAIRES, J. D. *Análise Numérica*. 8ª ed. São Paulo: Cengage Learning, 2008.
- RUGGIERO, M. A. G.; LOPES, V. L. R. *Cálculo Numérico: aspectos teóricos e computacionais*. 2ª ed. São Paulo:
  Pearson, 2008.
