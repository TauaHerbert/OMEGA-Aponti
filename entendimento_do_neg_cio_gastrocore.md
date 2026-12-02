# Entendimento do negócio GastroCore

A GastroCore atua na gestão de alimentação coletiva por meio de um ERP web utilizado na governança de cozinhas corporativas/industriais, hospitalares e escolares. O negócio depende do equilíbrio entre controle de custos, conformidade sanitária e eficiência operacional na produção e distribuição de refeições.

## Como a operação funciona hoje (e onde está o gargalo)

Na operação atual, o portal já concentra o acompanhamento diário de unidades, indicadores gerais, alertas imediatos e módulos como Painel Geral, Cozinhas & Filiais, Orçamentos, Cardápio & Compras, Fichas Técnicas, Estoque & PVPS, Auditoria de Perdas, Expedição Hot Box e Modo Cozinha (KDS).

Apesar disso, no dia a dia das cozinhas parceiras, o fluxo operacional gera dados, mas eles vivem isolados:
- **Planejamento:** o nutricionista monta o cardápio no GastroCore ERP e calcula o CMV (Custo de Mercadoria Vendida) teórico com base nas fichas técnicas.
- **Produção e descarte:** a equipe pesa na balança digital o que foi descartado ao fim de cada turno (almoço, jantar, ceia), separando sobra limpa (alimento preparado que não foi servido) e resto-ingesto (alimento deixado no prato pelos comensais).
- **Suprimentos:** o almoxarifado controla a baixa de estoque e as validades (critério PEPS).

Com isso, embora os registros existam em banco PostgreSQL (Cloud SQL no GCP), planilhas e extratos CSV de balança, ainda falta uma camada analítica consolidada que cruze de forma multivariada o volume de comensais (PAX), a tipologia da cozinha, o comportamento dos insumos (fatores de correção e validade PEPS) e os tipos de desperdício (sobra limpa vs. resto-ingesto).

Desse modo, as análises costumam depender de conferências operacionais e relatórios pontuais, dificultando a identificação antecipada de padrões, sazonalidades e anomalias. Entendemos que a proposta analítica deve manter aderência às fórmulas formais da RDC 216 da ANVISA e aos parâmetros gastronômicos de fator de correção, com resultados claros e explicáveis para apoiar decisões em compras, engenharia de cardápios, ajustes de produção e metas de CMV por filial.

## Perguntas que o projeto precisa responder

- Quais padrões de consumo, cardápios e tipologias de cozinha (industrial, hospitalar ou escolar) mais distorcem o CMV e geram descarte excessivo?
- Qual a correlação entre a variação imprevista de comensais (pax) e o aumento de sobra limpa nas cubas térmicas?
- Quais categorias de insumos (carnes, hortifrúti, laticínios) acumulam as maiores perdas financeiras no pré-preparo?
- Existe sazonalidade ou dia da semana específico com picos de não-conformidade sanitária no resto-ingesto?

As metas de referência do negócio são:

- **Margem bruta operacional média:** acima de 25%
- **Taxa de resto-ingesto:** abaixo de 35g por comensal (PAX)
- **Desvio de CMV (real vs. previsto):** zerar desvios superiores a 10% do teto orçado

## Proposta de solução

A solução proposta consiste em estruturar um pipeline analítico em Python e SQL conectado a um dashboard executivo e operacional em Power BI, atuando como uma camada de inteligência integrada ao ecossistema do portal GastroCore (lab.gastrocore.cesic.com.br) sem substituir a rotina operacional já estabelecida no sistema.

O pipeline reunirá os conjuntos de dados históricos (com atualização diária), insumos e estoque (custos e validades), fichas técnicas com fatores de correção, programação semanal de cardápios com PAX, apontamentos de balança de desperdício e manifestos de transporte térmico (Hot Box), tratando categorias não padronizadas e inconsistências entre fontes para gerar uma base analítica limpa e explicável.

O acoplamento ao portal pode ocorrer por meio de tabelas/views analíticas consolidadas no banco para consumo do Power BI, com acesso via link direto ou incorporação na interface do portal conforme a conveniência da operação.

## Organização do Relatório em Power BI por Função

Para garantir que cada área encontre exatamente o que precisa com linguagem adequada ao seu papel, o relatório utilizará um cruzamento único e padronizado de dados por trás, mas organizará as visualizações em abas direcionadas aos perfis envolvidos na operação, priorizando os papéis com maior aderência analítica e mantendo clareza e facilidade de manutenção:

- **Diretoria & Financeiro:** foco em margem bruta (>25%), CMV real vs. previsto, desvios acima de 10%, perdas financeiras (R$) e comparativos entre filiais e tipologias (industrial, hospitalar e escolar).
- **Gerência Operacional:** foco no desempenho por unidade e turno (almoço, jantar, ceia), relação entre variação de PAX e sobra limpa em cubas térmicas, evolução temporal e acompanhamento das metas.
- **Nutrição & Qualidade:** foco na taxa de resto-ingesto (<35g/PAX), padrões sazonais ou dias da semana com picos de não-conformidade, revisão de fatores de correção nas fichas técnicas e aderência sanitária.
- **Estoque & Suprimentos:** foco nas perdas acumuladas no pré-preparo por categoria (carnes, hortifrúti, laticínios), controle de validades PEPS, rupturas e identificação de insumos críticos para negociação com fornecedores.

### Aba de alinhamento entre áreas

A aba de Alinhamento entre áreas reúne, em um único espaço dentro do relatório em Power BI, os cruzamentos de dados que conectam as decisões de Diretoria & Financeiro, Gerência Operacional, Nutrição & Qualidade e Estoque & Suprimentos. Em vez de cada área tomar decisões isoladas ou depender de recados soltos, a aba apresenta blocos objetivos com os números da operação e o impacto prático entre os times.

#### Como a aba funciona na prática

- **Estoque & Suprimentos → Nutrição & Qualidade:** Exibe disponibilidade de insumos, lotes próximos ao vencimento (PEPS), rupturas e variação de preço, orientando a montagem do cardápio e a revisão de fichas técnicas com fatores de correção distorcidos.
- **Nutrição & Qualidade → Gerência Operacional:** Cruza cardápio, volume de comensais (PAX), sobra limpa e resto-ingesto (meta abaixo de 35 g/PAX) para ajustar o volume de preparo e o porcionamento por turno e tipologia de cozinha.
- **Gerência & Suprimentos → Diretoria & Financeiro:** Aponta quais insumos, categorias (carnes, hortifrúti, laticínios) e unidades entregam melhor rendimento e custo de compra frente às perdas em R$, conectando a rotina aos desvios de CMV (limite de 10%) e à margem bruta (meta acima de 25%).

## Concorrentes e alternativas

Nossa solução fica dentro do ERP que a empresa já tem. Por isso compete com ferramentas externas que medem desperdício, com sistemas de gestão de restaurante e com o processo manual de hoje.

| Alternativa | O que faz | O que o projeto quer ter de diferente |
| :--- | :--- | :--- |
| Leanpath, dos EUA | Mede desperdício em cozinhas comerciais, refeitórios e hospitais. Funciona por assinatura | Cruza o descarte com estoque, custo e cardápio dentro do ERP |
| Winnw, do Reino Unido | Balança com câmera que reconhece o alimento jogado fora | Não precisa de equipamento novo, usa o que o GastroCore já registra |
| Teknisa, do Brasil | Gestão de restaurante, com estoque e custo | Aba da nutricionista e relatório para as áreas, dentro do ERP que já existe |