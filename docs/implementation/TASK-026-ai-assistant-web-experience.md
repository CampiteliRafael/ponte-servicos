# TASK-026 — Interface conversacional e revisão do rascunho

- **Feature:** FEAT-010 — Assistente conversacional para criação de solicitações
- **Estado:** PLANNED
- **Data:** 2026-12-13
- **Requisitos relacionados:** AI-RF-01 a AI-RF-06, AI-RF-09, AI-RF-10 e AI-RF-12; seções 2, 3, 12, 13 e 18 de `docs/14-ai-assistant.md`.
- **Dependências:** TASK-022 (API); TASK-024 (contrato de resposta); TASK-025 (SSE/fallback); FEAT-008 (shell autenticado e Design System).
- **Arquivos/módulos de referência:** `apps/web/src/app/(authenticated)/requests/`, `apps/web/src/lib/service-request-client.ts`, shell autenticado e componentes do Design System.

## Objetivo e escopo

Construir a experiência web opcional em `/requests/assistant`, integrada ao shell autenticado e restrita a CLIENT. O usuário poderá criar/listar/retomar conversas, trocar mensagens, acompanhar processamento, corrigir o rascunho e revisar anexos antes da confirmação.

O formulário tradicional em `/requests` permanece disponível e não depende do assistente.

## Atividades

- Adicionar a rota e navegação contextual sem alterar o caminho/fluxo tradicional.
- Implementar lista das até 20 conversas ativas, início de conversa e retomada.
- Implementar histórico, composição/envio de mensagem, estados pending/processing/completed/failed e retry explícito.
- Conectar SSE e fallback polling, encerrando conexões quando o estado ficar ocioso ou a tela desmontar.
- Implementar editor manual de rascunho com estados de validação, campos obrigatórios e conflitos de versão.
- Apresentar perguntas de esclarecimento e resumo para revisão; nunca inferir prontidão apenas pela resposta do modelo.
- Implementar anexar/remover arquivos na revisão usando o mesmo fluxo multipart e limites existentes; arquivos não são enviados ao modelo.
- Implementar abandono e estados de conversa expirada/publicada.
- Tratar carregamento, vazio, erro, sessão expirada, indisponibilidade do assistente e repetição segura sem ocultar o formulário tradicional.
- Garantir acessibilidade por teclado, foco, labels e responsividade conforme Design System.

## Critérios de conclusão

- [ ] Rota acessível somente a CLIENT autenticado.
- [ ] Usuário inicia, lista e retoma somente conversas próprias.
- [ ] Mensagens exibem estado real da API e suportam retry explícito quando FAILED.
- [ ] Atualizações SSE/polling não duplicam mensagens nem perdem estado após reconexão.
- [ ] Editor atualiza versão/hash e mostra conflitos de edição.
- [ ] Resumo de revisão mostra exatamente os dados que serão enviados.
- [ ] Anexos são adicionados/removidos somente na revisão e respeitam limites/validação existentes.
- [ ] Abandono/expiração/publicação atualizam a interface sem manter histórico acessível.
- [ ] Estados de loading/empty/error/unavailable estão cobertos.
- [ ] Formulário tradicional continua acessível e funcional.
- [ ] Interface responsiva e acessível segundo os padrões existentes.

## Testes da Task

| Cenário | Tipo | Resultado | Evidência |
|---|---|---|---|
| CLIENT acessa rota; PROVIDER recebe bloqueio | E2E | Pendente | Playwright |
| Iniciar/listar/retomar conversa | E2E | Pendente | Playwright |
| Enviar mensagem e receber estado | E2E | Pendente | Playwright + mocks/servidor |
| Reconexão SSE e fallback polling | E2E | Pendente | Playwright |
| Editar rascunho e conflito de versão | E2E | Pendente | Playwright |
| Adicionar/remover anexos na revisão | E2E | Pendente | Playwright |
| Abandonar/expirar conversa | E2E | Pendente | Playwright |
| Formulário tradicional sem Ollama | Regressão E2E | Pendente | Jornada existente |

## Limites

Não chamar Ollama diretamente do browser. Não duplicar validação de domínio como autoridade; a interface melhora a experiência, mas a API decide. Não remover nem substituir o formulário atual.

## Evidências

A preencher durante a execução. Nenhuma interface foi implementada nesta decomposição documental.