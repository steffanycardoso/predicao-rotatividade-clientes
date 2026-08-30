# Predição de Rotatividade de Clientes (Machine Learning) — Model Fitness

## 📋 Descrição
Modelo preditivo de cancelamento (churn) de clientes para uma rede de academias, com segmentação de clientes por perfil de risco.

## 🎯 Objetivo
Prever quais clientes têm maior probabilidade de cancelar a academia no mês seguinte, identificar os fatores que mais influenciam o cancelamento, e segmentar os clientes em grupos de risco para orientar ações de retenção.

## 🗂️ Dados
Base de clientes da Model Fitness com dados demográficos, de contrato, frequência de uso e gastos, além da variável de cancelamento (Churn).

## 🛠️ Tecnologias
- Python (Pandas, NumPy)
- Scikit-learn (Regressão Logística, Random Forest, K-Means, padronização)
- SciPy (clusterização hierárquica / dendrograma)
- Matplotlib, Seaborn

## 🔍 Etapas da análise
1. Carregamento e exploração inicial dos dados
2. Análise exploratória: comparação de médias entre clientes que ficaram e que cancelaram, histogramas e matriz de correlação
3. Treinamento e comparação de dois modelos de classificação binária (Regressão Logística e Random Forest)
4. Segmentação de clientes via clusterização hierárquica (dendrograma) e K-Means
5. Análise de perfil e taxa de churn por grupo
6. Consolidação de conclusões e recomendações de retenção

## 📊 Principais resultados
- 26,5% dos clientes cancelam a academia, quase 1 em cada 4
- Os fatores que mais influenciam o cancelamento são tempo como cliente, frequência de visitas, duração do contrato, idade e gastos extras
- A segmentação identificou 5 grupos de clientes, com taxa de churn variando de 2,2% (clientes fiéis, contratos anuais) a 57,3% (clientes novos, jovens, contratos de 1 mês e baixa frequência)
- Recomendações: incentivar contratos longos, monitorar clientes novos nos primeiros 3 meses, aumentar engajamento com aulas em grupo, e expandir o programa de indicação de amigos

## 🚀 Como executar
```bash
git clone https://github.com/steffanycardoso/predicao-rotatividade-clientes.git
cd predicao-rotatividade-clientes
pip install pandas numpy scikit-learn scipy matplotlib seaborn
jupyter notebook
```

## 📁 Estrutura do repositório
```
├── predicao-rotatividade-clientes.ipynb
└── README.md
```
