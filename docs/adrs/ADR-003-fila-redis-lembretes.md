# ADR-003: Enviar lembretes por fila Redis e worker

Status: Accepted

Data: 2020-02-12

## Contexto

Em 2020-02-10 (18h) o comando síncrono levou 14 minutos para uma frequência de dez, sobrepondo execuções e duplicando mensagens; a lentidão foi relatada em 2020-02-11. O canal registra o fechamento em 12/02 e a entrada em produção em 17/02.

## Opções consideradas

Apenas withoutOverlapping (paliativo que atrasaria lembretes); fila database (polling e locks pressionariam Postgres, além da dúvida do schema); SQS (o time ainda não estava na AWS); Redis com worker dedicado.

## Decisão

Selecionar agendamentos no comando e despachar um job por lembrete na fila notificacoes, processada por worker dedicado em Redis. Acrescentar withoutOverlapping e proteção de despacho por agendamento.

## Consequências positivas

O rastro relata comando em três segundos após a mudança e ausência de reclamações de duplicados desde o deploy.

## Consequências negativas

Redis e worker tornam-se serviços operacionais adicionais, visíveis no compose. O registro de 2024 mostra duplicações por timeouts: a decisão não garante entrega exatamente uma vez.

## Evidências

Commit: `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/e4cf1d529e4d30ee85d420fffeab644f8dae13a1)).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `app/Jobs/EnviarLembreteAgendamento.php` — [fonte](../../app/Jobs/EnviarLembreteAgendamento.php).
- `app/Console/Commands/EnfileirarLembretes.php` — [fonte](../../app/Console/Commands/EnfileirarLembretes.php).
- `app/Console/Kernel.php` — [fonte](../../app/Console/Kernel.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
