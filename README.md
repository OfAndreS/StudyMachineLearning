# StudyMachineLearning

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?style=flat-square&logo=jupyter&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

Repositório unificado para meus estudos em **Machine Learning**, **Deep Learning** e **MLOps** — centralizando implementações de algoritmos do zero, projetos práticos e materiais de cursos acadêmicos e externos.

---

## Estrutura do Repositório

O repositório é organizado em três pilares complementares:

```text
StudyMachineLearning/
├── Algorithms/                        # Notebooks próprios implementando algoritmos específicos
│   ├── autoencoder/
│   ├── kmeans/
│   └── knn/
├── Projects/                          # Projetos práticos em maior escala
│   └── P1_intro_pytorch/
└── Courses/                           # Materiais de estudo e referências estruturadas
    ├── University/                    # Disciplinas cursadas na graduação
    │   └── IMD-AMS/
    └── External/                      # Cursos, livros e repositórios externos (Git Submodules)
        ├── ml_from_scratch/
        ├── ml_pytorch_sklearn/
        ├── dive_into_deep_learning/
        └── mlops_made_with_ml/
```

---

## Algorithms

Implementações individuais em Jupyter Notebook com foco em entender a matemática, a intuição e a mecânica interna de cada algoritmo.

| Algoritmo | Categoria | Notebook |
| :--- | :--- | :--- |
| **K-Nearest Neighbors (KNN)** | Supervisionado (*From Scratch*) | [`knn_from_scratch.ipynb`](./Algorithms/knn/knn_from_scratch.ipynb) |
| **K-Means** | Não Supervisionado (*From Scratch*) | [`kmeans_from_scratch.ipynb`](./Algorithms/kmeans/kmeans_from_scratch.ipynb) |
| **Autoencoder** | Deep Learning / Representação | [`auto_encoder.ipynb`](./Algorithms/autoencoder/auto_encoder.ipynb) |

---

## Projects

Projetos aplicados envolvendo pipelines de dados, treinamento e avaliação de modelos.

| Projeto | Descrição | Stack | Pasta |
| :--- | :--- | :--- | :--- |
| **P1 — Intro to PyTorch** | Classificação com MNIST, exploração de tensores, treinamento e ambiente reproduzível via Conda. | PyTorch, Jupyter, Conda | [`Projects/P1_intro_pytorch`](./Projects/P1_intro_pytorch) |

---

## Courses

### University
Disciplinas cursadas na faculdade e seus respectivos laboratórios práticos.

| Disciplina | Conteúdos Cobertos | Pasta |
| :--- | :--- | :--- |
| **IMD-AMS** | Pandas, KNN, Árvores de Decisão e Regressão, Naive Bayes, Modelos Lineares, Redes Neurais (Classificação e Regressão), PyTorch, SVM, Expectation-Maximization (EM) e Classificação Multi-Rótulo. | [`Courses/University/IMD-AMS`](./Courses/University/IMD-AMS) |

### External *(Git Submodules)*
Curadoria enxuta de repositórios didáticos de referência integrados via `git submodule` (com clone raso e `ignore = dirty` para execução local sem poluir o histórico).

| Pasta Local | Repositório Original | Foco |
| :--- | :--- | :--- |
| [`ml_from_scratch`](./Courses/External/ml_from_scratch) | [upul/Machine-Learning-Algorithms-From-Scratch](https://github.com/upul/Machine-Learning-Algorithms-From-Scratch) | Derivação matemática e implementação de algoritmos clássicos em NumPy |
| [`ml_pytorch_sklearn`](./Courses/External/ml_pytorch_sklearn) | [rasbt/machine-learning-book](https://github.com/rasbt/machine-learning-book) | Base completa de ML clássico (Scikit-Learn) e Deep Learning (PyTorch) |
| [`dive_into_deep_learning`](./Courses/External/dive_into_deep_learning) | [d2l-ai/d2l-en](https://github.com/d2l-ai/d2l-en) | Livro interativo de referência acadêmica em Deep Learning |
| [`mlops_made_with_ml`](./Courses/External/mlops_made_with_ml) | [GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML) | Engenharia de ML, testes, pipelines e boas práticas de produção (MLOps) |

---

## Como Clonar e Usar

### 1. Clonar o repositório com todos os cursos externos
```bash
git clone --recursive https://github.com/OfAndreS/StudyMachineLearning.git
cd StudyMachineLearning
```

Caso já tenha clonado sem a flag `--recursive`, inicialize os submodules com:
```bash
git submodule update --init --depth 1
```

### 2. Atualizar os repositórios de referência
```bash
git submodule update --remote --depth 1
```

### 3. Ambiente de execução
Projetos que dependem de versões específicas de bibliotecas incluem seu próprio arquivo de ambiente (como [`Projects/P1_intro_pytorch/environment.yml`](./Projects/P1_intro_pytorch/environment.yml)):
```bash
conda env create -f Projects/P1_intro_pytorch/environment.yml
```

---

## Fluxo de Estudo

1. **Estudar (`Courses/`)** — Explorar teoria, matemática e notebooks de referência das disciplinas e cursos externos.
2. **Consolidar (`Algorithms/`)** — Reimplementar os algoritmos do zero em notebooks próprios para fixar os fundamentos.
3. **Aplicar (`Projects/`)** — Construir projetos mais completos, evoluindo de experimentos em notebook para código estruturado.
