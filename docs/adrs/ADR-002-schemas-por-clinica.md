# ADR-002: Isolar clínicas por schemas PostgreSQL

Status: Superseded

Data: 2019-04-02

superseded by: [ADR-011](ADR-011-schema-unico-tenant-id.md)

## Contexto

A ata registra orientação jurídica para reduzir exposição entre clínicas em um sistema com dados de saúde. A decisão antecede a implementação de maio.

## Opções consideradas

Schema por clínica; tabelas únicas com clinica_id. Needs Input: a escolha do PostgreSQL como banco consta apenas como "Banco: Postgres (o Rafael já deixou configurado)" na ata de kickoff (linha 47), sem alternativas ou motivo. A ata descarta a segunda por depender de filtros em cada consulta.

## Decisão

Usar schema clinica_<slug>, search_path por requisição e migrations por schema. É uma escolha histórica; não é o modelo atual.

## Consequências positivas

Segundo a ata, uma consulta sem filtro de clínica não atravessa schemas na configuração esperada. Isso não equivale a uma prova geral de conformidade legal.

## Consequências negativas

O postmortem documenta crescimento do tempo de migração e estado misto: 380 schemas demoraram cerca de 5h30 em abril de 2022. A substituição é registrada na ADR-011.

## Evidências

Commit: `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/7a4da6ad5a62eb8a38caf923518d32ca734cfd84)).

- `contexto/atas/2019-04-02-kickoff-tecnico.md` — [fonte](../../contexto/atas/2019-04-02-kickoff-tecnico.md).
- `docs/ARQUITETURA.md` — [fonte](../../docs/ARQUITETURA.md).
- `docs/postmortems/2022-04-12-deploy-travado.md` — [fonte](../../docs/postmortems/2022-04-12-deploy-travado.md).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
