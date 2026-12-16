# ADR-004: Desacoplar canais de lembrete por interface

Status: Accepted

Data: 2020-03-10

amended by: [ADR-013](ADR-013-whatsapp-fallback-sms.md)

## Contexto

Em 10/03/2020 Helena relatou que seis clínicas diziam que o paciente não lê e-mail, e que a Odonto Vila Mariana mediu faltas de 22% em fevereiro (`contexto/slack/arquitetura.md`, linhas 46-47). Em 10/03 Rafael recusou acoplar o job ao Twilio porque WhatsApp já era esperado para o futuro.

## Opções consideradas

Manter só e-mail com texto/horário melhor (Helena considerou insuficiente); chamar Twilio diretamente no job; interface CanalLembrete com implementações de e-mail e SMS, preparada para outro canal.

## Decisão

Introduzir CanalLembrete entre job e provedores, inicialmente com SMS via Twilio e seleção global por configuração. Rafael justificou o Twilio por API simples e número brasileiro (linha 54). O canal de e-mail foi removido em 2023-12-05 pelo commit `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (remoção de app/Lembretes/Canais/EmailCanal.php); a abstração permanece. Needs Input: o motivo dessa remoção não consta nas fontes.

## Consequências positivas

Em 12/09/2023 o time relata incorporar WhatsApp e cadeia de fallback quase sem alterar o job, atribuindo isso à interface de 2020.

## Consequências negativas

A escolha inicial era um canal para todos, sem configuração por clínica (limitação explícita da discussão). Needs Input: custo comparativo da abstração não foi medido nas fontes, e não há comparação do Twilio com outros provedores de SMS além de a escolha registrar que Rafael "olhou o Twilio".

## Evidências

Commit: `850b301b9730bc3157ab30506e9cbb5809d42bc2` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/850b301b9730bc3157ab30506e9cbb5809d42bc2)).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `app/Lembretes/CanalLembrete.php` — [fonte](../../app/Lembretes/CanalLembrete.php).
- `app/Lembretes/FabricaDeCanais.php` — [fonte](../../app/Lembretes/FabricaDeCanais.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
