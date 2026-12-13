# TASK-019 — Especificação funcional e arquitetural integrada do assistente

- **Feature:** FEAT-010
- **Estado:** IN_PROGRESS
- **Data:** 2026-12-09
- **Requisitos relacionados:** AI-RF-01 a AI-RF-12 (IDs provisórios em `docs/14-ai-assistant.md`)
- **Dependências:** auditoria de FEAT-003, FEAT-004 e FEAT-008; ADR-0002, ADR-0004 a ADR-0011 e ADR-0015.

## Objetivo e escopo

Concluir a definição funcional, técnica e arquitetural do assistente conversacional antes de qualquer instalação de dependência ou alteração de código.

A Task é documental. Seu resultado deve permitir decompor a Feature em Tasks de implementação claras, com contratos, dependências, decisões, critérios de aceite e testes conhecidos.

## Critérios de conclusão

- [x] Localizar e revisar o fluxo atual de criação de solicitações.
- [x] Revisar a composição atual do NestJS, persistência e fronteira BFF.
- [x] Identificar documentos e ADRs relacionados.
- [ ] Revisar e aprovar requisitos funcionais e limites de atuação.
- [ ] Definir comportamento completo de conversas, retomada, mensagens e rascunhos (decisão parcial registrada: expiração após 24 horas sem interação do cliente; critério exato de atividade e retomada ainda pendentes).
- [x] Definir a abordagem inicial para anexos (fora da conversa; inclusão/remoção na etapa de revisão, reutilizando o fluxo multipart e as validações existentes).
- [ ] Definir contratos HTTP, DTOs, schemas, erros, autorização e idempotência.
- [ ] Definir modelo físico, relações, constraints, índices e concorrência.
- [ ] Detalhar tecnicamente retenção, expiração, exclusão e minimização de dados (decisão funcional parcial aprovada: histórico, mensagens e rascunho existem somente enquanto a conversa estiver ativa; remover ao abandonar, expirar após 24 horas ou concluir a publicação; solicitação publicada permanece no domínio de solicitações).
- [x] Definir a direção de processamento assíncrono das mensagens, desacoplando a requisição HTTP da duração da inferência.
- [x] Definir SSE como canal preferencial de notificação de mudanças de estado, mantendo polling como fallback; mensagens continuam sendo enviadas por HTTP convencional.
- [ ] Definir contrato/eventos SSE, autenticação, autorização por proprietário, reconexão, retomada e recuperação por estado persistido.
- [ ] Adaptar especificamente o BFF para SSE sem ampliar o timeout global de 15 segundos; validar streaming, cancelamento e desconexão.
- [x] Definir Redis Pub/Sub como direção para notificação entre worker e servidor SSE, mantendo PostgreSQL como fonte de verdade e sem requisito inicial de escala horizontal.
- [x] Definir uma assinatura Redis compartilhada por processo HTTP NestJS e distribuição interna em memória por `conversationId`, mantendo conexões SSE individuais e encaminhamento apenas às conexões autorizadas locais.
- [ ] Detalhar contrato e payload dos eventos, canal/nome da assinatura, estrutura do distribuidor, autorização por proprietário, reconexão, recuperação de estado e comportamento diante de notificações perdidas ou duplicadas.
- [x] Definir a política inicial de retry da publicação Outbox→BullMQ, claim token/lease e identidade/idempotência dos jobs (seção 16.3 de `docs/14-ai-assistant.md`).
- [ ] Definir estados e transições completos, retry específico da inferência no AI Worker, cancelamento e recuperação de falhas do processamento.
- [x] Aprovar Transactional Outbox como mecanismo durável para registrar a intenção de processamento na mesma transação PostgreSQL da mensagem.
- [x] Definir a topologia B1: Outbox Dispatcher e AI Worker como componentes independentes no processo worker separado já existente; manter o worker de retenção e isolar a fila de IA.
- [x] Definir PostgreSQL LISTEN/NOTIFY como mecanismo exclusivo de ativação do Outbox Dispatcher, sem polling periódico; manter varreduras de recuperação na inicialização e após reconexões.
- [x] Definir em nível arquitetural claim token único, lease inicial de 60s com renovação a cada 30s durante publicação, até 5 tentativas BullMQ por ciclo, backoff Full Jitter (base 1s/teto 30s), reativação após 30s, jobId estável derivado de outboxEventId e proteção persistente de idempotência no AI Worker.
- [ ] Detalhar modelo físico, estados/transições, limites globais de ciclos/dead-letter, constraints idempotentes, ordenação por conversa, expiração e recuperação do Outbox.
- [x] Definir a coordenação de reconexões do listener PostgreSQL com máquina de estados e single-flight, impedindo tentativas concorrentes e reconexão após início do shutdown.
- [x] Definir backoff exponencial com Full Jitter para reconexão do listener PostgreSQL, com base inicial de 1 segundo e limite máximo de 30 segundos.
- [x] Definir o comportamento diante de falhas permanentes do Dispatcher: entrar em `FAILED`, interromper retries automáticos e aguardar recuperação controlada, sem encerrar os demais componentes do processo worker.
- [x] Definir as categorias técnicas `TRANSIENT`, `PERMANENT` e `UNKNOWN` e o comportamento operacional de cada uma para o Outbox Dispatcher.
- [ ] Concluir a matriz de códigos/condições por fase do listener PostgreSQL e critérios para erros ambíguos; definir detalhes físicos de descarte/encerramento de conexões antigas. A política de retry de publicação BullMQ está definida na seção 16.3; reconexão do listener tem política própria na seção 16.5. (Shutdown gracioso e observabilidade foram especificados na seção 16.6.)
- [x] Definir a direção inicial de inferência: Ollama local com prioridade para modelo gratuito; não depender inicialmente de API hospedada paga.
- [x] Registrar Docker como ambiente preferencial, mas não obrigatório, para executar Ollama; manter execução nativa como alternativa condicionada aos resultados de compatibilidade e desempenho.
- [ ] Selecionar e avaliar o modelo local específico, considerando licença/uso comercial, compatibilidade com Ollama, hardware, memória, latência, qualidade em português e saída estruturada.
- [ ] Decidir se contexto curado atende ou se RAG é necessário.
- [ ] Definir limites de uso, segurança, observabilidade e recuperação de falhas.
- [ ] Definir testes convencionais, segurança e avaliação de qualidade da IA.
- [ ] Atualizar documentos de produto, arquitetura, API, dados, segurança, testes, operação e navegação.
- [ ] Registrar ADRs relevantes como Proposed ou Accepted conforme aprovação real.
- [ ] Apresentar especificação consolidada para aprovação explícita.

## Implementação

Nenhuma implementação de aplicação faz parte desta Task.

Arquivos principais já auditados:
- `apps/api/src/app.module.ts`
- `apps/api/src/service-requests/service-request.controller.ts`
- `apps/api/src/service-requests/service-request.service.ts`
- `apps/api/prisma/schema.prisma`
- `apps/web/src/lib/service-request-client.ts`
- `apps/web/src/lib/api-proxy.ts`
- `apps/web/src/app/api/[...path]/route.ts`
- `apps/web/src/app/(authenticated)/requests/service-request-workspace.tsx`

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| Conferir contrato real de criação e validações | Inspeção de código | Aprovado por inspeção | `service-request.service.ts`, `service-request.controller.ts` |
| Conferir allowlist e timeout do BFF | Inspeção de código | Aprovado por inspeção | `api-proxy.ts` |
| Conferir estado do schema e dependências atuais | Inspeção de código/configuração | Aprovado por inspeção | `schema.prisma`, `apps/api/package.json`, `apps/web/package.json` |
| Validar consistência da especificação entre documentos | Revisão documental | Aprovado por revisão documental | Revisão cruzada de docs/14-ai-assistant.md, TASK-019 e FEAT-010 após atualização das decisões de Outbox |

## Qualidade e documentação

- [x] Auditoria do baseline registrada em `docs/14-ai-assistant.md`.
- [x] Atualizar a especificação e este registro com as decisões aprovadas de shutdown e observabilidade do Outbox Dispatcher.
- [ ] Demais documentos relacionados atualizados.
- [ ] Propostas revisadas com o responsável.
- [ ] ADRs relevantes avaliadas.
- [ ] Pendências e limitações registradas.
- [ ] Especificação aprovada explicitamente.

## Evidências

- Branch: `docs/ai-assistant-conversational-design`.
- Especificação em evolução: `docs/14-ai-assistant.md`.
- A auditoria remota não equivale a execução de testes ou validação runtime.
- Não foram instaladas dependências, criadas migrations ou alterados arquivos de aplicação.


### Atualização da definição — Outbox Dispatcher

A direção de seleção e reserva combina `FOR UPDATE SKIP LOCKED`, claim persistente, lease e claim token único. O Dispatcher seleciona/reserva eventos Outbox e publica jobs no BullMQ; o AI Worker consome os jobs, executa inferência e persiste resultados. A seleção e a atualização do claim ocorrem em transação curta, com publicação no BullMQ fora da transação PostgreSQL.

Foram definidos lease inicial de 60 segundos, renovação a cada 30 segundos durante publicação, verificação do claim token em toda atualização da reserva, até cinco tentativas de publicação por ciclo com Full Jitter (base 1 segundo/teto 30 segundos), retorno a PENDING e nova varredura após 30 segundos quando o ciclo transitório se esgotar, além de jobId estável derivado de outboxEventId e idempotência persistente no AI Worker. Permanecem pendentes o modelo físico, limites globais de reprocessamento/dead-letter, constraints idempotentes, ordenação por conversa e tratamento de expiração. Detalhamento em `docs/14-ai-assistant.md`, seção 16.3.

A autenticação stateful permanece na fronteira HTTP: a API valida sessão, autorização e propriedade antes de registrar a mensagem e o evento Outbox. Cookies de sessão e tokens CSRF não devem ser transportados nos jobs assíncronos.

### Atualização da definição — ativação do Outbox Dispatcher

Foi aprovada a utilização de PostgreSQL LISTEN/NOTIFY como mecanismo exclusivo de ativação do Outbox Dispatcher, sem polling periódico enquanto a conexão estiver saudável. O Dispatcher utilizará conexão PostgreSQL dedicada para LISTEN e Prisma para consultar/reservar os registros persistidos. A notificação será apenas um sinal; o Outbox permanece como fonte durável da intenção de processamento.

Para recuperar notificações perdidas, haverá varredura do Outbox na inicialização e após reconexão. Em ambos os casos, a inscrição LISTEN deverá ser confirmada antes da consulta de recuperação. O polling de fallback previsto para SSE no navegador é independente desta decisão. Reconexão, backoff e coalescing estão definidos na seção 16.5; retry de publicação BullMQ e fencing dos claims estão definidos na seção 16.3; shutdown gracioso e observabilidade estão consolidados na seção 16.6 de `docs/14-ai-assistant.md`. Permanece pendente a matriz completa de erros do listener e o descarte físico de conexões antigas.


### Atualização da definição — coordenação de reconexões do listener PostgreSQL

Foi aprovada a combinação de máquina de estados e single-flight para o ciclo de vida do listener dedicado. A máquina distingue `STOPPED`, `CONNECTING`, `CONNECTED`, `RECONNECTING` e `STOPPING`; `CONNECTED` exige confirmação do `LISTEN`. Chamadas concorrentes de reconexão devem compartilhar a mesma Promise, e o encerramento impede o início de novas tentativas. A implementação também deverá impedir que callbacks de uma conexão antiga alterem o estado da conexão vigente.

Foi aprovada a política de reconexão com backoff exponencial e Full Jitter, base inicial de 1 segundo e limite máximo de 30 segundos. O tempo de espera de cada tentativa será sorteado entre zero e o limite exponencial calculado, respeitando o teto. Também foi aprovado que falhas permanentes que exijam intervenção coloquem o Dispatcher em `FAILED`, sem retries automáticos e sem encerrar os demais componentes do processo worker; a recuperação exigirá reinicialização controlada após corrigir a causa. Falhas fatais que comprometam a integridade do processo poderão encerrar o worker. A classificação técnica dos erros e o coalescing foram definidos; shutdown gracioso e observabilidade foram especificados na seção 16.6 de `docs/14-ai-assistant.md`. Permanecem pendentes a matriz completa de erros do listener e a política física de descarte/encerramento das conexões antigas. O retry de publicação BullMQ e o fencing dos claims estão definidos na seção 16.3. Detalhamento em `docs/14-ai-assistant.md`, seção 16.5.


### Atualização da definição — eventos do listener PostgreSQL e coalescing

Foram aprovadas as responsabilidades dos eventos do `pg.Client`: o listener `error` apenas encaminha a falha ao coordenador; encerramentos inesperados via `end` também são encaminhados, com classificação contextual e sem recuperação durante `STOPPING`; notificações `notification` validam o canal e apenas sinalizam possível trabalho na Outbox. A máquina de estados e o single-flight permanecem responsáveis por coordenar a recuperação, e callbacks de conexões antigas não podem alterar o estado da conexão vigente.

Também foi aprovado o coalescing de notificações por meio de um indicador interno de trabalho pendente, evitando execuções paralelas por aviso sem perder a necessidade de uma nova varredura quando notificações chegam durante o processamento. O Dispatcher executará varreduras na inicialização e após reconexão; nesta última, a confirmação do `LISTEN` deverá ocorrer antes da consulta de recuperação. A Outbox PostgreSQL permanece a fonte durável da intenção de processamento.

A matriz completa de erros do listener PostgreSQL e a política física de descarte/encerramento das conexões antigas continuam pendentes. O retry de publicação BullMQ e o fencing dos claims estão definidos na seção 16.3; shutdown e observabilidade do Dispatcher estão definidos na seção 16.6 de `docs/14-ai-assistant.md`.
