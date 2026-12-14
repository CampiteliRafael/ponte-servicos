# TASK-020 — Validação técnica dos gates do assistente

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-01 a AI-RF-12; seções 17, 19 e 21.7 de `docs/14-ai-assistant.md`.
- **Dependências:** TASK-019 (DONE); auditoria dos módulos atuais de FEAT-003, FEAT-004 e FEAT-008.
- **Posição no fluxo:** primeira Task de implementação; liberar as demais somente após registrar os resultados dos gates que impactam suas escolhas.

## Objetivo e escopo

Validar com evidências os pontos que dependem do ambiente real antes de construir a solução completa: desempenho/licença do modelo local, comportamento de SSE no runtime do BFF e fronteira transacional de publicação no serviço de solicitações.

Esta Task não implementa a Feature nem altera contratos de domínio. Pode produzir harnesses descartáveis ou testes de prova de conceito isolados, sem incorporá-los à aplicação sem revisão.

## Atividades

### Modelo local
- Preparar Ollama no ambiente de referência, preferencialmente Docker em Windows 11; registrar hardware, RAM disponível, configuração e versão.
- Avaliar Qwen3 4B com o conjunto inicial de casos sintéticos em português; registrar latência p50/p95, memória, estabilidade, qualidade por campo e falhas de saída estruturada.
- Verificar licença e condições de uso do artefato exato.
- Se os gates da seção 19 não forem atingidos, avaliar outro modelo compatível com Ollama e registrar a comparação; não adotar serviço hospedado sem nova decisão.

### SSE/BFF
- Executar prova isolada de streaming no runtime Next.js utilizado pelo projeto.
- Verificar ausência de buffering, headers, keep-alive, desconexão do navegador, cancelamento do upstream e comportamento em desenvolvimento/build.
- Confirmar que a exceção SSE não altera timeout, limites ou comportamento das demais rotas do proxy.

### Publicação
- Inspecionar a implementação atual de `ServiceRequestService.create`, transações, persistência de anexos e chamadas auxiliares.
- Definir, com base no código real, como associar idempotência da confirmação ao fluxo atual sem duplicar validações/regras nem criar solicitação duplicada.
- Registrar se a atomicidade completa é possível com a transação atual; se não, documentar a menor alteração necessária e seus impactos antes de implementá-la.

## Critérios de conclusão

- [ ] Hardware, versões, configuração e licença do modelo avaliados e registrados.
- [ ] Critérios quantitativos da seção 19 medidos; falhas e limitações documentadas.
- [ ] Prova SSE validou streaming, cancelamento e ausência de buffering no runtime real.
- [ ] Fronteira transacional/idempotente de `ServiceRequestService.create` documentada a partir do código atual.
- [ ] Nenhuma decisão de produto ou domínio foi alterada silenciosamente.
- [ ] Resultados e eventuais desvios foram incorporados à especificação/ADR após revisão.

## Cenários e evidências

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| Inferência Qwen3 4B com casos em português | Benchmark | Pendente | Relatório versionado |
| Saída inválida/ambígua e campos não informados | Avaliação de modelo | Pendente | Dataset e resultados |
| SSE com cliente conectado e desconectado | Prova de runtime | Pendente | Harness/log sanitizado |
| Confirmação concorrente e repetida | Inspeção + teste dirigido | Pendente | Análise transacional e teste proposto |

## Limites

- Não instalar dependências de produção, adicionar migrations ou implementar endpoints nesta Task.
- Não expor Ollama à rede pública nem registrar prompts/dados pessoais reais.
- Não modificar o comportamento de `ServiceRequestService.create` sem aprovação específica da solução.
- Esta Task não aprova automaticamente o modelo: os critérios da seção 19 precisam ser atendidos.

## Evidências

A preencher durante a execução. Nenhum teste foi executado nesta decomposição documental.