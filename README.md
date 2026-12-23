Financiamento de Campanha, Gênero e Incumbência no Brasil (TSE 2022)

Análise quantitativa dos microdados oficiais do Tribunal Superior Eleitoral (TSE) sobre a distribuição de recursos financeiros de campanha para Deputado Federal, cruzando gênero e condição de incumbência (mandato válido obtido em 2018), desenvolvida em R.

Problema de Pesquisa

Como a condição de incumbência (disputar a reeleição com mandato atual) e o gênero impactam o volume de recursos arrecadados pelas candidaturas à Câmara dos Deputados?

Base de Dados e Metodologia

• Fonte: Repositório de Dados Eleitorais do TSE (Eleições Gerais de 2018 e 2022), extraídos via pacote electionsBR.
• Cruzamento Longitudinal: Identificação de incumbentes por meio do cruzamento relacional pelo CPF (NR_CPF_CANDIDATO) entre eleitos em 2018 e candidaturas aptas em 2022.
• Ferramentas: R (tidyverse, electionsBR, scales, ggplot2).
• Rigor Estatístico: Uso de mediana e intervalo interquartil (Q25–Q75) em vez de média aritmética, evitando distorções causadas por campanhas atípicas de altíssimo orçamento.

Principais Achados e Leitura Crítica

• Abismo da incumbência: Ter mandato multiplica a mediana de financiamento em mais de 30 vezes — saltando de R$ 57,0 mil (homens) e R$ 72,4 mil (mulheres) entre desafiantes para R$ 2,15 milhões (homens) e R$ 2,53 milhões (mulheres) entre quem já detém mandato.
• Sub-representação estrutural: Embora as medianas intragrupo sejam próximas, o grupo de detentores de mandato é majoritariamente masculino, o que mantém a concentração absoluta de recursos e poder político nas mãos dos homens.
• Nota metodológica: Métricas agregadas de receita recebida não capturam desigualdades qualitativas na disputa (como apoio partidário efetivo, tempo de propaganda e candidaturas sem estrutura real).

Arquivos do Repositório

• analise_financiamento_tse.R — Script completo de extração, cruzamento longitudinal, cálculo de quartis e visualização.
• financiamento_genero_mandato_r.png — Visualização final em alta resolução.
