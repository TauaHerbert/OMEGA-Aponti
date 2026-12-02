# OMEGA-Aponti
Projeto de dados - Grupo OMEGA

### Integrantes:
*``Tauã Herbert`` - ``Alexandre Barbosa`` - ``Julio Cesar`` - ``Jefferson Araujo`` - ``Eliton Gabriel``* 

# 🍽️ GastroCore Analytics — Camada de Inteligência para Alimentação Coletiva

Projeto de engenharia e análise de dados desenvolvido para atuar como camada analítica integrada ao ecossistema do **GastroCore ERP** (`lab.gastrocore.cesic.com.br`). A solução consolida dados operacionais de cozinhas corporativas/industriais, hospitalares e escolares para equilibrar controle de custos, conformidade sanitária e eficiência na produção de refeições.

---

## 📌 Visão Geral do Negócio

A operação de alimentação coletiva depende do controle rigoroso entre planejamento de cardápios, gestão de insumos e redução de desperdícios. Embora o portal GastroCore já centralize módulos operacionais — como *Painel Geral, Cozinhas & Filiais, Orçamentos, Cardápio & Compras, Fichas Técnicas, Estoque & PVPS, Auditoria de Perdas, Expedição Hot Box* e *Modo Cozinha (KDS)* —, os dados gerados no dia a dia permanecem isolados por etapa:

- **Planejamento:** O nutricionista monta o cardápio no ERP e calcula o CMV teórico com base nas fichas técnicas.
- **Produção e Descarte:** A equipe pesa na balança digital o descarte ao fim de cada turno (almoço, jantar, ceia), separando **sobra limpa** (alimento preparado não servido) e **resto-ingesto** (alimento deixado no prato pelos comensais).
- **Suprimentos:** O almoxarifado controla baixas de estoque e validades sob o critério **PEPS** (Primeiro que Entra, Primeiro que Sai).

### O Gargalo Atual
Os registros existem em banco **PostgreSQL (Cloud SQL no GCP)**, planilhas e extratos CSV de balanças, mas carecem de uma camada analítica que cruze de forma multivariada o volume de comensais (**PAX**), a tipologia da cozinha, o comportamento dos insumos (fatores de correção e validades) e os tipos de desperdício. Sem essa consolidação, a gestão depende de conferências pontuais, dificultando a identificação antecipada de anomalias e sazonalidades.

---

## 🎯 Perguntas de Negócio

O projeto foi estruturado para responder a quatro questões centrais da operação:

1. **CMV e Descarte:** Quais padrões de consumo, cardápios e tipologias de cozinha (industrial, hospitalar ou escolar) mais distorcem o CMV e geram descarte excessivo?
2. **Previsibilidade de Demanda:** Qual a correlação entre a variação imprevista de comensais (PAX) e o aumento de sobra limpa nas cubas térmicas?
3. **Perdas no Pré-preparo:** Quais categorias de insumos (carnes, hortifrúti, laticínios) acumulam as maiores perdas financeiras no pré-preparo?
4. **Conformidade Sanitária:** Existe sazonalidade ou dia da semana específico com picos de não-conformidade sanitária no resto-ingesto?

---

## 📊 Metas de Referência (KPIs)

Todas as análises mantêm aderência às fórmulas formais da **RDC 216 da ANVISA** e aos parâmetros gastronômicos de fator de correção, monitorando os seguintes alvos:

| Indicador | Meta de Referência |
| :--- | :--- |
| **Margem Bruta Operacional Média** | Acima de **25%** |
| **Taxa de Resto-ingesto** | Abaixo de **35g por comensal (PAX)** |
| **Desvio de CMV (Real vs. Previsto)** | **Zerar** desvios superiores a **10%** do teto orçado |

---

## 🛠️ Arquitetura e Proposta de Solução

A solução estrutura um pipeline analítico em **Python** e **SQL** conectado a um dashboard executivo e operacional em **Power BI**, sem substituir a rotina já estabelecida no ERP.

- **Ingestão e Tratamento (ETL):** Consolidação diária de dados históricos, insumos/estoque (custos e validades), fichas técnicas (fatores de correção), programação semanal de cardápios (PAX), apontamentos de balança e manifestos de transporte térmico (*Hot Box*), padronizando categorias e tratando inconsistências entre fontes.
- **Armazenamento e Acoplamento:** Criação de tabelas e *views* analíticas consolidadas no PostgreSQL (GCP) para consumo direto pelo Power BI.
- **Disponibilização:** Acesso integrado ao portal GastroCore via link direto ou incorporação (*embed*) na interface.

---

## 📈 Organização do Relatório em Power BI

Utilizando uma base única e padronizada, o dashboard é segmentado em abas direcionadas às necessidades de cada perfil da operação:

- **Diretoria & Financeiro:** Margem bruta (>25%), CMV real vs. previsto, desvios acima de 10%, perdas financeiras (R$) e comparativos entre filiais e tipologias (industrial, hospitalar e escolar).
- **Gerência Operacional:** Desempenho por unidade e turno (almoço, jantar, ceia), relação entre variação de PAX e sobra limpa em cubas térmicas, evolução temporal e acompanhamento de metas.
- **Nutrição & Qualidade:** Taxa de resto-ingesto (<35g/PAX), sazonalidades e dias com picos de não-conformidade, revisão de fatores de correção nas fichas técnicas e aderência sanitária.
- **Estoque & Suprimentos:** Perdas acumuladas no pré-preparo por categoria (carnes, hortifrúti, laticínios), controle de validades PEPS, rupturas e insumos críticos para negociação com fornecedores.

### 🔄 Aba de Alinhamento entre Áreas
Para evitar decisões isoladas, o relatório conta com uma aba transversal que conecta o impacto prático entre os times:

- **Estoque & Suprimentos $\rightarrow$ Nutrição & Qualidade:** Exibe disponibilidade de insumos, lotes próximos ao vencimento (PEPS), rupturas e variação de preço, orientando o cardápio e a revisão de fichas técnicas.
- **Nutrição & Qualidade $\rightarrow$ Gerência Operacional:** Cruza cardápio, PAX, sobra limpa e resto-ingesto (<35g/PAX) para ajustar o volume de preparo e o porcionamento por turno e tipologia.
- **Gerência & Suprimentos $\rightarrow$ Diretoria & Financeiro:** Aponta quais insumos, categorias e unidades entregam melhor rendimento e custo de compra frente às perdas em R$, conectando a rotina aos desvios de CMV (limite de 10%) e à margem bruta (>25%).

---

## ⚔️ Análise Competitiva e Diferenciais

Por operar de forma nativa sobre os dados do ERP já utilizado pela empresa, a solução se diferencia de ferramentas externas de controle de desperdício, sistemas paralelos e controles manuais:

| Alternativa | O que faz | Diferencial do Projeto GastroCore |
| :--- | :--- | :--- |
| **Leanpath** *(EUA)* | Mede desperdício em cozinhas comerciais, refeitórios e hospitais por assinatura. | Cruza o descarte diretamente com estoque, custo e cardápio dentro do próprio ERP. |
| **Winnow** *(Reino Unido)* | Balança com câmera que reconhece o alimento descartado. | Dispensa a compra de hardware novo; aproveita os dados que o GastroCore já registra. |
| **Teknisa** *(Brasil)* | Sistema de gestão de restaurantes com controle de estoque e custos. | Entrega aba dedicada à nutrição e alinhamento entre áreas de forma integrada ao ERP já existente. |
