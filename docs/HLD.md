# Horalis — High Level Design

Retrato do código e configuração do baseline `683762ff17c93179b597bb06c703a80d82d82d06`, cujo último commit funcional é `989d7cc`. A entrega documental não altera esses mecanismos. O [documento de 2019](ARQUITETURA.md) permanece fonte histórica. As [exportações](../contexto/LEIA-ME.md) têm lacunas; configuração de desenvolvimento e relatos de produção são distinguidos abaixo.

## Objetivo técnico

Atender agenda de clínicas com painel para recepção/profissionais, API para pacientes, armazenamento de anexos e processamento de lembretes. O app mobile é cliente externo; seu código não está disponível. A implementação permanece [monólito Laravel/Blade](adrs/ADR-001-monolito-laravel-blade.md) com [API REST versionada](adrs/ADR-005-api-rest-versionada.md).

## Arquitetura geral

PHP 8.2/Laravel 10 são os requisitos de [composer.json](../composer.json); o painel usa Blade e CSS estático, sem frontend separado. HTTP chega ao Nginx, que serve arquivos públicos e encaminha PHP para FPM. O mesmo código roda em aplicação HTTP, worker e scheduler. PostgreSQL persiste dados e tokens; Redis guarda fila, cache e sessões; S3 guarda objetos (no compose, o S3Mock local; em produção, segundo o relato de 2021, o serviço S3 da AWS, conforme [anexos](adrs/ADR-008-anexos-s3.md)). Não há GraphQL, microsserviço de agenda, Meilisearch, canal de e-mail de lembrete ou schema por clínica no estado atual.

O [compose](../docker-compose.yml) é a topologia executável de desenvolvimento. Os relatos de 2021/2022 confirmam [migração AWS](adrs/ADR-007-hospedagem-aws.md), duas instâncias atrás de balanceador, RDS e ElastiCache, mas não existe IaC atual que prove quantidade de instâncias em produção hoje. Os C4 descrevem a mesma arquitetura lógica e explicitam a realização local, sem inventar uma topologia operacional atual da AWS.

## Componentes

| Container local | Tecnologia e responsabilidade |
|---|---|
| `nginx` | Nginx 1.27.5, porta externa 8080, conteúdo público e FastCGI para app:9000 |
| `app` | Imagem PHP 8.2 FPM do [Dockerfile](../docker/Dockerfile); Laravel, controllers web/API, models e serviços. [Entrypoint](../docker/entrypoint.sh) espera banco e inicializa migrations/seed quando aplicável |
| `worker` | Mesma imagem, `queue:work redis`, filas notificacoes/default, tries=3 e timeout=60 |
| `scheduler` | Mesma imagem, `schedule:work`; agenda lembretes a cada dez minutos com withoutOverlapping |
| `postgres` | PostgreSQL 16.15; volume postgres-data; banco horalis e bootstrap do banco de testes |
| `redis` | Redis 7.2.16; fila, sessões e cache. Não tem volume persistente declarado no compose |
| `s3` | Adobe S3Mock 4.7.0, API S3 local, bucket inicial horalis-anexos, porta 9090 |

Dentro do container da aplicação: controllers web renderizam Blade; controllers Api/V1 retornam JSON; middleware IdentificarTenant preenche TenantContext; models usam BelongsToTenant/TenantScope; Disponibilidade calcula conflitos/horários; ArmazenamentoAnexos envia objetos e gera URL; model Agendamento publica evento de status, com listeners síncronos de log e lista de espera. A fábrica de canais liga CanalLembrete à cadeia WhatsApp/SMS. Os mesmos serviços/models são carregados nos processos CLI, sem serem novos containers.

## Fluxo de requisição

1. Navegador pede painel via Nginx; login cria sessão Redis. Rotas protegidas passam por auth e tenant, que usa tenant_id do usuário.
2. Controller consulta models com escopo global quando TenantContext está ativo e renderiza Blade. A API autentica [token Sanctum](adrs/ADR-006-tokens-sanctum.md) antes de definir tenant pelo paciente autenticado.
3. Na marcação pela API, há transação, lockForUpdate do profissional, verificação de conflito e de disponibilidade, criação e eventual cancelamento anterior. Uma disputa detectada retorna 409; horário fora da agenda retorna 422. Isso descreve o código, sem afirmar ausência de toda corrida possível.
4. Upload de anexo valida arquivo e grava metadados no banco e conteúdo no S3. Download autenticado responde redirecionamento à URL assinada de dez minutos; o navegador acessa o object store. O endpoint público local é diferente do endpoint interno, conforme [ArmazenamentoAnexos](../app/Anexos/ArmazenamentoAnexos.php).
5. Scheduler executa EnfileirarLembretes; seleciona agendados/confirmados nas próximas 24h pelo relógio da clínica, usa Cache::add por ID com validade de uma hora e despacha para [fila Redis](adrs/ADR-003-fila-redis-lembretes.md). Worker busca o agendamento por ID, verifica estado e envia pelo canal elegível. Marca lembrete_enviado_em depois do envio. Não há garantia de exactly-once.
6. Agendamento::alterarStatus emite evento ao mudar de fato o status. RegistrarMudancaDeStatus grava log; AvisarListaEspera marca entradas e grava log. O nome “avisar” não prova envio externo: o listener não chama provedor de mensagem.

## Modelo de dados

[Migrations](../database/migrations/) e [models](../app/Models/Agendamento.php) mostram schema compartilhado com tenant_id nas tabelas das clínicas ([decisão vigente](adrs/ADR-011-schema-unico-tenant-id.md)). Tenant e User representam clínicas e equipe. Paciente, Profissional e Servico ligam-se a Agendamento, que contém início/fim, status, convênio, link de teleconsulta e notas clínicas. Disponibilidade representa faixas por dia da semana; Bloqueio impede atendimento em períodos/datas; Anexo referencia agendamento e guarda caminho, tamanho e tipo; ListaEspera registra interesse por data/profissional e avisado_em. personal_access_tokens guarda tokens polimórficos; failed_jobs registra falhas.

CPF fica no Paciente e notas_clinicas no Agendamento, com casts encrypted. cpf_hash permite busca exata com HMAC-SHA256 do CPF normalizado, usando chave própria; nome continua buscado por ILIKE. A [criptografia em nível de campo](adrs/ADR-010-criptografia-campos.md) foi pré-condição para unificação e não cifra todos os dados do sistema. Datas de agenda são interpretadas no fuso da clínica; Tenant::agora centraliza relógio local. Não se declara armazenamento universal em UTC.

## Interfaces públicas

As [rotas web](../routes/web.php) expõem GET/POST /login, POST /logout, GET /agenda, criação e mudança de status de agendamentos, upload/download de anexos, pacientes, profissionais e lista de espera. GET /health retorna somente JSON status=ok; não testa banco, Redis ou S3, mas a rota está no grupo web (routes/web.php:12) e, com SESSION_DRIVER=redis (config/session.php:21), o middleware de sessão usa Redis na requisição.

As [rotas API](../routes/api.php) expõem POST /api/v1/auth/token (email, senha, clinica e dispositivo opcional); GET /api/v1/horarios; GET/POST /api/v1/agendamentos; DELETE /api/v1/agendamentos/{id}. Reagendamento usa POST com reagendar_de, não endpoint PUT separado. Após login a clínica vem do dono do token; X-Clinica foi proposto em 2021 (#arquitetura, 18/02/2021) e não é usado nas rotas atuais. A listagem pagina vinte itens. [Controllers](../app/Http/Controllers/Api/V1/AgendamentoController.php) são o contrato disponível; o workspace Postman histórico não é evidência recuperada.

Integrações de saída: API HTTPS Meta/WhatsApp Cloud, API HTTPS Twilio/SMS, S3 e Sentry quando configurados. Provedores têm timeout HTTP de dez segundos nos canais. Com [.env.example](../.env.example), WhatsApp e SMS usam driver log e DSN Sentry está vazio: nenhuma chamada real de mensagem é exigida pelo setup local. SMTP não é canal atual de lembretes. Detalhes do app e serviços externos ficam fora do limite do sistema.

## Escalabilidade

[Anexos S3](adrs/ADR-008-anexos-s3.md) e [sessões Redis](adrs/ADR-009-sessoes-redis.md) retiram esses estados do filesystem das instâncias; o rastro de 18/08/2021 confirma teste entre duas instâncias. Worker pode consumir fila separadamente do HTTP. O código não prova autoscaling, número atual de réplicas ou SLO. Migrations de schema único deixam de multiplicar trabalho por clínica; não eliminam locks/custo de índices em tabelas grandes. O histórico relata 900 clínicas em fevereiro de 2025, sem medição de capacidade. A busca de pacientes permanece em SQL no Postgres; o [experimento com buscador dedicado, rejeitado em 2023](adrs/ADR-012-rejeicao-meilisearch.md), não é dependência atual.

## Segurança

Painel usa sessão e middleware web/CSRF; API usa Bearer Sanctum e tenant do paciente autenticado. TenantScope filtra quando há contexto; não é RLS nem barreira física. CPF/notas são cifrados pela aplicação e CPF é buscado por HMAC; as chaves de exemplo são de desenvolvimento. Senhas usam hashing. O controller de anexos usa escopo do tenant e URLs temporárias. Mensagem de 10/08/2021 em #arquitetura (contexto/slack/arquitetura.md:123) registra intenção de bucket privado, bloqueio público e role mínima; a política real atual de produção não está no repo. [Interface de canais](adrs/ADR-004-interface-canais-lembrete.md) e [WhatsApp/fallback](adrs/ADR-013-whatsapp-fallback-sms.md) respeitam aceita_whatsapp antes de tentar esse canal; SMS requer telefone.

## Observabilidade

Sentry é integrado ao Handler e condicionado à configuração; o postmortem comprova detecção histórica. [Logging](../config/logging.php) admite canais e .env.example seleciona stderr. Listener de status registra IDs, tenant e usuário. Logs de lembrete em desenvolvimento incluem telefone e mensagem. failed_jobs, três tentativas e backoff 30/120/300 apoiam diagnóstico/reprocessamento; timeout do job é 30, do worker 60, retry_after Redis 90. /health é liveness simples (ver nota de sessão em Interfaces públicas); não há dashboard, métricas ou tracing distribuído comprovados no código.

## Riscos

- O escopo é condicional: com contexto ausente consultas podem atravessar clínicas. SQL cru e bypass do escopo exigem cuidado, como a ata já reconhece. TenantContext é singleton; limpeza entre ciclos longos merece verificação operacional. Não foi executado ensaio de isolamento nesta entrega documental.
- A ata planejava tenant_id no payload do job, mas o construtor atual recebe apenas agendamentoId. O worker faz consulta por ID sem definir TenantContext. Isso deve ser avaliado, sem reescrever a fonte nem tratar intenção como proteção implementada.
- Enviar externamente antes de gravar lembrete_enviado_em deixa janela de duplicação em falha/retry. Cache de despacho expira; não prova deduplicação de entrega no provedor.
- Evento de status é disparado durante caminhos que usam transação; o listener não mostra outbox ou entrega pós-commit. Lista de espera marcada como avisada só tem log como saída demonstrável.
- Tokens Sanctum não expiram: sanctum.expiration é null (config/sanctum.php:52) e createToken não define validade (AuthController.php:36); a revogação depende de apagar o registro. O CORS libera qualquer origem, método e cabeçalho em api/* (config/cors.php:22). Se isso é adequado em produção é Needs Input.
- Redis e S3Mock locais não declaram persistência; o volume Postgres não é política de backup. Disponibilidade, recuperação e políticas atuais da AWS são Needs Input.
- URL temporária pode ser compartilhada enquanto válida; log de mensagens contém informação de paciente. Custódia/rotação de chaves, acesso direto ao banco e política de logs de produção são Needs Input.
- O documento de 2019 contém próximos passos que não foram implementados; a presença de GraphQL, microsserviço ou push notification em rastros isolados não comprova componente no HEAD.

[Índice das decisões](adrs/README.md) · [C1](c4/horalis-c1.puml) · [C2](c4/horalis-c2.puml) · [C3](c4/horalis-c3.puml) · [Processo](../README.md)
