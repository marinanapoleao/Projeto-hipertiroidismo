# 📊 Projeto — Machine Learning Aplicado ao Diagnóstico de Hipertireoidismo
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/e3502291-b2a2-4a1a-8c99-d14bb0cd2e9e" />

## 📌 Sobre o Projeto

Este projeto aplica técnicas de Ciência de Dados e Machine Learning para desenvolver um modelo capaz de auxiliar na identificação de casos de hipertireoidismo a partir de exames laboratoriais relacionados à função da tireoide.

O estudo compara diferentes algoritmos de classificação supervisionada para identificar qual apresenta melhor desempenho na detecção da doença, priorizando a redução de falsos negativos, fator essencial em aplicações clínicas.

## 🎯 Problema de Negócio / Pergunta de Pesquisa
*Problema:* Diagnosticar o hipertireoidismo precocemente pode reduzir complicações clínicas, porém a interpretação de diversos exames laboratoriais pode tornar esse processo mais complexo.

## Objetivo

Treinar e comparar diferentes algoritmos de Machine Learning para prever a presença de hipertireoidismo a partir de exames laboratoriais, identificando o modelo com melhor desempenho para apoiar a tomada de decisão clínica.

Público / Impacto
profissionais da saúde;
clínicas e hospitais;
pesquisadores;
sistemas de apoio à decisão médica.

### O modelo deve servir como ferramenta de apoio ao diagnóstico, não substituindo a avaliação médica especializada.

## 📊 Fonte de Dados
*Origem:* 

*Tipo de dados:* Base contendo exames laboratoriais e variável binária indicando presença ou ausência de hipertireoidismo.

#### Variáveis principais

*Pelas análises realizadas, destacam-se:*

TSH

TT4

T3

T4U

FTI

Classe Binária (0 = Não / 1 = Sim)

*Pré-processamento identificado*

Foi possível identificar que houve:

tratamento da variável alvo binária;
análise exploratória das distribuições;
comparação das variáveis laboratoriais entre as classes;
preparação da base para modelagem supervisionada.

⚠️ O notebook provavelmente possui etapas adicionais (tratamento de nulos, encoding etc.), mas elas não aparecem no PDF.

## ⚙️ Tecnologias Utilizadas

*Identificadas no projeto:*

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-Learn

XGBoost

Jupyter Notebook

*Os modelos utilizados foram:*
------------------------
Regressão Logística

Random Forest

XGBoost

SVM

## 🔍 Metodologia
Coleta dos dados

Utilização de uma base contendo exames laboratoriais relacionados à função tireoidiana.

Análise exploratória (EDA)

*Foram produzidas análises para investigar:*
----------------
distribuição da classe binária;

comportamento dos marcadores hormonais;

comparação entre pacientes com e sem hipertireoidismo;

distribuição do FTI;

comparação entre TSH, TT4, T3 e T4U.

## 🤖 Modelagem

*Comparação entre quatro modelos:*
--------------
Regressão Logística

Random Forest

XGBoost

SVM

## *Avaliação:* Os modelos foram comparados principalmente através do Recall, devido à importância clínica de minimizar falsos negativos.

## 📈 Resultados e Métricas
*Modelos comparados*
Modelo	| Recall Classe 0 | Recall Classe 1

Regressão Logística |	0,97 |	0,97

SVM |	1,00 |	1,00

XGBoost	| 0,97 |	1,00

Random Forest |	0,81 |	0,98

## Modelo final

*Segundo a conclusão do projeto:* Random Forest foi escolhido como modelo final, pois apresentou o melhor desempenho geral no conjunto de teste e reduziu a ocorrência de falsos negativos, aspecto considerado prioritário no contexto clínico.

## 💡 Principais Insights e Implicações
*Insight 1:* Os marcadores TT4, T3 e T4U apresentaram diferenças importantes entre pacientes positivos e negativos para hipertireoidismo, indicando elevado poder discriminativo.

*Insight 2:* A variável FTI mostrou comportamento relevante na diferenciação entre as classes e contribuiu para a identificação dos casos positivos.

*Insight 3:* Todos os algoritmos apresentaram desempenho elevado, demonstrando que os exames laboratoriais possuem forte capacidade preditiva para identificação da doença.

### Implicação prática: Um modelo preditivo como este pode auxiliar profissionais da saúde na triagem inicial de pacientes, contribuindo para diagnósticos mais rápidos e reduzindo o risco de casos positivos não identificados. Deve ser utilizado como ferramenta de apoio, nunca como substituto da avaliação médica.



### 𓂃🖊 Apresentação Storytelling: <[https://canva.link/lbkaeskb6mf3bwj](https://canva.link/p1eo3bn9gbao99x)>


## 👩‍💻 Sobre a Autora

Desenvolvido por Marina Napoleão — Cientista de Dados / Analista de Dados. 
### LinkedIn <https://www.linkedin.com/in/marina-napoleao/>
### GitHub <https://github.com/marinanapoleao>
