# 🎲📊 Dashboard de Salários na Área de Dados 📈💰

**Dashboard interativo para análise de salários na área de dados (USD anual).** Filtre por ano, senioridade, contrato e tamanho da empresa. Explore KPIs, gráficos e mapa global! ✨

Desenvolvido com Streamlit, Pandas e Plotly. **Dados: Imersão Dados Alura** [dados-imersao-final.csv](https://raw.githubusercontent.com/vqrca/dashboard_salarios_dados/refs/heads/main/dados-imersao-final.csv).

[![Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://streamlit.io/)

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=YELLOW)
![Streamlit](https://img.shields.io/badge/Streamlit-FE4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-239120?style=for-the-badge&logo=plotly&logoColor=white)

## ✨ Funcionalidades Principais

- **🔍 Filtros dinâmicos**: Ano, senioridade (Júnior/Pleno/Sênior), contrato (CLT/PJ), tamanho da empresa
- **📊 KPIs**: Salário médio/máximo, registros totais, cargo mais comum
- **📈 Gráficos interativos**:

| 📊 Gráfico | Descrição |
|------------|-----------|
| Barra horizontal | Top 10 cargos por salário médio |
| Histograma | Distribuição salarial |
| Pizza | Proporção remoto/presencial |
| Mapa coroplético | Salário médio Data Scientist por país |

- **📋 Tabela completa**: Dados filtrados

## 🚀 Instalação Rápida

```bash
git clone (https://github.com/gusthpf/imersao-dados-alura/)
cd dashboard_salarios_dados
pip install -r requirements.txt
streamlit run app.py
```
## 📊 Exemplo de Uso
Selecione "2024" + "Sênior" + "Contrato" + "Empresa media" → Veja salário médio ser de ~$109k USD.

<img width="947" height="706" alt="image" src="https://github.com/user-attachments/assets/558903e4-b72a-4525-96c8-3ffc2ea44c7d" />

Filtre "Proporção de tipos de trabalho" → Veja que presencial lidera.
Também veja que a maioria dos Data Scientists que ganham as maiores medias salarias estão nos EUA

<img width="872" height="344" alt="image" src="https://github.com/user-attachments/assets/e1743edc-c863-4737-be31-e26631442fca" />


Limitações: Salários em USD; sem dados brasileiros específicos visíveis no código.

## 📈 Dados
Colunas chave: ano, senioridade, contrato, tamanho_empresa, cargo, usd, remoto, residencia_iso3

Limitações: USD anual; sem dados BR específicos.

##🤝 Contribuições
Fork → feat/nova-funcionalidade
Commit + PR
Teste: streamlit run app.py --server.port 8502

## 📄 Licença
MIT License © 2026 Gustavo Henrique  
👨‍💼 Autor
Gustavo Henrique
Analista de Dados | Salvador, BA
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gust-henrique/)

​
