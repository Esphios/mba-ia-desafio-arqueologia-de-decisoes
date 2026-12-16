# ADR-013: Priorizar WhatsApp direto com fallback SMS

Status: Accepted

Data: 2023-09-12

amends: [ADR-004](ADR-004-interface-canais-lembrete.md)

depends on: [ADR-003](ADR-003-fila-redis-lembretes.md)

## Contexto

O anúncio de 12/09 relata piloto de 40 clínicas em julho/agosto com faltas de 18% para 11%. Esses números são relato do piloto, não garantia causal ou de resultado para todas as clínicas. Needs Input: o piloto de 40 clínicas em julho/agosto não tem commit anterior a 2023-09-05 (primeiro commit do canal WhatsApp) e seus dados completos não foram preservados; o relato é a única fonte.

## Opções consideradas

Só SMS (mais caro por mensagem e menor leitura segundo Rafael); BSPs (sobretaxa e outro intermediário com dados de paciente); Cloud API da Meta direta, com SMS de fallback. As razões contra BSPs vêm de resposta retrospectiva no mesmo dia do anúncio (12/09), a uma pergunta de quem chegou depois; Needs Input: não há registro de comparação feita antes da implementação.

## Decisão

Tentar WhatsApp apenas com aceite do paciente e telefone; se não elegível ou se falhar, tentar SMS. Usar Cloud API da Meta diretamente e template aprovado. O canal de e-mail foi removido depois, em 2023-12-05, pelo commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (remoção de app/Lembretes/Canais/EmailCanal.php); não existe canal de e-mail atual. Needs Input: o motivo dessa remoção não consta nas fontes e não é atribuído a esta decisão.

## Consequências positivas

Reaproveita CanalLembrete, como o time confirma no anúncio. A opção direta evita o intermediário adicional citado na discussão.

## Consequências negativas

Há dependência de provedores externos e aceite do paciente; a cadeia pode falhar integralmente (FalhaNoEnvioDoLembrete). Needs Input: custo real consolidado e dados completos do piloto não foram preservados.

## Evidências

Commit: `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/16d93d2f5ca9cd398f70e06a17c8811a35c29fab)).

- `contexto/slack/geral.md` — [fonte](../../contexto/slack/geral.md).
- `app/Lembretes/CanalComFallback.php` — [fonte](../../app/Lembretes/CanalComFallback.php).
- `app/Lembretes/Canais/WhatsAppCloud.php` — [fonte](../../app/Lembretes/Canais/WhatsAppCloud.php).
- `config/lembretes.php` — [fonte](../../config/lembretes.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
