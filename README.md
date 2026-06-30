# Predição de Doenças Cardíacas com Aprendizado de Máquina

**Disciplina:** Reconhecimento de Padrões  
**Autor:** Pamella Martins  
**Data:** Junho de 2026

---

## Descrição

Projeto acadêmico que desenvolve e compara cinco algoritmos de aprendizado de máquina para a **predição binária de doenças cardíacas**, utilizando o dataset [Heart Disease UCI](https://www.kaggle.com/datasets/ronitf/heart-disease-uci) disponível no Kaggle.

O dataset é originário da Cleveland Clinic Foundation e contém **303 instâncias** com **14 atributos** clínicos e demográficos de pacientes.

---

## Estrutura do Projeto

```
.
├── src/
│   └── heart_disease_ml.ipynb   # Notebook principal com toda a análise
├── .gitignore
└── README.md
```

---

## Dataset

- **Fonte:** [UCI ML Repository](https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data) / [Kaggle](https://www.kaggle.com/datasets/ronitf/heart-disease-uci)
- **Instâncias:** 303 pacientes
- **Atributos:** 14 (13 preditores + 1 variável alvo)
- **Problema:** Classificação binária — presença (1) ou ausência (0) de doença cardíaca
- **Carregamento:** automático via URL (não é necessário baixar o arquivo manualmente)

### Variáveis Principais

| Variável | Tipo | Descrição |
|----------|------|-----------|
| `age` | Numérica | Idade do paciente (anos) |
| `sex` | Categórica | Sexo (1 = masculino, 0 = feminino) |
| `cp` | Categórica | Tipo de dor no peito (0–3) |
| `trestbps` | Numérica | Pressão arterial em repouso (mm Hg) |
| `chol` | Numérica | Colesterol sérico (mg/dl) |
| `thalach` | Numérica | Frequência cardíaca máxima |
| `thal` | Categórica | Resultado do teste com tálio |
| `target` | Binária | **Variável alvo** (1 = doença, 0 = sem doença) |

---

## Modelos Implementados

| Modelo | Acurácia (teste) | ROC-AUC (teste) | Acurácia CV (10-fold) |
|--------|:-:|:-:|:-:|
| Regressão Logística | 86.9% | 0.9513 | **0.8223 ± 0.054** |
| KNN (k=5) | 88.5% | 0.9232 | 0.8180 ± 0.057 |
| SVM (RBF) | 85.2% | 0.9437 | 0.8138 ± 0.057 |
| **Random Forest** | **90.2%** | **0.9551** | 0.7933 ± 0.070 |
| Gradient Boosting | 86.9% | 0.9448 | 0.7522 ± 0.073 |

> **Destaque:** Random Forest obteve melhor desempenho no conjunto de teste; Regressão Logística foi o modelo mais estável na validação cruzada.

---

## Metodologia

1. **EDA** — análise exploratória, estatísticas descritivas, dados faltantes e distribuição das classes
2. **Preparação** — imputação por mediana (`ca`, `thal`), divisão 80/20 estratificada, padronização com `StandardScaler`
3. **Visualização** — histogramas, boxplots, gráficos categóricos, heatmap de correlação, scatter plots
4. **Modelagem** — 5 algoritmos treinados com `random_state=42`
5. **Avaliação** — acurácia, precisão, recall, F1-score, ROC-AUC, matrizes de confusão, curvas ROC, validação cruzada 10-fold

---

## Ambiente e Reprodutibilidade

### Requisitos

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Versões Utilizadas

| Componente | Versão |
|---|---|
| Python | 3.14.0 |
| pandas | 3.0.4 |
| numpy | 2.5.0 |
| matplotlib | 3.11.0 |
| seaborn | 0.13.2 |
| scikit-learn | 1.9.0 |

### Como Executar

1. Clone ou baixe este repositório
2. Instale as dependências: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Abra `src/heart_disease_ml.ipynb` no Jupyter ou VS Code
4. Execute as células em ordem sequencial (**Kernel → Restart & Run All**)

> A semente aleatória `random_state=42` está fixada em todos os pontos relevantes para garantir reprodutibilidade total.
