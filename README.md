<a id="topo"></a>

# ARCGISClient — Acesso programático a serviços ArcGIS

Um projeto de teste em Python demonstrando como acessar serviços **ArcGIS REST** e
**WMS** de forma programática. As operações abordadas incluem autenticação via API
Key, OAuth de usuário e credenciais de aplicação (*client credentials*), consulta de
metadados de ImageServer, exportação de tiles DEM e chamadas WMS
(`GetCapabilities` / `GetMap`).

O projeto também inclui notebooks interativos que exercitam a
**ArcGIS API for Python** (`arcgis` SDK) para testes de conexão com o portal e com
camadas de imagem (*ImageryLayer*).

Licenciado sob a [GNU General Public License v3.0](LICENSE).

---

<details>
	<summary><strong>Índice</strong></summary>
	<ul>
		<li><a href="#sec-estrutura-do-projeto">Estrutura do projeto</a></li>
		<li><a href="#sec-pre-requisitos">Pré-requisitos</a></li>
		<li><a href="#sec-inicio-rapido">Início rápido</a></li>
		<li><a href="#sec-notebooks-interativos">Notebooks interativos</a></li>
		<li><a href="#sec-executando-testes">Executando testes</a></li>
		<li><a href="#sec-visao-geral-modulos">Visão geral dos módulos</a></li>
		<li><a href="#sec-licenca">Licença</a></li>
	</ul>
</details>

---

<a id="sec-estrutura-do-projeto"></a>

## Estrutura do projeto

```
ARCGISClient/
├── src/
│   └── arcgisTest/
│       ├── __init__.py   # exportações públicas do pacote
│       ├── auth.py       # provedores de autenticação ArcGIS (API key, OAuth user, client credentials)
│       └── client.py     # cliente REST para ImageServer e WMS
├── tests/
│   ├── __init__.py
│   └── test_arcgis_auth.py   # testes unitários dos provedores de autenticação
├── examples/
│   └── example_arcgis_dem_tiles.py   # exportação de tiles DEM e chamadas WMS
├── notebooks/
│   ├── arcgis_auth_testing.ipynb   # testes de conexão via ArcGIS API for Python (GIS / ImageryLayer)
│   └── arcgis_http_testing.ipynb   # testes de chamadas REST e WMS via requests
├── docs/
├── pyproject.toml
└── README.md
```

[⬆ Voltar ao topo](#topo)

---

<a id="sec-pre-requisitos"></a>

## Pré-requisitos

| Requisito | Observações |
|---|---|
| Python ≥ 3.11 | Testado com 3.11+ |
| [UV](https://docs.astral.sh/uv/) | Gerenciador de pacotes e ambiente virtual |
| Credenciais ArcGIS | API key, OAuth token ou client credentials (portal + client_id + client_secret) |

[⬆ Voltar ao topo](#topo)

---

<a id="sec-inicio-rapido"></a>

## Início rápido

### 1. Instalar dependências

```bash
cd ARCGISClient
uv sync
```

### 2. Configurar credenciais

Crie um arquivo `.env` na raiz do repositório com as variáveis correspondentes ao
modo de autenticação desejado:

| Modo | Variáveis obrigatórias |
|---|---|
| `api_key` | `ARCGIS_API_KEY` |
| `user` | `ARCGIS_OAUTH_TOKEN` |
| `app` | `ARCGIS_PORTAL_URL`, `ARCGIS_CLIENT_ID`, `ARCGIS_CLIENT_SECRET` |

A variável `ARCGIS_AUTH_MODE` seleciona o modo (padrão: `api_key`).

### 3. Executar o exemplo

```bash
uv run examples/example_arcgis_dem_tiles.py
```

[⬆ Voltar ao topo](#topo)

---

<a id="sec-notebooks-interativos"></a>

## Notebooks interativos

Os notebooks permitem explorar e depurar o acesso aos serviços ArcGIS de forma
interativa, inspecionando respostas a cada etapa.

| Notebook | Finalidade |
|---|---|
| `arcgis_auth_testing.ipynb` | Testa conexão ao portal e à camada `ImageryLayer` via **ArcGIS API for Python** (`arcgis` SDK) |
| `arcgis_http_testing.ipynb` | Testa chamadas REST e WMS diretamente via `requests`, sem uso do SDK |

> [!WARNING]
> **Boas práticas com credenciais**
>
> - Nunca imprima valores de variáveis sensíveis do `.env`.
> - Limpe os outputs antes de commitar (`Clear All Outputs`).
> - Mantenha `.env` fora do versionamento.

[⬆ Voltar ao topo](#topo)

---

<a id="sec-executando-testes"></a>

## Executando testes

```bash
uv run pytest
```

O relatório de cobertura é impresso automaticamente. Os testes usam mocking e
**não** requerem credenciais reais.

[⬆ Voltar ao topo](#topo)

---

<a id="sec-visao-geral-modulos"></a>

## Visão geral dos módulos

### `auth.py`

Provedores de token para autenticação nos serviços ArcGIS REST:

| Classe | Descrição |
|---|---|
| `ApiKeyAuth` | Token de longa duração lido de `ARCGIS_API_KEY` |
| `UserTokenAuth` | OAuth token de usuário lido de `ARCGIS_OAUTH_TOKEN` |
| `AppTokenAuth` | Obtém e armazena em cache um token via *client credentials* (portal OAuth 2.0) |

### `client.py`

Cliente para ImageServer e WMS:

| Método | Descrição |
|---|---|
| `ArcGISImageServiceClient.service_info()` | Retorna metadados JSON do serviço ImageServer |
| `ArcGISImageServiceClient.export_image(bbox, ...)` | Exporta um tile raster (TIFF, PNG, etc.) via `exportImage` |
| `ArcGISImageServiceClient.wms_capabilities(version)` | Retorna o XML de `GetCapabilities` do WMS |
| `ArcGISImageServiceClient.wms_get_map(layers, bbox, ...)` | Retorna a imagem de um `GetMap` WMS |
| `extract_wms_layer_names(capabilities_xml)` | Extrai nomes de camadas de um documento `GetCapabilities` |

[⬆ Voltar ao topo](#topo)

---

<a id="sec-licenca"></a>

## Licença

Este projeto é licenciado sob a **GNU General Public License v3.0**.
Consulte [LICENSE](LICENSE) para o texto completo.

[⬆ Voltar ao topo](#topo)
