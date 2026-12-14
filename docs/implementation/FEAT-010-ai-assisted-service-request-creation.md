# FEAT-010 — Assistente conversacional para criação de solicitações

- **Estado:** PLANNED
- **Data:** 2026-12-09
- **Requisitos/regras:** requisitos aprovados AI-RF-01 a AI-RF-12 em `docs/14-ai-assistant.md`; regras de criação de solicitações em `docs/02-functional-requirements.md` e contrato implementado em `docs/06-api-guidelines.md`.
- **Tasks:** TASK-019 (DONE); TASK-020 a TASK-028 (PLANNED).
  - [TASK-020 — Validação técnica dos gates do assistente](./TASK-020-ai-assistant-technical-validation.md) — PLANNED.
  - [TASK-021 — Persistência conversacional e ciclo de vida](./TASK-021-ai-assistant-persistence-and-retention.md) — PLANNED.
  - [TASK-022 — API de conversas, mensagens e rascunhos](./TASK-022-ai-assistant-conversation-api.md) — PLANNED.
  - [TASK-023 — Transactional Outbox, Dispatcher e infraestrutura do AI Worker](./TASK-023-ai-assistant-outbox-and-worker.md) — PLANNED.
  - [TASK-024 — Adaptador Ollama e processamento de inferência](./TASK-024-ai-assistant-ollama-inference.md) — PLANNED.
  - [TASK-025 — Eventos SSE, Redis Pub/Sub e adaptação do BFF](./TASK-025-ai-assistant-sse-and-bff.md) — PLANNED.
  - [TASK-026 — Interface conversacional e revisão do rascunho](./TASK-026-ai-assistant-web-experience.md) — PLANNED.
  - [TASK-027 — Confirmação idempotente e publicação da solicitação](./TASK-027-ai-assistant-confirmation-and-publication.md) — PLANNED.
  - [TASK-028 — Validação integrada, segurança e liberação da FEAT-010](./TASK-028-ai-assistant-integrated-validation.md) — PLANNED.
- **Dependências:** FEAT-003 (autenticação e sessão), FEAT-004 (solicitações e propostas), FEAT-008 (shell e experiência autenticada), ADR-0002, ADR-0004, ADR-0005, ADR-0006, ADR-0008, ADR-0009, ADR-0010, ADR-0011, ADR-0015 e ADR-0019.

## Objetivo e escopo

Adicionar uma experiência conversacional opcional para auxiliar o CLIENT autenticado a preparar uma solicitação de serviço. O assistente deverá coletar informações em linguagem natural, identificar dados ausentes ou ambíguos, manter um rascunho estruturado compatível com o contrato existente e permitir revisão e confirmação explícita.

A publicação deverá reutilizar o caso de uso atual `ServiceRequestService.create`. O assistente não poderá publicar autonomamente nem modificar regras de negócio, permissões, prazos, pagamentos, propostas ou contratações.

O formulário tradicional de `/requests` continuará disponível e independente da disponibilidade do provedor de IA.

## Fora do escopo inicial

- Agente autônomo com permissões amplas ou acesso direto ao banco.
- Criação/publicação sem confirmação explícita.
- Envio ou decisão sobre propostas, seleção de prestadores e negociação.
- Alterações de solicitações já publicadas.
- Decisões administrativas, pagamentos, reembolsos ou mudanças do ciclo de contratação.
- Múltiplos agentes especializados sem necessidade demonstrada.
- RAG/embeddings/pgvector sem justificativa baseada no volume e natureza do conhecimento.
- Dependência obrigatória de serviço externo pago.

## Estado da definição

A definição funcional e arquitetural foi consolidada em `docs/14-ai-assistant.md`, seções 6.3 e 14–21. A TASK-019 foi concluída como entrega documental e a implementação foi decomposta nas TASK-020 a TASK-028. A Feature permanece PLANNED porque nenhuma implementação de aplicação foi autorizada ou executada.

As decisões incluem retomada/expiração, contratos HTTP, modelo físico conceitual, concorrência, Transactional Outbox, BullMQ, LISTEN/NOTIFY, retry, idempotência, SSE, adaptação BFF, Ollama, contexto curado, segurança, retenção, observabilidade e critérios de teste. A arquitetura está registrada também na ADR-0019.

Antes de declarar a implementação pronta, permanecem gates de validação: benchmark e licença do modelo, compatibilidade transacional da publicação com o ServiceRequestService atual, streaming SSE no runtime real e execução da matriz de testes.

A auditoria identificou:
- API NestJS composta atualmente pelo `AppModule`, com controllers e providers dos domínios registrados na composição raiz.
- `ServiceRequestController` e `ServiceRequestService` existentes.
- BFF Next.js com allowlist explícita em `apps/web/src/lib/api-proxy.ts`, timeout upstream padrão de 15 segundos e limite padrão de corpo de 1 MiB.
- Persistência PostgreSQL/Prisma e processamento assíncrono BullMQ/Redis já aprovados.
- Nenhuma implementação de conversa, mensagem, rascunho ou integração LLM identificada no baseline consultado.

## Plano de implementação e ordem recomendada

A implementação está decomposta em nove Tasks, além da especificação concluída. A ordem é deliberada para validar riscos antes de criar dependências de produção e para manter persistência, API, processamento, transporte, interface e publicação em limites revisáveis.

| Ordem | Task | Entrega | Dependência principal |
|---:|---|---|---|
| 1 | TASK-020 | Gates técnicos: Ollama/modelo, SSE real e fronteira de publicação | TASK-019 |
| 2 | TASK-021 | Persistência, constraints, idempotência e retenção | TASK-020 |
| 3 | TASK-022 | API de conversas/mensagens/rascunho e gravação Outbox | TASK-021 |
| 4 | TASK-023 | Dispatcher, LISTEN/NOTIFY, BullMQ e ciclo de vida do worker | TASK-021, TASK-022 |
| 5 | TASK-024 | Adaptador Ollama, contexto e saída estruturada | TASK-020, TASK-023 |
| 6 | TASK-025 | SSE, Redis Pub/Sub e BFF streaming | TASK-020, TASK-022, TASK-023, TASK-024 |
| 7 | TASK-026 | Interface conversacional e revisão | TASK-022, TASK-024, TASK-025 |
| 8 | TASK-027 | Confirmação idempotente e publicação via ServiceRequestService | TASK-020, TASK-021, TASK-022, TASK-026 |
| 9 | TASK-028 | Validação integrada, segurança, avaliação e liberação | TASK-020 a TASK-027 |

As Tasks podem ser implementadas em paralelo somente quando suas dependências estiverem concluídas e seus contratos estiverem estáveis. Não antecipar a UI integrada antes de a API/estados estarem disponíveis; não antecipar a publicação antes da TASK-020 definir a fronteira transacional.

## Tasks

- [x] TASK-019 — Especificação funcional e arquitetural integrada — DONE.
- [ ] TASK-020 a TASK-028 — Tasks de implementação — PLANNED.

## Critérios de aceite da Feature

- [x] Escopo e requisitos funcionais revisados e aprovados.
- [x] Fluxos de sucesso, esclarecimento, correção, abandono, falha e confirmação documentados.
- [x] Contratos HTTP definidos e compatíveis com o padrão atual de API/BFF.
- [x] Modelo de persistência, integridade, concorrência e retenção definidos.
- [x] Integração com o caso de uso atual de criação descrita sem duplicação de regras.
- [x] Estratégia de inferência, latência e indisponibilidade definida com critérios verificáveis.
- [x] Necessidade de streaming, filas, RAG e bibliotecas justificada.
- [x] Segurança, privacidade, limites de uso e observabilidade definidos.
- [x] Matriz de testes convencionais e de avaliação da IA documentada.
- [x] Documentos impactados atualizados e consistentes.
- [x] ADR relevante registrada e aprovada (ADR-0019).
- [x] Implementação decomposta em Tasks específicas, com dependências, escopo, critérios de conclusão e testes.

## Cenários de validação integrada

| Cenário | Requisito | Tipo | Resultado | Evidência |
|---|---|---|---|---|
| CLIENT inicia conversa autenticada | AI-RF-01 | E2E | Pendente | A definir |
| Conversa coleta e esclarece campos obrigatórios | AI-RF-02/03 | E2E + avaliação | Pendente | A definir |
| Rascunho é validado e editável | AI-RF-04/06 | Integração + E2E | Pendente | A definir |
| Confirmação publica usando o fluxo atual | AI-RF-07/08 | Integração + E2E | Pendente | A definir |
| Usuário não acessa conversa de outro usuário | AI-RF-10 | Segurança/integração | Pendente | A definir |
| Falha do provedor não publica solicitação | AI-RF-11 | Integração + E2E | Pendente | A definir |
| Formulário tradicional continua funcional | AI-RF-12 | Regressão E2E | Pendente | A definir |

## Verificações da Feature

- [ ] Todas as Tasks de implementação estarão concluídas.
- [ ] Critérios de aceite validados no conjunto integrado.
- [ ] Testes de integração, E2E, segurança e regressão executados.
- [ ] Documentação revisada e atualizada.
- [ ] Limitações, riscos e itens N/A registrados.
- [ ] CI aprovada para o SHA final da entrega.

## Limitações e riscos conhecidos

- O tempo de inferência pode exceder o timeout atual de 15 segundos do BFF.
- Desempenho e qualidade do modelo local ainda não foram medidos.
- A política funcional e o mecanismo técnico de retenção estão definidos nas seções 6.3 e 15.4 da especificação.
- Anexos não serão enviados durante a conversa; poderão ser adicionados/removidos na revisão do rascunho, reutilizando o fluxo multipart existente.
- BullMQ está aprovado como transporte dos jobs por Transactional Outbox; topologia, fila isolada, limites de retry e recuperação estão definidos nas seções 16 e 21.
- RAG/embeddings, LangChain e LangGraph não serão adotados na primeira versão; integração direta com Ollama foi definida.

## Evidências e pendências

- Especificação: `docs/14-ai-assistant.md`.
- Branch de documentação: `docs/ai-assistant-conversational-design`.
- Nenhuma implementação de aplicação, migration ou instalação foi realizada nesta etapa. A especificação documental está concluída; a Feature permanece PLANNED.
