# Dashboard de Vendas Xbox 2024

Projeto desenvolvido como desafio da DIO, com objetivo de criar um dashboard de vendas no Excel transformando dados brutos em visualizações claras para suporte à tomada de decisão.

---

## Contexto

O dashboard simula o desempenho comercial de produtos Xbox ao longo de 2024, cobrindo consoles, acessórios e assinaturas Game Pass em todas as regiões do Brasil.

---

## Estrutura do arquivo

O arquivo `dashboard_xbox.xlsx` contém três abas:

**Dados**
Base de dados bruta com 48 transações registradas ao longo de 2024. Colunas: ID, Data, Mês, Trimestre, Produto, Categoria, Região, Vendedor, Qtd Vendida, Preço Unitário, Receita, Custo, Lucro e Margem. Os campos de Receita, Custo, Lucro e Margem são calculados por fórmulas dinâmicas.

**Resumo**
Tabelas auxiliares com SUMIF consolidando os dados por Mês, Categoria, Região e Vendedor. Essas tabelas alimentam os gráficos do dashboard.

**Dashboard**
Painel visual com fundo escuro no estilo Xbox, contendo:
- 5 KPI cards: Receita Total, Lucro Total, Unidades Vendidas, Margem Média e Qtde de Transações
- Gráfico de linha: evolução da receita mês a mês
- Gráfico de pizza: participação por categoria (Console, Acessório, Assinatura)
- Gráfico de barras horizontais: receita por região
- Gráfico de colunas: desempenho por vendedor

---

## Produtos analisados

| Produto | Categoria |
|---|---|
| Xbox Series X | Console |
| Xbox Series S | Console |
| Controle Xbox Sem Fio | Acessório |
| Headset Xbox Sem Fio | Acessório |
| Game Pass Ultimate 12m | Assinatura |
| Game Pass Ultimate 3m | Assinatura |

---

## Como reproduzir

1. Abra o arquivo `dashboard_xbox.xlsx` no Microsoft Excel (recomendado) ou LibreOffice Calc
2. Certifique-se de habilitar o conteúdo/macros se solicitado
3. Navegue até a aba **Dashboard** para visualizar o painel completo
4. Os dados podem ser editados na aba **Dados** — os gráficos e KPIs atualizam automaticamente via fórmulas

---

## Tecnologias

- Microsoft Excel / LibreOffice Calc
- Python + openpyxl (geração programática do arquivo)
- Fórmulas: SUMIF, AVERAGE, COUNTA, TEXT, IF
