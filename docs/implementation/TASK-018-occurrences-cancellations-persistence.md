# TASK-018 — Fundação persistente de ocorrências e cancelamentos

- **Feature:** FEAT-009 — Ocorrências, cancelamentos e decisões administrativas
- **Estado:** DONE
- **Data:** 2026-12-01
- **Requisitos relacionados:** seção 6 de `docs/02-functional-requirements.md`
- **Dependências:** modelos Contract, Payment, User e Notification existentes

## Objetivo

Criar a fundação PostgreSQL/Prisma para ocorrências, mensagens, anexos, decisões/revisões e solicitações de cancelamento sem antecipar decisões automáticas.

## Critérios de conclusão

- [x] Enums persistentes definidos.
- [x] Modelos e relações adicionados ao Prisma.
- [x] Migration criada.
- [x] Prisma validate/generate aprovado.
- [x] Migration aplicada a PostgreSQL de teste.
- [x] Testes de integração persistente aprovados.

## Fora desta Task

- Endpoints HTTP.
- Interface web.
- Decisão automática de culpa ou reembolso.
- Integração de estorno ao gateway.

## Evidências de validação

- Prisma schema e Client validados.
- Migrations `20261201000000_occurrences_and_cancellations`, `20261202000000_occurrence_workflow_governance` e `20261203000000_admin_account_governance` estão versionadas na `main`.
- A CI #1275, no SHA `1859e52085ac286373ee9a4aa5130aefc9adf280`, aplicou as migrations em PostgreSQL dedicado e concluiu com sucesso os testes, build e E2E.
- A implementação persistente está presente em `apps/api/prisma/schema.prisma`, com serviços e controllers de ocorrências integrados ao `AppModule`.

## Alterações incrementais posteriores

A migration `20261202000000_occurrence_workflow_governance` amplia a persistência de análise, prazos, impedimentos e decisões. A migration `20261203000000_admin_account_governance` adiciona troca obrigatória da senha inicial, auditoria do ciclo de vida de administradores e solicitações/decisões de revisão de bloqueio. As três migrations estão integradas à `main` e são aplicadas na CI atual. O escopo desta Task — fundação persistente — está concluído. As APIs, interfaces e fluxos integrados pertencem aos demais critérios da FEAT-009, que permanece `IN_REVIEW`.
