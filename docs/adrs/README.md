# Decisões da Horalis

Reconstrução histórica de 2019–2025. Leia os rastros como fontes incompletas, não como aprovação de mecanismos atuais. As datas de deliberação, confirmação e implementação são distinguidas em cada ADR. `Needs Input` identifica informação que as fontes não fornecem.

| ADR | Data | Decisão | Status |
|---|---|---|---|
| 001 | 2019-04-02 | [Monólito Laravel com painel Blade](ADR-001-monolito-laravel-blade.md) | Accepted |
| 002 | 2019-04-02 | [Isolar clínicas por schemas PostgreSQL](ADR-002-schemas-por-clinica.md) | Superseded |
| 003 | 2020-02-12 | [Enviar lembretes por fila Redis e worker](ADR-003-fila-redis-lembretes.md) | Accepted |
| 004 | 2020-03-10 | [Desacoplar canais de lembrete por interface](ADR-004-interface-canais-lembrete.md) | Accepted |
| 005 | 2021-02-17 | [Expor API REST versionada na URL](ADR-005-api-rest-versionada.md) | Accepted |
| 006 | 2021-02-17 | [Autenticar pacientes com tokens Sanctum](ADR-006-tokens-sanctum.md) | Accepted |
| 007 | 2021-06-07 | [Migrar hospedagem da VPS para AWS](ADR-007-hospedagem-aws.md) | Accepted |
| 008 | 2021-08-10 | [Guardar anexos em S3 com URL temporária](ADR-008-anexos-s3.md) | Accepted |
| 009 | 2021-08-10 | [Compartilhar sessões no Redis](ADR-009-sessoes-redis.md) | Accepted |
| 010 | 2022-05-04 | [Criptografar campos sensíveis e pesquisar CPF por HMAC](ADR-010-criptografia-campos.md) | Accepted |
| 011 | 2022-05-20 | [Unificar clínicas em schema com tenant_id](ADR-011-schema-unico-tenant-id.md) | Accepted |
| 012 | 2023-06-06 | [Rejeitar buscador dedicado após PoC](ADR-012-rejeicao-meilisearch.md) | Rejected |
| 013 | 2023-09-12 | [Priorizar WhatsApp direto com fallback SMS](ADR-013-whatsapp-fallback-sms.md) | Accepted |

## Relações

As setas abaixo representam exatamente os pares dos metadados. Substituição e emenda têm metadados recíprocos. Dependências apontam para o pré-requisito; relações informativas não afirmam causalidade.

```mermaid
flowchart TD
  A001["001: Monólito Laravel com painel Blade"]
  A002["002: Isolar clínicas por schemas PostgreSQL"]
  A003["003: Enviar lembretes por fila Redis e worker"]
  A004["004: Desacoplar canais de lembrete por interface"]
  A005["005: Expor API REST versionada na URL"]
  A006["006: Autenticar pacientes com tokens Sanctum"]
  A007["007: Migrar hospedagem da VPS para AWS"]
  A008["008: Guardar anexos em S3 com URL temporária"]
  A009["009: Compartilhar sessões no Redis"]
  A010["010: Criptografar campos sensíveis e pesquisar CPF por HMAC"]
  A011["011: Unificar clínicas em schema com tenant_id"]
  A012["012: Rejeitar buscador dedicado após PoC"]
  A013["013: Priorizar WhatsApp direto com fallback SMS"]
  A002 -->|"superseded by"| A011
  A004 -->|"amended by"| A013
  A005 -->|"relates to"| A006
  A008 -->|"relates to"| A007
  A009 -->|"depends on"| A007
  A009 -->|"relates to"| A003
  A009 -->|"relates to"| A008
  A011 -->|"depends on"| A010
  A013 -->|"depends on"| A003
```

## Candidatos que não viraram ADR

A regra dos 3 Es exige decisão estrutural, evidente e estável. Ser observável no git é necessário, mas não torna toda mudança arquitetural.

- **Pint e formatação** — `d1794073071cb7cb398a449f7e4a3a5e6151d563`. 3 Es: evidente e estável como ferramenta, mas a troca de formatador não altera a estrutura do sistema; o grande diff de estilo não é uma arquitetura nova.
- **Hotfix de fuso dos lembretes** — `81c99499d36a0cbb4dc1c738d5670afddbe0ec27`. 3 Es: evidente e correção estável, mas corrige comparação de relógios para cumprir a regra existente; não é nova escolha estrutural. #geral de 08/11/2022 documenta o defeito.
- **Timeout/tries/backoff** — `83763e2beb4958222488dd3b5d155b52557f7e02`. 3 Es: ajuste evidente de parâmetros operacionais, estável até novo ajuste; não muda a estrutura fila/worker já decidida. #arquitetura de 12/03/2024 explica a incompatibilidade de timeouts.
- **Campo convênio no agendamento** — `bc6e413514fbe570e658e48d6b2295613e058b49`. 3 Es: campo evidente e duradouro, mas é evolução funcional localizada, sem escolha estrutural própria. O incidente que provocou não transforma o campo em ADR.
- **Plano de GraphQL e microsserviço de agenda** — `fd9a48764f2cfbbe595057b5ff2eeb2d333c2450` (commit que cria docs/ARQUITETURA.md em 2019-06-14; o plano GraphQL consta na linha 69 do arquivo atual). 3 Es: proposta evidente em docs/ARQUITETURA.md, mas sem decisão implementada estável; REST e monólito são o estado comprovado. Não registrar intenção como decisão Accepted.
- **Upgrade Laravel 10/PHP 8.2** — `40d1dc920a67d06ba275319ba5a08b52ea31e078`. 3 Es: mudança evidente e estável de versão, mas o rastro de 05/07/2023 a descreve como dependência sem mudança externa da API; não cria nova fronteira arquitetural.
- **Sentry** — `2bc64ae064287f55df5d36950b667cfa4c472758` (2019-09-10, mensagem "sentry"). 3 Es: evidente e estável no código (Handler, config/sentry.php), mas é instrumentação de captura de exceções que não define fronteira de componentes; as fontes não registram motivo nem alternativas, só o uso posterior no postmortem de 2022. Uma ADR teria de inventar a decisão.
- **Evento interno de status do agendamento** — `8aad4ed19f20dd9810bcc786988511cd9442b0ff` (2022-10-04) e `9c5c3ab1cb193d5c8adb19698500904d81600284` (2022-10-06). 3 Es: evidente e estável no código, mas é o mecanismo de eventos/listeners do próprio Laravel aplicado a um model, sem discussão ou alternativas recuperadas; não altera fronteiras do sistema nem atravessa processos (listeners síncronos).
- **Extração do serviço de disponibilidade** — `e3b22522a2d372e212768e44a73b79c11eb419ce` (2025-01-21, "refactor"). 3 Es: evidente e estável como classe App\Agenda\Disponibilidade, mas é refatoração dentro do mesmo processo do monólito, sem mudança de container ou contrato e sem rastro de decisão ou motivação.

## Limites de cobertura

São 13 decisões reconstruídas a partir das fontes disponíveis, incluindo uma rejeição após experimento. A ADR-012 permanece pelos 3 Es, e não pelo status Rejected: estrutural (adotar ou não um serviço de índice externo altera a topologia e a operação), evidente (decisão explícita de 06/06/2023, com motivo, alternativa e responsável, em `contexto/slack/geral.md`) e estável (a busca segue em SQL no HEAD, sem vestígio do buscador). O experimento em si, de duas semanas e declarado como teste, não é a decisão registrada. A migração AWS e a escolha de provedores de SMS/WhatsApp, entre outras, conservam lacunas de motivação explícitas (Needs Input nas ADRs).

[Arquitetura atual](../HLD.md) · [Processo](../../README.md)
