# ADR-012: Unificar clínicas em schema com tenant_id

Status: Accepted  
Data: 2022-05-20

supersedes: [ADR-002](ADR-002-schemas-por-clinica.md)

depends on: [ADR-011](ADR-011-criptografia-campos.md)

## Contexto

O postmortem associa cinco horas e meia de falha a migrations sequenciais e estado misto. A ata de 20/05 fecha a mudança com criptografia como pré-condição. Divergência: em #geral, 17/10/2023, Helena atribui a mudança à economia e Thiago confirma queda da conta. Adota-se a ata contemporânea: ela declara que redução de custo era efeito colateral, não motivo; o relato retrospectivo não apaga essa distinção.

## Opções consideradas

Paralelizar schemas (reduz tempo, preserva crescimento e estado misto); banco por clínica (agrava migração/conexões); schema único com RLS (receio de estado de sessão em conexões reaproveitadas e falta de domínio do time); schema único com escopo global na aplicação (escolhido). Esses receios são a avaliação histórica do time, não impossibilidades gerais do PostgreSQL.

## Decisão

Migrar para tabelas compartilhadas com tenant_id, BelongsToTenant, TenantScope e identificação pelo usuário/token. Migrations passam a rodar uma vez. A ata exige criptografia antes; a confirmação de 27/06 registra contagens batendo. A remoção de schema chega em 28/06.

## Consequências positivas

A ata elimina o multiplicador de migrations e o estado misto entre clínicas; redução de conexões/metadados é efeito colateral esperado, e #geral depois relata economia.

## Consequências negativas

Consultas fora do escopo podem atravessar tenants. O HEAD só filtra quando TenantContext está ativo. Divergência de implementação: a ata planeja tenant_id no payload dos jobs, mas EnviarLembreteAgendamento recebe apenas agendamentoId. Needs Input: não declarar isolamento universal nem considerar o plano evidência de implementação.

## Evidências

Commit: `396964c118618412a1348f5e32f91c7936a3d59d` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/396964c118618412a1348f5e32f91c7936a3d59d)).

- `contexto/atas/2022-05-20-reuniao-tenancy.md` — [fonte](../../contexto/atas/2022-05-20-reuniao-tenancy.md).
- `contexto/slack/geral.md` — [fonte](../../contexto/slack/geral.md).
- `docs/postmortems/2022-04-12-deploy-travado.md` — [fonte](../../docs/postmortems/2022-04-12-deploy-travado.md).
- `app/Tenancy/TenantScope.php` — [fonte](../../app/Tenancy/TenantScope.php).
- `app/Http/Middleware/IdentificarTenant.php` — [fonte](../../app/Http/Middleware/IdentificarTenant.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
