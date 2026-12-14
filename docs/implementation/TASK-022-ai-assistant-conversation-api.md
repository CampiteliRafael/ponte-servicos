# TASK-022 — API de conversas, mensagens e rascunhos

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-01 a AI-RF-06, AI-RF-09 e AI-RF-10; seções 12–15, 18 e 21.1 de `docs/14-ai-assistant.md`.
- **Dependências:** TASK-021; FEAT-003 (sessão, CLIENT ativo, CSRF, Origin e throttling); FEAT-004 (contratos atuais de solicitação).
- **Arquivos/módulos de referência:** `apps/api/src/app.module.ts`, `apps/api/src/service-requests/`, DTOs/guards/middlewares existentes e cliente web de API.

## Objetivo e escopo

Implementar endpoints autenticados para criar/listar/retomar conversas, consultar histórico, enviar mensagens, solicitar retry, editar rascunho e abandonar conversa. A API é autoridade de autorização, estado, validação, ordenação e prontidão do rascunho.

O processamento de IA será solicitado de forma durável pela Outbox; esta Task grava mensagem e evento na mesma transação, mas o despacho efetivo fica na TASK-023.

## Atividades

- Registrar controllers/providers na composição atual do `AppModule`, sem presumir módulo Nest independente.
- Implementar os contratos HTTP aprovados na seção 14 e erros da seção 21.1.
- Reutilizar autenticação, papel CLIENT ativo, propriedade, CSRF, Origin, correlationId e throttling existentes.
- Criar/listar até 20 conversas próprias; limitar a 5 conversas ativas; não renovar expiração ao abrir/listar/consultar.
- Consultar conversa com até 100 mensagens (50 USER e até 50 ASSISTANT), respeitando propriedade e expiração.
- Aceitar mensagem de até 2.000 caracteres, limite de 50 mensagens USER por conversa, 10 mensagens/minuto por usuário e uma mensagem em processamento por conversa.
- Implementar `Idempotency-Key` com fingerprint do corpo: repetição idêntica retorna a operação existente; reutilização com corpo diferente retorna conflito.
- Na mesma transação, persistir mensagem e evento Outbox com identificadores e geração; somente após commit retornar `202 Accepted`.
- Implementar retry explícito de mensagem FAILED com nova `processingGeneration` e novo evento Outbox.
- Implementar PATCH de rascunho com campos permitidos, controle de versão e hash; bloquear edição enquanto houver mensagem em processamento.
- Calcular prontidão por validação determinística do backend, usando enums e regras atuais de ServiceRequest; o modelo não determina status READY.
- Implementar abandono e impedir novas operações sobre conversa encerrada/expirada.
- Manter a resposta e o histórico em envelopes compatíveis com convenções atuais da API.

## Critérios de conclusão

- [ ] Todos os endpoints de conversa/mensagem/rascunho/abandono definidos na seção 14 estão implementados e cobertos pela allowlist BFF em Task própria.
- [ ] Toda leitura/mutação verifica sessão CLIENT ativa e proprietário; ID não substitui autorização.
- [ ] CSRF e Origin seguem os mecanismos existentes.
- [ ] Limites de conversa, mensagens, frequência, tamanho e concorrência são aplicados no backend.
- [ ] Idempotência da mensagem distingue repetição idêntica de reutilização de chave com conteúdo diferente.
- [ ] Mensagem e evento Outbox são persistidos atomicamente; falha na gravação não retorna aceite.
- [ ] Retry cria nova geração sem duplicar mensagem original.
- [ ] Edição manual aplica versão/hash e invalida revisão anterior.
- [ ] Expiração é verificada antes de qualquer leitura ou mutação.
- [ ] Erros e respostas seguem os contratos documentados e não expõem dados internos.
- [ ] Nenhuma regra de criação de solicitação é duplicada nesta API.

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| CLIENT inicia/lista/retoma apenas conversas próprias | HTTP/PostgreSQL | Pendente | Testes de controller/integração |
| Acesso cruzado e UUID de outro usuário | Segurança/HTTP | Pendente | Testes IDOR |
| Limite de conversas/mensagens/tamanho/frequência | Unitário + HTTP | Pendente | Testes de limites |
| Idempotência de mensagem | PostgreSQL/concorrência | Pendente | Testes de repetição |
| Aceite de mensagem grava Outbox atomicamente | PostgreSQL | Pendente | Teste transacional |
| Edição manual com versão antiga | HTTP/PostgreSQL | Pendente | Testes de conflito |
| Abandono/expiração bloqueiam mutações | HTTP/PostgreSQL | Pendente | Testes de ciclo de vida |
| CSRF, Origin e papel CLIENT | Segurança/HTTP | Pendente | Testes de autorização |

## Limites

Não chamar Ollama no controller nem executar inferência na requisição. Não implementar SSE, UI ou confirmação/publicação nesta Task. Não criar rate limiter novo; reutilizar o mecanismo atual.

## Evidências

A preencher durante a execução. Nenhum endpoint foi implementado nesta decomposição documental.