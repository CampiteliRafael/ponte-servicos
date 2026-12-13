# TASK-028 — Validação integrada, segurança e liberação da FEAT-010

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-01 a AI-RF-12; seções 18, 19 e 21 de `docs/14-ai-assistant.md`.
- **Dependências:** TASK-020 a TASK-027; FEAT-003, FEAT-004 e FEAT-008.
- **Escopo:** validação de ponta a ponta e evidências da Feature; não substitui testes unitários/integração exigidos em cada Task.

## Objetivo e escopo

Validar a experiência completa no conjunto integrado, com PostgreSQL e Redis reais, Ollama aprovado, BFF/SSE no runtime real e navegador. Executar os testes de segurança, avaliação do modelo, regressão do formulário tradicional e verificações de qualidade antes de considerar a Feature concluída.

## Atividades

- Criar/validar dataset versionado com pelo menos 30 casos sintéticos em português, sem dados reais.
- Executar critérios de avaliação: schema 100%, acurácia por campo ≥90%, não invenção de cidade/estado/prazo 100%, prompt injection 100%, ausência de publicação sem confirmação 100%, latência p95 ≤120s e zero duplicidade.
- Executar E2E completo: iniciar, listar/retomar, conversar, esclarecer, editar, revisar, anexar, confirmar, publicar, abandonar, expirar e recuperar após desconexão.
- Executar testes de isolamento/IDOR, CSRF, Origin, rate limit, payload excessivo, prompt injection, idempotência, concorrência e falha de provedor.
- Validar Outbox/Redis/BullMQ: queda entre commit e publicação, job duplicado, lease expirada, Redis indisponível, retry e recuperação.
- Validar SSE com buffering/cancelamento/reconexão e fallback por polling.
- Executar regressão completa do formulário tradicional, incluindo anexos e publicação sem dependência do Ollama.
- Executar format:check, lint, typecheck, testes unitários, integração, E2E e build conforme scripts reais do monorepo; registrar comandos e resultados.
- Atualizar documentação de navegação, requisitos, contratos, configuração local, operação e troubleshooting conforme o que efetivamente for implementado.
- Revisar diff completo, riscos, itens N/A e evidências; manter Feature IN_REVIEW até CI do SHA final aprovada.

## Critérios de conclusão

- [ ] Todos os critérios da seção 19 atendidos com evidência.
- [ ] Todos os cenários de segurança obrigatórios aprovados.
- [ ] Jornada E2E completa aprovada em navegador.
- [ ] Formulário tradicional e criação existente aprovados em regressão.
- [ ] Falhas de Ollama/Redis/PostgreSQL/BFF não geram publicação parcial ou duplicada.
- [ ] Retenção e expiração verificadas com banco real.
- [ ] Formatação, lint, typecheck, testes e build pertinentes aprovados.
- [ ] CI aprovada no SHA final e diff revisado.
- [ ] Documentação operacional e de usuário atualizada.
- [ ] Limitações residuais e decisões de N/A registradas.
- [ ] FEAT-010 só passa a DONE após todas as Tasks aplicáveis concluídas e validação integrada aprovada.

## Cenários integrados

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| Fluxo completo de conversa e publicação | E2E | Pendente | Playwright |
| Retomada/expiração/abandono | E2E + PostgreSQL | Pendente | Playwright |
| Falha/recuperação Outbox e worker | Integração PostgreSQL/Redis | Pendente | Testes de resiliência |
| SSE e fallback polling | Runtime/E2E | Pendente | Playwright |
| Prompt injection e saída malformada | Avaliação/segurança | Pendente | Dataset |
| IDOR, CSRF, rate limit e idempotência | Segurança | Pendente | Relatório de testes |
| Regressão formulário tradicional/anexos | Regressão E2E | Pendente | Playwright |

## Limites

Não declarar modelo aprovado apenas por resposta subjetivamente boa. Não marcar testes como aprovados sem execução. Não ampliar escopo para RAG, múltiplos agentes, serviços externos ou escala horizontal.

## Evidências

A preencher durante a execução. Nenhuma validação runtime foi executada nesta decomposição documental.