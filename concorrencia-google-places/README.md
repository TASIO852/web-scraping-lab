# Dados da concorrencia

> Parte do [web-scraping-lab](../README.md). Técnica: API oficial (Google Places) + PostGIS.

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Coleta de estabelecimentos por palavra-chave na API do Google Places, com geoprocessamento e exportação. |
| **Tipo** | Projeto autoral |
| **Tecnologias** | Python, requests, GeoPandas, Shapely, SQLAlchemy |
| **Como rodar** | Copie `.env.example` para `.env` com `GOOGLE_MAPS_API_KEY`, `pip install -r requirements.txt` e `python src/google_maps_scraping.py`. |
| **Segurança** | A chave do Google Maps saiu do código e foi para o `.env` local. |
| **Decisão (revisão 2026)** | Reescrever no futuro como geomarketing com dados abertos (CNPJ, Overture Maps, IBGE). |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Dados da concorrencia/
├── src/
│   └── google_maps_scraping.py      # coleta por palavra-chave na API do Google Places
├── notebooks/
│   └── google-maps-scraping.ipynb   # versão em notebook
├── .env.example                     # GOOGLE_MAPS_API_KEY
├── doc/
├── requirements.txt
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
python src/google_maps_scraping.py
```
<!-- estrutura:fim -->

---

Este código é um script Python projetado para coletar e processar dados de localização de diferentes tipos de estabelecimentos comerciais usando a API do Google Places. Ele executa as seguintes funções:

1. **Importação de Pacotes Necessários**: Importa bibliotecas como `pandas`, `geopandas`, `requests`, `json`, `shapely`, `fiona`, `pyproj`, `sqlalchemy`, `psycopg2`, e `geoalchemy2` que são usadas para manipulação de dados, requisições web, transformações geográficas, e operações de banco de dados.

2. **Definição de Palavras-Chave**: Uma lista de palavras-chave é definida, como "loja de roupa", "mecânica", "sapato", etc. Essas palavras-chave são usadas para buscar locais específicos usando a API do Google Places.

3. **Funções de Processamento de Dados**: Várias funções são definidas para realizar tarefas específicas:
    - `csv_to_point()`: Converte dados não espaciais em um GeoDataFrame e cria um arquivo de pontos.
    - `find_locations()`: Faz requisições à API do Google Places para encontrar locais com base nas palavras-chave, coletando dados como nome, ID, latitude, longitude, avaliação e tipos de estabelecimento.
    - `find_details()`: Usa o ID de cada local para fazer outra requisição à API e obter detalhes como telefone e site.
    - `join_data()`: Junta dados de localização e detalhes em um único DataFrame.
    - `main()`: Função principal que orquestra a execução das outras funções.

4. **Execução do Script para Cada Palavra-Chave**: O script é executado para cada palavra-chave definida, coletando e processando dados de locais correspondentes.

5. **Leitura e Concatenação de Arquivos CSV**: Após a execução do script principal, ele lê todos os arquivos CSV gerados, anexa uma coluna com o nome do arquivo original e os concatena em um único DataFrame.

6. **Exportação para Excel**: O DataFrame combinado é então exportado como um arquivo Excel.

Este script é útil para coletar e organizar informações geográficas e detalhes de contato de vários tipos de estabelecimentos comerciais em uma área específica. As chaves da API e as coordenadas geográficas devem ser fornecidas para que o script funcione corretamente.
