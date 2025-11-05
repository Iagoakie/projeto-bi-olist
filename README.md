# Análise de Vendas Olist | Projeto de Portfólio de BI End-to-End

Este projeto apresenta uma análise de Business Intelligence completa do dataset público da Olist (Kaggle), cobrindo todo o processo desde a engenharia de dados até a criação de um dashboard interativo.

## 🚀 Dashboard Interativo

Você pode acessar e interagir com o dashboard finalizado, publicado na web (o carregamento inicial pode levar alguns segundos):

**[➡️ CLIQUE AQUI PARA ACESSAR O DASHBOARD AO VIVO](https://app.powerbi.com/view?r=eyJrIjoiZDQ1OWEzODctNDViOS00MzRmLWEyYjItNzczMWZlZDFiMDliIiwidCI6ImFhNDk1ZjJjLWQzN2UtNGI1OC1hYjk1LWJmMDg3NGEzYWRiMiJ9)**

---

## 🏛️ Fluxo de Arquitetura de Dados

O projeto foi estruturado seguindo um fluxo de BI profissional, garantindo a qualidade, performance e governança dos dados.

![Fluxo de Arquitetura do Projeto Olist](Fluxo Olist (1).jpg)

---

## 🎯 Desafio de Negócio

Analisar +100.000 pedidos da Olist para gerar insights acionáveis sobre a performance de Vendas, Logística e Clientes, respondendo perguntas como:
* Qual o faturamento e ticket médio ao longo do tempo?
* Quais são as categorias de produtos mais vendidas?
* Qual o tempo médio de entrega e a taxa de pedidos atrasados?
* Quais estados possuem a pior performance logística?

## 🛠️ Ferramentas Utilizadas

* **Engenharia de Dados:** `SQL` | `SQLite` | `DBeaver`
* **Modelagem de Dados:** `Power Query` | `DAX`
* **UI/UX Design:** `Figma` | `Whimsical`
* **Visualização de Dados:** `Power BI`

## 📂 Principais Etapas do Projeto

1.  **Engenharia de Dados:** Os 8 CSVs brutos foram carregados no SQLite. A tabela FATO principal foi materializada usando SQL para otimizar a performance e corrigir bugs de lógica (como a inclusão de pedidos cancelados, que não possuíam itens).
2.  **Modelagem de Dados:** Foi implementado um Modelo Estrela (Star Schema) no Power BI, conectando a FATO a 4 Dimensões (`DIM_PRODUTOS`, `DIM_CLIENTES`, `DIM_STATUS`, `dCalendario`).
3.  **Análise (DAX):** Criação de mais de 15 medidas DAX complexas para calcular KPIs de Vendas (`Faturamento Total`, `Ticket Médio`) e Logística (`% Entregas no Prazo`, `Total Pedidos Atrasados`).
4.  **UI/UX e Visualização:** Um layout "premium" e responsivo foi prototipado no Figma e implementado no Power BI. O dashboard final é composto por 3 páginas: um Menu de navegação, um `Overview` executivo e uma análise profunda de `Logística`.

---
