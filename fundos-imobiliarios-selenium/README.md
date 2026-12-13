# Wallet de investimento

> Parte do [web-scraping-lab](../README.md). Técnica: Selenium.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Coleta de dados de fundos imobiliários no Funds Explorer com Selenium. |
| **Tipo** | Projeto autoral (esboço) |
| **Tecnologias** | Python, Selenium, pandas |
| **Como rodar** | `pip install -r requirements.txt` e `python src/main.py` a partir da raiz (exige Chrome e ChromeDriver em `drivers/`). |
| **Decisão (revisão 2026)** | Reescrever no futuro com CVM Dados Abertos e B3 COTAHIST. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Sobre o projeto

Robô que coleta dados de fundos imobiliários no site Funds Explorer: código, preço, variação e outros indicadores de cada fundo, gravados num CSV para montar uma carteira.

## Como funciona

1. Abre o Funds Explorer com Selenium.
2. Percorre a lista de fundos e extrai os campos por XPath.
3. Acrescenta cada fundo em `fundos.csv`.

## Estrutura

```text
Wallet de investimento/
├── src/
│   └── main.py       # robô de coleta
├── drivers/          # chromedriver local (fora do git: baixe a versão do seu Chrome)
├── doc/              # insumos para agentes e skills
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
python src/main.py
```

O código usa `find_element_by_xpath`, que só existe no Selenium até a versão 4.2, por isso o `requirements.txt` fixa `selenium<4.3`. O chromedriver saiu do git: baixe o da sua versão do Chrome para `drivers/chromedriver`.

## Próximos passos

Na revisão de 2026, a ideia vai ser reescrita com dados oficiais (CVM Dados Abertos e B3 COTAHIST) em vez de raspagem. Recomendar investimento é atividade regulada pela CVM: o projeto deve se limitar a organizar dados.
<!-- estrutura:fim -->
