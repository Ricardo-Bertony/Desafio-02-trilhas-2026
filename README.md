# Desafio Trilhas — Análise Demográfica Étnico-Racial (Censo IBGE 2022)

**Autor:** Ricardo Bertony Serejo Serra Filho  

---

## Estrutura do Repositório
* `dados/Tabela_04_Pop_resid_por_cor_ou_raca_e_pessoas_indigenas_2022_MU.xlsx` — Base original do IBGE, mantida sem alterações.
* `analise_censo_2022.ipynb` — Notebook executado e comentado com tratamento, análises, gráficos e teste de hipótese.

---

## 1. A Base Escolhida
Utilizamos a **Tabela 4 do Censo Demográfico 2022 (IBGE)** (*População residente por cor ou raça e total de pessoas indígenas, segundo os Municípios*), contendo **5.570 municípios** e 16 variáveis. A escolha se deve à confiabilidade oficial, abrangência nacional e à presença do código IBGE de 7 dígitos, que permite derivar as Grandes Regiões sem depender de bases externas.

## 2. Perguntas Investigadas e Contexto de Negócio
Para apoiar gestores públicos no planejamento de políticas de equidade racial, educação e saúde indígena, investigamos:
1. **Como a composição étnico-racial se distribui entre as 5 Grandes Regiões do Brasil?** *(Direciona investimentos regionais conforme o perfil demográfico local.)*
2. **Qual é o impacto do novo critério do Censo 2022 (*"se considera indígena"* em localidades indígenas) na contagem municipal?** *(Evita subnotificação no dimensionamento de serviços da FUNAI e SESAI.)*
3. **Há diferença estatisticamente significativa na proporção média de população negra (pretos + pardos) entre os municípios do Nordeste e do Sul?** *(Valida se a disparidade regional é estrutural ou fruto de casos isolados.)*

## 3. Preparação dos Dados
* **Estrutura:** Remoção das 8 linhas iniciais de cabeçalho mesclado (`skiprows=8`), da linha final de fonte e padronização dos nomes das colunas.
* **Tipagem:** Limpeza de espaços em branco usados como separadores de milhar e substituição de hífens (`-`) por `0` antes da conversão para inteiro.
* **Engenharia de atributos:** Extração da `regiao` pelo primeiro dígito do código IBGE, cálculo de `pct_negra` (`pct_preta + pct_parda`) e criação de `dif_indigena_quesito` (`abs_indigena_total - abs_indigena`).

## 4. Análise
As perguntas foram respondidas por meio de agregações por região (`groupby`), somatórios comparativos do critério indígena e testes estatísticos inferenciais aplicados sobre os 5.570 municípios. Todo o código comentado, saídas tabulares e gráficos encontram-se no notebook `.ipynb`.

## 5. Estatística e Visualizações
* **Perfil Regional:** Norte (**76,42%**) e Nordeste (**73,41%**) lideram a média municipal de população negra, seguidos por Centro-Oeste (**63,02%**) e Sudeste (**51,31%**). O Sul apresenta o perfil inverso, com média de **73,39%** de população branca e **25,75%** de população negra.
* **Recorte Indígena:** A inclusão do quesito *"se considera indígena"* elevou o total nacional de **1.227.642** para **1.694.836** pessoas (**+467.194** ou **+38,06%**), impactando **1.371 municípios** — com destaque para Manaus-AM (+52.837) e Salvador-BA (+23.320).
* **Visualizações:** Boxplots evidenciaram o deslocamento completo das distribuições regionais, enquanto gráficos de barras destacaram os municípios mais impactados pela metodologia.

## 6. Teste de Hipótese
* **Hipóteses ($\alpha = 0,05$):** $H_0: \mu_{\text{Nordeste}} = \mu_{\text{Sul}}$ vs. $H_1: \mu_{\text{Nordeste}} \neq \mu_{\text{Sul}}$ para a proporção municipal de população negra (`pct_negra`).
* **Resultados:** Nordeste ($n = 1.794$, média = **73,41%**, DP = 10,54%) vs. Sul ($n = 1.191$, média = **25,75%**, DP = 12,98%).
* **Estatísticas:** Teste *t* de Welch com $t = 105,69$ e **$p\text{-valor} < 0,0001$** (confirmado pelo teste não-paramétrico Mann-Whitney U, $p < 0,0001$). Rejeita-se $H_0$: a diferença média de **47,66 pontos percentuais** é estatisticamente significativa.

## 7. Conclusões
1. O Brasil apresenta forte polarização demográfica regional, exigindo políticas públicas territorializadas em vez de metas nacionais homogêneas.
2. O critério ampliado de autodeclaração indígena do Censo 2022 foi decisivo para revelar mais de 467 mil pessoas em áreas indígenas que não seriam captadas apenas pelo quesito tradicional de cor ou raça.
3. A disparidade étnico-racial entre municípios nordestinos e sulistas é consistente em toda a distribuição municipal.

## 8. Reflexão
* **Python vs. Planilha:** Tratar 5.570 linhas com cabeçalhos multinível, limpar strings numéricas com espaços ocultos, mapear códigos do IBGE e rodar testes de hipótese (`scipy.stats`) e visualizações em lote foi muito mais rápido, seguro e reproduzível em Python do que manualmente em planilhas.
* **Divisão do trabalho:** Projeto desenvolvido integralmente de forma individual (membro único), cobrindo organização do repositório, limpeza de dados, análise exploratória, visualizações, inferência estatística e documentação.
