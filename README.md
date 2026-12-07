# Preditive Team — Retail Analytics (`Online Retail II`)

Projeto de análise exploratória de dados, visualização e teste de hipótese sobre a base **Online Retail II**, investigando padrões de movimentação comercial, desempenho de produtos por faturamento e diferenças de ticket médio entre Reino Unido e mercado internacional.

## Integrantes e Divisão de Tarefas
- **Warleyson**: Base de dados (`dados/`), limpeza e tratamento, variáveis derivadas, estatística descritiva e gráficos exploratórios.
- **Liedson**: Perguntas de negócio, análises no notebook e teste de hipótese ($H_0$ e $H_1$, p-valor e significado prático).
- **Elcio**: Conclusões e reflexão (Python vs. planilhas e divisão da equipe), `README.md`, organização do repositório no GitHub, QA (*Reiniciar e executar tudo*) e envio final.

## Perguntas de Pesquisa
1. **Em quais dias da semana e horários o e-commerce apresenta maior movimentação comercial?**
2. **Quais produtos geram maior faturamento para a empresa?**
3. **O ticket médio dos clientes do Reino Unido apresenta diferença estatisticamente significativa em relação ao dos clientes internacionais?**

## Resumo do Projeto
- **Dados (`dados/online_retail_II.csv`):** 1.067.371 registros brutos consolidados; após limpeza de duplicatas, tratamento de nulos, filtro de vendas válidas e remoção de códigos administrativos/operacionais, restaram 776.837 linhas agrupadas em **36.610 pedidos**.
- **Análises realizadas:** Distribuição de pedidos e faturamento por dia da semana e horário, ranking de produtos por receita, análise de outliers (IQR) e comparação entre clientes do Reino Unido e internacionais com **teste *t* de Welch** ($\alpha = 0,05$).

## Conclusões e Reflexão
- **Movimentação comercial:** Maior concentração em dias úteis, com pico na **quinta-feira** (7.696 pedidos; ~£3,69 milhões), e entre **10h e 15h**, com pico às **12h** (6.130 pedidos; ~£2,66 milhões).
- **Produtos:** Maior quantidade vendida não garante maior receita; **Regency Cakestand 3 Tier** teve o maior faturamento individual (**£277.656,25**).
- **Ticket médio (UK vs. Internacional):** Clientes internacionais (8,68% da base analisada) tiveram ticket médio de **£639,11** contra **£356,55** no Reino Unido (~79,25% superior). O teste *t* de Welch ($t = -6,5779$, $p = 9,28 \times 10^{-11} < 0,05$) indicou diferença estatisticamente significativa entre as médias, sujeita às limitações da base (ausência de custos/lucratividade, presença de compras de alto volume e impossibilidade de afirmar causalidade apenas com o teste).
- **Python vs. planilhas:** Python ofereceu maior reprodutibilidade, automação e facilidade para lidar com ~1 milhão de registros e testes estatísticos em comparação a planilhas, que continuam práticas para conferências rápidas e tabelas resumidas.

## Estrutura do Repositório
- `README.md`: Documentação geral do projeto.
- `preditiva-team-retail-analytics.ipynb`: Notebook completo, comentado e executado sem erros.
- `dados/online_retail_II.csv`: Base de dados utilizada no projeto.
