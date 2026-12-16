# ADR-012: Rejeitar buscador dedicado após PoC

Status: Rejected

Data: 2023-06-06

## Contexto

Em 09/05 clínicas grandes reclamam de erros/acento na busca. O time autoriza teste de duas semanas de Scout/Meilisearch. O índice chegou a ficar desatualizado após reinício. A decisão final rejeita a adoção, não transforma o experimento em arquitetura vigente.

## Opções consideradas

Scout/Meilisearch com índice externo; continuar busca no banco e melhorar filtro quando necessário. O rastro de 06/06 informa diferença pequena para o volume atual, maior clínica com cerca de 30 mil pacientes.

## Decisão

Rejeitar a adoção permanente do buscador dedicado, revertendo os três commits experimentais. Permanecer com busca SQL no Postgres.

## Consequências positivas

Evita operar índice, reindexação, backup e alertas adicionais, custos explicitamente citados na conclusão do teste.

## Consequências negativas

A demanda por tolerância a erro não foi comprovada como resolvida pelo retorno ao banco. Needs Input: métricas completas de relevância/latência da PoC não foram exportadas.

## Evidências

Commit da reversão: `c99efbbac1a1724a64b197d73d141070b8cf849b` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/c99efbbac1a1724a64b197d73d141070b8cf849b)). Commits do experimento revertidos: `a08461f`, `0494bd3`, `8629f57` (maio de 2023); demais reversões: `307e564`, `a9de541`.

- `contexto/slack/geral.md` — [fonte](../../contexto/slack/geral.md).
- `app/Http/Controllers/PacienteController.php` — [fonte](../../app/Http/Controllers/PacienteController.php).
- `docker-compose.yml` — [fonte](../../docker-compose.yml).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
