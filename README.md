# Ponte — Plataforma de contratação de serviços

> Projeto full stack desenvolvido a partir de um desafio técnico. Conecta clientes e prestadores em uma jornada de solicitação, proposta, contratação e acompanhamento do serviço.

[![CI](https://github.com/CampiteliRafael/ponte-servicos/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/CampiteliRafael/ponte-servicos/actions/workflows/ci.yml)

## Visão geral

O cliente publica uma solicitação de serviço. Prestadores podem enviar propostas, e o cliente escolhe uma para iniciar a contratação. A aplicação acompanha as etapas do serviço, mantém notificações e histórico, e permite registrar ocorrências.

O projeto foi pensado como uma aplicação demonstrativa e executado localmente com Docker Compose. **Ainda não há uma instância pública hospedada.**

## Jornada demonstrável

1. Criar contas de cliente e prestador.
2. Publicar uma solicitação e enviar uma proposta.
3. Aceitar a proposta e acompanhar a contratação.
4. Registrar a conclusão do serviço.
5. Consultar notificações, histórico e ocorrências.

A jornada de pagamento é exclusivamente demonstrativa e usa o ambiente **Staging** do Juntos Se Faz Gateway. As simulações de aprovação e recusa **não movimentam dinheiro, não confirmam recebimento real e não devem ser usadas com dados financeiros verdadeiros**.

## Destaques técnicos

- Monorepo TypeScript com aplicações web e API separadas.
- API NestJS organizada por módulos de domínio.
- Interface Next.js com BFF same-origin; autenticação e autorização são aplicadas pela API.
- PostgreSQL, Prisma ORM e migrations para persistência.
- Redis e BullMQ para processamento em segundo plano.
- Integração de pagamento isolada no backend, com token Staging mantido fora do código.
- Testes unitários, de integração e E2E com Vitest e Playwright.
- Docker Compose para execução local e GitHub Actions para verificações automatizadas.

## Tecnologias

| Área | Tecnologias |
| --- | --- |
| Interface e BFF | React, Next.js, TypeScript |
| API | NestJS, TypeScript |
| Persistência | PostgreSQL, Prisma ORM, Prisma Migrate |
| Filas | Redis, BullMQ |
| Execução local | Docker Compose |
| Qualidade | Vitest, Playwright, ESLint, Prettier, GitHub Actions |

## Executar localmente

É necessário ter o Docker Desktop instalado e aberto. Na pasta do projeto, crie a configuração local:

```powershell
Copy-Item .env.example .env
```

Configure os valores locais conforme [Ambiente e Operação](docs/09-environment-and-operations.md). Não sobrescreva um `.env` existente sem conferir seu conteúdo: ele pode conter credenciais locais ou apontar para um volume PostgreSQL existente. Mantenha o arquivo `.env` no computador e nunca publique segredos.

Inicie os serviços:

```powershell
docker compose up --build -d
docker compose ps
```

Quando estiverem prontos, abra <http://localhost:3000>. Para encerrar sem apagar os dados locais:

```powershell
docker compose down
```

A primeira inicialização pode levar alguns minutos para baixar dependências. Consulte [Ambiente e Operação](docs/09-environment-and-operations.md) para configuração detalhada e solução de problemas.

## Pagamentos Staging

A integração com o Juntos Se Faz Gateway é executada **somente em Staging**. Para habilitar o fluxo, configure no backend um token Staging válido na variável `JUNTOS_SE_FAZ_API_TOKEN`. O token é privado e não está incluído no repositório.

Use duas sessões de navegador para percorrer a jornada como cliente e prestador. O cliente inicia o pagamento demonstrativo do sinal via PIX; após a conclusão do serviço, inicia a simulação do saldo via cartão. A interface registra os estados e o histórico localmente.

- Use somente credenciais de Staging.
- Não informe dados reais de cartão ou conta.
- Simulações não representam liquidação, recebimento ou estorno real.
- Sem token de Staging, as demais funcionalidades continuam disponíveis, mas o fluxo de pagamento não pode ser iniciado.

Veja o [Guia do Usuário](docs/13-user-guide.md) para os passos detalhados e a [documentação do gateway](https://www.juntosefaz.com.br/gateway/docs).

### Teste automatizado de pagamento

O teste Playwright `e2e/payments.spec.ts` percorre a jornada completa com contas sintéticas. Ele requer um banco isolado para E2E e um token Staging:

```powershell
pnpm exec playwright test e2e/payments.spec.ts
```

Nunca configure esse teste para usar o banco principal. Consulte [Testes e CI](docs/08-testing-and-ci.md) para os requisitos de ambiente.

## Documentação

- [Guia do Usuário](docs/13-user-guide.md): fluxos de cliente, prestador e administração.
- [Assistente conversacional](docs/14-ai-assistant.md): proposta inicial de escopo, integração e definição arquitetural; ainda não aprovada para implementação.
- [Arquitetura](docs/04-architecture.md): módulos e decisões arquiteturais.
- [Padrões da API](docs/06-api-guidelines.md): rotas, contratos e permissões.
- [Modelo de dados](docs/07-data-model.md): entidades e relações.
- [Segurança](docs/10-security.md): requisitos e controles de segurança.
- [Testes e CI](docs/08-testing-and-ci.md): estratégia e evidências de validação.
- [Ambiente e Operação](docs/09-environment-and-operations.md): configuração e execução.
- [Definição do produto](docs/01-product-definition.md) e [requisitos funcionais](docs/02-functional-requirements.md): escopo e regras.
- [Design system](docs/05-design-system.md): princípios de interface.

A API REST está descrita manualmente nos padrões da API; esta versão não oferece uma interface interativa Swagger/OpenAPI.

## Uso de inteligência artificial

ChatGPT e GitHub Copilot (Copilot SDK no VS Code) foram usados como apoio à pesquisa da documentação do gateway, organização de requisitos, implementação de funcionalidades, testes, documentação e investigação de falhas de CI. O uso de IA não substitui revisão: decisões e código precisam ser compreendidos e explicáveis pelo responsável pelo projeto.

## Limitações desta versão

- Não há instância hospedada; a aplicação é executada localmente.
- Pagamentos e reembolsos são simulações do ambiente Staging, sem movimentação financeira.
- Recuperação de senha e verificação de e-mail não estão ativas.
- Notificações são internas; não há envio por e-mail, SMS ou push.
- A API não possui interface interativa Swagger/OpenAPI.

## Origem

Desafio técnico para Desenvolvedor Full Stack Júnior, desenvolvido e ampliado como projeto de portfólio.
