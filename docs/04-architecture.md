# Arquitetura da Aplicação

> Status: arquitetura lógica aprovada como monólito modular. TypeScript, Next.js, NestJS, PostgreSQL, Prisma ORM/Prisma Migrate, persistência de sessões no PostgreSQL e BullMQ com Redis para filas foram aprovados. A integração Prisma/PostgreSQL está implementada e validada na CI da `main`. A CI #1275, executada no commit `1859e52085ac286373ee9a4aa5130aefc9adf280` em 2026-12-17, aplicou migrations em banco PostgreSQL dedicado, gerou o Prisma Client e concluiu testes, build, Docker Compose, smoke test e E2E com sucesso. A TASK-007 está concluída; não tratar a conectividade real como pendente.

## 1. Objetivo e princípios

A arquitetura deve sustentar a jornada completa de solicitação, proposta, contratação, execução e pagamento, com separação clara de responsabilidades e complexidade proporcional ao desafio.

Princípios:
- Preferir uma aplicação coesa e simples, evitando microserviços prematuros.
- Manter regras de negócio independentes de frameworks, banco de dados e gateway.
- Centralizar autenticação, autorização e validação no backend.
- Manter persistência própria para todos os dados de negócio e histórico financeiro.
- Tratar integrações externas como dependências instáveis, isoladas por adaptadores.
- Garantir rastreabilidade, testes automatizados e documentação atualizada.
- Nunca considerar uma resposta simulada do Staging como recebimento financeiro real.

## 2. Estilo arquitetural adotado

O estilo arquitetural aprovado é um **monólito modular**, com fronteiras internas explícitas por domínio. Essa escolha reduz custo operacional e facilita a entrega, sem impedir uma extração futura de módulos caso exista necessidade comprovada. A API será uma aplicação NestJS organizada por módulos de domínio; a aplicação web Next.js permanecerá como aplicação separada no mesmo monorepo, comunicando-se com a API por contratos HTTP.

A aplicação será organizada conceitualmente em:
- **Apresentação:** interface web e componentes visuais.
- **API:** autenticação, autorização, validação, casos de uso e composição das respostas.
- **Domínio:** entidades, regras, políticas e transições de estado.
- **Aplicação:** orquestração dos casos de uso e transações.
- **Infraestrutura:** PostgreSQL, Redis, gateway externo, e-mail e serviços técnicos.
- **Processamento assíncrono:** BullMQ coordena filas e workers usando Redis; os casos de uso assíncronos serão definidos conforme os requisitos.

A separação física em aplicações ou processos dependerá da stack escolhida. Não criar serviços independentes apenas para reproduzir uma arquitetura distribuída.

## 3. Módulos de domínio

| Módulo | Responsabilidade |
|---|---|
| Identidade e acesso | Cadastro, autenticação, sessão, papéis e permissões |
| Perfis | Dados e configurações de clientes e prestadores |
| Solicitações | Publicação, edição, consulta e ciclo de vida das solicitações |
| Propostas | Envio, análise, aceite e cancelamento de propostas |
| Contratações | Formação do vínculo, execução, prazos e estados |
| Pagamentos | Etapas INITIAL/FINAL, tentativas, histórico e reconciliação interna |
| Gateway | Comunicação HTTP com o Juntos Se Faz Staging e tradução de respostas |
| Ocorrências | Manifestações, mensagens, análise e decisões administrativas |
| Notificações | Notificações internas, leitura, retenção e exclusão |
| Administração | Gestão de usuários, moderação, análise e auditoria |
| Auditoria | Registro de ações relevantes sem dados secretos |

Módulos devem expor operações explícitas e evitar acesso direto às estruturas internas de outros módulos.

## 4. Diagrama lógico

```mermaid
flowchart TB
  Browser[Interface Web - Next.js] --> API[API - NestJS]
  API --> Auth[Identidade e Permissões]
  Auth --> DB[(PostgreSQL - sessões e dados)]
  API --> Modules[Módulos de Domínio]
  Modules --> DB
  Modules --> GatewayAdapter[Adaptador Juntos Se Faz]
  GatewayAdapter --> Staging[Juntos Se Faz Gateway - Staging]
  API --> Queue[BullMQ]
  Queue <--> Redis[(Redis)]
  Queue --> Worker[Worker NestJS]
  Worker --> DB
  Modules --> Audit[Auditoria]
```

O diagrama representa responsabilidades lógicas, não uma topologia de implantação já implementada.

## 5. Fronteiras e dependências

- O navegador acessa a camada web Next.js na mesma origem; o Next.js atua como BFF/Proxy e encaminha requisições à API NestJS por comunicação servidor-servidor, conforme ADR-0011. A API NestJS será privada na rede interna no MVP, e a comunicação interna exigirá credencial compartilhada configurada em variável de ambiente.
- O BFF limita-se ao encaminhamento HTTP e adaptações necessárias à fronteira web; não duplica regras de negócio nem substitui autenticação, validação de sessão ou autorização no NestJS.
- O Next.js é responsável pela experiência web; o NestJS é responsável pela API e pelas regras executadas no servidor.
- A API valida identidade, permissões e dados antes de executar casos de uso.
- Casos de uso dependem de contratos/interfaces, não de SDKs ou detalhes do gateway.
- O adaptador do gateway converte o contrato interno para o formato externo e normaliza respostas.
- A credencial `JUNTOS_SE_FAZ_API_TOKEN` existe somente no backend.
- O PostgreSQL da aplicação é a fonte persistente do histórico, inclusive porque o Staging não persiste pagamentos.
- Os registros de sessão serão persistidos no PostgreSQL; o NestJS valida e gerencia as sessões, com acesso à persistência integrado ao Prisma. A sessão expira após 30 minutos de inatividade e possui duração máxima absoluta de 24 horas desde sua criação; atividade válida renova o prazo de inatividade, sem estender o limite absoluto.
- Para proteção CSRF, o NestJS emitirá e validará um token associado à sessão. O token permanecerá válido durante a sessão; uma nova sessão receberá outro token e logout ou revogação invalidará o anterior. O Next.js obterá o token por mecanismo disponibilizado pela API e o encaminhará em cabeçalho próprio nas requisições mutáveis. POST, PUT, PATCH e DELETE exigirão token válido e `Origin` correspondente a uma allowlist explícita por ambiente, sem curingas. Requisições mutáveis sem `Origin` serão rejeitadas, sem fallback para `Referer`. O navegador acessará o Next.js na mesma origem; CORS será configurado conforme a topologia efetiva, sem liberar acesso público direto à API NestJS.
- BullMQ utilizará Redis para coordenar filas e workers. Redis não armazenará sessões nem substituirá o PostgreSQL como fonte de verdade dos dados e estados de negócio.
- Jobs deverão tolerar repetição e falhas. Resultados relevantes ao negócio devem ser persistidos no PostgreSQL; publicação e gravação devem ser coordenadas para evitar inconsistências.
- O Prisma 7.10.1 está configurado na API com o generator `prisma-client`, saída em `apps/api/src/generated/prisma` e adapter PostgreSQL `@prisma/adapter-pg`. A validação do schema e a geração do cliente foram executadas, e a conectividade real com PostgreSQL é exercitada na CI da `main`, que aplica as migrations em banco dedicado e executa os testes integrados.
- O Prisma Migrate será utilizado para versionar alterações do schema e aplicar migrações de forma controlada. Migrações deverão ser revisadas e testadas; não substituirão o planejamento de constraints e transações.
- A camada de domínio/aplicação não deve depender diretamente de detalhes do Prisma. A integração ficará concentrada na infraestrutura/repositórios ou adaptadores definidos durante a implementação.
- Nenhum módulo deve alterar diretamente tabelas ou estado interno de outro módulo sem uma operação de domínio definida.

## 6. Fluxo de pagamento

1. O caso de uso valida a contratação e calcula a etapa de pagamento.
2. A aplicação registra uma tentativa local antes da chamada externa.
3. O adaptador envia a requisição autenticada ao Staging.
4. A resposta é validada, sanitizada e armazenada como evidência técnica.
5. O resultado permanece marcado como simulado quando a resposta indicar `environment: "staging"` e `simulated: true`.
6. As regras de transição do domínio são aplicadas e testadas pela própria aplicação.
7. A interface apresenta claramente o estado demonstrativo.

O Staging não é fonte de reconciliação financeira real. Não implementar um fluxo que apresente pagamento real concluído com base em aprovação simulada.

## 7. Segurança arquitetural

- Autenticação e autorização obrigatórias no servidor.
- Cadastro e login utilizam e-mail e senha; senhas serão armazenadas somente por hash seguro.
- A sessão será identificada por cookie com atributos HttpOnly, Secure e SameSite.
- O Next.js implementará as interfaces de autenticação; o NestJS autentica credenciais, valida sessões e aplica autorização em cada operação protegida.
- Para requisições que alteram estado, o NestJS validará token CSRF associado à sessão e a origem HTTP contra uma lista permitida.
- A interface não é fonte de autoridade para papéis ou permissões.
- Princípio do menor privilégio para cada papel.
- Validação de entrada nas fronteiras da API.
- Segredos exclusivamente em variáveis de ambiente ou mecanismo seguro equivalente.
- Proteção contra acesso indevido a recursos de outros usuários.
- Sanitização de logs e mensagens de erro.
- Operações críticas e financeiras idempotentes.
- Auditoria para decisões administrativas e alterações críticas.
- Testes de autorização, isolamento entre usuários e rejeição de requisições CSRF inválidas.

## 8. Tecnologias aprovadas e decisões pendentes

### 8.0. Admissão global Argon2id (TASK-012 integrada)

A implementação integrada utiliza locks consultivos de sessão do PostgreSQL como semáforo compartilhado entre instâncias: quatro slots globais de execução, oito slots globais de espera e prazo máximo de dois segundos. A operação de verificação mantém a conexão/lock durante o Argon2id e libera em `finally`; a desconexão libera locks automaticamente. As regressões de concorrência entre instâncias/pools PostgreSQL independentes foram aprovadas nas validações registradas da TASK-012 (PR #18/CI #185 e PR #19/CI #189). A CI atual da `main` também passou. O teste de carga e a calibração no runtime operacional representativo permanecem pendentes. Consulte ADR-0017.

### 8.1. Aprovadas

- **Estilo arquitetural:** monólito modular, conforme ADR-0002.
- **Linguagem compartilhada:** TypeScript no frontend e no backend.
- **Frontend web:** Next.js, baseado em React.
- **Backend/API:** NestJS, sobre Node.js e TypeScript.
- **Banco de dados:** PostgreSQL.
- **ORM e migrações:** Prisma ORM e Prisma Migrate.
- **Filas:** BullMQ com Redis.
- **Sessões:** persistência no PostgreSQL.
- **Proteção CSRF:** token associado à sessão, combinado com validação de Origin.

### 8.2. Organização do repositório aprovada

- Monorepo com **pnpm workspaces**.
- Aplicação web em `apps/web` (Next.js).
- API em `apps/api` (NestJS).
- `packages/shared` é opcional e só deverá ser criado quando houver contratos, schemas ou utilitários realmente compartilhados.
- Frontend e backend permanecem aplicações independentes, com responsabilidades e configurações próprias, coordenadas pelo workspace.

### 8.3. Pendentes

As decisões e validações abaixo ainda dependem de ambiente ou evolução futura e não devem ser presumidas como concluídas:
- Topologia de rede de produção, URL interna concreta da API, configuração efetiva de proxy confiável/identificação de IP e validação de CORS conforme os ambientes. O BFF atual utiliza Route Handlers; a confiança em ingress/CIDRs precisa ser validada na implantação.
- Allowlist concreta de Origins por ambiente e validação operacional da cadeia de proxy. O endpoint `GET /api/v1/auth/csrf` e o cabeçalho `X-CSRF-Token` já estão implementados.
- Rotação/anti-reuso do identificador de sessão permanece fora do escopo implementado; revogação de sessão, encerramento de outras sessões e limpeza de sessões expiradas/revogadas já possuem implementação.
- Teste de carga/calibração do Argon2id e validação operacional dos controles de admissão; fluxos reais de verificação e recuperação de e-mail permanecem desativados por decisão aprovada.
- Topologia e políticas específicas de processamento da AI Assistant (FEAT-010), incluindo Outbox, Dispatcher, fila dedicada e worker de inferência, permanecem planejadas. O worker BullMQ atual executa os ciclos recorrentes de retenção e prazos dos domínios existentes.
- Estratégia de hospedagem e deploy continua dependente do ambiente de publicação.
- Os contratos e rotas efetivamente implementados estão registrados em `docs/06-api-guidelines.md`; não há interface interativa Swagger/OpenAPI nesta versão.

Cada decisão técnica relevante será registrada em `docs/adr/` com contexto, alternativas, decisão, consequências e estado.

## 9. Critérios para revisar a arquitetura

Revisar este documento quando uma mudança:
- Introduzir novo módulo ou integração externa.
- Alterar limites de responsabilidade entre módulos.
- Modificar persistência, autenticação ou autorização.
- Introduzir processamento assíncrono ou comunicação entre processos.
- Afetar consistência de pagamentos, idempotência ou auditoria.

A arquitetura deve refletir o código existente. Propostas futuras devem estar identificadas como propostas.

## 9.1. Módulos do marketplace (FEAT-004)

- `ServiceRequestService` é responsável pela publicação, descoberta, autorização por papel/propriedade, cancelamento e expiração.
- `ProposalService` controla envio, edição versionada, retirada, recusa e aceite das propostas.
- A aceitação bloqueia a solicitação e realiza as transições de proposta/solicitação e a criação do contrato em uma única transação PostgreSQL.
- O processo `apps/api/src/worker/main.ts` executa um worker BullMQ recorrente. Cada execução coordena a limpeza de registros de autenticação expirados, expiração de solicitações e propostas PENDING associadas, processamento de prazos de pagamentos, processamento de prazos de ocorrências e exclusão de notificações vencidas. As operações de cada domínio permanecem encapsuladas em seus respectivos serviços; o worker atua como orquestrador.
- O Next.js expõe somente as rotas do BFF allowlist; o NestJS permanece responsável pela validação, sessão, CSRF, autorização e regras de domínio.
- Anexos opcionais usam armazenamento BYTEA no PostgreSQL, com limites rígidos, validação de assinatura e download autenticado; não há URLs públicas ou dependência de bucket externo no MVP.

## 10. Decisões complementares aprovadas em 2026-11-28

- O navegador acessa somente o Next.js; o BFF encaminha chamadas server-to-server ao NestJS.
- A API NestJS permanece privada na rede interna no MVP. A comunicação interna utiliza credencial compartilhada em variáveis de ambiente, não exposta ao navegador.
- O BFF encaminha somente os elementos necessários: cookie de sessão, resposta `Set-Cookie`, `Origin` original e cabeçalho CSRF. Não confia em cabeçalhos de identidade fornecidos pelo navegador.
- Timeout padrão Next.js → NestJS: 15 segundos. Limite geral do corpo: 1 MB; uploads de anexos terão política própria definida na implementação.
- O NestJS aplica validação definitiva, autenticação, autorização, CSRF e regras de negócio. A validação antecipada no Next.js não substitui a do backend.
- Cookie: `HttpOnly`, `SameSite=Lax`, `Path=/`, sem `Domain`; `Secure` em produção/HTTPS e desativado apenas no HTTP local.
- A allowlist de `Origin` é explícita por ambiente. Requisições mutáveis sem `Origin` válido são rejeitadas, sem fallback para `Referer`.
- API REST/JSON versionada em `/api/v1`, com contrato documentado em Swagger/OpenAPI.
- Rate limiting geral inicial: 100 requisições/minuto/IP; paginação padrão de 20 e máximo de 100 registros por página.

Estes parâmetros registram decisões aprovadas, não implementação concluída. Permanecem para implementação os detalhes de Route Handlers versus rewrites, configuração concreta da rede/proxy confiável, CORS conforme a topologia, limites específicos de anexos, medição de custo e controles de admissão/concorrência do Argon2id, além dos demais itens operacionais não decididos.

## 9.2. Contratação, execução e pagamentos (FEAT-005)

- ContractService lista contratações por participante e permite que somente o prestador da contratação marque como concluído um serviço IN_PROGRESS.
- PaymentService controla uma etapa INITIAL e uma FINAL por contratação, tentativas separadas, autorização por cliente, prazos e transições de estado.
- PaymentGatewayService encapsula a API externa; token Bearer e URL do gateway são configurados exclusivamente no backend. O navegador nunca chama o gateway diretamente.
- O aceite cria Payment INITIAL na mesma transação do contrato. A aprovação Staging validada e explicitamente simulada move o contrato para IN_PROGRESS.
- A conclusão pelo prestador cria Payment FINAL com vencimento em 24 horas. A aprovação simulada final move a contratação para PAID.
- O mesmo worker recorrente chama `PaymentService.processDueDeadlines()` para processar vencimento do pagamento INITIAL e lembrete do FINAL. O cancelamento externo só é registrado depois de resposta Staging válida; falha de integração mantém o estado local pendente para nova execução.
- O painel /contracts apresenta estado, método e histórico de tentativas. A UI informa que o Staging é simulado e não movimenta dinheiro.
- A aplicação persiste o histórico no PostgreSQL porque o Staging não persiste recursos. Não há webhook confiável ou processamento real de liquidação implementado.


## 10. Notificações internas (FEAT-007)

O módulo de notificações mantém registros persistentes no PostgreSQL. Os módulos de propostas, pagamentos e contratações chamam o serviço de notificações dentro da mesma transação que efetiva a mudança de negócio, evitando notificação sem evento confirmado. A chave `eventKey` única torna a criação idempotente.

O módulo expõe operações de listagem paginada, contador de não lidas, leitura individual e leitura em massa. A autorização é sempre derivada da sessão autenticada; o serviço resolve o destino contextual verificando a propriedade/participação no recurso. O navegador não recebe nem controla URLs arbitrárias.

O worker recorrente também executa `NotificationService.deleteExpired()` para excluir notificações após o prazo de retenção de 90 dias e `OccurrenceService.processDeadlines()` para processar prazos e transições do fluxo de ocorrências. Portanto, ocorrências já participam do ciclo de vida assíncrono atual; a arquitetura da AI Assistant (FEAT-010) permanece planejada e não deve ser confundida com esse worker existente.
