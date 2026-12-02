# 📊 Análise de Dados de E-Commerce (Base Olist): Do Tratamento em Python ao Dashboard no Power BI

Projeto de análise de dados construído sobre a base pública do marketplace brasileiro **Olist** (período de **setembro de 2016 a outubro de 2018**). O objetivo é transformar dados operacionais brutos em um modelo dimensional confiável e em um dashboard executivo no **Power BI** capaz de orientar decisões de receita, sortimento, logística, pagamentos e experiência do cliente.

## Acesse o Dashboard Interativo
<iframe title="Análise de Dados de E-Commerce" width="600" height="373.5" src="https://app.powerbi.com/view?r=eyJrIjoiZTk1YjU1ZWYtNGI4ZC00YzUxLWFmN2ItNGYyNTY1MDFmNjg3IiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9" frameborder="0" allowFullScreen="true"></iframe>

**=> Clique nas setas, na parte superior esquerda do Dashboard, para navegar entre as páginas do Dashboard Interativo** 

---

## 🎯 Problema de Negócio

Marketplaces lidam com alto volume transacional, múltiplos vendedores (*sellers*), diferentes meios de pagamento e cadeias logísticas distribuídas por todo o país. Na prática, análises feitas diretamente sobre tabelas brutas costumam falhar por causa de:

* **Inconsistências e duplicidades:** registros repetidos em bases de geolocalização e múltiplas avaliações associadas ao mesmo pedido.
* **Campos incompletos ou fora de padrão:** datas armazenadas como texto, valores nulos em etapas ainda não concluídas do pedido e categorias sem tradução ou sem preenchimento.
* **Problemas de importação e modelagem no BI:** conflitos de separadores/decimais em arquivos CSV, relacionamentos ambíguos e risco de multiplicação de linhas (*fan-out* / *many-to-many*) ao cruzar fatos e dimensões.

**Perguntas-chave respondidas pelo projeto:**
1. Como evoluíram o GMV, o volume de pedidos e o ticket médio ao longo do período?
2. Quais categorias e estados concentram mais faturamento e qual o peso do frete?
3. Qual o percentual de entregas atrasadas e como ele varia por região e tempo de trânsito?
4. Como o comportamento de pagamento e os atrasos logísticos impactam a nota de avaliação dos clientes?

---

## 🗂️ Fonte de Dados e Arquitetura Dimensional

O projeto parte dos **9 arquivos CSV** da base Olist (abrangendo **99.441 pedidos**, **112.650 itens**, **103.886 registros de pagamento**, **99.224 avaliações** e **1.000.163 linhas de geolocalização**):

* `olist_orders_dataset.csv`
* `olist_order_items_dataset.csv`
* `olist_order_payments_dataset.csv`
* `olist_order_reviews_dataset.csv`
* `olist_products_dataset.csv`
* `olist_customers_dataset.csv`
* `olist_sellers_dataset.csv`
* `olist_geolocation_dataset.csv`
* `product_category_name_translation.csv`

### Modelagem em Schema Estrela (*Star Schema*)

Para garantir performance, clareza de leitura e integridade nos filtros do Power BI, os dados tratados são organizados em **tabelas fato** e **tabelas dimensão** (exportadas em `.csv` padronizado e em pasta de trabalho `.xlsx`):

| Tipo | Tabela | Granularidade | Função no Modelo |
| :--- | :--- | :--- | :--- |
| **Fato** | `fato_itens_pedido` | 1 item por pedido | Receita de produtos, frete, GMV do item, status do pedido e indicadores de prazo/atraso |
| **Fato** | `fato_pagamentos` | 1 linha por pagamento/parcela | Valor pago, modalidade (`credit_card`, `boleto`, `voucher`, `debit_card`) e parcelamento |
| **Fato** | `fato_avaliacoes` | 1 avaliação principal por pedido | Nota (`review_score` de 1 a 5), presença de comentário e datas de avaliação |
| **Dimensão** | `dim_clientes` | 1 cliente de pedido | Identificadores, prefixo de CEP, cidade e UF do cliente |
| **Dimensão** | `dim_produtos` | 1 produto | Categorias tratadas (PT/EN), quantidade de fotos, peso e volume calculado (`cm³`) |
| **Dimensão** | `dim_vendedores` | 1 vendedor | Prefixo de CEP, cidade e UF do vendedor |
| **Dimensão** | `dim_calendario` | 1 dia corrido | Chave de data (`YYYYMMDD`), ano, trimestre, mês, ano-mês e dia da semana |
| **Dimensão** | `dim_geolocalizacao` | 1 prefixo de CEP | Coordenadas agregadas (mediana de latitude/longitude), cidade e UF sem duplicidades |

---

## 🛠️ Ferramentas e Tecnologias

* **Google Colab & Python (`pandas`, `numpy`, `openpyxl`):** auditoria de qualidade de dados, conversão de datas, padronização de strings, deduplicação, engenharia de atributos (prazo, atraso, volume) e exportação em CSV e Excel.
* **Power Query & Modelagem Dimensional:** validação de tipos de dados, criação de relacionamentos `1 -> *` de filtro único e organização de tabela dedicada de medidas (`_Medidas`).
* **DAX (*Data Analysis Expressions*):** cálculo de GMV, ticket médio, variação mensal (`MoM`), taxa de atraso, tempo médio de entrega, parcelamento médio e indicadores de satisfação (`review_score`).
* **Power BI (Dashboard em 4 páginas):** visualização executiva estruturada em 16:9 com filtros dinâmicos e narrativa orientada a insights.

---

## 🔄 Etapas do Projeto

1. **Etapa 1 — Análise e Tratamento no Google Colab:**
   * Conversão de colunas temporais para `datetime` e padronização de textos (cidades e UFs).
   * Deduplicação de `olist_geolocation_dataset.csv` por prefixo de CEP para evitar explosão de linhas no modelo.
   * Tratamento de pedidos com múltiplos registros em `olist_order_reviews_dataset.csv` e preenchimento seguro de campos nulos/categorias ausentes.
   * Padronização da exportação CSV (`sep=";"`, `decimal=","`, `encoding="utf-8-sig"`) para evitar erros de leitura no Power BI.
2. **Etapa 2 — Geração de Fatos e Dimensões (CSV e Excel):**
   * Construção das tabelas fato e dimensões com chaves consistentes e tabela calendário completa.
   * Exportação dos arquivos `.csv` individuais e do arquivo consolidado `olist_modelo_estrela.xlsx`.
3. **Etapa 3 — Dashboard no Power BI e Análise de Resultados:**
   * **Página 1 — Visão Executiva:** KPIs financeiros, evolução mensal do GMV e ticket médio, ranking de categorias e distribuição por UF.
   * **Página 2 — Performance de Produtos & Vendedores:** relação entre frete e faturamento e matriz detalhada de categorias e vendedores.
   * **Página 3 — Logística & SLA de Entregas:** taxa de atrasos, tempo médio de entrega e desempenho por estado.
   * **Página 4 — Pagamentos & Satisfação do Cliente:** meios de pagamento, parcelamento e impacto dos atrasos na avaliação.

---

## 📈 Principais Resultados e Insights

* **Escala e sazonalidade:** O marketplace movimenta cerca de **R$ 15,84 milhões em GMV** (sendo ~**R$ 13,59 milhões** em produtos e ~**R$ 2,25 milhões** em frete), com forte expansão entre 2017 e 2018 e picos sazonais expressivos.
* **Peso do frete:** O frete representa cerca de **14,2%** do GMV total, exigindo atenção especial em categorias de menor valor agregado ou rotas de maior distância.
* **Concentração regional e de categorias:** Estados como **SP**, **RJ** e **MG** lideram o faturamento, enquanto categorias como `beleza_saude`, `relogios_presentes`, `cama_mesa_banho`, `esporte_lazer` e `informatica_acessorios` figuram entre as principais geradoras de GMV.
* **Comportamento de pagamento:** O **cartão de crédito** concentra cerca de **78,34%** das transações de pagamento, seguido por **boleto** (~**17,92%**), com parcelamento médio próximo de **2,85 parcelas**.
* **Logística como alavanca de satisfação:** A nota média geral é de aproximadamente **4,09**, mas cerca de **6,77%** das entregas ultrapassam a data estimada — e os pedidos atrasados apresentam queda acentuada na nota média e maior concentração de avaliações 1 estrela, tornando a previsibilidade logística uma das alavancas mais diretas para melhorar a experiência do cliente.

---
