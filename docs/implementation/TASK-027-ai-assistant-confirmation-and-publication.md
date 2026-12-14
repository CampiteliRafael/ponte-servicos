# TASK-027 — Confirmação idempotente e publicação da solicitação

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-07, AI-RF-08 e AI-RF-10; seções 4, 13, 15.1, 15.3, 18 e 21.1 de `docs/14-ai-assistant.md`; ADR-0019.
- **Dependências:** TASK-020 (fronteira transacional validada); TASK-021 (persistência/idempotência); TASK-022 (API); TASK-026 (contrato de revisão/anexos); FEAT-004 (ServiceRequestService existente).
- **Arquivos/módulos de referência:** `apps/api/src/service-requests/service-request.service.ts`, controller/DTO atuais e persistência Prisma.

## Objetivo e escopo

Implementar a confirmação explícita e idempotente de uma versão exata do rascunho. O backend deve revalidar proprietário, estado, versão/hash, conteúdo e anexos e reutilizar `ServiceRequestService.create`, preservando as regras de domínio existentes.

A confirmação nunca será iniciada pelo modelo. O cliente só poderá publicar após revisar e confirmar a versão apresentada.

## Atividades

- Receber `Idempotency-Key`, versão/hash do rascunho e arquivos multipart opcionais.
- Verificar sessão CLIENT ativa, proprietário, conversa ativa, prazo, estado READY_FOR_REVIEW e versão/hash atuais.
- Calcular fingerprint canônico do rascunho e hashes dos anexos na ordem recebida.
- Repetição da mesma chave/fingerprint retorna a solicitação já criada; mesma chave com fingerprint diferente retorna `409 IDEMPOTENCY_KEY_REUSED`.
- Concorrência com edição, expiração ou confirmação deve ser serializada; versão antiga retorna `409 DRAFT_VERSION_CONFLICT`.
- Chamar `ServiceRequestService.create(clientId, input, files)` e preservar validações, status, prazos e armazenamento de anexos do domínio.
- Persistir associação da confirmação e resultado idempotente conforme a fronteira transacional validada na TASK-020.
- Não manter texto conversacional no registro idempotente; conservar apenas metadados pelo prazo aprovado.
- Após sucesso, marcar a conversa como publicada e remover dados conversacionais conforme a política, preservando a solicitação e a chave idempotente.
- Após falha, não deixar solicitação parcial; manter rascunho/conversa disponíveis quando seguro para nova tentativa.

## Critérios de conclusão

- [ ] Confirmação exige autenticação, propriedade, CSRF, versão/hash e chave idempotente.
- [ ] Somente versão READY_FOR_REVIEW atual pode ser publicada.
- [ ] Mesma chave e fingerprint retornam o mesmo resultado sem duplicar solicitação.
- [ ] Reutilização da chave com fingerprint diferente retorna conflito.
- [ ] Edição/expiração/dupla confirmação concorrente não produz publicação duplicada.
- [ ] Caso de uso existente `ServiceRequestService.create` é reutilizado; nenhuma regra de domínio é duplicada.
- [ ] Anexos respeitam exatamente os limites, formatos e validações do endpoint existente.
- [ ] Falha de persistência não deixa publicação parcial nem apaga rascunho.
- [ ] Sucesso encerra a conversa e preserva solicitação e registro idempotente.
- [ ] Contrato BFF/cliente trata timeout ambíguo repetindo somente com a mesma chave.

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| Confirmação com versão/hash atuais | Integração PostgreSQL | Pendente | Teste do serviço |
| Versão antiga ou edição concorrente | Concorrência/PostgreSQL | Pendente | Teste transacional |
| Duas confirmações simultâneas | Concorrência/PostgreSQL | Pendente | Teste de duplicidade |
| Mesmo Idempotency-Key e fingerprint | HTTP/PostgreSQL | Pendente | Teste de repetição |
| Mesma chave e conteúdo/anexo diferente | HTTP | Pendente | Teste de conflito |
| Falha no meio da publicação | Integração PostgreSQL | Pendente | Teste rollback |
| Anexos válidos/inválidos | Integração HTTP | Pendente | Teste multipart |
| Regressão da criação tradicional | Regressão | Pendente | Teste existente de ServiceRequest |

## Limites

Não criar uma segunda implementação de criação de solicitação nem relaxar DTOs/validações existentes. Não mover anexos para o contexto do modelo. Não executar publicação sem confirmação explícita.

## Evidências

A preencher durante a execução. Nenhuma publicação foi implementada nesta decomposição documental.