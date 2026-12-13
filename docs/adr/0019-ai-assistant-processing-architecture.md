# ADR-0019 — Processamento e inferência do assistente conversacional

- **Estado:** Accepted
- **Data:** 2026-12-13

## Contexto

A FEAT-010 precisa processar mensagens sem manter a requisição HTTP aberta durante a inferência, preservar a intenção de processamento em caso de falha, notificar a interface quando o estado mudar e manter o domínio de solicitações independente do provedor de IA.

O Ponte já utiliza PostgreSQL/Prisma, Redis/BullMQ, um processo worker separado e Next.js como BFF. A decisão deve reutilizar esses recursos, sem introduzir um serviço operacional adicional ou dependência obrigatória de API hospedada.

## Alternativas consideradas

- Inferência síncrona na requisição HTTP: rejeitada porque a latência do modelo local pode exceder o timeout atual do BFF.
- Publicação direta em BullMQ após gravar a mensagem: rejeitada porque uma falha entre o commit PostgreSQL e a publicação pode perder a intenção de processamento.
- Polling periódico da Outbox: rejeitado como mecanismo normal porque gera consultas recorrentes mesmo sem trabalho; LISTEN/NOTIFY permite ativação por sinal, mantendo recuperação explícita.
- Streaming de tokens: adiado; SSE será usado somente para eventos de estado.
- API de LLM hospedada: não adotada na primeira versão por custo, privacidade e ausência de necessidade comprovada.
- Framework de agentes/orquestração e RAG: não adotados inicialmente porque o fluxo é delimitado, sem ferramentas autônomas ou busca semântica necessária.

## Decisão

1. Utilizar Ollama local como fronteira inicial de inferência, com Qwen3 4B como modelo-base de avaliação. A liberação depende de benchmark no hardware de referência, qualidade mínima definida na especificação e verificação de licença.
2. Chamar Ollama diretamente por um adaptador interno HTTP. Não adotar LangChain, LangGraph, LangSmith, embeddings, RAG ou pgvector na primeira versão.
3. Processar mensagens de forma assíncrona usando Transactional Outbox: mensagem e evento Outbox são persistidos na mesma transação PostgreSQL.
4. Utilizar PostgreSQL LISTEN/NOTIFY para ativar o Outbox Dispatcher, com conexão dedicada `pg.Client`. A Outbox continua sendo a fonte durável; LISTEN/NOTIFY é apenas sinalização.
5. Utilizar BullMQ para transportar jobs de inferência. Outbox Dispatcher e AI Worker serão componentes logicamente separados no processo worker existente (topologia B1), com fila de IA isolada da fila de retenção.
6. Aplicar claims persistentes com `FOR UPDATE SKIP LOCKED`, claim token, lease e idempotência persistente. Jobs possuem identidade estável derivada do evento Outbox; entrega exactly-once não é presumida.
7. O worker persiste o resultado antes de publicar uma notificação Redis Pub/Sub. Cada processo HTTP mantém uma assinatura compartilhada e distribui eventos às conexões SSE locais autorizadas.
8. Utilizar SSE somente para notificação de estado; mensagens seguem HTTP convencional. PostgreSQL permanece fonte de verdade e polling é fallback do navegador.
9. Manter o BFF com timeout global atual; somente a rota SSE recebe tratamento específico de stream, cancelamento e ausência de buffering.
10. Limitar a primeira versão a um assistente sem ferramentas, sem acesso direto a banco/rede/arquivos e sem publicação autônoma. A confirmação humana chama o caso de uso existente de criação de solicitações.

Parâmetros operacionais, estados, limites, retenção, retry e critérios de teste estão detalhados em `docs/14-ai-assistant.md`, seções 14 a 21.

## Consequências

### Positivas
- A aceitação da mensagem e a intenção de processá-la são persistidas atomicamente.
- A inferência não depende do timeout da requisição HTTP.
- O desenho reutiliza PostgreSQL, Prisma, Redis/BullMQ e o worker existente.
- O provedor permanece substituível e não atravessa a camada de domínio.
- A interface pode recuperar estado persistido após perda de eventos SSE.
- A primeira versão evita agentes, RAG e infraestrutura de monitoramento adicional.

### Custos e limitações
- Há maior complexidade operacional do que uma chamada síncrona simples: Outbox, Dispatcher, worker, leases, idempotência e reconexão.
- O desempenho depende do hardware local e deverá ser medido antes da liberação.
- Redis Pub/Sub não é durável; a recuperação depende da API e do estado PostgreSQL.
- SSE exige exceção específica no BFF e validação do comportamento real de streaming.
- A topologia inicial não tem como objetivo suportar escala horizontal.

## Revisão

Revisar esta ADR se houver necessidade comprovada de escala horizontal, múltiplos agentes, RAG, inferência hospedada, streaming de tokens ou mudança do mecanismo de filas/notificação. A adoção de outro modelo dentro do Ollama, após avaliação, não exige necessariamente substituir esta ADR.
