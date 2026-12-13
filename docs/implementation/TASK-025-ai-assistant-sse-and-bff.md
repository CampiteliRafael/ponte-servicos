# TASK-025 — Eventos SSE, Redis Pub/Sub e adaptação do BFF

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-02, AI-RF-10 e AI-RF-11; seções 16.1, 16.2, 21.2 e 21.7 de `docs/14-ai-assistant.md`; ADR-0011 e ADR-0019.
- **Dependências:** TASK-020 (prova de SSE); TASK-022 (eventos de estado e autorização); TASK-023 (Redis Pub/Sub); TASK-024 (eventos após persistência).
- **Arquivos/módulos de referência:** `apps/web/src/app/api/[...path]/route.ts`, `apps/web/src/lib/api-proxy.ts`, `apps/api/src/app.module.ts` e infraestrutura Redis atual.

## Objetivo e escopo

Entregar notificação de mudanças de estado por SSE, com Redis Pub/Sub como transporte interno entre worker e processo HTTP, e streaming transparente pelo BFF Next.js. PostgreSQL continua sendo fonte de verdade; SSE não transporta conteúdo de mensagem nem substitui consulta HTTP.

## Atividades

- Implementar assinatura Redis compartilhada por processo HTTP e distribuidor em memória por conversationId.
- Implementar endpoint SSE autenticado, com verificação de sessão CLIENT e propriedade antes de registrar conexão.
- Permitir somente eventos definidos: message.processing, message.completed, message.failed, conversation.updated e conversation.closed.
- Publicar evento mínimo após commit para alterações feitas pela API e após persistência para resultado do worker.
- Aplicar keep-alive de 20s, retry sugerido de 3s e máximo de 3 conexões por usuário no processo.
- Implementar exceção específica no BFF: sem timeout de 15s somente na rota SSE, sem buffering, com propagação de cancelamento e headers apropriados.
- Manter allowlist explícita de método/caminho; não liberar prefixo genérico.
- Implementar fallback frontend por polling a cada 3s durante processamento; ao ficar ocioso, encerrar polling e SSE.
- Ao reconectar, consultar estado persistido; não implementar replay de eventos Redis Pub/Sub.

## Critérios de conclusão

- [ ] SSE exige sessão e proprietário válidos; ID de conversa não substitui autorização.
- [ ] Payload contém somente IDs opacos, sequência, status e timestamp, nunca texto ou rascunho.
- [ ] Redis Pub/Sub é interno e não expõe credenciais/canais ao navegador.
- [ ] Eventos são publicados somente após commit/persistência.
- [ ] Assinatura Redis é compartilhada por processo, sem assinatura por conexão.
- [ ] BFF transmite stream sem buffering e cancela upstream ao desconectar.
- [ ] Timeout global de 15s permanece para todas as rotas não SSE.
- [ ] Allowlist é explícita por rota e método.
- [ ] Keep-alive, reconexão e limite de conexões seguem a especificação.
- [ ] Fallback por polling recupera estado após perda de evento.

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| SSE apenas para proprietário | HTTP/segurança | Pendente | Testes de autorização |
| Evento mínimo sem conteúdo | Unitário/contrato | Pendente | Schema de payload |
| Pub/Sub distribuído às conexões locais | Integração Redis | Pendente | Teste do distribuidor |
| Perda/duplicidade de evento | Integração/E2E | Pendente | Recuperação por GET |
| BFF sem buffering e sem timeout padrão | Integração/runtime | Pendente | Teste streaming |
| Cancelamento após desconexão | Integração/runtime | Pendente | Teste AbortSignal |
| Limite de conexões por usuário | Unitário/integração | Pendente | Teste de capacidade |

## Limites

Não usar WebSocket nem streaming de tokens. Não tornar Redis Pub/Sub fonte de verdade ou canal acessível ao browser. Não ampliar timeout global nem limite geral de corpo do BFF.

## Evidências

A preencher durante a execução. Nenhum endpoint SSE ou alteração no BFF foi implementado nesta decomposição documental.