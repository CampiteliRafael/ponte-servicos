# TASK-019 — Especificação funcional e arquitetural integrada do assistente

- **Feature:** FEAT-010
- **Estado:** DONE
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-01 a AI-RF-12 em `docs/14-ai-assistant.md`.
- **Dependências:** auditoria de FEAT-003, FEAT-004 e FEAT-008; ADR-0002, ADR-0004 a ADR-0011, ADR-0015 e ADR-0019.

## Objetivo e escopo

Concluir a definição funcional e arquitetural do assistente conversacional antes de qualquer implementação. Esta Task é exclusivamente documental: consolida fluxo, contratos, persistência, processamento assíncrono, segurança, operação, testes e critérios de liberação.

## Resultado da definição

A especificação consolidada está em [`docs/14-ai-assistant.md`](../14-ai-assistant.md). As decisões abrangem:

- Experiência conversacional opcional, CLIENT autenticado, revisão humana e publicação exclusivamente pelo caso de uso atual de solicitações.
- Retomada de conversas ativas, 24 horas de inatividade, exclusão de histórico ao abandonar/expirar/publicar e retenção separada de metadados operacionais.
- Contratos HTTP, códigos de erro, limites, idempotência, concorrência e versão/hash do rascunho.
- Modelos conceituais e constraints para conversa, mensagem, rascunho, Outbox e confirmação.
- Transactional Outbox, BullMQ, LISTEN/NOTIFY, claims/leases/fencing, retry limitado e topologia B1 no worker existente.
- AI Worker sequencial, inferência local Ollama, Qwen3 4B como baseline sujeito a benchmark, retry e idempotência.
- Redis Pub/Sub e SSE com assinatura compartilhada por processo, payload mínimo e exceção específica no BFF.
- Contexto curado sem RAG, sem múltiplos agentes e sem bibliotecas de orquestração na primeira versão.
- Segurança, privacidade, observabilidade, retenção e critérios de avaliação/testes.

## Critérios de conclusão

- [x] Auditar o fluxo atual de criação de solicitações, NestJS, Prisma, BFF, allowlist e filas existentes.
- [x] Revisar requisitos funcionais e limites de atuação do assistente.
- [x] Definir retomada, expiração, retenção, histórico, mensagens e rascunho.
- [x] Definir contratos HTTP, DTOs conceituais, erros, autorização e idempotência.
- [x] Definir modelo de dados conceitual, constraints, índices e concorrência.
- [x] Definir integração com o caso de uso existente de publicação, sem duplicar regras de domínio.
- [x] Definir processamento assíncrono, Outbox, BullMQ, retry, recuperação e ordenação.
- [x] Definir SSE, Redis Pub/Sub, autenticação, reconexão, BFF e fallback.
- [x] Definir inferência local, modelo-base, contexto, dependências e critérios de benchmark.
- [x] Definir limites de uso, segurança, privacidade, observabilidade e retenção.
- [x] Definir matriz de testes convencionais e avaliação da IA.
- [x] Revisar duplicidades e consolidar as decisões antes dispersas em listas de pendências.
- [x] Registrar ADR relevante e atualizar os documentos relacionados.
- [x] Verificar consistência cruzada entre especificação, Feature, Task e índice de ADRs.
- [x] Decompor a implementação em Tasks específicas, com dependências, limites, critérios de conclusão e testes.

## Implementação

Nenhuma implementação de aplicação foi realizada nesta Task.

Arquivos de aplicação auditados:
- `apps/api/src/app.module.ts`
- `apps/api/src/service-requests/service-request.controller.ts`
- `apps/api/src/service-requests/service-request.service.ts`
- `apps/api/prisma/schema.prisma`
- `apps/web/src/lib/service-request-client.ts`
- `apps/web/src/lib/api-proxy.ts`
- `apps/web/src/app/api/[...path]/route.ts`
- `apps/api/src/worker/main.ts`

## Testes e verificações da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| Conferir contrato de criação e validações existentes | Inspeção de código | Aprovado por inspeção | Controller e Service de solicitações |
| Conferir allowlist e timeout do BFF | Inspeção de código | Aprovado por inspeção | `api-proxy.ts` e Route Handler |
| Conferir schema e dependências atuais | Inspeção de código/configuração | Aprovado por inspeção | `schema.prisma` e manifests |
| Revisar consistência entre especificação e registros | Revisão documental | Aprovado por revisão documental | `docs/14-ai-assistant.md`, FEAT-010, TASK-019 e ADR-0019 |
| Testes runtime, build, lint e CI | Não aplicável à Task documental | Não executados | Não houve alteração em código de aplicação |

## Qualidade e documentação

- [x] Especificação consolidada e revisada.
- [x] Feature e índice de ADRs atualizados.
- [x] ADR relevante registrada.
- [x] Pendências de definição substituídas por decisões ou gates explícitos.
- [x] Nenhuma dependência instalada, migration criada ou arquivo de aplicação alterado.

## Gates para a etapa de implementação

Estes itens não impedem a conclusão desta Task documental; são validações obrigatórias antes de declarar a implementação pronta:

1. Medir Qwen3 4B no hardware de referência e verificar licença/condições de uso.
2. Inspecionar a fronteira transacional atual de `ServiceRequestService.create` e implementar publicação idempotente/atômica sem duplicar regras.
3. Validar streaming SSE, cancelamento e ausência de buffering no runtime real do BFF.
4. Executar os testes definidos na seção 19 da especificação.
5. Revisar a decomposição TASK-020 a TASK-028 antes do início do código.

## Decomposição subsequente

A implementação foi decomposta em TASK-020 a TASK-028, registradas na FEAT-010 e indexadas em `docs/implementation/README.md`. A TASK-019 permanece exclusivamente documental e DONE; as Tasks de implementação permanecem PLANNED até serem iniciadas.

## Evidências

- Branch: `docs/ai-assistant-conversational-design`.
- Especificação: [`docs/14-ai-assistant.md`](../14-ai-assistant.md).
- ADR: [`ADR-0019 — Processamento e inferência do assistente`](../adr/0019-ai-assistant-processing-architecture.md).
- Nenhuma alteração foi feita em `main`, nenhuma PR foi aberta e nenhum commit de aplicação foi realizado.
