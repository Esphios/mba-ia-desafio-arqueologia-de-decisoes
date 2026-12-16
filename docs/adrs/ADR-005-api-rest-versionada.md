# ADR-005: Expor API REST versionada na URL

Status: Accepted

Data: 2021-02-17

relates to: [ADR-006](ADR-006-tokens-sanctum.md)

## Contexto

O app de loja precisava de horários, marcação, consulta e cancelamento. Não era possível forçar atualização de todos os clientes; o painel seguia Blade.

## Opções consideradas

REST com a versão na URL (`/api/v1`); versão no header foi sugerida e descartada ("vai de URL. simples", `contexto/slack/arquitetura.md`, 17/02/2021 10:13–10:16). O plano GraphQL em docs/ARQUITETURA.md era próximo passo, sem registro de adoção. Divergência: ARQUITETURA.md (2019) prevê GraphQL; adotou-se o rastro de #arquitetura de 17/02/2021 e o código (`/api/v1` REST), por serem posteriores e implementados. Needs Input: não há comparação explícita REST versus GraphQL.

## Decisão

Hospedar a API REST no mesmo monólito com versão na URL. Mudança incompatível exigiria nova versão, mantendo a antiga durante atualização dos clientes.

## Consequências positivas

A URL facilita log, roteamento e configuração do app segundo Beatriz. Em agosto de 2023 o app 3.0 continuava na v1.

## Consequências negativas

O compromisso de compatibilidade pode exigir manutenção simultânea de versões, segundo a discussão. Não existe v2 no HEAD.

## Evidências

Commits: `c1f87bc663c37552fe840188153a5a9cd3dc9d40` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/c1f87bc663c37552fe840188153a5a9cd3dc9d40), 2021-03-09, horários livres) e `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/e75f6080ff8b83a1ecdb9754a02260f4eaa3c467), 2021-03-04, login do paciente por token, que introduz o grupo `v1` em routes/api.php).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `routes/api.php` — [fonte](../../routes/api.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
