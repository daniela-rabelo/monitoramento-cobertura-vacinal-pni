# Monitoramento de Cobertura Vacinal e Mortalidade Infantil Imunoprevenível (2015-2026)

## Sobre o Projeto
Este projeto apresenta uma análise estratégica sobre a cobertura vacinal infantil no Brasil e sua relação histórica com os óbitos por causas imunopreveníveis entre 2015 e 2026 (com dados preliminares de 2026).
Desenvolvido no Power BI com foco em Inteligência de Dados em Saúde e Vigilância Epidemiológica, o painel permite avaliar o cumprimento da meta oficial do Programa Nacional de Inunizações (95%) por região e por imunizante, além de monitorar o comportamento da mortalidade infantil evitável ao longo da última década.

## Perguntas de Negócio Respondidas
1. Desempenho Regional: Quais regiões do Brasil estão mais próximas ou mais distantes da meta oficial de 95% estabelecida pelo PNI?
2. Adesão por Imunizantes: Dentre as 25 vacinas monitoradas no calendário infantil, quais atingiram a meta e quais apresentam maior vulnerabilidade (queda na cobertura de reforços)?
3. Impacto Epidemiológico: Como a queda na cobertura vacinal (especialmente entre 2019 e 2021) se comportou frente à série histórica de óbitos infantis por causas evitáveis por imunização?

## Estrutura do Painel (3 Páginas)
### Página 1: Panorama Nacional e Regional (2026*)
- KPIs Principais: Meta Oficial do PNI (95%), Cobertura Média Atual (80,39%) e Média Histórica 2015-2026 (94,70%).
- Comparativo Regional: Ranking de cobertura vacinal entre Sul (84,85%), Sudeste (81,34%), Nordeste (79,77%), Centro-Oeste (79,20%) e Norte (76,78%).
  <img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/8738f7fb-9eeb-4cc4-b0b3-99bb52737105" />
  
### Página 2: Detalhamento por Imunizante (25 Vacinas)
- Filtros Dinâmicos: Segmentação interativa por Região e Vacina/Imunizante.
- Ranking de Cobertura: Formatação condicional destacando em verde os imunizantes que superaram a meta de 95% (BCG com 99,89%, Hepatite B <= 30 dias com 98,90% e Tríplice Viral - 1ª Dose com 96,09%), evitando o desafio na adesão às doses de reforço (como Pneumo 20 e Pneumo 10).
  <img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b7da49a7-72e6-48aa-804a-5aa088a5d793" />

### Página 3: Série Histórica - Cobertura Vacinal vs. Óbitos Evitáveis (2015-2026)
- Totalizador e Filtros: Monitoramento dos 384 óbitos acumulados no período por Ano e Região.
- Análise de Eixo Duplo: Cruzamento anual entre o volume de óbitos infantis (barras) e a curva percentual de cobertura vacinal (linha), destacando a queda brusca da cobertura em 2020-2021 (78,80%) e o repique de casos em 2024.
- Distribuição Regional de Óbitos: Concentração absoluta no Sudeste (150), Nordeste (84) e Norte (76).
  <img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2053a35d-b9f4-4ea0-993e-a4c2202a343d" />

## Stack Tecnológica e Metodologia (ETL)
- Fontes Oficiais: Ministério da Sáude - Plataforma Integrada de Vigilância em Saúde (IVIS/SIM) e Rede Nacional de Dados em Saúde (RNDS/PNI).
- ETL e Modelagem (Power Query & DAX): Extração, limpeza, padronização de tabelas dimensionais (d_Ano, d_Região), criação de medidas DAX e formatação condicional baseada na meta oficial de 95%.
- Visualização de Dados (Power BI Desktop): Construção de layout executivo com navegação limpa, gráficos de eixo duplo e filtros dinâmicos.

## Autora
Daniela dos Reis Rabelo
Graduada em Enfermagem/Análise de Dados em Saúde & Business Intelligence
