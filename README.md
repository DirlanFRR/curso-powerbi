# 📦 Logística e Análise de Dados — Power BI

## 🔗 [Acesse o Relatório Online](https://app.powerbi.com/view?r=eyJrIjoiYzgyNjU4YzQtOGM0ZC00MmQwLWFhMTMtMGQxYmU3NzdlNTc3IiwidCI6Ijk0MDc0NzExLTc1MmMtNDA5My04M2ZiLTIzMGJhMzJlMTVhMSJ9)

Dashboard desenvolvido em Power BI para análise de KPIs logísticos, com foco em **custos operacionais**, **entregas** e **pedidos**. O relatório permite monitorar a performance da operação de forma visual e interativa, com filtros por ano, mês e filial.

---

## 📊 Páginas do Relatório

### 🏠 HOME
Página inicial com navegação direta para as duas grandes áreas de análise:
- **CUSTOS**
- **ENTREGAS**

---

### 💰 CUSTOS
Análise financeira da operação com os seguintes indicadores:

- **Receita Bruta:** R$ 126,98 Mi
- **Custo Total:** R$ 88,33 Mi
- **Resultado:** R$ 38,65 Mi
- **Margem Operacional por Filial** (Campinas 33%, Biguaçu 32%, Maringá 19%...)
- **Receita Bruta e Custo Total por Ano** (2017–2021)
- **Resultado por Filial**
- **Custo Total por Tipo de Veículo** (Truck, Carreta, Toco)
- **Tabela com QTD Pedidos, Receita Bruta, Ticket Médio e % Margem por Filial**

---

### 🚚 ENTREGAS
Análise de performance de entregas com os KPIs:

- **% OTIF:** 68,0%
- **% Ontime:** 68,7%
- **% Infull:** 99,0%
- **Order Cycle Time:** 6,13 dias
- **Fora do Prazo:** 44 Mil pedidos
- **Pedidos com Ocorrência:** 1.412
- **Ontime por Ano** e **Quantidade de Pedidos por Ano**
- **Pedidos com Ocorrências por Motivo** (Falta de Pedido, Preço Errado, Estab. Fechado...)
- **Pedidos com Ocorrências por Filial**
- **Mapa geográfico de distribuição de pedidos**

---

### 🌳 ÁRVORE HIERÁRQUICA
Visualização em árvore de decomposição das entregas:

- Drill-down por **Motivo → Cidade → Filial**
- Análise de pedidos **Entregues** vs **Fora do Prazo**
- Exemplo: Entregues → São Paulo → Campinas (9.209 pedidos)

---

### 🔍 PRINCIPAIS INFLUENCIADORES
Análise de fatores que influenciam o indicador **ONTIME**:

- Identifica que **Tipo de Veículo = Carreta** aumenta 1,02x a probabilidade de ONTIME ser SIM
- Comparação visual entre Truck, Carreta e Toco
- Segmentação por principais influenciadores do KPI

---

## 🗂️ Estrutura do Modelo de Dados

| Tabela | Tipo | Descrição |
|---|---|---|
| `CALENDÁRIO` | Dimensão | Tabela de datas |
| `D_CIDADE` | Dimensão | Cidades atendidas |
| `D_OCORRÊNCIA` | Dimensão | Tipos de ocorrências |
| `D_VEÍCULO` | Dimensão | Tipos de veículos |
| `F_CUSTOS` | Fato | Dados financeiros de custos |
| `F_PEDIDOS` | Fato | Dados de pedidos e entregas |
| `MEDIDAS` | Medidas DAX | Cálculos e KPIs |

---

## 🛠️ Tecnologias Utilizadas

- **Power BI Desktop**
- **DAX** — Medidas e KPIs calculados
- **Power Query (M)** — Transformação de dados

---

## 📁 Arquivo

| Arquivo | Descrição |
|---|---|
| `PROJETO_1.pbix` | Arquivo principal do relatório Power BI |

---

## 👤 Autor

**Dirlan Fernando Rodrigues**  
Projeto desenvolvido como parte do curso de Power BI — AlexLage.
