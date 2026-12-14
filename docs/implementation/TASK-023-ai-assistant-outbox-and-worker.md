# TASK-023 — Transactional Outbox, Dispatcher e infraestrutura do AI Worker

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-02 e AI-RF-11; seções 15.1, 16.2–16.6 e 21.3–21.4 de `docs/14-ai-assistant.md`; ADR-0009 e ADR-0019.
- **Dependências:** TASK-021 e TASK-022; infraestrutura Redis/BullMQ existente; worker atual em `apps/api/src/worker/main.ts`.
- **Arquivos/módulos de referência:** worker existente, configuração BullMQ/Redis, PrismaService, conexão `pg.Client` e logs JSON existentes.

## Objetivo e escopo

Implementar o transporte durável entre API e inferência. O Outbox Dispatcher publica eventos persistidos no PostgreSQL em fila BullMQ isolada; o AI Worker consome os jobs no processo worker existente. LISTEN/NOTIFY apenas ativa o Dispatcher; não substitui a Outbox.

Esta Task entrega a infraestrutura de despacho, reserva, retry, recuperação e ciclo de vida do job. A integração com o provedor Ollama e o processamento de saída estruturada ficam na TASK-024.

## Atividades

- Implementar conexão dedicada `pg.Client` para LISTEN/NOTIFY, separada do pool Prisma.
- Implementar coordenador de conexão/reconexão, estados, classificação de falhas, Full Jitter, single-flight e coalescing conforme seção 16.5.
- Confirmar LISTEN antes da varredura de recuperação na inicialização/reconexão.
- Implementar seleção e claim em transação curta com `FOR UPDATE SKIP LOCKED`, claim token e lease; commit antes de chamar BullMQ.
- Processar lote máximo de 10 eventos e manter uma única varredura ativa por processo.
- Usar jobId estável derivado do outboxEventId; marcar PUBLISHED somente após confirmação de aceitação BullMQ e somente se claim token ainda for válido.
- Implementar até 3 ciclos de despacho com até 5 tentativas por ciclo, classificação TRANSIENT/PERMANENT/UNKNOWN e agendamento de timer único para availableAt/leaseExpiresAt; não criar polling periódico.
- Recuperar claims expirados e eventos PENDING na inicialização/reconexão; respeitar estado de conversa/mensagem e marcar eventos encerrados como CANCELLED.
- Registrar Dispatcher e AI Worker como componentes logicamente separados no processo worker atual; fila de IA isolada da fila de retenção, concorrência inicial 1.
- Integrar shutdown gracioso de 30 segundos, bloqueio de novas operações, drenagem de publicações e proteção contra callbacks tardios.
- Implementar health status, métricas, logs e resumo JSON definidos na seção 16.6, sem stack externa.
- Preparar o consumidor BullMQ com validação de payload e encaminhamento para o serviço de inferência da TASK-024.

## Critérios de conclusão

- [ ] Outbox é fonte durável e eventos só são marcados PUBLISHED após aceitação confirmada pelo BullMQ.
- [ ] LISTEN/NOTIFY usa conexão dedicada e payload serve somente como sinal.
- [ ] Recuperação ocorre na inicialização e reconexão, após LISTEN confirmado.
- [ ] Claims usam token/lease e impedem atualização por reserva antiga.
- [ ] JobId estável e retry limitado impedem duplicação lógica; não se presume exactly-once.
- [ ] Falhas TRANSIENT/PERMANENT/UNKNOWN seguem a política aprovada.
- [ ] Timer único substitui polling periódico para availableAt/lease; timer é cancelado no shutdown.
- [ ] Fila de IA é isolada da retenção e tem concorrência inicial 1.
- [ ] Shutdown respeita prazo global de 30s e não marca publicação incerta como publicada.
- [ ] Health, métricas e logs não contêm conteúdo conversacional ou credenciais.
- [ ] Worker atual de retenção continua funcionando independentemente da saúde do Dispatcher.

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| LISTEN confirmado antes da varredura | Integração PostgreSQL | Pendente | Teste de ciclo de vida |
| NOTIFY duplicado/coalescing | Integração PostgreSQL | Pendente | Teste do Dispatcher |
| Dois Dispatchers concorrentes | PostgreSQL/concorrência | Pendente | Teste SKIP LOCKED |
| Lease expira e claim antigo não atualiza | PostgreSQL | Pendente | Teste fencing |
| BullMQ aceita e processo cai antes de marcar PUBLISHED | Integração Redis/PostgreSQL | Pendente | Teste de recuperação |
| Retry e esgotamento por ciclo | Unitário/integração | Pendente | Teste de classificação |
| Conversa encerrada antes do despacho | Integração | Pendente | Teste CANCELLED |
| Shutdown durante publicação | Integração | Pendente | Teste de drenagem |
| Falha Dispatcher não interrompe retenção | Integração worker | Pendente | Teste de isolamento |

## Limites

Não criar processo operacional adicional, fila compartilhada com retenção, polling periódico, dead-letter UI ou monitoramento externo. Não implementar inferência nesta Task.

## Evidências

A preencher durante a execução. Nenhum worker ou fila foi alterado nesta decomposição documental.