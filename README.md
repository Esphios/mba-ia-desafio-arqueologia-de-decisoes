# Horalis — arqueologia de decisões

Reconstrução documental do histórico de abril de 2019 a novembro de 2025, sobre o baseline `683762ff17c93179b597bb06c703a80d82d82d06`. O código e os rastros foram preservados. O [enunciado original fixado](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md) define os critérios.

## Ferramentas e papéis

**Primeira entrega (Codex).** Codex conduziu a leitura de fontes, comparação de commits, rascunho e revisão dos documentos. Git foi usado para recuperar versões, datas e arquivos; Python para checar estrutura, links, evidências, relações e fronteira de alterações; Java/PlantUML para compilar C1/C2/C3. Context7 foi consultado somente para a sintaxe da biblioteca C4-PlantUML. Nessa primeira entrega não foi usada uma segunda IA como avaliador independente, nem API paga para rodar a aplicação ou enviar lembretes. Uma validação automática de documentos não substitui a lista interna do avaliador do curso.

**Auditoria posterior (Claude Code).** Uma segunda passagem, feita com Claude Code (modelo Sonnet 5.5) sobre o HEAD `81065ac`, não refez o trabalho: o coordenador preparou o gate e distribuiu unidades a subagentes `horalis-audit` (dois revisores de contexto novo, em worktrees detached fora do repositório, e um implementador). Os revisores só liam; o implementador editou apenas `docs/adrs/`, `docs/HLD.md` e `docs/c4/`. O gate externo `gate.py` e o PlantUML 1.2026.10 (jar oficial, SHA-256 `e9bc9e6b2eb715e8c0c929f3dcb5fc1923be13f37599b09c293c66d354e88686`, verificado antes do uso) foram executados sobre commits. Não houve execução da aplicação, Docker nem chamadas externas de aplicação.

## Organização da investigação

Primeiro foi lido o enunciado integral na revisão-base, depois contexto/LEIA-ME.md, atas, e-mail da DPO, ambos os canais de Slack, arquitetura de 2019 e postmortem. O histórico completo foi clonado e a linha do tempo de todos os commits foi inspecionada. Diffs das mudanças estruturais foram confrontados com os arquivos atuais, em especial tenancy, lembretes, armazenamento e API.

Antes dos documentos, foram preparados e executados testes de aceite documental. A primeira execução coletou quatro testes, com três falhas esperadas por ausência de ADRs, HLD e índice; a preservação do histórico passou. Na primeira entrega, a matriz derivada do enunciado orientou 16 ADRs, índice, HLD e os C4 (hoje 13 ADRs, ver a auditoria abaixo). Cada data e hash foi conferido com git; uma fonte que explica o mecanismo não foi tomada automaticamente como prova do motivo. `Needs Input` conserva perguntas sem resposta, inclusive na migração AWS.

As decisões foram escritas em ordem temporal. Depois, o HLD e os C4 foram construídos contra o código atual e o compose, e não por cópia da arquitetura histórica. A compilação PlantUML foi executada após os três níveis existirem, e a revisão final reconciliou relações, arquivos e critérios. A aplicação não foi iniciada: esse comportamento não é pré-requisito do enunciado e não se afirma validação de produção.

## Ordem de investigação da auditoria Claude

1. Preflight: HEAD, histórico completo (165 commits), ancestralidade da base `683762f` (também no upstream), escopo das alterações e gate (291 checagens, 0 falhas, 1 bloqueio por falta do JAR; com o JAR, 295 checagens, 0 falhas).
2. Revisão histórica (W1): inventário independente de decisões e descartes a partir de `contexto/`, rastros e `git log` da base, antes de abrir as ADRs; só então confronto afirmação por afirmação.
3. Revisão do estado atual (W2): inventário de compose, config, rotas, middleware, jobs e modelos antes de abrir HLD e C4.
4. Correção (W3): vinte critérios externos congelados, com 17 falhas no HEAD recebido, e um implementador que aplicou só os achados verificados na fonte, em três commits locais.
5. Revisão independente final em novo contexto sobre o SHA candidato.

Uso observado de tokens nos subagentes (relatado pela ferramenta): W1 ≈130,7 mil, W2 ≈94,6 mil, W3 ≈78,5 mil. Não há medição do coordenador.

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

Os dois prompts acima pertencem à primeira entrega. Na auditoria Claude, dois handoffs reais (adaptados do conjunto acima) pediram: (1) inventário independente de decisões a partir das fontes, antes de ler as ADRs, separando o quê, quando, porquê, alternativas e consequências, com hash ou arquivo:linha e `Needs Input` para lacunas; (2) inventário do estado atual no HEAD a partir do código, antes de ler HLD e C4, distinguindo desenvolvimento local de produção.

Esses blocos representam a formulação consolidada das tarefas desta investigação, não transcrição literal de uma conversa histórica do time Horalis.

## Erros da IA identificados e corrigidos

Os erros 1 e 2 são do relato da primeira entrega (Codex); o erro 1 foi reverificado no diff, e o erro 2 não é verificável (ver abaixo). Os erros 3 a 5 (comprovados no git) foram achados pela auditoria Claude e corrigidos nos commits `8b0fd4b`, `228dda8` e `b92c705`.

**Erro 1 — confundir arquivos do mesmo commit com consumidores de um serviço.** Na triagem do commit `e3b22522a2d372e212768e44a73b79c11eb419ce`, Codex interpretou que o serviço Disponibilidade seria compartilhado também pelo relatório de faltas porque o relatório aparecia no stat da extração. O diff de [RelatorioFaltas](app/Console/Commands/RelatorioFaltas.php) mostra apenas troca de CarbonImmutable::now pelo relógio do tenant, sem chamada a Disponibilidade. A ADR então produzida limitava consumidores a painel/API e registrava a distinção. Conferir o stat não bastou; foi necessário ler o diff. Essa ADR foi depois removida pela auditoria Claude (erro 3).

**Relato Codex não verificável (não contabilizado como erro comprovado) — transformar contexto de rollout em dependência arquitetural.** Segundo o relato da primeira entrega, o primeiro rascunho dos metadados da ADR dos anexos dizia `depends on` para a migração de hospedagem AWS. O [rastro de 10/08/2021](contexto/slack/arquitetura.md) relaciona o problema a duas instâncias e filesystem local; não exige hospedagem na AWS para usar S3. [ArmazenamentoAnexos](app/Anexos/ArmazenamentoAnexos.php) usa uma API de armazenamento configurável. A relação foi corrigida para `relates to` na [ADR-008](docs/adrs/ADR-008-anexos-s3.md) e no grafo: há contexto histórico comum, sem a dependência técnica que a IA teria inferido. O rascunho é anterior ao primeiro commit e não há prova versionada dele; a auditoria Claude só confirma que o estado commitado já tinha `relates to`. Por isso o relato fica preservado e atribuído ao Codex, sem valer como erro comprovado.

**Erro 3 — registrar como decisão o que as fontes não mostram como decisão.** A primeira entrega tinha ADRs para Sentry (`2bc64ae`), evento de status (`8aad4ed`, `9c5c3ab`) e serviço de disponibilidade (`e3b2252`). O revisor independente, partindo só das fontes, não achou rastro de motivo, alternativa ou deliberação para nenhuma; um commit de 31 linhas, um idioma padrão do Laravel e um refactor. O próprio índice descartava Pint e ajustes de timeout pelo mesmo critério, o que era inconsistente. As três ADRs foram removidas, as demais renumeradas (13 ADRs) e os três candidatos entraram na lista de não-ADR com hash e justificativa pelos 3 Es.

**Erro 4 — causalidade sem prova.** A ADR de hospedagem AWS dizia que o postmortem de 2022 mostrava que a infraestrutura "não impediu indisponibilidade". A causa raiz do postmortem é o `tenants:migrate` sequencial, não a hospedagem; a frase foi apagada. Do mesmo modo, a remoção do canal de e-mail (`5b4aca3`, 2023-12-05) aparecia nas ADRs de WhatsApp e de interface de canais como se fizesse parte da decisão de 2023-09-12, sem fonte; passou a citar o commit e a marcar `Needs Input` para o motivo.

**Erro 5 — afirmação de produção sem fonte nos diagramas.** O C2 dizia "HTTPS no acesso de producao"; nenhuma fonte cita HTTPS e o nginx do compose escuta só em HTTP. O texto passou a "HTTP local :8080; acesso em producao e Needs Input". O C3 também omitia os componentes de lembretes que o HLD descrevia e agora os inclui. Outras correções: relação `depends on` das sessões Redis passou da fila para a hospedagem AWS (o Redis citado é o ElastiCache); riscos de Sanctum sem expiração e CORS `*` entraram no HLD.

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

Os arquivos usam a biblioteca C4 incluída no PlantUML. A checagem sintática foi executada com PlantUML 1.2025.10 e Java 17 na primeira entrega e, na auditoria, com PlantUML 1.2026.10 e Java 17 pelo `gate.py`, sem falhas nos três níveis; ela não comprova a semântica histórica. Os testes documentais verificam formato, datas sustentadas, hashes existentes, caminhos históricos, links e coerência do grafo, mas a cobertura da lista interna e a revisão independente permanecem externas a essa automação. A entrega está commitada localmente; o push e a avaliação oficial não foram realizados. Não houve acesso à lista interna do avaliador, portanto nenhuma aprovação oficial é alegada.
