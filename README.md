# Sales Action

A Vereda Suprimentos é uma distribuidora fictícia de materiais para escritório. Na demonstração, um gestor comercial identifica vendedores abaixo da meta e escolhe um caso para registrar e acompanhar um plano de ação. O dataset fornece o histórico de vendas e metas para esse cenário. Cada vendedor é representado por um rótulo fictício e um identificador sintético.

Esta branch é o ponto de partida da demonstração. Ela inclui o projeto Power BI com o relatório e o modelo semântico, os quatro CSVs prontos e o briefing para criar o aplicativo. [PROMPT.md](PROMPT.md)

## Abrir no Power BI Desktop

Abra o projeto [Sales Action.pbip](Sales%20Action.pbip) no Power BI Desktop. Mantenha as pastas `Sales Action.Report`, `Sales Action.SemanticModel` e `data` ao lado do arquivo. O modelo importa os quatro CSVs da pasta indicada pelo parâmetro `Path`. [Projetos PBIP no Power BI Desktop](https://learn.microsoft.com/pt-br/power-bi/developer/projects/projects-overview)

1. Na primeira abertura de um clone ou após mover o projeto, selecione **Transformar dados** para abrir o Editor do Power Query.
2. Em **Página Inicial → Gerenciar Parâmetros**, selecione `Path` e informe o caminho absoluto da pasta `data`, com a barra invertida final, como `C:\repos\sales-action\data\`. O Power Query acrescenta o nome de cada CSV diretamente ao caminho. [Parâmetros no Power Query](https://learn.microsoft.com/pt-br/power-query/power-query-query-parameters)
3. Clique em **Fechar e Aplicar**. Se o relatório ainda exibir o aviso de tabelas sem dados, use **Página Inicial → Atualizar** no Power BI Desktop. Salve o projeto para manter a configuração e o cache local.

A página **Desempenho** abre com novembro de 2026 selecionado. Os filtros de competência e região atualizam os quatro indicadores, a tabela de vendedores e o gráfico regional. A tabela começa pelos menores atingimentos. No atingimento, vermelho indica desempenho abaixo de 100% e verde indica meta atingida ou superada. No desvio, vermelho indica valor negativo, verde indica valor positivo e cinza indica zero.

| Indicador | Medida DAX | Cálculo |
| --- | --- | --- |
| Vendas | `Revenue` | `SUM(FactSales[SalesAmount])` |
| Meta | `Target` | `SUM(FactTarget[TargetAmount])` |
| Atingimento | `Achievement %` | `DIVIDE([Revenue], [Target])` |
| Desvio da meta | `Gap to Target` | `[Revenue] - [Target]` |

## Publicar o modelo e criar o aplicativo

1. Com os dados carregados no Power BI Desktop, selecione **Publicar** e escolha um workspace do tipo **Pro** chamado `Sales Action`. No serviço do Power BI, confira se o relatório e o modelo semântico aparecem com o nome `Sales Action`. A publicação pelo Desktop leva os dados importados junto com as definições do projeto. [Publicar pelo Power BI Desktop](https://learn.microsoft.com/pt-br/power-bi/create-reports/desktop-upload-desktop-files) · [Publicação de projetos PBIP](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview#deploy-to-fabric-workspace)
2. Confirme com o administrador se **Fabric Apps** está habilitado para sua conta. No tenant usado na demonstração, provisionar o PostgreSQL de um novo app também exigiu habilitar **PostgreSQL database (preview)** em **Admin portal → Tenant settings**. O Power BI Pro usa hospedagem gerenciada pela Microsoft para essa experiência. [Configurações de Fabric Apps](https://learn.microsoft.com/en-us/fabric/apps/overview#tenant-admin-settings) · [Licenciamento do Power BI Pro](https://learn.microsoft.com/en-us/fabric/apps/licensing#power-bi-pro)
3. Abra esta pasta no agente de código e peça que leia o [PROMPT.md](PROMPT.md) na íntegra e crie o app em `app/`. Use sua própria conta para autorizar o conector delegado e mantenha a configuração do seu ambiente em arquivos locais ignorados pelo Git. O prompt usa os nomes `Sales Action` e `Sales Action`. Se você publicou com nomes diferentes, informe os nomes corretos ao agente. [Conectar um Fabric App a um modelo semântico](https://learn.microsoft.com/en-us/fabric/apps/connectors)
4. Após publicar o app, compare os quatro indicadores com o relatório na mesma competência. Cadastre um plano para o vendedor SP12, atualize seu status e reabra o app para conferir a persistência. Use uma conta com acesso ao app e ao modelo para o fluxo normal e uma conta sem as permissões correspondentes para conferir o bloqueio.

## Dados da demonstração

O histórico vai de **2024-12-01 a 2026-11-30**, com 24 competências completas. **Novembro de 2026** é o mês de referência para a demonstração de 4 de dezembro de 2026. Encerrar o histórico em novembro permite comparar vendas de um mês completo com a meta integral.

Cada região (Sudeste, Sul e Nordeste) tem quatro vendedores. A geração combina metas-base individuais, sazonalidade mensal, crescimento gradual e variação aleatória no atingimento, na quantidade de transações e nos valores individuais. Os perfis individuais incluem superação recorrente, desempenho próximo da meta e desempenho persistentemente abaixo dela. As vendas caem de segunda a sexta e o gerador simplifica o calendário comercial ao tratar feriados como dias comuns. Os perfis e a sazonalidade foram escolhidos para a demonstração e não foram calibrados com dados de mercado.

Os quatro CSVs em `data/` foram gerados com a seed **42** e já estão prontos para importação. Se editar os arquivos, use **Página Inicial → Atualizar** no Power BI Desktop para carregar as alterações.

Os CSVs usam UTF-8, vírgula como separador de campos, ponto decimal e duas casas para valores em BRL. As datas seguem ISO 8601. `DateKey` é uma chave inteira no formato `AAAAMMDD`. O modelo importa os valores monetários como decimal fixo usando a localidade `en-US` para interpretar o ponto decimal.

## Arquivos e granularidades

| Arquivo | Granularidade | Colunas |
| --- | --- | --- |
| `DimDate.csv` | Um dia do calendário | `DateKey`, `Date`, `Year`, `MonthNumber`, `MonthName` (em português), `YearMonth` (`AAAA-MM`), `MonthStart` (primeiro dia da competência) |
| `DimSalesperson.csv` | Um vendedor | `SalespersonID`, `SalespersonName`, `Region` |
| `FactSales.csv` | Uma transação | `SalesID`, `DateKey`, `SalespersonID`, `SalesAmount` (BRL) |
| `FactTarget.csv` | Uma meta por vendedor e competência | `SalespersonID`, `MonthStart` e `TargetAmount` (BRL) |

## Relacionamentos do modelo semântico

O modelo usa relacionamentos ativos de um para muitos, com propagação de filtro em uma direção.

- `DimSalesperson[SalespersonID]` filtra `FactSales[SalespersonID]` e `FactTarget[SalespersonID]`.
- `DimDate[DateKey]` filtra `FactSales[DateKey]`.
- `DimMonth` contém uma linha por competência derivada de `DimDate`. `DimMonth[MonthStart]` filtra `DimDate[MonthStart]` e `FactTarget[MonthStart]`. O filtro do relatório usa `DimMonth[MonthLabel]`, ordenado por `MonthStart`.

O filtro de competência alcança as vendas por meio de `DimDate` e as metas diretamente. Um filtro de dias restringe as vendas e preserva as metas integrais das competências selecionadas em `DimMonth`, inclusive quando os dias escolhidos excluem o primeiro dia do mês. Com um filtro apenas de dias, a meta mantém todas as competências no contexto. Para comparar as vendas de um mês com sua meta mensal, selecione a competência correspondente.

## Resultado da validação local

| Arquivo | Linhas de dados |
| --- | ---: |
| `DimDate.csv` | 730 |
| `DimSalesperson.csv` | 12 |
| `FactSales.csv` | 8.000 |
| `FactTarget.csv` | 288 |

O validador confirmou chaves únicas, integridade referencial, cobertura completa de 24 competências para cada um dos 12 vendedores, calendário contínuo e valores monetários válidos. Também confirmou a presença de perfis acima e abaixo da meta em pelo menos 18 competências cada e de casos abaixo e acima de 100% em novembro de 2026.

| Vendedor | Vendas | Meta | Atingimento em novembro de 2026 |
| --- | ---: | ---: | ---: |
| SP12 | R$ 51.079,56 | R$ 69.972,00 | 73% |
| SP04 | R$ 71.746,29 | R$ 82.467,00 | 87% |
| SP08 | R$ 68.172,72 | R$ 77.469,00 | 88% |
| SP11 | R$ 66.723,30 | R$ 74.970,00 | 89% |
| SP03 | R$ 82.217,10 | R$ 87.465,00 | 94% |
| SP07 | R$ 76.769,28 | R$ 79.968,00 | 96% |
| SP06 | R$ 87.465,00 | R$ 87.465,00 | 100% |
| SP10 | R$ 93.400,70 | R$ 81.218,00 | 115% |
| SP05 | R$ 109.644,21 | R$ 93.713,00 | 117% |
| SP02 | R$ 113.004,78 | R$ 94.962,00 | 119% |
| SP01 | R$ 123.975,39 | R$ 102.459,00 | 121% |
| SP09 | R$ 109.494,32 | R$ 86.216,00 | 127% |

SP12 é o candidato mais evidente para o plano de ação na demonstração, com **R$ 18.892,44** faltando para a meta. Ao todo, seis vendedores ficaram abaixo da meta, um atingiu 100% e cinco ficaram acima.

### Conferência do modelo no Power BI Desktop

A carga dos CSVs da seed 42 deve reproduzir as contagens acima e gerar 24 linhas em `DimMonth`. Use os valores abaixo para conferir o modelo nos contextos de competência, dia, região e vendedor. A seleção da região Sul deve atualizar os cartões, a tabela e o gráfico para esse recorte.

| Contexto em novembro de 2026 | Vendas | Meta | Atingimento | Desvio da meta |
| --- | ---: | ---: | ---: | ---: |
| Mês completo | R$ 1.053.692,65 | R$ 1.018.344,00 | 103,5% | +R$ 35.348,65 |
| Dias 10 a 20 | R$ 476.187,47 | R$ 1.018.344,00 | 46,8% | -R$ 542.156,53 |
| Região Sul | R$ 342.051,21 | R$ 338.615,00 | 101,0% | +R$ 3.436,21 |
| Vendedor SP12 | R$ 51.079,56 | R$ 69.972,00 | 73,0% | -R$ 18.892,44 |
