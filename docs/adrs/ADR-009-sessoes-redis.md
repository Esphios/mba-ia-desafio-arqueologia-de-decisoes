# ADR-009: Compartilhar sessões no Redis

Status: Accepted

Data: 2021-08-10

depends on: [ADR-007](ADR-007-hospedagem-aws.md)

relates to: [ADR-003](ADR-003-fila-redis-lembretes.md)

relates to: [ADR-008](ADR-008-anexos-s3.md)

## Contexto

Na segunda instância usuários eram deslogados porque a sessão estava em arquivo local. A decisão consta na mesma discussão dos anexos, mas trata de outro estado e tem implementação própria.

## Opções consideradas

Sessão em arquivo era a opção anterior; Redis/ElastiCache já existente (instalado na migração para AWS, ADR-007; "que a gente já tem no ElastiCache", linha 122 da exportação de #arquitetura) foi escolhido. Needs Input: sticky sessions e sessões em banco não foram comparadas no material.

## Decisão

Usar Redis para sessões, compartilhadas entre instâncias da aplicação.

## Consequências positivas

A confirmação de 18/08 relata sessão no Redis e duas instâncias novamente no balanceador.

## Consequências negativas

O Redis passa a guardar também sessões além da fila, conforme a configuração. Needs Input: política de falha, eviction e dimensionamento não constam das fontes.

## Evidências

Commit: `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/4e96d46f731cf5273a2774d0e6f9f52b987d6af6)).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `config/session.php` — [fonte](../../config/session.php).
- `.env.example` — [fonte](../../.env.example).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
