# ADR-016: Compartilhar cálculo de disponibilidade no monólito

Status: Accepted  
Data: 2025-01-21

relates to: [ADR-006](ADR-006-api-rest-versionada.md)

## Contexto

O commit extrai regras para App\Agenda\Disponibilidade, com uso no painel; em fevereiro o endpoint de horários passa a usá-lo. O serviço é uma classe no mesmo processo, não um container ou microsserviço.

## Opções consideradas

Regras antes no controller; serviço compartilhado no monólito é a implementação observada. Needs Input: razões da extração, alternativas avaliadas e critérios de desenho não aparecem nos rastros.

## Decisão

Concentrar checagem de conflito e cálculo de horários livres no serviço Disponibilidade, consumido pelo painel e API. A data corresponde ao commit da extração, sem presumir aprovação anterior.

## Consequências positivas

O código atual mostra regras comuns usadas pelas duas interfaces e testes dedicados. Needs Input: não atribuir objetivo ou redução de defeitos sem evidência.

## Consequências negativas

O serviço permanece acoplado aos models Eloquent. Needs Input: tradeoffs assumidos pelo time não constam das fontes. RelatorioFaltas não consome esse serviço: no commit ele apenas passa a usar o relógio do tenant.

## Evidências

Commit: `e3b22522a2d372e212768e44a73b79c11eb419ce` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/e3b22522a2d372e212768e44a73b79c11eb419ce)).

- `app/Agenda/Disponibilidade.php` — [fonte](../../app/Agenda/Disponibilidade.php).
- `app/Http/Controllers/AgendamentoController.php` — [fonte](../../app/Http/Controllers/AgendamentoController.php).
- `app/Http/Controllers/Api/V1/HorarioController.php` — [fonte](../../app/Http/Controllers/Api/V1/HorarioController.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
