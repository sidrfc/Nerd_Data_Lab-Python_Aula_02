# Dos dados sujos aos padrões · Amazing Data IA Lab
### Aula 02 — Tratamento de Dados, Análise Exploratória e Bancos de Dados Relacionais

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen) ![Python](https://img.shields.io/badge/Python-3.x-blue) ![Pandas](https://img.shields.io/badge/Pandas-Tratamento%20de%20Dados-orange) ![SQLite](https://img.shields.io/badge/SQLite-Banco%20de%20Dados-blueviolet) ![Google Colab](https://img.shields.io/badge/Google%20Colab-Ambiente-yellow)

**UNIESP Centro Universitário**

---

## 🎯 Sobre o Projeto
Este repositório reúne os materiais, bases de dados e o notebook de análise desenvolvidos durante a **Aula 02** da trilha Nerd Data Lab (Amazing Data IA Lab). Nesta etapa, avançamos da simples leitura para um trabalho real de **Engenharia e Análise de Dados**: identificação de dados nulos (*vazios*), tratamento de inconsistências, padronização de cadastros textuais, remoção de duplicatas e exportação das tabelas limpas para um banco de dados relacional local usando **SQLite**.

Focamos na resolução dos novos desafios operacionais do **Café Tambaú**, analisando o tempo de entrega do iFood, a satisfação dos clientes através de avaliações estruturadas e o perfil socioeconômico do público cadastrado.

---

## 📂 Estrutura do Repositório
```text
📁 nerd-data-lab-aula02
 ├── 📁 base
 │    └── 📊 Cafe_Tambau_Vendas_Setembro.xlsx   # Histórico de vendas consolidado do Excel
 ├── 📁 dados
 │    ├── 📄 pedidos_setembro.csv               # Tempos de entrega e identificação de clientes
 │    ├── 📄 avaliacoes.csv                     # Feedbacks, notas de satisfação e comentários
 │    └── 📄 clientes.csv                       # Cadastro socioeconômico dos clientes do café
 ├── 🗄️ cafe_tambau.db                          # Banco de dados SQLite gerado após o tratamento
 ├── 📓 aula_dados_sujos_padroes_02.ipynb      # Notebook com a esteira de limpeza e gráficos
 └── 📄 README.md 
