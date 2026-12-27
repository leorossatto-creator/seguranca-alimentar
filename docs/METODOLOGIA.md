# Metodologia do painel

Versão de 27/12/2026. Este documento descreve as fontes, as regras de cálculo, os testes e os limites de cada camada do painel. A confiança segue a linguagem calibrada do IPCC (Mastrandrea et al., 2010): *muito baixa*, *baixa*, *média*, *alta* e *muito alta*. Intervalos entre colchetes são de 95%.

## 1. Unidade e integração

A unidade é o município (645), identificado pelo código IBGE de 7 dígitos. A regionalização segue as 26 DRADS da Resolução SEDS nº 09/2026. A lista de adesões ao Sisan traz esse código, usado na ligação. A densidade de estabelecimentos chega por nome de município, e os 645 nomes foram casados com o código.

| Base | Uso | Referência temporal |
|---|---|---|
| IBGE, MUNIC 2023, bloco de Segurança Alimentar, e suplemento de 2024 | Capacidade institucional declarada | Edições de 2023 e 2024 |
| SEDS, planilha IVBP, com dados do CadÚnico (CECAD) | Pobreza, trabalho, IVBP e presença de Bom Prato | Setembro de 2026 |
| MDS/SECF, nota técnica CadInsan | Famílias em risco de insegurança alimentar grave | CadÚnico de janeiro de 2025 e PNAD Contínua do 4º trimestre de 2024 |
| MDS/Caisan, lista de adesões ao Sisan | Comprovação externa de conselho e câmara | Até 03/11/2026 |
| MDS e ESALQ/USP, desertos e pântanos alimentares | Oferta de alimentos | RAIS 2022 e Censo 2022, versão de 29/05/2025 |
| IBGE, malha municipal | Desenho dos mapas | Malha de São Paulo |

## 2. Necessidade

**CadINSAN.** O MDS ajusta um modelo na PNAD Contínua, em que a insegurança alimentar é medida diretamente, e o aplica às famílias do CadÚnico com cadastro atualizado. O resultado é a proporção de famílias em risco de insegurança alimentar grave. São Paulo tem 266.260 famílias em risco, 9,7% das 2.750.400 cadastradas, e a mediana municipal é de 6,7%. O intervalo de 95% do percentual tem largura mediana de 2,9 pontos e contém a mediana paulista em 324 municípios, o que recomenda ler os municípios pequenos junto com o número absoluto (*confiança média* no nível regional e *baixa* na posição de um município pequeno).

**IVBP.** Cada um dos três componentes (taxa de pobreza, pessoas em trabalho precarizado e pessoas que não trabalharam na semana anterior) recebe nota de 0 a 10 por normalização entre o mínimo e o máximo, e o índice é a média simples das três notas:

```
Nota = 10 × (x − mínimo) ÷ (máximo − mínimo)
IVBP = (nota de pobreza + nota de trabalho precarizado + nota de inatividade) ÷ 3
```

As faixas de 1 a 4 são os quartis estaduais. As duas notas de trabalho usam números absolutos, que se concentram na capital. Por isso a ordem dos demais municípios acompanha a taxa de pobreza (correlação de 0,99, *confiança muito alta*).

## 3. Capacidade institucional declarada (ICI-SAN)

O ICI-SAN é a média simples de seis componentes, cada um com nota de 0 a 1, calculada com a mesma regra nas duas edições. Resposta ausente, “não se aplica” ou “não sabe informar” vale zero.

| Componente | Variáveis em 2023 e em 2024 | Nota |
|---|---|---|
| Órgão gestor | MSAN01 e SORG01 | Secretaria exclusiva, 1; em conjunto ou administração indireta, 0,75; setor subordinado, 0,5; sem estrutura, 0 |
| Lei | MSAN04 e SLIG01 | Em vigor, 1; em trâmite, 0,5; não possui, 0 |
| Conselho e câmara | MSAN051C, MSAN11 e SLIG051C, SLIG13 | Média entre conselho (ativo, 1; inativo, 0,5) e câmara intersetorial (existe, 1) |
| Plano | MSAN15 e SLIG02 | Sim, 1 |
| Orçamento | MSAN16 e SLIG25 | Sim, 1 |
| Ações | MSAN171, 173, 179, 171311, 171312 e SACO09, 02, 11, 10, 07 | Parte de cinco ações comuns às duas edições |

A mediana estadual é de 0,267 em 2023 e de 0,217 em 2024.

**Estabilidade.** A correlação entre as duas edições é de 0,59 [0,53; 0,64], e 72% dos municípios ficam do mesmo lado da mediana. O componente mais estável é o de conselho e câmara (kappa de 0,73), e o menos estável é o orçamento (0,17). Das 66 leis que aparecem só em 2024, 47 têm data anterior a 2023, sinal de que parte da variação vem da resposta. O painel chama essa diferença de *variação declarada* e a trata como hipótese a conferir (*confiança alta*).

**Adesão ao Sisan.** A adesão exige conselho e câmara instituídos e compromisso de elaborar o plano (Decreto nº 7.272/2010, art. 11) e sai em ato federal. São Paulo tem 96 municípios na lista até 03/11/2026. É a única camada de capacidade que independe da resposta da prefeitura ao IBGE. Ela comprova a existência de conselho e câmara na data da adesão, e o funcionamento atual requer conferência.

Em uma comparação nacional com 567 municípios que já haviam aderido até agosto de 2023, 91,7% [89,1; 93,8] declararam conselho e 79,4% [75,8; 82,6] declararam câmara na MUNIC de 2023. A ausência dos três componentes do Sisan nas duas edições ocorreu em 3,9% [2,4; 5,8] deles. Uma resposta negativa isolada, portanto, pede conferência, e a ausência repetida nas duas edições é um sinal firme (*confiança alta*).

## 4. Descompasso entre necessidade e capacidade

O município é classificado em uma matriz de dois eixos. A necessidade é alta quando o IVBP está nas faixas 3 ou 4, ou quando o CadINSAN está na mediana paulista ou acima dela. A estrutura é frágil quando o ICI-SAN está abaixo da mediana estadual da edição escolhida. O grupo *descompasso crítico* reúne necessidade alta e estrutura frágil.

**Núcleo confirmado.** Para cada edição da MUNIC foram feitas 5.000 simulações que variam os pesos dos seis componentes (de 0,5 a 1,5), os cortes (do percentil 40 ao 60) e o erro amostral do CadINSAN. O núcleo reúne os 22 municípios que ficam críticos nas duas medidas de necessidade em 90% ou mais das simulações de 2023 e também de 2024 (*muito provável*). Um deles, Mariápolis, aderiu ao Sisan em 30/04/2025.

A seleção é conservadora: um município fora do núcleo pode ter necessidade alta e estrutura frágil.

## 5. Oferta de alimentos

**Densidade.** Estabelecimentos por 10 mil habitantes nos 645 municípios, separados entre os que vendem sobretudo alimentos in natura e minimamente processados (*saudáveis*) e os que vendem sobretudo ultraprocessados (*não saudáveis*). Os valores foram lidos no BI da plataforma federal em 27/12/2026. A média estadual ponderada pela população é de 19,1 e de 13,7, igual à do BI.

**Desertos e pântanos.** O estudo federal cobre 91 cidades com mais de 300 mil habitantes, 25 delas paulistas, em hexágonos de cerca de 0,1 km². A regra foi refeita nos 145 mil hexágonos e reproduz a classificação oficial sem erro:

```
Deserto: estabelecimentos saudáveis a até 15 min a pé ÷ moradores do hexágono × 1.000 ≤ 5
Pântano: estabelecimentos não saudáveis a até 15 min a pé ÷ moradores do hexágono × 1.000 > 15
```

Nas 25 cidades, 7,77 milhões de pessoas vivem em desertos (31,9%) e 5,46 milhões em pântanos (22,4%). As somas por cidade coincidem com as do BI federal.

**Sensibilidade.** O divisor oficial é a população do próprio hexágono, e os estabelecimentos atendem também os vizinhos. O teste abaixo mantém a mesma parcela da população (31,9%) e troca a medida:

| Medida | Coincide com a oficial | Baixa renda no grupo | Favela no grupo |
|---|---|---|---|
| Regra oficial | 100% | 38,7% | 74,5% |
| Estabelecimentos por morador em um raio de 650 m | 81,6% | 39,9% | 65,8% |
| Número de estabelecimentos ao alcance, sem dividir | 74,6% | 36,3% | 54,8% |

A maior presença da baixa renda nos desertos aparece nas três medidas (*confiança alta*). A concentração nas favelas também aparece nas três, com tamanho que depende da definição (*confiança média*). A RAIS registra apenas o comércio formal, e feirantes, ambulantes e mercadinhos sem registro ficam fora da conta.

**Relação com as outras camadas.** Nos 645 municípios, a densidade de estabelecimentos saudáveis tem correlação de −0,05 [−0,12; 0,03] com a pobreza e de 0,04 [−0,04; 0,12] com o ICI-SAN de 2024. Por isso a oferta aparece em capítulo próprio, separada da matriz de descompasso.

## 6. Regiões (IRD)

A agregação por DRADS usa a fórmula ponderada por porte de Queiroz (2024, §6.3.5.5), com pesos de 1 a 7 conforme a faixa populacional do IBGE:

```
IRD = [ Σ (peso × ICI-SAN) × 2 ] ÷ número de municípios
```

O IRD expressa capacidade ponderada pela escala populacional e ultrapassa 1 por construção. O peso médio de porte acompanha 80% da sua variação entre as DRADS. Para comparar regiões na escala do índice, o ICI-SAN médio é mais direto.

## 7. Limites de uso

A capacidade é declarada pela prefeitura e mede existência informada, sem alcançar o funcionamento. As correlações descrevem associação entre municípios e não estimam efeito de política. O CadINSAN vale para o público do CadÚnico. Desertos e pântanos existem apenas para as 25 cidades cobertas, e a cor cinza nos demais municípios indica ausência de dado. As bases têm datas diferentes, listadas na seção 1.

Decisão sobre um município específico requer conferência prévia com a prefeitura e com a DRADS.

## Referências

BRASIL. Decreto nº 7.272, de 25 de agosto de 2010.

BRASIL. Ministério do Desenvolvimento e Assistência Social, Família e Combate à Fome (MDS). *CadInsan: indicador de risco de insegurança alimentar municipal a partir dos dados do CadÚnico*. Nota técnica. Brasília: MDS, 2026.

BRASIL. MDS; ESALQ/USP. *Mapeamento dos desertos e pântanos alimentares*. Plataforma Alimenta Cidades, 2025. <https://alimentacidades.digital/>

IBGE. *Pesquisa de Informações Básicas Municipais (MUNIC) 2023*. Rio de Janeiro: IBGE.

IBGE. *Pesquisa de Informações Básicas Municipais (MUNIC): Suplemento de Segurança Alimentar 2024*. Rio de Janeiro: IBGE, 2025.

MASTRANDREA, M. D. et al. *Guidance note for lead authors of the IPCC Fifth Assessment Report on consistent treatment of uncertainties*. IPCC, 2010.

QUEIROZ, L. R. *Evolução da capacidade institucional de enfrentamento às mudanças climáticas na região metropolitana de São Paulo entre 2013 e 2020*. Tese (Doutorado em Ciência do Sistema Terrestre). São José dos Campos: INPE, 2024.

SÃO PAULO (Estado). Secretaria de Desenvolvimento Social. Resolução SEDS nº 09, de 2 de março de 2026.
