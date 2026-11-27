# Mapeamento de lineage dos servidores Azure Analysis Services

## Objetivo

Mapear o fluxo de dados desde as fontes até os modelos publicados nos servidores Azure Analysis Services (AAS) e seus consumidores, como relatórios Power BI, planilhas, aplicações e processos.

## Escopo consolidado da primeira entrega

O entendimento retomado da conversa anterior é produzir uma primeira versão da linhagem observada `servidor AAS → modelo AAS → dataset → relatório → workspace`, cruzando os logs do AAS com as bases de auditoria do Power BI.

A consolidação deve preservar IDs e nomes, primeiro e último evento observado e, quando os logs fornecerem, aplicação e visuais. Nomes adicionais de relatórios encontrados nos eventos de auditoria entram como fallback no cruzamento. As extrações estáticas de AAS podem fornecer fontes de dados, tabelas, partições, medidas, relacionamentos e datas de atualização.

Owner e frequência configurada de atualização continuam pendentes de validação. A última atualização pode estar disponível, mas não representa a frequência programada. O owner depende de um campo confiável nas bases Power BI ou de outra fonte. Custo não faz parte desta extração e exigiria fontes adicionais.

No PBIP atual, os eventos observados ficam na fato `ft_lineage`, com dimensões Gold para dataset, relatório e workspace. A página do Power BI deve mostrar o fluxo e os identificadores disponíveis, sem apresentar owner, frequência ou custo como se já estivessem confirmados.

## O que o arquivo analisado permite identificar

O arquivo `C:\Users\BRCRA0003\Downloads\saleslab-analysisservices.zip` contém definições de modelos semânticos, projetos e pipelines. A partir dele é possível construir uma primeira versão documental do lineage:

```text
Fontes de dados → consultas e tabelas dos modelos → modelos semânticos → destino AAS configurado
```

Essa análise pode identificar fontes e tabelas consultadas, medidas, relacionamentos, partições e destinos de publicação explicitamente configurados. Os vínculos devem registrar sua evidência e eventuais ambiguidades.

As configurações encontradas são um retrato do conteúdo do ZIP. Elas não comprovam que um servidor esteja ativo, que um modelo esteja atualmente publicado ou que a lista de servidores seja completa.

## Servidores AAS identificados

| Servidor | Endereço registrado | Projetos ou modelos associados nas configurações |
|---|---|---|
| salesprodbi | `asazure://southcentralus.asazure.windows.net/salesprodbi` | `brewdat`, como caminho padrão do pipeline de deploy |
| saleslabprodmarketplace | `asazure://westus.asazure.windows.net/saleslabprodmarketplace` | `BeesPartners` |
| rdigital2 | `asazure://westus.asazure.windows.net/rdigital2` | `antifraude_v2`, `b2o`, `bees_fans`, `coupons`, `donus`, `gestao_assinatura_cooler`, `meunegocio`, `mktplace`, `o2o`, `o2o_V2` |
| lab2 | `asazure://aspaaseastus2.asazure.windows.net/lab2` | `b2o_v2`, `mktplace`, `pex_comercial` |
| saleslabprodfrontline | `asazure://westus.asazure.windows.net/saleslabprodfrontline` | `bi_remuneracao`, `bonusrn_2022Q4`, `bonusrn_2023Q1`, `bonusrn_2023Q2`, `bonusrn_2023Q3`, `nps_frontline`, `rotaefetiva`, `visits` |
| devbi | `asazure://brazilsouth.asazure.windows.net/devbi` | `ciclo_importacao_demanda`, `cobertura`, `nps_bricks`, `volume_canais_2.0_`, `volume_historico` |
| saleslabprodrevenue | `asazure://westus.asazure.windows.net/saleslabprodrevenue` | `cobertura` |
| rdigital | `asazure://brazilsouth.asazure.windows.net/rdigital` | `cooler`, `cooler_bricks` |
| matinal3 | `asazure://westus.asazure.windows.net/matinal3` | `gestao_diaria`, `matinal`, `novo_matinal` |
| bitelesalesanalysis | `asazure://brazilsouth.asazure.windows.net/bitelesalesanalysis` | `pex_comercial`, `sellinsellout` |

Os servidores constam como destinos em arquivos `.smproj`, exceto `salesprodbi`, que aparece como destino padrão em `brewdat_deploy_aas_te2.yml`. Alguns projetos têm configurações para mais de um servidor; isso pode refletir ambientes distintos ou configurações antigas. Outros modelos não têm destino AAS explícito no material analisado.

## Limitação: consumidores

Um projeto configurado para publicar um modelo no AAS não é necessariamente um consumidor desse servidor. O consumidor é o relatório, planilha, aplicação ou processo que consulta o modelo publicado.

O ZIP não permite identificar de forma completa e confiável este trecho:

```text
AAS / modelo publicado → relatórios Power BI, Excel, aplicações e processos consumidores
```

As conexões dos consumidores podem estar em configurações e repositórios externos. A existência de uma configuração de deploy também não comprova publicação ou uso atual.

## PBIP criado para observar consumidores

O PBIP foi criado pelo assistente e está em `C:\Ambev\gov\aas_lineage\lineage-aas-powerbi` (visível neste ambiente em `/mnt/c/Ambev/gov/aas_lineage/lineage-aas-powerbi`). O projeto contém `Lineage AAS.pbip`, um relatório, um modelo semântico e `lineage_aas.sql`.

### Parâmetros de conexão usados pelo PBIP

Conector: **Azure Databricks** (Power BI Desktop → Obter dados).

| Campo | Valor |
|---|---|
| Host / Server hostname | `adb-1820723078635205.5.azuredatabricks.net` |
| HTTP Path | `/sql/1.0/warehouses/b8a3a51029132a09` |
| Catalog | `brewdat_uc_saz_prod` |
| Database/Schema inicial | não definido no conector; a consulta usa nomes totalmente qualificados |
| Autenticação | não há credenciais gravadas no PBIP; usar o método corporativo autorizado para o workspace/warehouse |

O modelo usa `Databricks.Catalogs(...)` com esses valores e executa `lineage_aas.sql` via `Value.NativeQuery`. A consulta lê `brz_saz_technology_analysis_services_engine.br_log` e tabelas de `gld_saz_technology_auditoria_acessos`.

A consulta usa o catálogo `brewdat_uc_saz_prod` e relaciona:

- logs do Azure Analysis Services em `brz_saz_technology_analysis_services_engine.br_log`;
- eventos de auditoria do Power BI em `gld_saz_technology_auditoria_acessos.activity_events`;
- dimensões de datasets, relatórios e workspaces.

O lineage observado é agrupado por servidor, modelo AAS, `DatasetId` e `ReportId`, com primeira e última ocorrência AAS. O relatório e o workspace recebem nomes e atributos pelas tabelas de auditoria e dimensões. A consulta filtra os eventos AAS para os últimos 30 dias e o próprio SQL informa que o resultado não representa o inventário completo. Ele mostra consumo observado nos logs disponíveis, não todos os relatórios configurados nem consumidores que não geraram eventos nesse período.

### PBIP atual e visual criado

O projeto atual indicado pelo usuário está em `C:\Ambev\gov\aas_lineage\pbip` (ambiente: `/mnt/c/Ambev/gov/aas_lineage/pbip`) e se chama `aas_lineage.pbip`. Foi criada a página **Linhagem observada** com duas tabelas visuais:

1. **Fluxo observado:** servidor AAS, modelo, nome do dataset, aplicações, relatório, workspace e primeiro/último evento AAS.
2. **IDs, visuais e evidência de auditoria:** IDs de dataset, relatório e workspace, visual IDs, grupo/geografia do workspace, último evento da auditoria e a origem do cruzamento (logs AAS `br_log` + auditoria Power BI `activity_events` e dimensões).

O modelo foi ampliado para agregar `properties.application_name` e `VisualId` do contexto AAS por combinação de servidor, modelo, dataset e relatório. Visual IDs e aplicações são evidências agregadas observadas; não significam que todos os visuais ou aplicações estejam cobertos. A definição PBIP ainda precisa ser aberta e validada no Power BI Desktop pelo usuário. As duas tabelas não incluem owner, frequência de atualização nem custo, pois esses atributos não estão confirmados na consulta atual.

### Refatoração para fato e dimensões

Para reduzir o trabalho da consulta e normalizar o modelo, o PBIP foi separado em:

- **Fato `ft_lineage`:** chaves de servidor, modelo, dataset, relatório e workspace; aplicações e visual IDs agregados; primeiro/último evento AAS; último evento de auditoria recente e origem da evidência.
- **Dimensões `dim_dataset`, `dim_report` e `dim_workspace`:** leitura das dimensões Gold já materializadas, com nomes, datas de ciclo de vida/último acesso e atributos de workspace.
- **Servidor AAS e modelo AAS:** permanecem como atributos na fato `ft_lineage`. Na abertura do projeto, o Power BI rejeitou o relacionamento com a dimensão calculada `dim_aas_model` por ID de coluna inválido; para remover essa causa de falha, retirei as duas dimensões AAS calculadas e seus relacionamentos. O visual agora lê servidor e modelo diretamente da fato.

Permanecem as relações 1:* de `dim_dataset`, `dim_report` e `dim_workspace` para `ft_lineage`. Os visuais buscam nomes e atributos descritivos nessas dimensões e IDs/datas de observação na fato.

A consulta da fato mantém a janela AAS de 30 dias e também restringe `__insert_utc_ts` a 32 dias para aproveitar a partição de ingestão da tabela Bronze. O histórico de auditoria deixou de ser agregado integralmente no PBIP: o vínculo de workspace lê apenas eventos com `load_date` nos últimos 30 dias e só para `ReportId` vistos na fato; seleciona o workspace do evento mais recente por relatório. Nomes e atributos descritivos vêm das dimensões Gold. Isso reduz a varredura e as agregações feitas pelo PBIP, mas o ganho precisa ser medido na próxima atualização no Databricks. A associação ao workspace pode ficar como `-1` quando não houver evento recente correspondente; esse recorte não representa todo o histórico de migração de workspaces.

`dim_report.data_ultimo_acesso` vem da dimensão de relatórios e é diferente de `ft_lineage.ultimo_evento_auditoria`, que é o evento observado na janela recente. Nenhum deles deve ser apresentado como frequência configurada de atualização do dataset. Owner, frequência e custo continuam fora do escopo implementado.

### Histórico de abertura e estado atual do PBIP

O usuário relatou que uma versão anterior travou o computador por consumo de memória. Também houve uma falha de salvar/fechar com `System.NullReferenceException` no Power BI Desktop October 2026 (`2.159.883.0`) e, depois, a falha ao carregar o relatório com ID de atividade `bdda5d09-7f70-4c26-81ce-f35ed7d5a264`. Esses registros correspondem às tentativas anteriores; não comprovam que o problema de abertura atual tenha a mesma causa.

No erro mais recente (27/11/2026, 12:53:41 no horário local), o Desktop reportou `PFE_TM_RELATIONSHIP_END_COLUMN_INVALID`: o relacionamento `4b3a697e-16f6-467c-9ff0-84fcde812ef2` apontava para `dim_aas_model.modelo_key`, com ID de coluna inválido `3190`.

**Correção aplicada no PBIP `C:\Ambev\gov\aas_lineage\pbip`:** removidas as tabelas calculadas `dim_aas_model` e `dim_aas_server` e suas relações; servidor e modelo AAS são exibidos a partir de `ft_lineage`. Permanecem as dimensões Gold de dataset, relatório e workspace, com seus relacionamentos. O visual foi atualizado e o diagrama teve corrigida uma referência com o ID incorreto de uma tabela de data. Os arquivos JSON foram verificados e as referências remanescentes das relações apontam para tabelas existentes. A abertura no Desktop após essa correção ainda aguarda confirmação do usuário.

O projeto original `C:\Ambev\gov\aas_lineage\lineage-aas-powerbi` e o backup `C:\Ambev\gov\aas_lineage\lineage-aas-powerbi-backup` pertencem às tentativas anteriores. A cópia corrigida é a pasta `pbip` indicada acima. O modelo é Import; uma cópia dos arquivos do projeto não garante que dados em cache estejam atualizados.

Quanto ao desempenho, a definição atual da fato filtra os eventos AAS para 30 dias e `__insert_utc_ts` para 32 dias. O vínculo de workspace limita a auditoria a `load_date` dos últimos 30 dias e a relatórios vistos na fato. O resultado pode deixar workspace como `-1` quando não há evento correspondente na janela. O ganho de desempenho e a quantidade de linhas ainda precisam ser medidos em uma atualização controlada; não há evidência de que a alteração do modelo, por si só, tenha resolvido o travamento de memória relatado anteriormente.

Este PBIP é uma tentativa de mapear consumidores Power BI. Não substitui o inventário estático dos modelos e destinos AAS descrito acima, nem comprova por si só o uso atual fora da janela de observação.

## Etapas propostas

1. **Construir o inventário a partir do ZIP:** listar modelos, destinos configurados, fontes, tabelas, consultas e dependências; registrar o arquivo que comprova cada vínculo e apontar lacunas.
2. **Diagnosticar o PBIP sem nova carga pesada:** medir no Databricks as linhas e o custo da consulta, validar o recorte de 30 dias para logs e auditoria e avaliar o resultado antes de ampliar a janela de observação.
3. **Validar o ambiente AAS:** obter o inventário dos servidores existentes e dos modelos efetivamente publicados, seus nomes e ambientes.
4. **Completar o mapeamento de consumidores:** validar a janela e os logs disponíveis, cruzar com conexões e linhagem do Power BI e investigar aplicações, planilhas e processos em outros repositórios.
5. **Consolidar e validar:** distinguir vínculos encontrados no código, configurações confirmadas no ambiente e consumo efetivamente observado; envolver os responsáveis para esclarecer conexões sem evidência suficiente.

## Resultado esperado

Uma matriz ou diagrama que relacione fonte, tabela, modelo, servidor, consumidor e responsável, incluindo evidência, ambiente e status de validação. A primeira versão pode ser produzida com o ZIP; a confirmação dos consumidores depende de acesso aos ambientes pertinentes ou de exportações das configurações e logs.
