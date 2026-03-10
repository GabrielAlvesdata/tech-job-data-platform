# 📊 Tech Job Data Platform

Uma plataforma de dados ponta a ponta desenvolvida para coletar, processar e visualizar tendências salariais no mercado de tecnologia.

## 🚀 Funcionalidades
- **Ingestão:** Coleta de dados brutos de salários em formato CSV.
- **Processamento:** Limpeza e transformação de dados usando Python e Pandas.
- **Armazenamento:** Persistência dos dados limpos em um banco de dados SQLite.
- **Dashboard:** Interface visual interativa construída com Streamlit para análise de insights.

## 🛠️ Tecnologias Utilizadas
- **Linguagem:** Python 3.x
- **Bibliotecas:** Pandas, SQLite3, Streamlit
- **Ambiente:** IntelliJ IDEA / PyCharm

## 📂 Estrutura do Projeto
- `pipelines/`: Scripts de ETL (Ingestão e Processamento).
- `database/`: Conexão e criação do banco de dados SQL.
- `api/`: Código do dashboard visual.
- `data/`: Armazenamento de arquivos raw e processed.

## 📈 Como Executar
1. Execute o script principal para rodar o pipeline completo:
   ```bash
   python main.py