# ADR-001: Monólito Laravel com painel Blade

Status: Accepted  
Data: 2019-04-02

## Contexto

O MVP tinha três meses e duas pessoas com experiência em PHP/Laravel. A ata do kickoff registra a escolha; o commit anterior já retirava o frontend do skeleton. A data é a deliberação explícita da ata, não a criação do projeto.

## Opções consideradas

Monólito PHP/Laravel com Blade; backend Node com SPA React. A segunda opção exigia curva de aprendizado e dois projetos que o prazo não comportava.

## Decisão

Entregar o sistema em um monólito Laravel, com telas renderizadas em Blade. O aparecimento da API depois não prova separação do monólito.

## Consequências positivas

Reutilizar a experiência do time e atender formulários e listagens dentro do prazo, conforme a ata.

## Consequências negativas

A opção de frontend separado foi adiada. Needs Input: não há avaliação documentada dos custos futuros de acoplamento do painel.

## Evidências

Commit: `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/92b00f0e34422d1bbdec3530c7f7677bfaa929cc)).

- `contexto/atas/2019-04-02-kickoff-tecnico.md` — [fonte](../../contexto/atas/2019-04-02-kickoff-tecnico.md).
- `composer.json` — [fonte](../../composer.json).
- `resources/views/layouts/painel.blade.php` — [fonte](../../resources/views/layouts/painel.blade.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
