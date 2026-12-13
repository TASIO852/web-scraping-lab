# API e Codigos 📚

> Parte do [web-scraping-lab](../README.md). Técnica: Scrapy.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Spider Scrapy de comentários do TripAdvisor e scripts de raspagem. |
| **Tipo** | Estudo |
| **Tecnologias** | Python, Scrapy, BeautifulSoup, Airflow |
| **Como rodar** | `pip install -r requirements.txt` e `scrapy crawl comentarios -o data/comentarios.json` a partir da raiz. |
| **Segurança** | `Data/file.*` (comentários com dados pessoais) fica fora do git. |
| **Decisão (revisão 2026)** | Arquivar. A PTAX vira ingestão via API do BCB no projeto modelo. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Dois exercícios de coleta na web:

- **Spider Scrapy `comentarios`:** percorre as páginas de avaliações de uma atração no TripAdvisor e extrai os comentários, seguindo a paginação.
- **DAG do Airflow `moedas`:** raspa a tabela de cotações de todas as moedas do site da PTAX (Banco Central) com requests e BeautifulSoup e grava um CSV.

## Estrutura

```text
Web Scraping/
├── scrapy.cfg              # aponta para o pacote spid
├── spid/                   # projeto Scrapy
│   ├── items.py            # TripadvisorItem
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py         # respeita robots.txt e espera 3 s entre requisições
│   └── spiders/
│       └── comentarios.py
├── dags/
│   └── cotacao_ptax.py     # DAG "moedas" do Airflow
├── Dockerfile
├── doc/                    # insumos para agentes e skills
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
scrapy crawl comentarios -o data/comentarios.json
```

Para a DAG, copie `dags/cotacao_ptax.py` para a pasta de DAGs de um Airflow. Ela grava num caminho absoluto de Linux definido no código: ajuste antes de rodar.

Os comentários coletados têm nomes de pessoas e ficam fora do git. Havia uma cópia quase idêntica da DAG (`Site/Web Scraping.py`), removida na reorganização; ela continua no histórico.

## Situação

Arquivado na revisão de 2026. A cotação PTAX passa a vir da API oficial do Banco Central no [lakehouse-brasil-aberto](https://github.com/TASIO852/lakehouse-brasil-aberto). A DAG também cita a URL de um portal corporativo de parceiros: não tornar este repositório público.
<!-- estrutura:fim -->
