# TASK-024 — Adaptador Ollama e processamento de inferência

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-02, AI-RF-03, AI-RF-04 e AI-RF-11; seções 17, 18, 19 e 21.3 de `docs/14-ai-assistant.md`; ADR-0019.
- **Dependências:** TASK-020 (modelo aprovado pelos gates), TASK-021, TASK-023 (consumidor BullMQ disponível).
- **Arquivos/módulos de referência:** composição NestJS atual, worker existente, schema/validação já adotados e configuração por ambiente.

## Objetivo e escopo

Implementar a fronteira interna de inferência via HTTP Ollama, a construção de contexto curado e a validação da saída estruturada. O serviço de inferência não terá acesso direto a Prisma, shell, arquivos, ferramentas ou rede externa; recebe dados preparados pela aplicação e retorna uma resposta candidata.

## Atividades

- Criar adaptador/provedor interno configurável, com URL/modelo/timeout vindos de configuração validada; não expor endpoint do Ollama ao navegador.
- Usar o modelo que passou pelo gate TASK-020; Qwen3 4B é baseline, não seleção automática se falhar os critérios.
- Construir prompt com instruções fixas, metadados curados/versionados do Ponte, rascunho atual e até 20 mensagens recentes, respeitando 8.000 tokens.
- Aplicar contrato JSON da seção 17.4; parsear e validar `reply`, `draftPatch` e `clarifications`, rejeitando propriedades extras, enums inválidos, tipos incorretos e datas sem offset.
- Aplicar patch somente a campos explicitamente informados; campo ausente não altera valor; null só remove quando a intenção de remoção estiver explícita.
- Calcular prontidão e validação final no backend; nunca aceitar declaração de prontidão do modelo.
- Implementar timeout de 120s, até 3 tentativas totais, retry Full Jitter para falhas transitórias e no máximo uma tentativa corretiva de saída estruturada dentro do limite total.
- Garantir idempotência por outboxEventId/messageId/processingGeneration, controle de versão e persistência atômica da resposta/rascunho antes da notificação.
- Descartar resultados se conversa expirada/encerrada ou se a geração/claim não for mais atual.
- Atualizar estados da mensagem e conversa; em falha definitiva, mensagem FAILED, conversa ACTIVE e rascunho anterior preservado.
- Registrar métricas/logs sanitizados de inferência conforme seção 19.

## Critérios de conclusão

- [ ] Nenhum componente frontend acessa Ollama diretamente.
- [ ] URL/modelo/timeout são configuração validada, sem segredos versionados.
- [ ] Contexto inclui somente dados necessários e respeita janela/limite definidos.
- [ ] Saída JSON é validada por schema antes de qualquer mutação persistente.
- [ ] Saída inválida não altera rascunho; tentativa corretiva respeita máximo total.
- [ ] Campos ausentes/ambíguos não são inventados.
- [ ] Retry, timeout e estados seguem seção 21.3.
- [ ] Job duplicado ou geração antiga não cria resposta duplicada nem sobrescreve rascunho mais recente.
- [ ] Resultado é persistido antes de evento Redis Pub/Sub.
- [ ] Prompt injection não habilita ferramentas, acesso a dados ou ações fora do escopo.
- [ ] Avaliação do modelo atinge os gates mínimos da seção 19.

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| JSON válido/inválido/propriedade extra | Unitário | Pendente | Parser/schema |
| Enum/data inválida e patch parcial | Unitário | Pendente | Validação de saída |
| Campos ausentes não inventados | Avaliação do modelo | Pendente | Dataset sintético |
| Timeout, falha de conexão e modelo inexistente | Unitário/integração | Pendente | Testes do adaptador |
| Retry limitado e saída corretiva única | Unitário | Pendente | Testes de política |
| Job duplicado/geração antiga | PostgreSQL/Redis | Pendente | Testes de idempotência |
| Conversa expirada durante inferência | Integração | Pendente | Teste de descarte |
| Prompt injection e escopo | Avaliação de segurança | Pendente | Dataset versionado |

## Limites

Não adotar LangChain, LangGraph, RAG, embeddings, pgvector, ferramentas ou agentes. Não transferir dados para serviços externos. Não deixar o modelo definir owner, status final, prazos, preços, permissões ou publicação.

## Evidências

A preencher durante a execução. Nenhuma integração Ollama foi implementada nesta decomposição documental.