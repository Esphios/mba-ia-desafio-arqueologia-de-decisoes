# ADR-009: Guardar anexos em S3 com URL temporária

Status: Accepted  
Data: 2021-08-10

relates to: [ADR-008](ADR-008-hospedagem-aws.md)

## Contexto

A segunda instância fez uploads locais retornarem 404 ao download pela outra. O canal registra o diagnóstico e a decisão em 10/08.

## Opções consideradas

Disco local era o mecanismo existente; S3 com URL pré-assinada é a escolha registrada. Needs Input: não consta comparação com filesystem compartilhado ou outros object stores.

## Decisão

Mover anexos para S3 privado e entregar download por URL temporária. No HEAD a validade é dez minutos e o controller redireciona. Cerca de 41 mil arquivos foram copiados, segundo a confirmação de 18/08.

## Consequências positivas

O rastro de 18/08 confirma upload/download alternando instância. O arquivo não precisa residir no servidor que atende a requisição.

## Consequências negativas

O navegador passa a depender do endpoint do object store e da validade da URL, observável no código. Needs Input: mensuração de custos/latência e política atual do bucket não estão no repositório.

## Evidências

Commit: `1eec607b7224b31120340e53d9a06d750b6213fa` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/1eec607b7224b31120340e53d9a06d750b6213fa)).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `app/Anexos/ArmazenamentoAnexos.php` — [fonte](../../app/Anexos/ArmazenamentoAnexos.php).
- `app/Http/Controllers/AnexoController.php` — [fonte](../../app/Http/Controllers/AnexoController.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
