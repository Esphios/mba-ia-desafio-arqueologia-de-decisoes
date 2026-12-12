# ADR-005: Desacoplar canais de lembrete por interface

Status: Accepted  
Data: 2020-03-10

amended by: [ADR-015](ADR-015-whatsapp-fallback-sms.md)

## Contexto

Clínicas relataram baixa leitura de e-mail. Em 10/03 Rafael recusou acoplar o job ao Twilio porque WhatsApp já era esperado para o futuro.

## Opções consideradas

Manter só e-mail com texto/horário melhor (Helena considerou insuficiente); chamar Twilio diretamente no job; interface CanalLembrete com implementações de e-mail e SMS, preparada para outro canal.

## Decisão

Introduzir CanalLembrete entre job e provedores, inicialmente com SMS via Twilio e seleção global por configuração. O e-mail era implementação histórica e foi removido; a abstração permanece.

## Consequências positivas

Em 12/09/2023 o time relata incorporar WhatsApp e cadeia de fallback quase sem alterar o job, atribuindo isso à interface de 2020.

## Consequências negativas

A escolha inicial era um canal para todos, sem configuração por clínica (limitação explícita da discussão). Needs Input: custo comparativo da abstração não foi medido nas fontes.

## Evidências

Commit: `850b301b9730bc3157ab30506e9cbb5809d42bc2` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/850b301b9730bc3157ab30506e9cbb5809d42bc2)).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `app/Lembretes/CanalLembrete.php` — [fonte](../../app/Lembretes/CanalLembrete.php).
- `app/Lembretes/FabricaDeCanais.php` — [fonte](../../app/Lembretes/FabricaDeCanais.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
