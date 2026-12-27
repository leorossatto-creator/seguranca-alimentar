# Dicionário dos dados

## `dados/SAN_municipios_SP.csv`

Uma linha por município, 645 linhas. Percentuais em proporção (0,15 = 15%).

| Coluna | Significado |
|---|---|
| `cod_ibge`, `municipio`, `drads`, `porte_pnas` | Código IBGE de 7 dígitos, nome, DRADS e porte da PNAS |
| `populacao`, `pessoas_pobreza`, `pct_pobreza` | População e pessoas em pobreza no CadÚnico, conforme a planilha IVBP de setembro de 2026 |
| `trabalho_precarizado`, `nao_trabalhou` | Pessoas em trabalho precarizado e pessoas que não trabalharam na semana anterior (CadÚnico) |
| `ivbp`, `ivbp_faixa` | Índice de 0 a 10 e quartil estadual, de 1 (menor) a 4 (maior vulnerabilidade) |
| `ivbp_porte`, `ivbp_faixa_porte` | O mesmo índice recalculado dentro de cada porte |
| `bom_prato` | Presença do programa no município |
| `ici_san_2023`, `ici_san_2024` | Capacidade institucional declarada, de 0 a 1, com a regra comum às duas edições |
| `orgao_*`, `lei_*`, `conselho_*`, `plano_*`, `orcamento_*`, `acoes_*` | Nota de 0 a 1 de cada componente em cada edição |
| `grupo_ivbp_*`, `grupo_cadinsan_*` | Grupo na matriz de necessidade e capacidade, com cada medida de necessidade |
| `prioridade_maxima_*` | Faixa 4 do IVBP, ICI-SAN no quartil inferior e sem Bom Prato |
| `variacao_declarada` | ICI-SAN de 2024 menos o de 2023 |
| `classe_confianca` | Quanto a classificação como crítico resiste às duas edições e às simulações |
| `ici_san_2023_original` | Índice na pontuação usada na primeira versão do painel |
| `cadinsan_pct`, `cadinsan_familias` | Proporção e número de famílias do CadÚnico em risco de insegurança alimentar grave |
| `cadinsan_pct_sem_pbf`, `cadinsan_familias_sem_pbf` | O mesmo, no cenário simulado pelo MDS sem o Bolsa Família |
| `familias_cadastradas` | Famílias com cadastro atualizado, base do CadINSAN |
| `medidas_criticas_*` | Em quantas das duas medidas de necessidade o município é crítico (0 a 2) |
| `adesao_sisan` | Data da adesão ao Sisan. Vazio indica que o município não consta na lista até 03/11/2026 |
| `lojas_saudaveis_10mil`, `lojas_nao_saudaveis_10mil` | Estabelecimentos por 10 mil habitantes |
| `pct_pop_desertos`, `pct_pop_pantanos` | População em desertos e em pântanos, nas 25 cidades cobertas |
| `pct_baixa_renda_desertos`, `baixa_renda_em_desertos` | Proporção e número de pessoas de baixa renda em desertos |

## `dados/desertos_pantanos_25_cidades_SP.csv`

Uma linha por cidade, 25 linhas. Somas dos hexágonos do estudo federal, com população do Censo 2022.

| Coluna | Significado |
|---|---|
| `cod_ibge`, `municipio` | Código IBGE de 7 dígitos e nome |
| `populacao_estudo` | Moradores dos hexágonos da cidade |
| `pop_desertos`, `pct_desertos` | Moradores em desertos, em número e proporção |
| `pop_pantanos`, `pct_pantanos` | Moradores em pântanos, em número e proporção |
| `baixa_renda_desertos`, `pct_baixa_renda_desertos` | Pessoas do CadÚnico com renda por pessoa de até meio salário mínimo que vivem em desertos, em número e em proporção da baixa renda da cidade |
| `favela_desertos`, `pct_favela_desertos` | Moradores de favela em desertos, em número e em proporção. Vazio quando o estudo não registra moradores em favela |
