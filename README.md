# numerical-modeling — Cálculo Numérico (UNIFESP SJC)

Repositório de **Lorenzo Faria Girardi** (RA 188.195) com as atividades, os exercícios de aula e os materiais da
Unidade Curricular **Cálculo Numérico** — Universidade Federal de São Paulo, campus São José dos Campos (ICT),
Profª. Raquel J. Lobosco.

## Estrutura

```text
numerical-modeling/
├── atividades/            # atividades práticas e investigativas (um notebook + README por pasta)
│   ├── CN-01/             # erros numéricos, Hagen–Poiseuille e nanocateter
│   ├── CN-02/             # estabilidade numérica e overflow (Couette / FTCS)
│   ├── CN-03/             # zeros de funções: bisseção, Newton, secante (+ GIFs e dashboard)
│   ├── CN-05/             # sistemas lineares e eliminação de Gauss
│   ├── CN-GS/             # método de Gauss-Seidel
│   ├── CN-INT/            # interpolação polinomial (atividade explanatória)
│   └── CN-INT-ERR/        # erros em métodos de interpolação (tarefa investigativa)
├── aulas/                 # notebooks das aulas com os exercícios resolvidos
├── literatura/            # "Minha Literatura Matemática" (O Homem que Calculava)
├── materiais/             # guia rápido de métodos numéricos em Python (PDF + LaTeX)
├── pyproject.toml         # dependências (grupo dev) gerenciadas com uv
└── uv.lock
```

| Pasta | Conteúdo |
|---|---|
| [atividades/](atividades/README.md) | 7 atividades, cada uma com notebook executado, figuras e README com os resultados |
| [aulas/](aulas/README.md) | 12 notebooks de aula com os exercícios de final de aula resolvidos |
| [literatura/](literatura/README.md) | texto individual relacionando *O Homem que Calculava* (Malba Tahan) ao Cálculo Numérico |
| [materiais/](materiais/README.md) | guia rápido de fórmulas e comandos |

## Como executar

Com [uv](https://docs.astral.sh/uv/) (como no resto do repositório):

```bash
uv sync --group dev     # cria/atualiza o .venv com numpy, pandas, matplotlib, scipy, sympy, pillow e ipykernel
```

Depois é só abrir os `.ipynb` no VS Code (ou outro editor com suporte a Jupyter) e escolher o kernel do `.venv`.

Ou com pip:

```bash
pip install numpy pandas matplotlib scipy sympy pillow ipykernel
```

Cada notebook também pode ser aberto direto no Google Colab pelo botão no README da pasta.
