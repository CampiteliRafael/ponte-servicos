# FEAT-010 — Assistente conversacional para criação de solicitações

- **Estado:** PLANNED
- **Data:** 2026-12-09
- **Requisitos/regras:** proposta AI-RF-01 a AI-RF-12 em `docs/14-ai-assistant.md`; regras de criação de solicitações em `docs/02-functional-requirements.md` e contrato implementado em `docs/06-api-guidelines.md`.
- **Tasks:** TASK-019 — Especificação funcional e arquitetural (em andamento); Tasks de implementação serão definidas após aprovação da especificação.
- **Dependências:** FEAT-003 (autenticação e sessão), FEAT-004 (solicitações e propostas), FEAT-008 (shell e experiência autenticada), ADR-0002, ADR-0004, ADR-0005, ADR-0006, ADR-0008, ADR-0009, ADR-0010, ADR-0011 e ADR-0015.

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

A especificação inicial está em `docs/14-ai-assistant.md`. O documento contém auditoria do baseline, requisitos propostos, fluxo funcional, contratos candidatos, modelo conceitual, fronteiras arquiteturais, alternativas de inferência, segurança, testes e questões em aberto.

A auditoria identificou:
- API NestJS composta atualmente pelo `AppModule`, com controllers e providers dos domínios registrados na composição raiz.
- `ServiceRequestController` e `ServiceRequestService` existentes.
- BFF Next.js com allowlist explícita em `apps/web/src/lib/api-proxy.ts`, timeout upstream padrão de 15 segundos e limite padrão de corpo de 1 MiB.
- Persistência PostgreSQL/Prisma e processamento assíncrono BullMQ/Redis já aprovados.
- Nenhuma implementação de conversa, mensagem, rascunho ou integração LLM identificada no baseline consultado.

## Tasks

- [ ] TASK-019 — Especificação funcional e arquitetural integrada — IN_PROGRESS.
- [ ] Definir Tasks de implementação após aprovação explícita da especificação.

## Critérios de aceite da Feature

- [ ] Escopo e requisitos funcionais revisados e aprovados.
- [ ] Fluxos de sucesso, esclarecimento, correção, abandono, falha e confirmação documentados.
- [ ] Contratos HTTP definidos e compatíveis com o padrão atual de API/BFF.
- [ ] Modelo de persistência, integridade, concorrência e retenção definidos.
- [ ] Integração com o caso de uso atual de criação descrita sem duplicação de regras.
- [ ] Estratégia de inferência, latência e indisponibilidade definida com critérios verificáveis.
- [ ] Necessidade de streaming, filas, RAG e bibliotecas justificada.
- [ ] Segurança, privacidade, limites de uso e observabilidade definidos.
- [ ] Matriz de testes convencionais e de avaliação da IA documentada.
- [ ] Documentos impactados atualizados e consistentes.
- [ ] ADRs relevantes registradas e aprovadas, quando aplicável.
- [ ] Implementação decomposta em Tasks após aprovação da definição.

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
- A política funcional de retenção está aprovada (24 horas sem interação do cliente e remoção ao abandonar, expirar ou publicar); o mecanismo físico de exclusão, concorrência e retenção de metadados ainda precisa ser definido.
- Anexos não serão enviados durante a conversa; poderão ser adicionados/removidos na revisão do rascunho, reutilizando o fluxo multipart existente.
- BullMQ está aprovado como transporte dos jobs de inferência por meio da arquitetura Transactional Outbox; detalhes físicos da fila, limites globais de retry e recuperação ainda estão pendentes.
- RAG/embeddings, LangChain e LangGraph não foram aprovados; a integração direta com Ollama permanece a direção inicial a avaliar.

## Evidências e pendências

- Especificação: `docs/14-ai-assistant.md`.
- Branch de documentação: `docs/ai-assistant-conversational-design`.
- Nenhuma implementação de aplicação, migration ou instalação foi realizada nesta etapa.
