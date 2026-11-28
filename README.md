# Supressão de vegetação nativa e focos de calor no bioma Pantanal

Base de dados geográficos do bioma Pantanal reunindo o **monitoramento anual da
supressão de vegetação nativa (PRODES)** e os **focos de calor detectados por
satélite**, ambos do INPE, modelada e documentada para importação direta no
PostGIS.

Trabalho da disciplina **CSI803 – Banco de Dados Geográficos** (UFOP/DECSI,
Prof. Bruno R. Monteiro) — exercício de coleta e documentação de uma base de
dados geográficos.

---

## 1. Descrição

A base cobre o bioma Pantanal (22 municípios em Mato Grosso do Sul e Mato
Grosso) e permite relacionar, no espaço e no tempo, **onde a vegetação nativa
foi suprimida** e **onde o fogo foi detectado**, cruzando com municípios,
unidades de conservação, terras indígenas e corpos d'água.

| Tabela | Geometria | SRID | Registros | Conteúdo |
|---|---|---|---:|---|
| `estado` | MultiPolygon | 4674 | 2 | UFs com área no bioma (MS, MT) |
| `municipio` | MultiPolygon | 4674 | 22 | Municípios do bioma |
| `limite_bioma` | MultiPolygon | 4674 | 1 | Limite oficial do Pantanal |
| `unidade_conservacao` | MultiPolygon | 4674 | 19 | Áreas protegidas |
| `terra_indigena` | MultiPolygon | 4674 | 8 | Áreas indígenas |
| `desmatamento_anual` | MultiPolygon | 4674 | 37.152 | PRODES, incremento anual 2001–2025 |
| `hidrografia` | MultiPolygon | 4674 | 35.061 | Máscara de corpos d'água |
| `foco_calor` | **Point** | 4674 | 8.330 | Focos de calor, ago–out/2026 |
| `classe_ocupacao` | — | — | 2 | Domínio das classes do PRODES |
| `satelite` | — | — | 20 | Domínio das plataformas orbitais |

**8 tabelas espaciais · 2 tipos geométricos · 80.595 feições**, carregadas e
validadas no PostGIS: 0 geometrias inválidas, vazias ou nulas, 0 chaves órfãs.

As contagens conferem com o WFS do INPE (`GetFeature&resultType=hits`,
consultado em 27/11/2026) e com a validação estrutural registrada em
[`docs/validacao_gpkg.txt`](docs/validacao_gpkg.txt).

---

## 2. Fonte e licença dos dados

### 2.1 INPE – TerraBrasilis (PRODES e camadas auxiliares)

- **Órgão:** Instituto Nacional de Pesquisas Espaciais (INPE) — Programa de
  Monitoramento dos Biomas Brasileiros (BiomasBR)
- **Portal:** <https://terrabrasilis.dpi.inpe.br/>
- **Downloads:** <https://terrabrasilis.dpi.inpe.br/downloads/>
- **Versão do conjunto PRODES Pantanal:** `v20260717`
- **Data de coleta:** 27/11/2026

> A página `/downloads/` é renderizada por JavaScript e não expõe os arquivos no
> HTML. As URLs usadas em `scripts/01_coleta_terrabrasilis.sh` vieram da API de
> catálogo do próprio portal
> (`https://terrabrasilis.dpi.inpe.br/business/api/v1/download/all`),
> consultada em 27/11/2026.

### 2.2 INPE – Programa Queimadas (focos de calor)

- **Órgão:** INPE — Programa Queimadas / BDQueimadas
- **Portal:** <https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/>
- **Arquivos:** <https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/mensal/Brasil/>
- **Data de coleta:** 27/11/2026
- **Recorte:** meses `202608`, `202609` e `202610`, filtrados a `bioma == 'Pantanal'`

URL, `Last-Modified`, tamanho em bytes e SHA-256 de cada arquivo estão em
[`dados/brutos/PROVENIENCIA.md`](dados/brutos/PROVENIENCIA.md).

### 2.3 Licença

Os dados estão sob **Creative Commons Atribuição-CompartilhaIgual 4.0
Internacional (CC BY-SA 4.0)**, conforme
<https://terrabrasilis.dpi.inpe.br/citacoes-e-licenca-de-uso/>.

A cláusula *CompartilhaIgual* exige que a redistribuição seja feita **sob a
mesma licença**. Por isso este repositório mantém **CC BY-SA 4.0 para os dados**
e MIT apenas para o código dos scripts — ver [`LICENSE`](LICENSE).

---

## 3. Requisitos

| Componente | Versão usada |
|---|---|
| PostgreSQL | **18.7** (x86_64-windows, msvc-19.44.35230, 64-bit) |
| PostGIS | **3.7.0** — GEOS 3.15.0, PROJ 9.8.1, GDAL/Wagyu 0.5.0 |
| GDAL/OGR (`ogr2ogr`) | **3.13.1** "Iowa City", 2026/06/01 |
| Python (coleta e preparo) | 3.9+, **apenas biblioteca padrão** (testado em 3.14.6) |

Saída exata de `SELECT postgis_full_version();`:

```
POSTGIS="3.7.0 3.7.0" [EXTENSION] PGSQL="180" GEOS="3.15.0-CAPI-1.21.0"
PROJ="9.8.1" LIBXML="2.12.5" LIBJSON="0.16" LIBPROTOBUF="1.2.1"
WAGYU="0.5.0 (Internal)"
```

O esquema usa `ST_MakeValid`, `ST_CollectionExtract` e `ST_PointOnSurface`:
**PostGIS 3.0 ou superior**.

Instruções de instalação no Windows em
[`docs/INSTALACAO.md`](docs/INSTALACAO.md).

> **Nota sobre o preparo.** A coleta e o preparo **não precisam de GDAL**: os
> scripts leem Shapefile e escrevem GeoPackage com código próprio em Python puro
> (`scripts/lib_shapefile.py` e `scripts/lib_geopackage.py`). O GDAL só é
> necessário no passo de importação para o PostGIS (`ogr2ogr`). Quem quiser pode
> importar os GeoPackages pelo QGIS em vez disso.

---

## 4. Como importar

### Passo 1 — Coletar os dados brutos

```bash
bash scripts/01_coleta_terrabrasilis.sh
python scripts/02_coleta_queimadas.py 202608 202609 202610
```

O segundo script filtra `bioma == 'Pantanal'` **durante o download**: os CSV
mensais do Brasil somam 371 MB e ultrapassariam o limite de 100 MB por arquivo
do GitHub.

### Passo 2 — Preparar (validação estrutural e GeoPackage)

```bash
unzip -o 'dados/brutos/terrabrasilis/*.zip' -d dados/brutos/terrabrasilis/extraidos
python scripts/03_preparo.py
python scripts/04_valida_gpkg.py
```

Gera `dados/tratados/pantanal.gpkg` (47,7 MB) e
`dados/tratados/pantanal_hidrografia.gpkg` (49,0 MB), ambos em EPSG:4674, com os
logs em `docs/log_preparo.txt` e `docs/validacao_gpkg.txt`.

> São dois arquivos porque, reunidas, as camadas somariam 96,6 MB — perto demais
> do limite de 100 MB por arquivo do GitHub.

### Passo 3 — Criar o banco e o esquema

> **No Windows, exporte `PGCLIENTENCODING=UTF8` antes de qualquer `psql`.** Sem
> isso o cliente assume a página de código do console (WIN1252) e a carga falha
> com `character with byte sequence 0x81 ... has no equivalent in encoding
> "UTF8"` nos nomes acentuados.

```bash
export PGCLIENTENCODING=UTF8          # no PowerShell: $env:PGCLIENTENCODING='UTF8'

createdb -U postgres pantanal
psql -U postgres -d pantanal -c "CREATE EXTENSION postgis;"
psql -U postgres -d pantanal -f sql/schema.sql
```

### Passo 4 — Carregar as camadas em *staging*

```bash
psql -U postgres -d pantanal -c "CREATE SCHEMA IF NOT EXISTS staging;"

ogr2ogr -f PostgreSQL "PG:dbname=pantanal user=postgres" \
  dados/tratados/pantanal.gpkg \
  -lco SCHEMA=staging -lco GEOMETRY_NAME=geom -lco FID=gid \
  -a_srs EPSG:4674 -overwrite -progress

ogr2ogr -f PostgreSQL "PG:dbname=pantanal user=postgres" \
  dados/tratados/pantanal_hidrografia.gpkg \
  -lco SCHEMA=staging -lco GEOMETRY_NAME=geom -lco FID=gid \
  -a_srs EPSG:4674 -append -progress
```

### Passo 5 — Mover de *staging* para as tabelas definitivas

```bash
psql -U postgres -d pantanal -f sql/carga.sql
```

Este passo aplica `ST_MakeValid`, converte nomes para `snake_case` em
português, deriva `municipio.sigla_uf` e `foco_calor.cod_municipio` por junção
espacial, corrige os defeitos de origem documentados no dicionário e descarta
geometrias nulas ou vazias.

### Passo 5b — Aplicar as restrições de integridade espaciais

```bash
psql -U postgres -d pantanal -f sql/restricoes_espaciais.sql      > docs/validacao_restricoes.txt
```

Instala as restrições **R1, R4, R8 e RT** da disciplina (aula 9) como funções de
verificação e triggers, e emite o relatório de conformidade. Roda **depois** da
carga, de propósito: um trigger por linha com consulta espacial sobre 72 mil
polígonos tornaria a carga inviável. Ver `DICIONARIO.md`, seção **B.7**.

### Passo 6 — Validar

```bash
psql -U postgres -d pantanal -f sql/validacao.sql > docs/validacao.txt
```

Todas as tabelas devem retornar `invalidas = 0`, `vazias = 0`, `nulas = 0` e
`srids = 1` — foi o resultado obtido, registrado em
[`docs/validacao.txt`](docs/validacao.txt).

### Passo 7 (opcional) — Consultas de exemplo

```bash
psql -U postgres -d pantanal -f sql/consultas.sql
```

---

## 5. Sistema de referência

**EPSG:4674 (SIRGAS 2000)** em todas as tabelas.

Justificativa: é o datum oficial do Brasil e o SRC nativo das camadas do
TerraBrasilis. Adotá-lo evita reprojetar o maior volume de dados (72 mil
polígonos).

Um detalhe relevante: as 5 camadas auxiliares trazem `.prj` com
`AUTHORITY["EPSG","4674"]`, mas **as 2 camadas do PRODES trazem `.prj` no estilo
ESRI (`GCS_SIRGAS_2000`) sem nenhum código EPSG**. O datum é o mesmo, então o
4674 é **atribuído** (`-a_srs`), nunca reprojetado (`-t_srs`) — e o script de
preparo aborta se encontrar um `.prj` declarando EPSG diferente, para não
corromper coordenadas em silêncio.

Os focos de calor chegam em lat/lon WGS 84 e são adotados como 4674 sem
transformação: a diferença entre os dois no Brasil é subcentimétrica, muito
abaixo da precisão do dado (pixel de 375 m a 2 km).

Para medidas em metros, as consultas convertem para `geography` ou reprojetam
para EPSG:31981/31982 (SIRGAS 2000 / UTM 21S e 22S).

---

## 6. Estrutura do repositório

```
pantanal-desmatamento-fogo/
├── README.md                        # este arquivo
├── DICIONARIO.md                    # dicionário de dados (seções B.1 a B.7)
├── LICENSE                          # CC BY-SA 4.0 (dados) + MIT (código)
├── sql/
│   ├── schema.sql                   # extensão, tabelas, restrições, índices
│   ├── carga.sql                    # staging -> tabelas definitivas
│   ├── restricoes_espaciais.sql     # R1, R4, R8, RT: funções + triggers
│   ├── validacao.sql                # checagens do checklist do enunciado
│   ├── teste_restricoes.sql         # testes negativos dos triggers
│   └── consultas.sql                # 7 consultas espaciais de exemplo
├── dados/
│   ├── brutos/
│   │   ├── terrabrasilis/           # 7 .zip originais do INPE (46 MB)
│   │   ├── queimadas/               # focos já filtrados ao Pantanal
│   │   └── PROVENIENCIA.md          # URL, Last-Modified, bytes, SHA-256
│   └── tratados/
│       ├── pantanal.gpkg            # 7 camadas (47,7 MB)
│       └── pantanal_hidrografia.gpkg  # hidrografia (49,0 MB)
├── scripts/
│   ├── 01_coleta_terrabrasilis.sh   # download + proveniência
│   ├── 02_coleta_queimadas.py       # download + filtro por bioma
│   ├── 03_preparo.py                # Shapefile/CSV -> GeoPackage
│   ├── 04_valida_gpkg.py            # validação estrutural independente
│   ├── 05_gera_der.py               # gera docs/der.svg
│   ├── 06_gera_omtg.py              # gera docs/omtg.svg
│   ├── lib_shapefile.py             # leitor de Shapefile/dBASE (Python puro)
│   └── lib_geopackage.py            # escritor de GeoPackage (Python puro)
└── docs/
    ├── INSTALACAO.md                # PostgreSQL + PostGIS no Windows
    ├── diagramas.md                 # DER, conceitual e fluxo de carga (Mermaid)
    ├── der.mmd                      # fonte do DER (Mermaid)
    ├── der.svg                      # DER renderizado
    ├── omtg.svg                     # esquema conceitual OMT-G
    ├── mapeamento_conceitual_fisico.md   # as 9 etapas da aula 10
    ├── log_preparo.txt              # SRC por camada, descartes, contagens
    ├── validacao_gpkg.txt           # validação das 82.051 geometrias
    ├── validacao.txt                # validação pós-carga no PostGIS
    ├── validacao_restricoes.txt     # conformidade R1/R4/R8/RT
    └── consultas_resultado.txt      # saída das 7 consultas
```

---

## 7. Como citar esta base

```
FIGUEIROA, Lucas Mendes. Supressão de vegetação nativa e focos de calor no bioma
Pantanal: base de dados geográficos. Universidade Federal de Ouro Preto,
disciplina CSI803 - Banco de Dados Geográficos, 2026.
Dados originais: INPE - TerraBrasilis (PRODES) e INPE - Programa Queimadas.
Disponível em: <https://github.com/LucasMendesFigueiroa/pantanal-desmatamento-fogo>.
```

Ao usar esta base, **cite também as fontes originais**, como exige a licença
CC BY-SA 4.0:

```
INPE - Instituto Nacional de Pesquisas Espaciais. PRODES - Monitoramento anual
da supressão de vegetação nativa, bioma Pantanal, versão v20260717.
TerraBrasilis. Disponível em: <https://terrabrasilis.dpi.inpe.br/>.

INPE - Instituto Nacional de Pesquisas Espaciais. Programa Queimadas - Focos de
calor. Disponível em: <https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/>.

ASSIS, L. F. F. G.; FERREIRA, K. R.; VINHAS, L.; MAURANO, L.; ALMEIDA, C.;
CARVALHO, A.; RODRIGUES, J.; MACIEL, A.; CAMARGO, C. TerraBrasilis: A Spatial
Data Analytics Infrastructure for Large-Scale Thematic Mapping. ISPRS
International Journal of Geo-Information, v. 8, n. 11, p. 513, 2019.
DOI: 10.3390/ijgi8110513.
```

---

## 8. Relação com o conteúdo da disciplina

| Conceito (aula) | Onde está nesta base |
|---|---|
| Arquitetura **integrada** com extensão espacial (aula 4, sl. 23) | PostgreSQL + PostGIS, não arquitetura dual |
| `CREATE EXTENSION postgis`, `spatial_ref_sys`, `geometry_columns` (aula 11) | `sql/schema.sql`, `sql/validacao.sql` |
| Tipos geométricos **tipados** via typmod (aula 11, sl. 24) | `geometry(MultiPolygon, 4674)`, `geometry(Point, 4674)` |
| Predicados topológicos e **DE-9IM** (aula 9, sl. 23, 30, 39–45) | `verifica_de9im_municipio()` lê a matriz real e confere contra as máscaras `T*F**F***` e `FT*******` |
| **Restrições de integridade espaciais R1–R11 + RT** (aula 9) | `DICIONARIO.md` **B.7** + `sql/restricoes_espaciais.sql` |
| Classes e relacionamentos **OMT-G** (aula 7) | [`docs/omtg.svg`](docs/omtg.svg) |
| **Mapeamento conceitual→físico**, 9 etapas (aula 10) | [`docs/mapeamento_conceitual_fisico.md`](docs/mapeamento_conceitual_fisico.md) |

Dois pontos vão **além** do material visto, por exigência do enunciado ou boa
prática de implementação: `ST_MakeValid` (a disciplina define a validade
geométrica em R9/R10/R11, mas não apresenta função de correção) e os **índices
GiST** (não aparecem em nenhum slide, mas a p.2 do enunciado os exige
explicitamente). O SRID **4674** é justificado pelo próprio enunciado, p.2:
*"4674 SIRGAS 2000, o datum oficial no Brasil"*.

---

## 9. Limitações conhecidas

As principais, em resumo — a lista completa, com números, está na seção B.5 do
[`DICIONARIO.md`](DICIONARIO.md):

- **`hidrografia` são polígonos, não linhas.** É a máscara de espelhos d'água do
  PRODES, não a rede de drenagem.
- **A série do PRODES não é homogênea.** Vai de 2001 a 2025 (e não "desde 2004",
  como a fonte descreve), **faltam 2012 e 2015**, e alguns anos têm 1 ou 2
  polígonos contra milhares em outros.
- **Focos de calor de satélites diferentes não são comparáveis entre si.** São 12
  plataformas, de GOES-19 (pixel ~2 km) a VIIRS (375 m). O INPE recomenda usar
  só o *satélite de referência* em séries temporais.
- **O recorte dos focos é ago–out/2026**, o pico da estação seca — não é total
  anual.
- **1.456 focos descartados: os dois produtos do INPE discordam sobre o limite
  do Pantanal.** Foram coletados 9.786 focos rotulados como `bioma='Pantanal'`
  pelo Programa Queimadas, mas 1.456 caem fora do limite do bioma adotado pelo
  PRODES — inclusive 170 em Cuiabá e 21 em Várzea Grande, que o TerraBrasilis
  não considera municípios pantaneiros. A base mantém o recorte do PRODES, que é
  o usado por todas as demais camadas.
- **`risco_fogo = -999` é sentinela de "sem dado"** (87 registros): vira `NULL`,
  e o foco é mantido.
- **Defeitos de origem corrigidos na carga e documentados:** `def_cloud` com ano
  no lugar de 0/1 (2 registros), `source` com caixa inconsistente e o erro de
  digitação `ANTIGO AMAZIONA`.
- **Defeitos de origem mantidos como vieram:** nomes de unidades de conservação
  com acentuação corrompida, e 1 polígono com `class_name` divergente de `year`.
- **Polígonos cruzam divisas municipais.** A relação município ↔ supressão é
  espacial N:N, não FK; as consultas recortam com `ST_Intersection` para não
  contar área em duplicidade.
