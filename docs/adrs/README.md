# Decisões da Horalis

Reconstrução histórica de 2019–2025. Leia os rastros como fontes incompletas, não como aprovação de mecanismos atuais. As datas de deliberação, confirmação e implementação são distinguidas em cada ADR. `Needs Input` identifica informação que as fontes não fornecem.

| ADR | Data | Decisão | Status |
|---|---|---|---|
| 001 | 2019-04-02 | [Monólito Laravel com painel Blade](ADR-001-monolito-laravel-blade.md) | Accepted |
| 002 | 2019-04-02 | [Isolar clínicas por schemas PostgreSQL](ADR-002-schemas-por-clinica.md) | Superseded |
| 003 | 2019-09-10 | [Capturar erros com Sentry](ADR-003-captura-erros-sentry.md) | Accepted |
| 004 | 2020-02-12 | [Enviar lembretes por fila Redis e worker](ADR-004-fila-redis-lembretes.md) | Accepted |
| 005 | 2020-03-10 | [Desacoplar canais de lembrete por interface](ADR-005-interface-canais-lembrete.md) | Accepted |
| 006 | 2021-02-17 | [Expor API REST versionada na URL](ADR-006-api-rest-versionada.md) | Accepted |
| 007 | 2021-02-17 | [Autenticar pacientes com tokens Sanctum](ADR-007-tokens-sanctum.md) | Accepted |
| 008 | 2021-06-07 | [Migrar hospedagem da VPS para AWS](ADR-008-hospedagem-aws.md) | Accepted |
| 009 | 2021-08-10 | [Guardar anexos em S3 com URL temporária](ADR-009-anexos-s3.md) | Accepted |
| 010 | 2021-08-10 | [Compartilhar sessões no Redis](ADR-010-sessoes-redis.md) | Accepted |
| 011 | 2022-05-04 | [Criptografar campos sensíveis e pesquisar CPF por HMAC](ADR-011-criptografia-campos.md) | Accepted |
| 012 | 2022-05-20 | [Unificar clínicas em schema com tenant_id](ADR-012-schema-unico-tenant-id.md) | Accepted |
| 013 | 2022-10-04 | [Emitir evento interno ao alterar status](ADR-013-evento-status-agendamento.md) | Accepted |
| 014 | 2023-06-06 | [Rejeitar buscador dedicado após PoC](ADR-014-rejeicao-meilisearch.md) | Rejected |
| 015 | 2023-09-12 | [Priorizar WhatsApp direto com fallback SMS](ADR-015-whatsapp-fallback-sms.md) | Accepted |
| 016 | 2025-01-21 | [Compartilhar cálculo de disponibilidade no monólito](ADR-016-servico-disponibilidade.md) | Accepted |

## Relações

As setas abaixo representam exatamente os pares dos metadados. Substituição e emenda têm metadados recíprocos. Dependências apontam para o pré-requisito; relações informativas não afirmam causalidade.

```mermaid
flowchart TD
  A001["001: Monólito Laravel com painel Blade"]
  A002["002: Isolar clínicas por schemas PostgreSQL"]
  A003["003: Capturar erros com Sentry"]
  A004["004: Enviar lembretes por fila Redis e worker"]
  A005["005: Desacoplar canais de lembrete por interface"]
  A006["006: Expor API REST versionada na URL"]
  A007["007: Autenticar pacientes com tokens Sanctum"]
  A008["008: Migrar hospedagem da VPS para AWS"]
  A009["009: Guardar anexos em S3 com URL temporária"]
  A010["010: Compartilhar sessões no Redis"]
  A011["011: Criptografar campos sensíveis e pesquisar CPF por HMAC"]
  A012["012: Unificar clínicas em schema com tenant_id"]
  A013["013: Emitir evento interno ao alterar status"]
  A014["014: Rejeitar buscador dedicado após PoC"]
  A015["015: Priorizar WhatsApp direto com fallback SMS"]
  A016["016: Compartilhar cálculo de disponibilidade no monólito"]
  A002 -->|"superseded by"| A012
  A005 -->|"amended by"| A015
  A009 -->|"relates to"| A008
  A010 -->|"depends on"| A004
  A010 -->|"relates to"| A009
  A012 -->|"depends on"| A011
  A015 -->|"depends on"| A004
  A016 -->|"relates to"| A006
```

## Candidatos que não viraram ADR

A regra dos 3 Es exige decisão estrutural, evidente e estável. Ser observável no git é necessário, mas não torna toda mudança arquitetural.

- **Pint e formatação** — `d1794073071cb7cb398a449f7e4a3a5e6151d563`. 3 Es: evidente e estável como ferramenta, mas a troca de formatador não altera a estrutura do sistema; o grande diff de estilo não é uma arquitetura nova.
- **Hotfix de fuso dos lembretes** — `81c99499d36a0cbb4dc1c738d5670afddbe0ec27`. 3 Es: evidente e correção estável, mas corrige comparação de relógios para cumprir a regra existente; não é nova escolha estrutural. #geral de 08/11/2022 documenta o defeito.
- **Timeout/tries/backoff** — `83763e2beb4958222488dd3b5d155b52557f7e02`. 3 Es: ajuste evidente de parâmetros operacionais, estável até novo ajuste; não muda a estrutura fila/worker já decidida. #arquitetura de 12/03/2024 explica a incompatibilidade de timeouts.
- **Campo convênio no agendamento** — `bc6e413514fbe570e658e48d6b2295613e058b49`. 3 Es: campo evidente e duradouro, mas é evolução funcional localizada, sem escolha estrutural própria. O incidente que provocou não transforma o campo em ADR.
- **Plano de GraphQL e microsserviço de agenda** — `dd800dc703a33e15139ca3cc6f00916bcc3798af`. 3 Es: proposta evidente em docs/ARQUITETURA.md, mas sem decisão implementada estável; REST e monólito são o estado comprovado. Não registrar intenção como decisão Accepted.
- **Upgrade Laravel 10/PHP 8.2** — `40d1dc920a67d06ba275319ba5a08b52ea31e078`. 3 Es: mudança evidente e estável de versão, mas o rastro de 05/07/2023 a descreve como dependência sem mudança externa da API; não cria nova fronteira arquitetural.

## Limites de cobertura

São 16 decisões reconstruídas a partir das fontes disponíveis, incluindo rejeição após experimento. A lista interna do avaliador não está disponível; a quantidade não comprova correspondência com ela. A migração AWS e a adoção de Sentry, entre outras, conservam lacunas de motivação explícitas.

[Arquitetura atual](../HLD.md) · [Processo](../../README.md)
