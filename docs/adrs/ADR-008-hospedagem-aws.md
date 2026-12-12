# ADR-008: Migrar hospedagem da VPS para AWS

Status: Accepted  
Data: 2021-06-07

## Contexto

A mensagem de 07/06 informa que a migração terminou na sexta anterior, com RDS, ElastiCache, aplicação e worker; o commit de 08/06 remove o deploy da VPS. A data usada é a confirmação registrada, não uma data inventada de aprovação.

## Opções consideradas

VPS é o estado anterior; AWS é o destino comprovado. Needs Input: não há comparação de provedores, custos ou registro da deliberação original.

## Decisão

Hospedar aplicação e worker na AWS com Postgres e Redis gerenciados. O compose é ambiente de desenvolvimento, não descrição executável da infraestrutura de produção.

## Consequências positivas

Needs Input: não atribuir alta disponibilidade, redução de custo ou capacidade como motivo/resultado sem fonte. O postmortem confirma existência dos serviços gerenciados.

## Consequências negativas

Needs Input: custo e tradeoffs originais não estão nas fontes. O postmortem demonstra que essa infraestrutura não impediu indisponibilidade por migração.

## Evidências

Commit: `cad4e262aea79e3908d6ed40c086e6c8707fd116` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/cad4e262aea79e3908d6ed40c086e6c8707fd116)).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `docs/postmortems/2022-04-12-deploy-travado.md` — [fonte](../../docs/postmortems/2022-04-12-deploy-travado.md).
- `docker-compose.yml` — [fonte](../../docker-compose.yml).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
