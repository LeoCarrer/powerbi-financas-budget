# 📊 Power BI — Finanças & Budget 2024

Projeto de portfólio desenvolvido em Power BI com foco em análise financeira, acompanhamento de orçamento e uso progressivo de **DAX** — do básico ao intermediário.

---

## 📸 Prévia do Relatório

> <img width="1428" height="802" alt="image" src="https://github.com/user-attachments/assets/4f20aa7a-fb33-4a6e-8fe3-cdfa7ce592eb" />

> <img width="1428" height="802" alt="image" src="https://github.com/user-attachments/assets/b267afaa-50c8-4bb3-9a4e-b05bf31b8daa" />

> <img width="1427" height="803" alt="image" src="https://github.com/user-attachments/assets/6b259c57-7f50-43b5-890b-9953c499e072" />


---

## 🎯 Objetivo

Construir um relatório financeiro completo simulando o cenário real de uma empresa, com análise de receitas, despesas, variação orçamentária e evolução mensal ao longo de 2024.

---

## 📁 Estrutura do Repositório

```
powerbi-financas-budget/
│
├── financas_budget_2024.pbix       # Arquivo principal do Power BI
├── financas_transacoes.csv         # Dataset com 133 transações (Jan–Dez/2024)
├── financas_orcamento.csv          # Orçamento mensal por categoria
├── medidas_DAX_financas.dax        # Todas as medidas DAX comentadas
└── README.md
```

---

## 🗂️ Páginas do Relatório

### 1. Visão Geral Executiva
KPIs de receita, despesa, resultado líquido e margem operacional com evolução mensal.

### 2. Budget vs Realizado
Comparativo entre valores planejados e realizados por mês, com variação absoluta e percentual e formatação condicional de status.

### 3. Análise de Despesas
Detalhamento de gastos por categoria, subcategoria e departamento com acumulado YTD.

---

## 🧮 Medidas DAX Utilizadas

O projeto cobre 4 níveis de complexidade:

| Nível | Funções |
|---|---|
| Básico | `SUM`, `COUNT`, `DISTINCTCOUNT`, `DIVIDE` |
| Intermediário | `CALCULATE`, `FILTER`, `ALL` |
| Time Intelligence | `DATEADD`, `TOTALYTD` |
| Orçamento | Cruzamento entre tabelas de fato e orçamento |

Todas as medidas estão comentadas e explicadas no arquivo `medidas_DAX_financas.dax`.

---

## 🔧 Modelagem

- Tabela fato: `financas_transacoes`
- Tabela orçamento: `financas_orcamento`
- Tabela de datas: `dCalendario` (criada via `CALENDARAUTO()`)
- Relacionamento: `dCalendario[Date] → financas_transacoes[Data]` (1:N)

---

## 🛠️ Tecnologias

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Excel](https://img.shields.io/badge/CSV-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

---

## 👤 Autor

Feito por **Leonardo Carrer Lemos**  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/leonardo-carrer-lemos)
