# FUNDAMENTOS DE ANÁLISE DE DADOS E INTRODUÇÃO À IA - Revisão de Inteligência Artificial e Machine Learning

Projeto desenvolvido durante o curso Fundamentos de Inteligência Artificial e Análise de Dados, do SENAI, com foco na revisão de conceitos de análise e preparação de dados e na aplicação de algoritmos de Machine Learning para classificação.

A atividade simula um cenário de controle de qualidade industrial, no qual uma base de dados contém informações sobre peças produzidas em uma fábrica. O objetivo é analisar as medições e desenvolver modelos capazes de classificar as peças como **Aprovadas ou Reprovadas**.

## 🎯 Objetivo

Explorar uma base de dados de controle de qualidade industrial para revisar conceitos de análise de dados e desenvolver modelos de classificação, buscando responder perguntas como:

- Quais informações estão presentes na base de dados?
- Existem valores ausentes ou registros duplicados?
- Como tratar medições incompletas?
- Qual é a distribuição das peças aprovadas e reprovadas?
- Como utilizar características das peças para realizar classificações?
- Qual algoritmo apresenta melhor desempenho na previsão dos resultados?
- Como avaliar os acertos e erros de um modelo de Machine Learning?

## 🔍 Etapas desenvolvidas

- Exploração dos dados: importação da base, análise de dimensões, colunas e tipos de dados.
- Verificação da qualidade: identificação de valores ausentes, registros duplicados e estatísticas descritivas.
- Tratamento de dados: preenchimento de medições ausentes utilizando a mediana.
- Análise estatística: investigação das características e distribuição dos dados.
- Visualização de dados: construção de gráficos para interpretar os resultados das inspeções e as medições industriais.
- Preparação para Machine Learning: definição das variáveis de entrada e da variável de saída.
- Divisão da base: separação dos dados em conjuntos de treinamento e teste.
- Modelo de Árvore de Decisão: treinamento de um algoritmo para classificar as peças.
- Avaliação do modelo: análise da acurácia e da matriz de confusão.
- Modelo SVM: implementação de um segundo algoritmo de classificação.
- Comparação dos modelos: análise dos resultados obtidos por cada algoritmo.

## 📊 Principais resultados

A atividade utilizou uma base fictícia composta por **320 registros e 7 colunas**, contendo informações sobre turno, temperatura, pressão, vibração, diâmetro e resultado da inspeção.

Na etapa de preparação, foram identificados 10 valores ausentes distribuídos entre as medições numéricas, sem registros duplicados.

### Comparação dos modelos de Machine Learning

Foram desenvolvidos e avaliados dois algoritmos de classificação:

| Modelo | Acurácia |
|---|---:|
| Árvore de Decisão | 81,25% |
| SVM | 87,50% |

**Resultados da Árvore de Decisão:**
- 64 registros utilizados para teste.
- 52 classificações corretas.
- 12 classificações incorretas.
- Acurácia de 81,25%.

O modelo SVM apresentou uma acurácia de 87,50%, superando o resultado da Árvore de Decisão nessa divisão de treinamento e teste.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Google Drive

## 📚 Principais conceitos praticados

**Análise e Preparação de Dados**

- Exploração de DataFrames.
- Identificação de valores ausentes.
- Verificação de registros duplicados.
- Estatística descritiva.
- Tratamento de dados com mediana.
- Preparação de variáveis para Machine Learning.

**Visualização de Dados**

- Construção de gráficos com Matplotlib.
- Visualização estatística com Seaborn.
- Gráficos de barras.
- Histogramas.
- Análise visual da distribuição dos dados.

**Machine Learning**

- Aprendizado supervisionado.
- Classificação.
- Variáveis preditoras (X) e variável-alvo (y).
- Separação entre dados de treino e teste.
- Árvore de Decisão (`DecisionTreeClassifier`).
- Máquina de Vetores de Suporte (SVM).
- Pipeline de processamento.
- Preenchimento automático com `SimpleImputer`.
- Padronização de dados com `StandardScaler`.
- Avaliação de modelos com `accuracy_score`.
- Matriz de confusão (`ConfusionMatrixDisplay`).
- Comparação de algoritmos de classificação.

## 🎓 Sobre o desenvolvimento

Projeto desenvolvido como parte das atividades práticas do curso Fundamentos de Inteligência Artificial e Análise de Dados — SENAI.

O notebook tem finalidade educacional e utiliza uma base fictícia de controle de qualidade industrial para revisar conceitos fundamentais e explorar a aplicação de algoritmos de Machine Learning em problemas de classificação.

Os resultados obtidos não substituem inspeções técnicas reais nem garantem o desempenho dos modelos em ambientes industriais.

## 👩‍💻 Autora

Maria Luiza Fernandes

---

⭐ Projeto desenvolvido para consolidar conhecimentos em Python, Análise de Dados, Estatística e Machine Learning.
