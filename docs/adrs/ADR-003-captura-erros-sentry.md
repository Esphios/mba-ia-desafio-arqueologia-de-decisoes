# ADR-003: Capturar erros com Sentry

Status: Accepted  
Data: 2019-09-10

## Contexto

O commit adiciona integração e configuração do Sentry; o postmortem de 2022 comprova seu uso para detectar erros de coluna ausente em dois minutos.

## Opções consideradas

Sentry é a opção implementada. Needs Input: não foi recuperada comparação com alternativas nem a motivação original da escolha de fornecedor.

## Decisão

Integrar captura de exceções ao Sentry. A data corresponde ao commit da integração; não se presume reunião não registrada.

## Consequências positivas

O postmortem relata detecção rápida e agrupamento que identificou a coluna ausente.

## Consequências negativas

Needs Input: custo, política de retenção e tratamento de dados enviados ao serviço não estão documentados nas fontes.

## Evidências

Commit: `2bc64ae064287f55df5d36950b667cfa4c472758` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/2bc64ae064287f55df5d36950b667cfa4c472758)).

- `app/Exceptions/Handler.php` — [fonte](../../app/Exceptions/Handler.php).
- `config/sentry.php` — [fonte](../../config/sentry.php).
- `docs/postmortems/2022-04-12-deploy-travado.md` — [fonte](../../docs/postmortems/2022-04-12-deploy-travado.md).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
