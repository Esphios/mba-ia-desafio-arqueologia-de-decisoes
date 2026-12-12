# ADR-007: Autenticar pacientes com tokens Sanctum

Status: Accepted  
Data: 2021-02-17

## Contexto

O paciente passa a acessar o sistema pelo app. O time discutiu explicitamente revogar acesso após perda de celular ou bloqueio do paciente.

## Opções consideradas

JWT com tymon/jwt-auth, blacklist ou token curto com refresh; token opaco persistido via Sanctum. Rafael considerou a revogação por linha mais simples que reconstituir sessão em torno de JWT.

## Decisão

Usar Sanctum para emitir token opaco e autenticar rotas. O rastro registra intenção de um token por dispositivo. O HEAD nomeia o token pelo dispositivo, mas createToken não substitui tokens anteriores com o mesmo nome; unicidade não é comprovada.

## Consequências positivas

Revogação por exclusão de registro e pacote oficial do ecossistema foram os motivos registrados.

## Consequências negativas

Há estado de autenticação no banco, demonstrado por personal_access_tokens. Needs Input: procedimento operacional de revogação e política efetiva de expiração não foram recuperados.

## Evidências

Commit: `4381c6bdf5612e4cd1f7d14a301e9133456816bc` ([alteração](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/4381c6bdf5612e4cd1f7d14a301e9133456816bc)).

- `contexto/slack/arquitetura.md` — [fonte](../../contexto/slack/arquitetura.md).
- `app/Http/Controllers/Api/V1/AuthController.php` — [fonte](../../app/Http/Controllers/Api/V1/AuthController.php).
- `routes/api.php` — [fonte](../../routes/api.php).

Os rastros são incompletos conforme [LEIA-ME](../../contexto/LEIA-ME.md). Código prova o mecanismo; a motivação só é atribuída quando registrada.
