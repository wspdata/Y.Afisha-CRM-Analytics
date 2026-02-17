# Y.Afisha — Análise de Produto, CRM e Eficiência de Marketing

## Descrição do Projeto

Este projeto tem como objetivo analisar dados de produto, vendas e marketing da Y.Afisha para apoiar decisões de alocação de orçamento e otimização de investimentos. O foco principal está na construção de métricas estratégicas de CRM e Marketing Analytics, incluindo análise de coortes, LTV, CAC e ROI.

---

## 🔎 Etapas do Projeto

### 1 - Preparação e Limpeza dos Dados

- Conversão e padronização de tipos de dados
- Tratamento de valores ausentes
- Criação de variáveis temporais (dia, semana, mês)
- Construção de coortes de aquisição

### 2 - Análise de Produto

- Usuários ativos por dia, semana e mês (DAU, WAU, MAU)
- Volume diário de sessões
- Duração média das sessões
- Frequência de retorno (retenção)

### 3 - Análise de Vendas (CRM & Monetização)

Conversão
- Tempo entre registro e primeira compra (análise por coorte)
- Identificação de janelas críticas de conversão (0d, 1d, etc.)
- Eficiência comparativa entre canais de aquisição

Comportamento de Compra
- Número médio de pedidos por cliente
- Ticket médio
- Receita acumulada por coorte

Lifetime Value (LTV)
- Cálculo do LTV por canal e por coorte
- Evolução do LTV ao longo do tempo
- Comparação entre dispositivos e origens

### 4 - Análise de Marketing

Investimentos
- Gasto total em marketing
- Distribuição por origem
- Evolução temporal dos investimentos

CAC (Custo de Aquisição de Cliente)
- CAC por origem de tráfego
- Comparação entre canais pagos

ROI (Retorno sobre Investimento)
- Relação entre LTV e CAC
- Identificação de canais rentáveis vs. deficitários
- Tempo estimado de payback

---

## Principais perguntas respondidas

- **Quando os usuários começam a comprar (conversão por coorte)?**  
  A maior parte dos usuários realiza a primeira compra **no mesmo mês** do primeiro acesso (conversão 0d/0m é majoritária). As análises de coorte mostram a queda natural de retenção com o tempo e as janelas de maior eficiência de conversão.

- **Quantos pedidos os clientes fazem e qual é o ticket médio?**  
  Os clientes geralmente fazem **1 pedido por mês**, com uma ocorrência frequente de até **10 pedidos** em períodos mais ativos. O **ticket médio** calculado no notebook foi de **US$ 5,00** por compra.

- **Quanto foi gasto em marketing e o retorno agregado?**  
  O **gasto total em marketing** no período foi **US$ 329.131,62**. A **receita total** registrada foi **US$ 252.057,20**, resultando em um **ROI agregado ≈ −23,4%** (investimento > retorno) — cálculo e série temporal de custos estão no notebook.

- **Quais fontes de aquisição são mais eficientes (CAC/ROI)?**  
  O custo por cliente e o ROI foram calculados por `source_id`. As **origens 1, 2 e 5** se destacam por apresentar eficiência substancialmente superior às demais. Ainda assim, o ROI agregado negativo indica que nem todos os investimentos foram compensados.

---

## Recomendações operacionais
  1. **Priorizar e escalar com cautela as origens 1, 2 e 5**, monitorando se a eficiência se mantém ao escalar o investimento (canary / rollout gradual).  
  2. **Reduzir ou reavaliar investimentos** em fontes com CAC elevado e ROI negativo persistente.  
  3. **Investir em retenção inicial** (onboarding, campanhas de reengajamento nos primeiros 7–30 dias) para aproveitar a janela de conversão precoce e aumentar LTV.  
  4. **Diagnosticar porque ROI agregado é negativo** — checar possíveis custos não atribuídos, problemas de atribuição, campanhas com performance degradada, ou erros de coleta/duplicidade nos dados.  
  5. **Executar testes A/B** nas campanhas e nas variantes de recomendação / experiência para confirmar causalidade antes de escalar.  
  6. **Focar em métricas complementares** (tempo de payback, retenção por coorte, ARPU e LTV por canal) antes de decisões de budget final.

---

## 📂 Conteúdo do Repositório

- y.afisha.ipynb — Notebook com o código, gráficos e análises datalhadas.

- README.md — este arquivo.

---

## Tecnologias e bibliotecas
- Linguagem: **Python**  
- Bibliotecas: **pandas**, **seaborn**, **matplotlib**, **pyplot**

---

## Contato

Willian De Souza Pereira — ws13292@gmail.com

LinkedIn: https://linkedin.com/in/willian-de-souza-pereira-b69109202


## Licença

Este repositório está disponível para estudo e demonstração. Sinta-se à vontade para clonar, adaptar e abrir *issues* com dúvidas ou sugestões.
