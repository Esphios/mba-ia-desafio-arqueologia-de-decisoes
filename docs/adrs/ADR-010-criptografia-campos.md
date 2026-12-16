# ADR-010: Criptografar campos sensíveis e pesquisar CPF por HMAC

Status: Accepted

Data: 2022-05-04

## Contexto

A DPO condicionou a base única à criptografia de CPF e notas clínicas. Rafael aceita em 04/05. O commit de 10/05 implementa os casts; o HMAC entra em 12/05 e o comando de conversão dos dados existentes (`1896d92`) em 17/05; a execução da conversão em produção não consta nas fontes (Needs Input).

## Opções consideradas

Confiar só em criptografia de disco/RDS foi considerado insuficiente pela DPO para consulta direta. Criptografar depois da unificação foi explicitamente recusado; campos criptografados antes da migração com hash para busca foi aceito.

## Decisão

Usar casts encrypted para CPF do paciente e notas do agendamento; CPF normalizado tem HMAC-SHA256 com chave própria para igualdade de busca. Converter existentes antes da unificação.

## Consequências positivas

O e-mail exige que leitura direta da tabela não exponha os campos em claro e que busca por CPF continue possível. O código sustenta ambos os mecanismos; não houve ensaio de produção nesta reconstrução.

## Consequências negativas

A aplicação continua capaz de descriptografar: isso não substitui autorização por tenant. Chaves devem ficar fora do banco segundo a DPO. Needs Input: custódia, rotação e evidência operacional de conversão completa não estão disponíveis além das confirmações recuperadas.

## Evidências

Commit: `1be1d2263713a962e87f4fadc2d13e584cc94b6c` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/1be1d2263713a962e87f4fadc2d13e584cc94b6c)).

- `contexto/emails/2022-05-03-dpo-criptografia.md` — [fonte](../../contexto/emails/2022-05-03-dpo-criptografia.md).
- `app/Models/Paciente.php` — [fonte](../../app/Models/Paciente.php).
- `app/Models/Agendamento.php` — [fonte](../../app/Models/Agendamento.php).
- `app/Criptografia/HashCpf.php` — [fonte](../../app/Criptografia/HashCpf.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
