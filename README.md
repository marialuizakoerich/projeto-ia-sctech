#  Análise Exploratória e Preparação de Dados para Previsão de Picos de Demanda da Uber

## 1.  Contextualização

O crescimento dos serviços de transporte por aplicativo transformou a mobilidade urbana e gerou grandes volumes de dados sobre comportamento de usuários, padrões temporais e dinâmica de preços. A análise desses dados permite identificar variações na demanda ao longo do tempo, compreender fatores que influenciam o número de corridas e estruturar bases sólidas para aplicações introdutórias de Inteligência Artificial.

Neste projeto, foi utilizado o dataset **“Uber Ride Analytics Dashboard”**, disponibilizado no Kaggle, com o objetivo de realizar uma Análise Exploratória de Dados (AED) estruturada, seguida da preparação dos dados para uma possível aplicação em modelos preditivos.

---

## 2.  Objetivo do Projeto

O objetivo principal deste projeto é investigar padrões temporais e comportamentais relacionados à demanda por corridas da Uber, buscando responder à seguinte pergunta:

> **É possível identificar e estruturar variáveis que permitam prever horários de pico de demanda?**

Como objetivo complementar, também foi analisado quais fatores podem influenciar o valor das corridas, explorando relações entre variáveis como horário, distância e volume de corridas.

---

## 3.  Metodologia

O desenvolvimento do projeto seguiu as seguintes etapas:

###  3.1 Coleta e Compreensão dos Dados
- Importação do dataset
- Análise dos tipos de dados
- Identificação de valores ausentes ou inconsistentes
- Estatísticas descritivas iniciais

###  3.2 Limpeza e Tratamento
- Tratamento de valores nulos
- Conversão de variáveis temporais
- Padronização de formatos

###  3.3 Análise Exploratória de Dados (AED)
- Distribuição de corridas por hora
- Análise por dia da semana
- Identificação de padrões sazonais
- Correlação entre variáveis (preço, distância, horário, volume)

###  3.4 Engenharia de Atributos (Feature Engineering)
Foram criadas novas variáveis relevantes para modelagem:

- Extração da **hora**
- Extração do **dia da semana**
- Identificação de **fim de semana**
- Classificação de **período do dia** (manhã, tarde, noite, madrugada)
- Criação de variável binária indicando **horário de pico**

###  3.5 Preparação para Modelagem
- Seleção de variáveis relevantes
- Divisão entre treino e teste
- Treinamento de modelo supervisionado simples para previsão de pico de demanda

---

## 4.  Principais Descobertas

A análise exploratória permitiu identificar padrões claros de variação na demanda ao longo do dia e da semana. Foram observados períodos recorrentes de maior volume de corridas, sugerindo comportamento sazonal e influência significativa de variáveis temporais.

A engenharia de atributos demonstrou que variáveis derivadas do tempo possuem forte relevância para previsão de demanda, reforçando a importância da preparação adequada dos dados antes da aplicação de modelos de aprendizado de máquina.

---

## 5.  Aplicações em Inteligência Artificial

Os resultados indicam que o conjunto de dados pode ser utilizado em tarefas como:

- **Classificação:** previsão de horários de pico (pico vs. não pico)
- **Regressão:** estimativa do volume de corridas
- **Otimização operacional:** apoio à alocação de motoristas
- **Análise estratégica:** suporte à precificação dinâmica

Este projeto demonstra não apenas a realização de uma Análise Exploratória de Dados, mas também a aplicação estruturada do ciclo de vida de um projeto de Inteligência Artificial: compreensão do problema, preparação de dados, exploração, modelagem e avaliação.

---

##  Tecnologias Utilizadas

- Python
- Pandas
- Matplotlib / Seaborn
- Scikit-learn

---

## Estrutura do Projeto
```bash
projeto/
├── data/
├── src/
│   ├── eda.py
│   ├── preprocessing.py
│   └── model.py
└── README.md
```


---

##  Conclusão

A realização desta AED permitiu compreender padrões relevantes de utilização do serviço da Uber e demonstrou como dados estruturados podem servir como base para aplicações introdutórias de Inteligência Artificial. A abordagem adotada reforça a importância da preparação e organização dos dados como etapa fundamental para construção de modelos confiáveis.

