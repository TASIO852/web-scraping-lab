# Laboratório de web scraping

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Laboratório de coleta de dados na web com seis projetos, um por técnica: Scrapy, requests com BeautifulSoup, Selenium, orquestração no Airflow e API oficial, aplicados a turismo, câmbio, fundos imobiliários, games e geomarketing. |
| **Tipo** | Acervo de estudos e projetos |
| **Tecnologias** | Python, Scrapy, requests, BeautifulSoup, Selenium, Airflow, pandas, BigQuery, Google Places API, PostGIS |
| **Como rodar** | Cada projeto tem o próprio `requirements.txt` e README. Rode a partir da pasta do projeto. |
| **Segurança** | Chaves e cookies ficam em `.env` local de cada projeto. Dados coletados com nomes de pessoas ficam fora do git. |
| **Decisão (revisão 2026)** | Unificado em dez/2026 a partir de cinco repositórios de coleta de dados que usavam as mesmas técnicas. |
<!-- ficha-fase0:fim -->

Cada projeto resolve um problema real de coleta com uma técnica diferente. Juntos, mostram quando usar cada ferramenta e como evoluir de raspagem para fonte oficial.

## Projetos, por técnica

| Projeto | Técnica | O que faz |
| --- | --- | --- |
| [`tripadvisor-scrapy`](tripadvisor-scrapy) | Scrapy | Spider que percorre avaliações de uma atração no TripAdvisor seguindo a paginação |
| [`ptax-bcb-airflow`](ptax-bcb-airflow) | requests + BeautifulSoup + Airflow | DAG que raspa a tabela de cotações da PTAX do Banco Central e grava CSV |
| [`cotacao-moedas-selenium`](cotacao-moedas-selenium) | Selenium | Busca dólar, euro e ouro e recalcula os preços de uma planilha de produtos |
| [`fundos-imobiliarios-selenium`](fundos-imobiliarios-selenium) | Selenium | Coleta código, preço e variação de fundos imobiliários no Funds Explorer |
| [`steamdb-promocoes-bigquery`](steamdb-promocoes-bigquery) | requests + BigQuery | Raspa promoções do SteamDB e carrega no BigQuery e no Google Sheets |
| [`concorrencia-google-places`](concorrencia-google-places) | API oficial (Google Places) + PostGIS | Levanta concorrentes por palavra-chave e região para geomarketing |

## Qual técnica usar

| Situação | Melhor escolha | Exemplo aqui |
| --- | --- | --- |
| Existe API ou dado aberto oficial | Usar a fonte oficial | `concorrencia-google-places`; a PTAX também tem API no BCB |
| Página estática, muitas páginas | Scrapy | `tripadvisor-scrapy` |
| Página estática, coleta simples | requests + BeautifulSoup | `ptax-bcb-airflow`, `steamdb-promocoes-bigquery` |
| Página montada por JavaScript ou com interação | Selenium | `fundos-imobiliarios-selenium`, `cotacao-moedas-selenium` |
| Coleta recorrente | Agendar no Airflow | `ptax-bcb-airflow` |

## Regras de boa coleta

- Ler os termos de uso e respeitar o `robots.txt` (o projeto Scrapy já respeita, com 3 s entre requisições).
- Preferir sempre API ou dado aberto oficial quando existir.
- Não guardar dados pessoais coletados no repositório.
- Identificar o cliente HTTP e limitar a taxa de requisições.

## Estrutura

```text
web-scraping-lab/
├── tripadvisor-scrapy/            # Scrapy
├── ptax-bcb-airflow/              # requests + BeautifulSoup + Airflow
├── cotacao-moedas-selenium/       # Selenium
├── fundos-imobiliarios-selenium/  # Selenium
├── steamdb-promocoes-bigquery/    # requests + BigQuery
├── concorrencia-google-places/    # API oficial (Google Places) + PostGIS
├── doc/                            # insumos para agentes e skills
├── .claude/
└── README.md
```

## Origem

| Pasta | Repositório de origem |
| --- | --- |
| `tripadvisor-scrapy` | Web Scraping |
| `ptax-bcb-airflow` | Web Scraping |
| `cotacao-moedas-selenium` | Cotacao Dolar |
| `fundos-imobiliarios-selenium` | Wallet de investimento |
| `steamdb-promocoes-bigquery` | Dados da Steam |
| `concorrencia-google-places` | Dados da concorrencia |

## Próximos passos

A PTAX e as cotações passam a vir da API do Banco Central no [lakehouse-brasil-aberto](https://github.com/TASIO852/lakehouse-brasil-aberto). O Google Places pode virar um produto de geomarketing com dados abertos (CNPJ, Overture Maps e IBGE).
