# 🚢 Titanic - Machine Learning from Disaster

[![Kaggle Score](https://img.shields.io/badge/Kaggle%20Score-0.78229-blue)](https://www.kaggle.com/c/titanic)
[![Python](https://img.shields.io/badge/Python-3.x-green)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange)](https://scikit-learn.org/)

Solução para a competição [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic) do Kaggle, uma das competições mais populares para iniciantes em Data Science e Machine Learning.

## 📋 Sobre o Projeto

O desafio consiste em prever se um passageiro do Titanic sobreviveu ou não com base em características como idade, sexo, classe do bilhete, família a bordo, etc. É um problema clássico de **classificação binária**.

### 🎯 Objetivo
Construir um modelo de machine learning capaz de prever a sobrevivência dos passageiros com base nas características disponíveis.

## 📊 Dataset

O dataset contém informações sobre passageiros do Titanic:

- **train.csv**: Dados de treino (891 passageiros)
- **test.csv**: Dados de teste (418 passageiros)
- **gender_submission.csv**: Exemplo de submissão

### 🔍 Features Principais
- `Pclass`: Classe do bilhete (1ª, 2ª, 3ª)
- `Sex`: Gênero do passageiro
- `Age`: Idade
- `SibSp`: Número de irmãos/cônjuges a bordo
- `Parch`: Número de pais/filhos a bordo
- `Fare`: Preço da passagem
- `Embarked`: Porto de embarque (C, Q, S)
- `Cabin`: Número da cabine

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação e análise de dados
- **Scikit-learn**: Machine learning
  - `LogisticRegression`
  - `SVC` (Support Vector Machine)
  - `ColumnTransformer`, `Pipeline`
  - `OneHotEncoder`, `StandardScaler`
- **Jupyter Notebook**: Desenvolvimento interativo

## 📁 Estrutura do Projeto

```
titanic-kaggle/
│
├── main.ipynb                          # Notebook principal
├── titanic/                            # Pasta com dados
│   ├── train.csv
│   ├── test.csv
│   └── gender_submission.csv
├── submission_svm_baseline.csv         # Arquivo de submissão gerado
└── README.md
```

## 🔄 Pipeline de Machine Learning

### 1. **Análise Exploratória**
- Verificação da estrutura dos dados
- Identificação de valores missing
- Análise de tipos de dados

### 2. **Pré-processamento**
- **Feature Engineering**: Criação da variável `has_cabin` (binária)
- **Tratamento de Missing Values**:
  - `Age`: Preenchido com mediana
  - `Embarked`: Preenchido com moda
  - `Fare`: Preenchido com mediana
- **Remoção**: Coluna `Cabin` original removida

### 3. **Preparação dos Dados**
- **Features Categóricas**: `Sex`, `Embarked`
- **Features Numéricas**: `Pclass`, `Age`, `SibSp`, `Parch`, `Fare`, `has_cabin`
- **Encoding**: OneHotEncoder para categóricas
- **Scaling**: StandardScaler para numéricas

### 4. **Modelos Implementados**

#### 🎯 Logistic Regression
- **Acurácia no conjunto de validação**: ~81%
- Modelo baseline simples e interpretável

#### 🎯 Support Vector Machine (SVM)
- **Kernel**: RBF
- **Parâmetros**: C=1.0, gamma='scale'
- Modelo utilizado para submissão final

## 📈 Resultados

| Modelo | Acurácia (Validação Local) | Score Kaggle |
|--------|---------------------------|--------------|
| Logistic Regression | ~81.0% | - |
| SVM (RBF) | - | **0.78229** |

### 📊 Performance no Kaggle
- **Score Público**: 0.78229
- **Posição**: Top ~30-40% (aproximadamente)
- **Baseline sólida** para futuras melhorias

## 🚀 Como Executar

1. **Clone o repositório**:
```bash
git clone https://github.com/seu-usuario/titanic-kaggle.git
cd titanic-kaggle
```

2. **Instale as dependências**:
```bash
pip install pandas scikit-learn jupyter
```

3. **Execute o notebook**:
```bash
jupyter notebook main.ipynb
```

4. **Baixe os dados do Kaggle** e coloque na pasta `titanic/`

## 📤 Submissão

O arquivo `submission_svm_baseline.csv` contém as predições no formato requerido pelo Kaggle:
```csv
PassengerId,Survived
892,0
893,1
894,0
...
```

## 🎓 Aprendizados

Este projeto demonstra:
- **Análise exploratória** de dados estruturados
- **Feature engineering** básica
- **Pipelines de ML** com scikit-learn
- **Tratamento de dados missing**
- **Comparação de modelos** diferentes
- **Preparação para competições** do Kaggle

### 💡 Insights Importantes
- **Diferença Validação vs Kaggle**: Score local (~81%) vs Kaggle (78.2%) - comum devido a diferenças na distribuição dos dados
- **Overfitting vs Underfitting**: Importante equilibrar complexidade do modelo
- **Feature Engineering**: Criar `has_cabin` mostrou-se uma feature útil

## 🔮 Próximos Passos

**Para melhorar o score atual (0.78229):**
- [ ] **Feature Engineering Avançada**: 
  - Extrair título do nome (Mr, Mrs, Miss, etc.)
  - Criar feature família total (`SibSp + Parch`)
  - Binning da idade em grupos
- [ ] **Modelos mais sofisticados**: Random Forest, XGBoost, LightGBM
- [ ] **Ensemble Methods**: Voting, Stacking
- [ ] **Hyperparameter Tuning**: GridSearch/RandomSearch
- [ ] **Validação Cruzada Estratificada**: Para melhor estimativa de performance
- [ ] **Análise de Feature Importance**: Identificar variáveis mais preditivas

**Meta**: Atingir score >0.80 (Top 20%)

## 📚 Referências

- [Competição Titanic no Kaggle](https://www.kaggle.com/c/titanic)
- [Documentação Scikit-learn](https://scikit-learn.org/)
- [Documentação Pandas](https://pandas.pydata.org/)

---

**⭐ Se este projeto foi útil, considere dar uma estrela!**

**🤝 Contribuições são bem-vindas!** Sinta-se à vontade para abrir issues ou pull requests.