# Desafio

> Parte do [web-scraping-lab](../README.md). Técnica: Selenium.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Automação web que busca as cotações de dólar, euro e ouro e recalcula preços de produtos. |
| **Tipo** | Exercício de curso |
| **Tecnologias** | Python, Selenium, pandas |
| **Período** | 11/2022 a 10/2023 |
| **Como rodar** | `pip install -r requirements.txt` e abra `notebooks/extracao-do-dolar.ipynb` no Jupyter. Exige Chrome e o ChromeDriver compatível. |
| **Decisão (revisão 2026)** | Fundir no projeto modelo como fonte de câmbio via API do BCB. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Cotacao Dolar/
├── data/
│   └── Produtos.xlsx    # planilha lida e atualizada pelo notebook
├── notebooks/
│   └── extracao-do-dolar.ipynb   # busca cotações e recalcula os preços
├── doc/                 # insumos para agentes e skills
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/
```
<!-- estrutura:fim -->

---

Trabalhamos em uma importadora e o preço dos nossos produtos é vinculado a cotação de:

- Dólar
- Euro
- Ouro

Precisamos pegar na internet, de forma automática, a cotação desses 3 itens e saber quanto devemos cobrar pelos nossos produtos, considerando uma margem de contribuição que temos na nossa base de dados.

[Base de Dados](https://drive.google.com/drive/folders/1KmAdo593nD8J9QBaZxPOG1yxHZua4Rtv?usp=sharing)

Para isso, vamos criar uma automação web:

- Usaremos o selenium
- Importante: baixar o webdriver
