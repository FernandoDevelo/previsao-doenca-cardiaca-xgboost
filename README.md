# previsao-doenca-cardiaca-xgboost
nesse projeto, utilizo o modelo de alta performance XGBOOST com hiperparametros para criar previsões com acurácia de 86%


# Previsão de Doença Cardíaca com XGBoost

Projeto de classificação binária para identificar a presença ou ausência de doença cardíaca a partir de variáveis clínicas e laboratoriais.

## Objetivo
Comparar um modelo base de árvore de decisão (`DecisionTreeClassifier`) com o `XGBClassifier`, aplicando validação cruzada, *early stopping* e ajuste de hiperparâmetros para melhorar a capacidade preditiva.

## Dados e Variáveis
- **Amostras:** 270 registros e 14 colunas (13 variáveis preditoras + alvo `Doenca cardiaca`).
- **Variável alvo:** `Presenca` (1) e `Ausencia` (0), com 120 e 150 observações, respectivamente.
- **Exemplos de features:** `Idade`, `Sexo`, `Tipo dor`, `Pressao arterial`, `Colesterol`, `Frequencia cardiaca max`, `Dor exercicio`, `Depressao ST`, `Numero vasos fluro` e `Teste cintilografia`.

## Etapas do Projeto
1. Exploração inicial dos dados, verificação de tipos e distribuição da variável alvo.
2. Separação em treino e teste (`80% / 20%`, estratificada).
3. Treinamento e avaliação da `DecisionTreeClassifier` como baseline.
4. Treinamento do `XGBClassifier` (`binary:logistic`) e análise de métricas, curva ROC e matriz de confusão.
5. Validação cruzada com `xgb.cv`, análise de *early stopping* e busca de hiperparâmetros com `RandomizedSearchCV` e `GridSearchCV`.

## Principais Resultados (Conjunto de Teste)
| Modelo | Acurácia | Precisão (Classe 1) | Recall (Classe 1) | F1-Score (Classe 1) |
| :--- | :---: | :---: | :---: | :---: |
| Decision Tree | 0.76 | 0.70 | 0.79 | 0.75 |
| XGBoost (padrão) | 0.81 | 0.77 | 0.83 | 0.80 |
| XGBoost (ajustado) | 0.85 | 0.81 | 0.88 | 0.84 |

## Tecnologias Utilizadas
- Python, Pandas, NumPy
- Scikit-Learn
- XGBoost
- Matplotlib e Seaborn
