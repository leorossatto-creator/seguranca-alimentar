# Segurança alimentar e nutricional nos municípios paulistas

Painel com mapas dos 645 municípios de São Paulo e das 26 DRADS sobre necessidade, capacidade institucional declarada, oferta de alimentos e presença do Estado.

**[Abrir o painel](https://leorossatto-creator.github.io/seguranca-alimentar/)**

O painel é um arquivo único (`index.html`). Funciona no navegador do computador e do celular e também sem internet, depois de baixado.

## O que o painel mostra

| Capítulo | Pergunta | Base |
|---|---|---|
| Necessidade | Onde a fome ameaça mais? | CadINSAN (MDS), IVBP (SEDS), CadÚnico |
| Capacidade | Que estrutura a prefeitura declara ter? | MUNIC 2023 e 2024 (IBGE), adesões ao Sisan (MDS) |
| 2023 × 2024 | O que mudou nas declarações? | MUNIC 2023 e 2024 |
| Descompasso | Onde a necessidade é alta e a estrutura é frágil? | Cruzamento das anteriores |
| Oferta de alimentos | Onde há desertos e pântanos alimentares? | MDS e ESALQ/USP |
| Regiões | Como fica cada DRADS? | Agregação municipal |
| Fontes e método | De onde vem cada dado? | Todas |

## Antes de usar os números

Os dados de capacidade são **declarados** pelas prefeituras ao IBGE. Eles registram o que o município informou em cada edição e precisam de conferência com lei, ata ou plano antes de orientar decisão sobre uma cidade específica. O CadINSAN é uma **estimativa** estatística e vale para as famílias do CadÚnico. A base de desertos e pântanos registra apenas o **comércio formal**.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Painel completo |
| [`docs/METODOLOGIA.md`](docs/METODOLOGIA.md) | Fontes, regras de cálculo, testes, confiança e limites |
| [`docs/DICIONARIO.md`](docs/DICIONARIO.md) | Significado de cada coluna dos dados |
| `dados/SAN_municipios_SP.csv` | Os 645 municípios, igual ao botão “Baixar dados” do painel |
| `dados/desertos_pantanos_25_cidades_SP.csv` | População em desertos e pântanos nas 25 cidades com mais de 300 mil habitantes cobertas pelo estudo federal |

Os CSV usam ponto e vírgula como separador, vírgula decimal e codificação UTF-8.

## Datas de referência

MUNIC 2023 e suplemento de 2024; CadÚnico de setembro de 2026 (IVBP) e de janeiro de 2025 (CadINSAN); adesões ao Sisan até 03/11/2026; desertos e pântanos com RAIS 2022 e Censo 2022, na versão de 29/05/2025. Painel atualizado em 27/12/2026.
