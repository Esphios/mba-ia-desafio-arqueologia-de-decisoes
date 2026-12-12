# Horalis — arqueologia de decisões

Reconstrução documental do histórico de abril de 2019 a novembro de 2025, sobre o baseline `683762ff17c93179b597bb06c703a80d82d82d06`. O código e os rastros foram preservados. O [enunciado original fixado](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md) define os critérios.

## Ferramentas e papéis

Codex conduziu a leitura de fontes, comparação de commits, rascunho e revisão dos documentos. Git foi usado para recuperar versões, datas e arquivos; Python para checar estrutura, links, evidências, relações e fronteira de alterações; Java/PlantUML para compilar C1/C2/C3. Context7 foi consultado somente para a sintaxe da biblioteca C4-PlantUML. Não foi usada uma segunda IA como avaliador independente, nem API paga para rodar a aplicação ou enviar lembretes. Uma validação automática de documentos não substitui a lista interna do avaliador do curso.

## Organização da investigação

Primeiro foi lido o enunciado integral na revisão-base, depois contexto/LEIA-ME.md, atas, e-mail da DPO, ambos os canais de Slack, arquitetura de 2019 e postmortem. O histórico completo foi clonado e a linha do tempo de todos os commits foi inspecionada. Diffs das mudanças estruturais foram confrontados com os arquivos atuais, em especial tenancy, lembretes, armazenamento e API.

Antes dos documentos, foram preparados e executados testes de aceite documental. A primeira execução coletou quatro testes, com três falhas esperadas por ausência de ADRs, HLD e índice; a preservação do histórico passou. A matriz derivada do enunciado orientou 16 ADRs, índice, HLD e os C4. Cada data e hash foi conferido com git; uma fonte que explica o mecanismo não foi tomada automaticamente como prova do motivo. `Needs Input` conserva perguntas sem resposta, inclusive na migração AWS, Sentry e evento de status.

As decisões foram escritas em ordem temporal. Depois, o HLD e os C4 foram construídos contra o código atual e o compose, e não por cópia da arquitetura histórica. A compilação PlantUML foi executada após os três níveis existirem, e a revisão final reconciliou relações, arquivos e critérios. A aplicação não foi iniciada: esse comportamento não é pré-requisito do enunciado e não se afirma validação de produção.

## Prompts utilizados e adaptados

As instruções de investigação foram desdobradas em perguntas dirigidas às fontes; estes são dois prompts de trabalho consolidados para reproduzir a abordagem:

```text
Leia contexto/LEIA-ME.md, os rastros e a linha do tempo completa do git.
Para cada candidata a decisão, separe prova do que mudou de prova do motivo.
Registre data sustentada, commit, arquivo, estado atual e contradições.
Não complete razões, alternativas ou consequências ausentes: use Needs Input.
```

```text
Confronte cada afirmação do HLD com routes/, models, middleware,
jobs, canais de lembrete e docker-compose.yml no HEAD.
Distinga topologia local de relatos históricos de produção.
Confira que C1, C2 e C3 representam o mesmo sistema, todos os containers
atuais e nenhuma tecnologia removida; compile os arquivos PlantUML.
```

Esses blocos representam a formulação consolidada das tarefas desta investigação, não transcrição literal de uma conversa histórica do time Horalis.

## Erros da IA identificados e corrigidos

**Erro 1 — confundir arquivos do mesmo commit com consumidores de um serviço.** Na triagem do commit `e3b22522a2d372e212768e44a73b79c11eb419ce`, Codex interpretou que o serviço Disponibilidade seria compartilhado também pelo relatório de faltas porque o relatório aparecia no stat da extração. O diff de [RelatorioFaltas](app/Console/Commands/RelatorioFaltas.php) mostra apenas troca de CarbonImmutable::now pelo relógio do tenant, sem chamada a Disponibilidade. A [ADR-016](docs/adrs/ADR-016-servico-disponibilidade.md) limita consumidores a painel/API e registra a distinção. Conferir o stat não bastou; foi necessário ler o diff.

**Erro 2 — transformar contexto de rollout em dependência arquitetural.** O primeiro rascunho dos metadados da ADR dos anexos dizia `depends on` para a migração de hospedagem AWS. O [rastro de 10/08/2021](contexto/slack/arquitetura.md) relaciona o problema a duas instâncias e filesystem local; não exige hospedagem na AWS para usar S3. [ArmazenamentoAnexos](app/Anexos/ArmazenamentoAnexos.php) usa uma API de armazenamento configurável. A relação foi corrigida para `relates to` na [ADR-009](docs/adrs/ADR-009-anexos-s3.md) e no grafo: há contexto histórico comum, sem a dependência técnica que a IA havia inferido.

Outras armadilhas das fontes foram tratadas explicitamente: a ata contemporânea de tenancy aponta deploy como motivo, enquanto #geral em 2023 a reconta como economia; a ata prevê tenant_id no payload de jobs, mas o construtor atual leva só agendamentoId; a intenção de um token por dispositivo não equivale a unicidade implementada. Não foram criadas decisões novas para corrigir esses pontos.

## Navegação e verificação

Leia nesta ordem:

1. [Índice, linha do tempo, grafo e candidatos descartados](docs/adrs/README.md).
2. As ADRs ligadas no índice; cada uma aponta fontes e commit da mudança.
3. [HLD atual](docs/HLD.md), incluindo riscos e distinção entre desenvolvimento e produção.
4. [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml) e [C3](docs/c4/horalis-c3.puml).

Com Java e o jar oficial do PlantUML disponível, a checagem do enunciado é:

```shell
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Os arquivos usam a biblioteca C4 incluída no PlantUML. A checagem sintática foi executada com PlantUML 1.2025.10 e Java 17, com código zero nos três níveis; ela não comprova a semântica histórica. Os testes documentais verificam formato, datas sustentadas, hashes existentes, caminhos históricos, links e coerência do grafo, mas a cobertura da lista interna e a revisão independente permanecem externas a essa automação. A entrega está preparada e commitada localmente; publicação em fork público/main e avaliação oficial ainda não foram realizadas.
