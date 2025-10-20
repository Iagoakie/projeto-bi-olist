# Projeto de BI de Vendas (Portfólio) | Dataset Olist

Este repositório contém os scripts SQL para a etapa de **Modelagem de Dados** de um projeto completo de Business Intelligence, utilizando o dataset público [Brazilian E-Commerce by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

O objetivo deste projeto é demonstrar o processo de ETL (Extract, Transform, Load) e a criação de um modelo dimensional otimizado para análise de performance de vendas no Power BI.

---

## 🎯 Metodologia: Star Schema

A abordagem utilizada foi a de **Modelagem Dimensional (Star Schema)**. Em vez de carregar os dados brutos e transacionais diretamente no Power BI, os scripts neste repositório transformam os dados em um modelo limpo e performático, composto por:

* **1 Tabela Fato (FATO):** A "query central" que contém as métricas de negócio e as chaves para as dimensões.
* **3 Tabelas Dimensão (DIM):** As tabelas de contexto (Quem, O quê, Onde) que dão significado aos números da Fato.

Essa modelagem é a base para um dashboard de BI eficiente, rápido e de fácil manutenção.

---

## 🛠️ Ferramentas Utilizadas

* **Banco de Dados:** SQLite
* **IDE SQL:** DBeaver
* **Linguagem:** SQL
* **Ferramenta de BI:** Power BI
* **Controle de Versão:** Git / GitHub

---

## 📂 Estrutura dos Scripts

Os scripts SQL são responsáveis por criar as *consultas* que serão usadas como fonte de dados no Power BI:

* **`01_DIM_PRODUTOS.sql`**: Cria a dimensão de Produtos, unindo dados brutos com a tabela de tradução de categorias.
* **`02_DIM_CLIENTES.sql`**: Cria a dimensão de Clientes.
* **`03_DIM_VENDEDORES.sql`**: Cria a dimensão de Vendedores.
* **`04_FATO_ITENS_PEDIDO.sql`**: A Tabela Fato central, que consolida e agrega dados de pedidos, itens e pagamentos, criando a fonte principal de métricas (Preço, Frete, Total Pago, etc.) e chaves.

---

## 🏁 Próximo Passo

Os scripts deste repositório são a "fundação" do projeto. O próximo passo é conectar o Power BI a estas queries para criar as visualizações e o dashboard interativo de análise de vendas.

*(**[EM BREVE]** Link para o dashboard final no Behance/NovyPro)*
