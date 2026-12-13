# PTAX do Banco Central no Airflow

> Parte do [web-scraping-lab](../README.md). Técnica: requests + BeautifulSoup + Airflow.

DAG `moedas` que raspa a tabela de cotações de todas as moedas no site da PTAX do Banco Central, transforma com pandas e grava um CSV. As tarefas são `acessa_site` (data de referência), `retorna_tabela`, `transforma_tabela` e `salva_arquivo`.

## Estrutura

```text
ptax-bcb-airflow/
├── dags/
│   └── cotacao_ptax.py
└── README.md
```

## Como rodar

Copie `dags/cotacao_ptax.py` para a pasta de DAGs de um Airflow (por exemplo o do [airflow-lab](https://github.com/TASIO852/airflow-lab)). A DAG grava num caminho absoluto de Linux definido no código: ajuste antes de rodar.

Esta DAG veio do antigo repositório Web Scraping. A data de referência, que antes era lida de um portal externo, agora é a data do dia.
