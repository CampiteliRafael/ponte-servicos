# TASK-021 — Persistência conversacional e ciclo de vida

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-01, AI-RF-02, AI-RF-04, AI-RF-05, AI-RF-06, AI-RF-09 e AI-RF-10; seções 6.3, 15.1–15.4 e 21 de `docs/14-ai-assistant.md`.
- **Dependências:** TASK-020 (gates e fronteiras técnicas registrados); FEAT-003 (identidade/sessão); FEAT-004 (modelos de domínio existentes).
- **Arquivos/módulos de referência:** `apps/api/prisma/schema.prisma`, migrations Prisma existentes, `apps/api/src/worker/main.ts` e componente atual de retenção.

## Objetivo e escopo

Criar a persistência relacional para conversas, mensagens, rascunho atual, Outbox e idempotência da confirmação conforme modelo conceitual aprovado. Integrar a exclusão de dados conversacionais ao worker de retenção existente.

A estrutura deve permanecer no monólito NestJS e no PostgreSQL/Prisma atuais. Não criar serviço, banco, worker ou módulo Nest independente.

## Atividades

- Confirmar os nomes finais dos campos e relações com o schema real antes de escrever a migration.
- Modelar proprietário CLIENT, conversa, sequência de mensagens, status, versão do rascunho, hash canônico, processamento por geração e evento Outbox.
- Aplicar constraints e índices definidos na seção 15: unicidade de sequência por conversa, idempotência de entrada, uma mensagem em processamento por conversa, geração de processamento e claims Outbox.
- Modelar a idempotência de confirmação com proprietário, chave, fingerprint, versão/hash, referência opaca da conversa e referência da solicitação criada; não armazenar texto de conversa nem depender de FK da conversa para a retenção de 30 dias.
- Garantir que exclusão da conversa não remova solicitação publicada nem registro mínimo de idempotência ainda dentro do prazo.
- Integrar varredura de expiração ao componente de retenção existente, a cada 5 minutos, revalidando `expiresAt` dentro da transação antes da exclusão.
- Implementar exclusão transacional de mensagens, rascunho e dados conversacionais associados; metadados técnicos seguem seus prazos próprios.
- Validar que resultados tardios de worker não recriam dados de conversa encerrada/expirada.

## Critérios de conclusão

- [ ] Migration Prisma cria apenas os modelos/índices necessários, sem duplicar entidades existentes.
- [ ] Constraints impedem sequência duplicada, idempotency key duplicada e mais de um processamento ativo por conversa.
- [ ] Dados pertencem a CLIENT autenticado e as relações preservam isolamento por proprietário.
- [ ] Rascunho mantém apenas versão atual e incrementa versão/hash em alteração válida.
- [ ] Idempotência de confirmação persiste sem texto conversacional e sobrevive à exclusão da conversa pelo prazo definido.
- [ ] Expiração de 24h é verificada pela API e pela limpeza; leitura/listagem não renova atividade.
- [ ] Corrida entre expiração e atividade é serializada e testada.
- [ ] Retenção é integrada ao worker existente, sem novo processo.
- [ ] Exclusão não remove solicitação publicada nem anexos da solicitação.
- [ ] Documentação do modelo e migrations atualizada.

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| Constraints e índices do modelo | Integração PostgreSQL | Pendente | Teste de persistência |
| Sequência e idempotência de mensagem | Integração PostgreSQL | Pendente | Teste de concorrência |
| Uma mensagem em processamento por conversa | Integração PostgreSQL | Pendente | Teste concorrente |
| Expiração versus renovação de atividade | Integração PostgreSQL | Pendente | Teste transacional |
| Exclusão de histórico sem remover solicitação publicada | Integração PostgreSQL | Pendente | Teste de retenção |
| Idempotência permanece após exclusão da conversa | Integração PostgreSQL | Pendente | Teste de persistência |

## Limites

Não implementar controllers, interface, inferência ou publicação de solicitação nesta Task. Não introduzir tabelas de histórico de versões, tombstones com conteúdo ou armazenamento paralelo. A estrutura física deve seguir o modelo aprovado e os padrões Prisma existentes.

## Evidências

A preencher durante a execução. Nenhuma migration ou teste foi executado nesta decomposição documental.