# ADR-013: Emitir evento interno ao alterar status

Status: Accepted  
Data: 2022-10-04

## Contexto

O commit centraliza a alteração de status no model e publica evento usado por painel e API. Depois surgem listeners de log e lista de espera. Não é uma migração para microsserviços nem event sourcing.

## Opções consideradas

Evento interno é o mecanismo comprovado. Needs Input: não foi recuperada discussão com alternativas, nem motivação original; utilidade posterior não prova intenção anterior.

## Decisão

Despachar AgendamentoStatusAlterado após salvar uma mudança real de status, com agendamento e status anterior. Listeners são registrados no EventServiceProvider e não implementam fila.

## Consequências positivas

O HEAD conecta a mesma ocorrência a log e lista de espera sem chamadas desses listeners nos controllers. É efeito observável do código; Needs Input: benefícios medidos ou intenção original não constam das fontes.

## Consequências negativas

AvisarListaEspera apenas marca avisado_em e escreve log; não comprova mensagem ao paciente. Needs Input: semântica transacional pretendida e tratamento de falha de listener não estão documentados.

## Evidências

Commit: `8aad4ed19f20dd9810bcc786988511cd9442b0ff` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/8aad4ed19f20dd9810bcc786988511cd9442b0ff)).

- `app/Events/AgendamentoStatusAlterado.php` — [fonte](../../app/Events/AgendamentoStatusAlterado.php).
- `app/Models/Agendamento.php` — [fonte](../../app/Models/Agendamento.php).
- `app/Providers/EventServiceProvider.php` — [fonte](../../app/Providers/EventServiceProvider.php).
- `app/Listeners/AvisarListaEspera.php` — [fonte](../../app/Listeners/AvisarListaEspera.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
