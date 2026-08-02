# 📊 Global Superstore: Análise de Vendas e Previsão Temporal (Time Series Forecasting)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.2-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Prophet](https://img.shields.io/badge/Prophet-FB-008080?style=for-the-badge&logo=facebook&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Interactive-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

## 📌 Visão Geral do Projeto
Este projeto realiza uma **Análise Exploratória de Dados (EDA)** detalhada e constrói modelos de **Previsão de Séries Temporais (Forecasting)** para o *Global Superstore Sales Dataset*. 

O objetivo principal é entender o comportamento das vendas ao longo dos anos (2015 a 2019) e projetar o faturamento futuro para apoiar a tomada de decisão executiva em gestão de estoque, planejamento orçamentário e estratégias de vendas.

---

## 🎯 Problema de Negócio & Insights Principais
* **Volatilidade Diária vs. Estabilidade Estratégica:** A análise inicial mostrou que vendas diárias possuem ruído excessivo, tornando previsões diárias instáveis. O agrupamento em **nível semanal e mensal** permitiu capturar tendências sazonais reais.
* **Sazonalidade de Fim de Ano:** Há um pico recorrente de vendas nos meses de Novembro e Dezembro (Black Friday e Natal), exigindo modelos com suporte a sazonalidade multiplicativa e feriados.
* **Top Categorias e Segmentos:** A maioria da receita é gerada pelas categorias *Technology* e *Furniture*, com forte participação do segmento de clientes *Consumer*.

---

## 📈 Evolução dos Modelos de Forecasting (Métricas)

Demonstração da otimização do erro após transição de granularidade e ajuste de hiperparâmetros com o **Prophet**:

| Granularidade | Modelo | MAE | RMSE | MAPE (%) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Diário** | Prophet Padrão | $1,254.69 | $1,613.37 | **167.6%** | ❌ Alto ruído |
| **Semanal** | Prophet + Feriados | $5,271.51 | $6,716.07 | **27.6%** | 🟡 Bom para operação |
| **Mensal** | Prophet + Sazonalidade Multiplicativa | $5,154.35 | $8,488.78 | **6.3%** | 🟢 Ideal para Executivos |

---

## 🛠️ Tecnologias e Ferramentas Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** Pandas, NumPy, Scipy
* **Visualização de Dados:** Plotly (Gráficos Interativos), Seaborn, Matplotlib
* **Modelagem Preditiva:** Prophet (Facebook Meta), Statsmodels (Decomposição STL / ADF Test), Scikit-Learn

---

## 🚀 Como Executar o Projeto

1. **Clonar o repositório:**
   ```bash
   git clone https://github.com/lucaslamin023/Data-Project-1---Global-Superstore-Sales-Analysis-Forecasting.git
   cd Data-Project-1---Global-Superstore-Sales-Analysis-Forecasting
   ```

2. **Instalar as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Abrir o Jupyter Notebook:**
   ```bash
   jupyter notebook "Analise e Previsao de Vendas.ipynb"
   ```

---

## 💼 Conexão com Portfólio (GitHub Pages)
Este projeto faz parte do meu portfólio de Ciência e Análise de Dados. 
🔗 Visite meu portfólio interativo: [lucaslamin023.github.io](https://lucaslamin023.github.io)

---
*Desenvolvido por Lucas Lamin*
