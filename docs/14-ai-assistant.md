# Assistente conversacional para criação de solicitações

**Status:** definição funcional e arquitetural consolidada — implementação ainda não autorizada.  
> **Escopo:** definição funcional e arquitetural inicial da experiência conversacional integrada ao Ponte.  
> **Princípio:** esta documentação deve evoluir a partir dos módulos, contratos, regras e decisões já existentes; não define uma aplicação paralela.

## 1. Objetivo

Oferecer ao cliente uma experiência conversacional opcional para preparar uma solicitação de serviço. O cliente descreve sua necessidade em linguagem natural; o assistente identifica informações ausentes, faz perguntas de esclarecimento e organiza as respostas em um rascunho compatível com o contrato de criação de solicitações já existente.

A experiência conversacional deve coexistir com o formulário tradicional. Ela não substitui o fluxo atual nem altera as regras de negócio da plataforma.

O objetivo técnico também é demonstrar integração de IA aplicada a um caso de uso real, mantendo o Ponte como sistema responsável por identidade, autorização, validação, persistência e execução das operações de negócio.

## 2. Decisões de produto já estabelecidas

- A experiência será conversacional e própria do Ponte, sem depender de uma interface externa de chat.
- O formulário tradicional continuará disponível.
- O caso de uso inicial será exclusivamente apoiar a preparação de uma solicitação de serviço.
- O assistente poderá perguntar, organizar informações e produzir um rascunho estruturado.
- O cliente deverá revisar e confirmar explicitamente o rascunho antes da publicação.
- A publicação deverá utilizar o fluxo de criação de solicitações já existente.
- O assistente não poderá publicar por conta própria, aprovar prestadores, decidir propostas, iniciar pagamentos ou alterar regras de negócio.
- A primeira versão deve priorizar um único assistente com capacidades delimitadas; múltiplos agentes não fazem parte do escopo inicial.

## 3. Experiência e fluxo proposto

1. O cliente autenticado acessa a experiência conversacional.
2. Descreve o serviço que deseja contratar em linguagem natural.
3. O assistente identifica quais informações do contrato existente já foram fornecidas e quais ainda precisam ser esclarecidas.
4. O assistente faz perguntas objetivas, sem solicitar novamente informações já disponíveis.
5. O sistema mantém um rascunho estruturado e o atualiza a partir das respostas.
6. Quando os campos necessários estiverem preenchidos, o assistente apresenta um resumo para revisão.
7. O cliente pode corrigir informações, continuar a conversa ou confirmar a publicação.
8. Somente após a confirmação explícita, o backend executa o caso de uso existente de criação da solicitação.
9. A interface apresenta o resultado real retornado pelo backend.

Na primeira versão, os anexos não serão enviados durante a conversa. Eles poderão ser adicionados ou removidos pelo cliente na etapa de revisão do rascunho, antes da confirmação explícita da publicação. A anexação deverá reutilizar o mecanismo multipart, os limites e as validações já existentes no fluxo de criação de solicitações.

A prontidão do rascunho não equivale à aprovação do backend. Todas as validações, permissões e regras atuais continuam obrigatórias no momento da publicação.

## 4. Integração com o domínio de solicitações

A implementação deverá reutilizar o domínio existente de solicitações, sem duplicar regras ou criar uma segunda forma de publicação.

A análise inicial da branch `main` identificou:

- Módulo backend em `apps/api/src/service-requests/`, incluindo controller e service.
- Workspace web em `apps/web/src/app/(authenticated)/requests/service-request-workspace.tsx`.
- Contratos e orientações da API em `docs/06-api-guidelines.md`.
- Modelo de dados em `apps/api/prisma/schema.prisma`.
- Requisitos funcionais em `docs/02-functional-requirements.md`.

O contrato atual de solicitação contempla título, descrição, categoria, modalidade, cidade/estado quando presencial, prazo desejado de execução e anexos opcionais. A análise do código e dos DTOs deverá confirmar os nomes, tipos, limites e validações exatos antes de fechar o contrato do assistente.

Regras identificadas no fluxo atual que não podem ser relaxadas pelo assistente:

- Somente clientes ativos e autorizados podem publicar solicitações.
- Título limitado a 120 caracteres e descrição a 5.000 caracteres.
- Categorias e modalidades devem corresponder aos valores aceitos pelo domínio.
- Cidade e estado são obrigatórios para atendimento presencial.
- Prazo desejado de execução é obrigatório.
- Anexos, quando suportados pelo fluxo, respeitam limite de quantidade, tamanho e validação de conteúdo.
- A validade e o estado inicial da solicitação são definidos pelo backend.

A confirmação do cliente deve encaminhar os dados ao mesmo caso de uso/serviço de domínio usado pelo formulário atual. Não se deve criar uma rota ou serviço que contorne o fluxo existente.

## 5. Fronteiras arquiteturais

A solução deve respeitar o monólito modular e a separação atual entre Next.js BFF e API NestJS.

Responsabilidades esperadas:

- **Next.js:** apresentar a interface conversacional e encaminhar as requisições por meio do BFF existente.
- **BFF:** aplicar a allowlist de rotas e métodos e encaminhar chamadas; não implementar regras de negócio nem acessar diretamente o provedor de IA.
- **NestJS:** autenticar e autorizar o usuário, validar entradas, controlar conversas e rascunhos, orquestrar a capacidade de IA e executar o caso de uso de publicação após confirmação.
- **Domínio de solicitações:** permanecer como autoridade para validar e criar solicitações.
- **Persistência:** utilizar PostgreSQL/Prisma para dados duráveis do produto. Redis/BullMQ permanece destinado a processamento assíncrono quando houver justificativa concreta; não deve ser introduzido em cada turno de conversa por padrão.
- **Provedor de modelo:** ser acessado exclusivamente pelo backend, por meio de uma fronteira/adaptador definido na análise técnica. O navegador não deve receber credenciais nem conectar-se diretamente ao provedor.

O assistente não deve receber acesso irrestrito ao banco, ao Prisma ou a serviços internos. Qualquer ferramenta disponível ao modelo deverá ser explícita, limitada e executada pelo backend após validação de identidade e autorização.

## 6. Estado conversacional e persistência — decisões consolidadas

A conversa e o rascunho representam conceitos distintos:

- **Conversa:** identidade da sessão de trabalho, proprietário, estado e metadados necessários à continuidade.
- **Mensagens:** entradas do cliente e respostas do assistente, com ordenação e metadados mínimos necessários.
- **Rascunho:** representação estruturada e validável dos dados que poderão originar uma solicitação.

Uma solicitação publicada não deve ser confundida com um rascunho. O rascunho não deve receber estados do ciclo de vida de `ServiceRequest`.

### 6.1. Expiração por inatividade — decisão funcional aprovada

Foi aprovado que uma conversa deverá expirar após **24 horas sem interação do cliente**. A finalidade é permitir que o cliente consulte informações e esclareça dúvidas ao longo do processo, sem manter conversas ativas indefinidamente.

- Ao atingir 24 horas sem interação, a conversa deixa de aceitar novas mensagens ou confirmação do rascunho e deve ser removida da persistência.
- O prazo deverá ser renovado quando o cliente enviar uma mensagem válida. Abrir ou visualizar a conversa, sem enviar mensagem, não renova o prazo.
- A expiração e a limpeza devem ser executadas pelo backend, sem depender de o navegador permanecer aberto.
- O cliente poderá iniciar uma nova conversa após a remoção; uma conversa expirada não será reaberta.

### 6.2. Retenção mínima e exclusão — decisão funcional aprovada

O histórico completo, as mensagens e o rascunho estruturado serão mantidos somente enquanto a conversa estiver ativa. Quando a conversa for encerrada, seus dados conversacionais deverão ser removidos da persistência, sem política de arquivamento ou retenção posterior.

Eventos que encerram a conversa e iniciam a remoção:

- **Abandono voluntário:** o cliente escolhe encerrar/abandonar a conversa.
- **Expiração:** a conversa alcança 24 horas sem interação válida.
- **Publicação concluída:** o backend confirma a criação da solicitação a partir do rascunho.

A remoção dos dados conversacionais não deverá remover nem alterar uma solicitação já publicada. A solicitação permanece sob responsabilidade do domínio de solicitações e segue suas próprias regras de persistência, retenção e exclusão.

A exclusão deve abranger mensagens, rascunhos e demais dados exclusivos da conversa. Relações, chaves estrangeiras, anexos temporários, logs e metadados operacionais deverão ser avaliados no desenho físico para evitar dados órfãos ou retenção acidental de conteúdo. Logs técnicos não devem preservar cópias do texto das mensagens.

### 6.3. Decisões técnicas de ciclo de vida e retenção — aprovadas

- O cliente poderá manter várias conversas ativas, listá-las e retomar qualquer conversa própria ainda ativa. A listagem será ordenada por `updatedAt` decrescente; não haverá paginação na primeira versão, mas a resposta será limitada às 20 conversas mais recentes. Conversas encerradas não poderão ser retomadas.
- A atividade que renova a expiração é uma mensagem válida do cliente ou uma alteração explícita do rascunho. Abrir, listar ou consultar uma conversa não renova o prazo. A confirmação/abandono encerra a conversa.
- Cada conversa terá `expiresAt` persistido, calculado a partir da última atividade válida do cliente. O prazo é de 24 horas. A API também verificará `expiresAt` antes de qualquer leitura ou mutação, sem depender exclusivamente do job de limpeza. O GET de conversa retorna no máximo 100 mensagens (50 USER + até 50 ASSISTANT); não há paginação na primeira versão.
- A limpeza será incorporada ao componente de retenção já executado no processo worker existente. A varredura ocorrerá a cada 5 minutos. O processo marcará a conversa como expirada e removerá, em transação, mensagens, rascunho e dados conversacionais associados. Não será criado um novo serviço ou processo.
- Expiração, envio de mensagem, edição e confirmação serão serializados por bloqueio/atualização condicional da conversa e verificação de estado/versão. Se a expiração vencer a disputa, a operação será rejeitada; se uma operação válida renovar `expiresAt` primeiro, a limpeza deverá reavaliar o prazo antes de excluir.
- Se uma inferência terminar depois de a conversa expirar ou encerrar, o worker descartará o resultado sem recriar dados nem alterar a conversa.
- O histórico completo será persistido enquanto a conversa estiver ativa. Não haverá sumarização permanente nem arquivamento. O contexto enviado ao modelo será limitado conforme a seção 21.
- Será mantida somente a versão atual do rascunho, com número de versão incremental. Não haverá tabela de histórico de versões. A versão e o hash apresentados na revisão serão usados para invalidar confirmações antigas.
- A exclusão de dados conversacionais não afetará a solicitação publicada. Estados `ABANDONED` e `EXPIRED` são terminais transitórios antes da exclusão física; não será mantido tombstone com conteúdo. Registros de idempotência da confirmação e metadados técnicos de Outbox permanecem apenas pelos prazos operacionais definidos nesta especificação, sem conteúdo de mensagens.
- A exclusão física de dados de conversa será feita pelo backend em transação; logs não preservarão texto de mensagens nem cópias de rascunhos.

Essas decisões substituem as perguntas anteriormente abertas sobre retomada, atividade, retenção e preservação do histórico.


## 7. Segurança e confiabilidade

O desenho deverá contemplar, no mínimo:

- Autenticação por sessão e autorização no NestJS em todas as operações.
- Isolamento estrito por proprietário da conversa e do rascunho.
- Proteção CSRF e validação de origem conforme os mecanismos existentes.
- Validação de todos os dados estruturados no backend, independentemente da saída do modelo.
- Tratamento da saída do modelo como entrada não confiável.
- Defesa contra prompt injection e instruções presentes em conteúdo fornecido pelo usuário ou recuperado de fontes externas.
- Limites de tamanho, frequência, duração e custo das interações.
- Proteção de segredos, dados pessoais e conteúdo sensível em logs e rastreamento.
- Tratamento de indisponibilidade, timeout e respostas inválidas do provedor.
- Confirmação explícita vinculada ao rascunho revisado, evitando publicar uma versão diferente daquela apresentada ao cliente.
- Idempotência ou mecanismo equivalente para impedir publicação duplicada em caso de repetição da confirmação.

Os controles específicos e seus testes deverão ser detalhados na definição técnica.

## 8. Direção aprovada e tecnologias

Foi aprovada a direção inicial de executar um modelo de linguagem localmente por meio do **Ollama**, priorizando um modelo gratuito e sem dependência inicial de uma API hospedada paga. Essa decisão define a modalidade de execução, mas não seleciona ainda um modelo específico nem autoriza instalação ou alteração de infraestrutura.

A preferência de ambiente aprovada é executar o Ollama em **container Docker** durante o desenvolvimento e a operação local do assistente. Essa preferência não é um requisito obrigatório: a execução nativa no Windows poderá ser considerada se medições demonstrarem vantagem relevante de compatibilidade, desempenho ou consumo de recursos. A decisão final deverá considerar resultados no hardware disponível e a facilidade de reproduzir e manter o ambiente.

A configuração inicial deverá considerar processamento por CPU. Não se deve presumir que a GPU AMD integrada estará disponível para aceleração dentro do Docker Desktop/WSL2; essa possibilidade deverá ser verificada separadamente, sem bloquear a avaliação inicial em CPU.

Decisões consolidadas: Ollama local; Qwen3 4B como baseline de avaliação, sujeito aos gates definidos na seção 19; integração HTTP direta por adaptador interno; sem LangChain, LangGraph, embeddings, RAG, pgvector ou LangSmith na primeira versão. A validação de saída deverá utilizar o mecanismo de schema já adotado no projeto, após confirmar a compatibilidade no módulo. Docker é preferencial, mas a execução nativa permanece alternativa se os testes justificarem.

## 9. Etapas de definição realizadas

1. **Auditoria do fluxo atual:** confirmar controller, DTOs, service, persistência, validações, BFF/allowlist, autenticação e testes.
2. **Contrato funcional:** definir operações de conversa, mensagens, rascunho, revisão e confirmação.
3. **Modelo de persistência:** definir entidades, relações, índices, estados, retenção e migrações necessárias.
4. **Arquitetura de integração:** definir fronteiras entre Next.js, BFF, NestJS, orquestração, provedor e domínio.
5. **Avaliação de tecnologias:** comparar alternativas e justificar dependências.
6. **Segurança e qualidade:** definir ameaças, controles, cenários de teste e critérios de aceite.
7. **Documentação e aprovação:** atualizar arquitetura, API, dados, navegação e ADRs pertinentes. Apresentar a proposta consolidada para aprovação.
8. **Implementação:** somente após aprovação explícita da solução e do escopo.

## 10. Resultado e limites da fase de definição

A fase de definição foi concluída documentalmente com os seguintes resultados:

- Fluxo conversacional e limites de atuação descritos.
- Contratos de API e integração com o BFF definidos.
- Modelo de estado e persistência revisado, incluindo retenção.
- Reutilização do caso de uso atual de criação demonstrada no desenho.
- Estratégia de autorização, privacidade e proteção contra abuso definida.
- Alternativas tecnológicas comparadas e dependências justificadas.
- Estratégia de testes e critérios de aceite definidos.
- Documentação pertinente atualizada e decisões arquiteturais submetidas à aprovação.

**Status da definição:** decisões funcionais e arquiteturais consolidadas nas seções 6.3, 14–21. A aprovação desta documentação não autoriza instalação de dependências, migrations, alteração de código de aplicação ou execução de implementação. Os gates da seção 21.7 devem ser validados na etapa de implementação.


## 11. Auditoria do estado atual do Ponte

Auditoria realizada na branch de trabalho a partir do código e da documentação existentes. Esta seção descreve o baseline observado, não alterações implementadas para o assistente.

### 11.1. Backend e composição

- A API utiliza NestJS e o monólito modular é a arquitetura aprovada (ADR-0002).
- A composição atual é centralizada em `apps/api/src/app.module.ts`: controllers e providers dos domínios são registrados no `AppModule`. Os diretórios de domínio organizam os arquivos, mas não há atualmente um `@Module` NestJS independente para `service-requests`.
- O controller atual está em `apps/api/src/service-requests/service-request.controller.ts`; o caso de uso de criação e as validações estão em `service-request.service.ts`.
- `ServiceRequestService` é registrado no `AppModule` e está disponível na composição atual. O método público `create(clientId, input, files)` verifica conta ativa e papel CLIENT, valida os dados e persiste a solicitação.
- Não foi identificada uma camada de IA ou dependência de LLM no manifesto `apps/api/package.json`.

A proposta deverá seguir a composição atual do NestJS. Criar módulos NestJS independentes ou refatorar os domínios é uma decisão arquitetural separada, não um requisito automático desta Feature.

### 11.2. Contrato real de criação de solicitações

O código atual define `CreateServiceRequestInput` com:

| Campo | Tipo/limite observado | Regra |
|---|---|---|
| `title` | string, até 120 caracteres | Obrigatório, após trim |
| `description` | string, até 5.000 caracteres | Obrigatório, após trim |
| `category` | `ServiceCategory` | Enum permitido |
| `mode` | `ServiceMode` | `IN_PERSON` ou `REMOTE` |
| `city` | string opcional, até 120 | Obrigatória para `IN_PERSON` |
| `state` | string opcional, até 80 | Obrigatória para `IN_PERSON` |
| `desiredExecutionAt` | string convertível em data válida | Obrigatório |

Categorias atuais: `TECHNOLOGY`, `HOME_REPAIRS`, `CLEANING_MAINTENANCE`, `DESIGN_COMMUNICATION`, `LESSONS_CONSULTING` e `OTHER`.

Modalidades atuais: `IN_PERSON` e `REMOTE`.

O backend rejeita propriedades inesperadas. A data é convertida para `Date`; a solicitação recebe status `OPEN`, `publishedAt` e validade de sete dias calculada no servidor.

O endpoint atual é `POST /api/v1/service-requests`, com multipart/form-data, sessão CLIENT e CSRF. Aceita até três anexos JPEG, PNG, WEBP ou PDF, de até 5 MB cada, com validação de assinatura binária. O método de domínio recebe os anexos já normalizados.

A interface atual utiliza `apps/web/src/lib/service-request-client.ts` e `service-request-workspace.tsx`. O cliente web obtém o token CSRF pelo fluxo existente e trata erros e expiração de sessão. A nova experiência deve seguir essas convenções, sem criar um mecanismo paralelo de autenticação ou tratamento de erros.

### 11.3. BFF e limites de comunicação

- O navegador acessa a API exclusivamente pelo BFF same-origin do Next.js (ADR-0011).
- O Route Handler catch-all está em `apps/web/src/app/api/[...path]/route.ts`.
- A allowlist e o encaminhamento estão em `apps/web/src/lib/api-proxy.ts`. Rotas futuras não são expostas automaticamente.
- O timeout padrão do BFF para o NestJS é de 15 segundos.
- O limite padrão do corpo é 1 MiB. A criação multipart de solicitações possui exceção específica no BFF; isso não deve ser interpretado como autorização para ampliar o limite geral.
- Operações mutáveis não recebem retry automático após timeout.
- O NestJS valida sessão, autorização, CSRF, Origin e credencial interna; o BFF não é autoridade de negócio.

Uma rota de assistente exigirá entradas explícitas na allowlist e testes do proxy. A escolha entre resposta síncrona, streaming ou processamento assíncrono deve considerar o timeout de 15 segundos e ser resolvida antes de implementar.

### 11.4. Persistência e processamento assíncrono

- PostgreSQL é o armazenamento persistente aprovado (ADR-0005); Prisma ORM/Prisma Migrate são aprovados (ADR-0006).
- `apps/api/prisma/schema.prisma` já contém os modelos de usuário, sessão, solicitação, anexo, proposta, contratação, pagamento, ocorrência e notificação.
- Não foram identificados modelos de conversa, mensagem ou rascunho do assistente no schema atual.
- Redis/BullMQ são aprovados para processamento assíncrono, mas PostgreSQL permanece a fonte de verdade (ADR-0009).
- O worker atual é inicializado separadamente por `apps/api/src/worker/main.ts` e executa tarefas de retenção e ciclo de vida. A fila existente não deve ser reaproveitada para jobs de IA sem avaliação de isolamento, concorrência, retry e operação.

Não foi identificada evidência de extensão pgvector no schema/migrations consultados. Busca vetorial, embeddings e RAG permanecem hipóteses, não requisitos confirmados.

### 11.5. Interface e navegação

- `/requests` é a tela existente para clientes e prestadores; o componente atual combina listagem e criação para CLIENT.
- A rota `/requests/assistant` ainda não existe no inventário de telas.
- A experiência de assistente deverá ser restrita a CLIENT, mantendo o formulário atual acessível como alternativa e fallback.
- A tela deverá utilizar o shell autenticado e os padrões do Design System existentes.

### 11.6. Lacunas identificadas

1. Não há requisitos funcionais específicos do assistente no documento de requisitos atual.
2. Não há contratos HTTP para conversas, mensagens, rascunhos ou confirmação.
3. Não há modelo persistente para estado conversacional.
4. Não há adaptador ou configuração de provedor LLM.
5. Não há política definida para retenção de mensagens e rascunhos.
6. Não há estratégia específica para limites de uso, custo, latência ou indisponibilidade do modelo.
7. Não há testes para saída estruturada de IA, prompt injection, isolamento de conversas ou publicação após confirmação.
8. A documentação de navegação ainda não contempla a nova tela.

## 12. Requisitos funcionais aprovados

Os requisitos abaixo estão aprovados para a FEAT-010. A incorporação ao catálogo normativo geral será feita na etapa documental de implementação, sem alterar o contrato de domínio existente.

| ID provisório | Requisito |
|---|---|
| AI-RF-01 | O CLIENT autenticado poderá iniciar uma conversa destinada à preparação de uma solicitação. |
| AI-RF-02 | O cliente poderá enviar mensagens e receber respostas vinculadas à conversa. |
| AI-RF-03 | O assistente deverá identificar os campos do contrato atual já informados e solicitar esclarecimentos sobre os campos obrigatórios ausentes ou ambíguos. |
| AI-RF-04 | O backend deverá manter um rascunho estruturado compatível com o contrato de `ServiceRequest`. |
| AI-RF-05 | O cliente poderá consultar e revisar o rascunho antes da publicação. |
| AI-RF-06 | O cliente poderá corrigir dados do rascunho, inclusive sem depender exclusivamente da interpretação do modelo. |
| AI-RF-07 | A publicação exigirá confirmação explícita do cliente sobre uma versão específica do rascunho. |
| AI-RF-08 | A publicação deverá reutilizar `ServiceRequestService.create` e suas validações, autorização e persistência atuais. |
| AI-RF-09 | O cliente poderá abandonar uma conversa sem publicar a solicitação. |
| AI-RF-10 | O cliente não poderá consultar, alterar ou publicar rascunhos de outro usuário. |
| AI-RF-11 | Indisponibilidade, timeout ou resposta inválida do modelo não poderá gerar uma solicitação parcialmente publicada. |
| AI-RF-12 | O formulário tradicional continuará funcionando independentemente da disponibilidade do assistente. |

### Fora do escopo inicial proposto

- Criar solicitações sem confirmação humana.
- Editar, cancelar ou administrar solicitações já publicadas por meio do agente.
- Enviar propostas, escolher prestadores, negociar preços ou prazos.
- Aprovar profissionais, decidir ocorrências ou executar pagamentos/reembolsos.
- Dar ao modelo acesso direto ao Prisma, SQL, Redis ou credenciais.
- Criar agentes autônomos com permissões amplas.
- Responder perguntas gerais fora do contexto de preparação de uma solicitação, salvo conteúdo de orientação aprovado.
- Substituir o formulário tradicional.

## 13. Fluxo funcional detalhado

1. **Início:** o CLIENT abre `/requests/assistant` e inicia uma conversa. O backend cria a conversa associada ao usuário autenticado.
2. **Entrada:** o cliente envia uma mensagem. O backend valida tamanho, frequência, sessão, CSRF, propriedade e estado da conversa.
3. **Contextualização:** a aplicação carrega apenas o histórico e o rascunho pertencentes à conversa. Informações de domínio confiáveis são fornecidas ao modelo por contexto controlado.
4. **Inferência:** o modelo recebe instruções de escopo limitado e deve retornar uma resposta ao usuário e uma atualização estruturada candidata para o rascunho.
5. **Validação:** o backend valida a estrutura, enumera campos permitidos, aplica limites e rejeita valores inválidos. A saída do modelo nunca é considerada dado confiável.
6. **Persistência:** a mensagem do usuário, o resultado do assistente e a versão atualizada do rascunho são persistidos com ordenação e controle de concorrência.
7. **Esclarecimento:** enquanto houver informação obrigatória ausente ou ambígua, o assistente solicita esclarecimentos. Não deve inventar dados nem inferir cidade, prazo ou modalidade sem evidência.
8. **Revisão:** quando o rascunho estiver completo, a interface apresenta os dados em formato editável e um resumo explícito. A prontidão é calculada pelo backend, não apenas declarada pelo modelo.
9. **Confirmação:** o cliente confirma a versão apresentada. A confirmação deve incluir uma referência à versão/hash do rascunho revisado e um identificador idempotente.
10. **Publicação:** o backend revalida a sessão, propriedade, estado, versão e dados; chama o caso de uso existente de criação; persiste o resultado e vincula a solicitação publicada à conversa.
11. **Resultado:** a interface mostra a solicitação retornada pelo backend. Se a publicação falhar, a conversa e o rascunho permanecem disponíveis para correção ou nova tentativa segura.

A confirmação não deve ser executada por tool call do modelo. É uma ação explícita da interface e do usuário autenticado.

## 14. Contratos HTTP — direção consolidada

Os caminhos abaixo representam o contrato aprovado para implementação futura; não são endpoints existentes até que a implementação seja concluída.

| Método | Caminho planejado | Finalidade | Acesso |
|---|---|---|---|
| POST | `/api/v1/assistant/conversations` | Criar conversa | CLIENT + sessão + CSRF |
| GET | `/api/v1/assistant/conversations` | Listar até 20 conversas ativas próprias | CLIENT + sessão |
| GET | `/api/v1/assistant/conversations/:conversationId` | Consultar conversa, mensagens e estado do rascunho | Proprietário + sessão |
| POST | `/api/v1/assistant/conversations/:conversationId/messages` | Enviar mensagem e iniciar turno do assistente | Proprietário + sessão + CSRF |
| POST | `/api/v1/assistant/conversations/:conversationId/messages/:messageId/retry` | Reprocessar mensagem em `FAILED`, com nova geração idempotente | Proprietário + sessão + CSRF |
| PATCH | `/api/v1/assistant/conversations/:conversationId/draft` | Corrigir campos estruturados manualmente | Proprietário + sessão + CSRF |
| POST | `/api/v1/assistant/conversations/:conversationId/confirm` | Confirmar versão do rascunho e publicar | Proprietário + sessão + CSRF |
| POST | `/api/v1/assistant/conversations/:conversationId/abandon` | Abandonar conversa | Proprietário + sessão + CSRF |
| GET | `/api/v1/assistant/conversations/:conversationId/events` | Receber eventos de estado por SSE | Proprietário + sessão |

Os contratos detalhados, schemas de validação, limites, códigos de erro, concorrência e idempotência estão consolidados na seção 21.1. Os caminhos desta tabela são planejados e só existirão após implementação.

### 14.1. Direção aprovada: processamento assíncrono

Foi aprovada a direção de processar as mensagens de forma assíncrona. A requisição HTTP deverá validar e persistir a entrada, solicitar o processamento e retornar rapidamente um identificador/estado que permita à interface acompanhar o resultado, sem manter a conexão original aberta durante toda a inferência.

O fluxo conceitual é:

1. O NestJS valida sessão, autorização, CSRF, propriedade e estado da conversa, além do conteúdo recebido.
2. A mensagem do cliente é persistida com estado de processamento.
3. O backend agenda o trabalho de inferência e retorna a confirmação de recebimento com o identificador necessário para acompanhar a operação.
4. Um worker executa a inferência por meio do adaptador do Ollama.
5. A resposta e a atualização estruturada candidata do rascunho são validadas e persistidas.
6. A interface consulta ou recebe a atualização do estado e apresenta a resposta quando estiver disponível.

Uma inferência que termine rapidamente poderá ser apresentada à interface na primeira consulta de estado após o recebimento; o contrato não deverá pressupor que a resposta estará pronta no momento do retorno inicial.

O processamento assíncrono separa a aceitação da mensagem da conclusão da inferência. Falha ao persistir/agendar impede o aceite da mensagem; falhas posteriores são tratadas pela política de retry e estado de mensagem da seção 21.3. A política de retry de publicação Outbox→BullMQ é independente e está definida na seção 16.3. Uma falha de inferência não poderá perder a mensagem do cliente nem publicar uma solicitação.

O BFF mantém seu timeout padrão de 15 segundos; não será ampliado globalmente. A fila de IA será isolada da fila de retenção, com concorrência inicial 1. Os limites, retry e operação estão definidos nas seções 16 e 21.

Decisões finais de processamento e notificação:

- A API persiste a mensagem e o evento Outbox e responde `202 Accepted` com `conversationId`, `messageId`, `sequence` e estado `PENDING`. A inferência nunca será executada dentro da requisição HTTP.
- O processamento será sequencial por conversa: somente uma mensagem poderá estar em `PENDING`/`PROCESSING` por vez. Uma nova mensagem durante processamento será rejeitada com `409 CONVERSATION_BUSY`; a interface deverá aguardar a conclusão. Não haverá fila de mensagens do usuário na primeira versão.
- O cliente poderá repetir com o mesmo `Idempotency-Key`; a API retornará a operação já criada se o fingerprint do conteúdo for igual; se a mesma chave for reutilizada com corpo diferente, retorna `409 IDEMPOTENCY_KEY_REUSED`. Uma chave diferente enquanto houver mensagem em processamento receberá conflito. A conversa aceita no máximo 50 mensagens USER; após isso retorna `409 CONVERSATION_MESSAGE_LIMIT`.
- SSE será o canal primário de notificação de estado. O evento não transportará conteúdo da mensagem nem resposta do modelo; após recebê-lo, o navegador consultará a API. Polling de fallback ocorrerá a cada 3 segundos enquanto houver processamento ativo.
- A política de retry da inferência, cancelamento e recuperação está definida na seção 21.3. A política de retry de publicação Outbox→BullMQ está definida na seção 16.3.
- O worker persistirá o resultado antes da notificação Redis Pub/Sub. Perda ou duplicidade de notificação não altera a fonte de verdade PostgreSQL.


Streaming de tokens deixa de ser a estratégia inicial de transporte da inferência. Poderá ser reavaliado posteriormente como melhoria de experiência, sem alterar a decisão de manter o processamento desacoplado da requisição original.

## 15. Modelo de dados — direção aprovada

O modelo físico será implementado em Prisma/PostgreSQL, sem banco ou mecanismo de persistência paralelo. Os nomes abaixo são nomes conceituais recomendados para os models e enums; a revisão final deverá seguir as convenções já usadas no schema existente.

### 15.1. Entidades

**AssistantConversation**
- `id` UUID; `ownerId` FK para User; `status`; `createdAt`; `updatedAt`; `lastActivityAt`; `expiresAt`; 
- Índices: `(ownerId, status, updatedAt)` e `expiresAt`.
- Todas as consultas incluem `ownerId` no filtro; UUID não substitui autorização.

**AssistantMessage**
- `id` UUID; `conversationId` FK; `sequence` inteiro crescente por conversa; `role` USER/ASSISTANT; `content`; `status`; `clientRequestId` opcional; `requestFingerprint`; `processingGeneration` inteiro crescente; `processingOutboxEventId` opcional; `inReplyToMessageId` opcional e único para vincular a resposta do assistente à mensagem do cliente; `createdAt`; `completedAt`; `provider`; `model`; `durationMs`; `errorCode` sanitizado.
- Constraints: único `(conversationId, sequence)`; único `(conversationId, clientRequestId)` quando clientRequestId não for nulo. Cada retry explícito incrementa `processingGeneration` e cria novo evento Outbox para a mesma mensagem.
- O texto integral só existe na tabela enquanto a conversa estiver ativa. Limite de 50 mensagens USER por conversa; a resposta do assistente não conta para esse limite. O limite total de contexto é independente e está na seção 18.

**ServiceRequestDraft**
- Uma linha por conversa, com `conversationId` único; `version`; campos compatíveis com `CreateServiceRequestInput`; `missingFields` e `ambiguousFields` calculados pelo backend; `updatedAt`.
- O hash da versão revisada será calculado no backend a partir de uma representação canônica dos campos permitidos; não será aceito hash calculado pelo navegador como prova de integridade.
- O rascunho não contém anexos; anexos são enviados na confirmação.

**AssistantOutboxEvent**
- `id` UUID; `eventType`; `conversationId`; `messageId`; `processingGeneration`; `status`; `attemptsInCycle`; `cycles`; `availableAt`; `claimToken`; `leaseExpiresAt`; `publishedAt`; `failedAt`; `lastErrorCode`; `createdAt`; `updatedAt`.
- O registro contém apenas identificadores e metadados de despacho, nunca o texto da mensagem.
- Índices: `(status, availableAt)`, `leaseExpiresAt` e índice único de deduplicação por `messageId` + `processingGeneration`.
- As referências de IDs do Outbox são identificadores operacionais; a limpeza de conversa não deve depender de manter mensagens por causa de um evento terminal.

**AssistantConfirmation**
- Registro de idempotência da confirmação: `id`, `ownerId` FK para User, `conversationId` opaco e único, `idempotencyKey` único, `requestFingerprint`, `draftVersion`, `draftHash`, `status`, `serviceRequestId` único opcional e timestamps.
- A chave é criada antes da publicação. Repetições com a mesma chave retornam o mesmo resultado; uma chave diferente após confirmação iniciada não cria outra solicitação. O registro de idempotência não mantém texto conversacional nem depende de FK para a conversa; mantém `ownerId` para autorização e é retido por 30 dias após conclusão. Uma repetição consulta a chave pelo proprietário antes de exigir que a conversa ainda exista e retorna a mesma solicitação se a chave e o fingerprint coincidirem; se a chave for reutilizada com conteúdo/anexos diferentes, retorna `409 IDEMPOTENCY_KEY_REUSED`.

### 15.2. Estados e transições

Conversa:
- `ACTIVE`: recebe mensagens e alterações manuais.
- `PROCESSING`: existe uma mensagem em processamento; nenhuma outra mensagem ou edição manual do rascunho pode ser aceita.
- `READY_FOR_REVIEW`: rascunho completo segundo validação determinística do backend.
- `PUBLISHED`: solicitação criada; a conversa e seu conteúdo são removidos após a confirmação persistida.
- `ABANDONED`: encerrada voluntariamente e removida.
- `EXPIRED`: prazo de inatividade atingido e dados removidos.

Transições: `ACTIVE` → `PROCESSING` ao aceitar mensagem; `PROCESSING` → `ACTIVE` quando faltarem dados ou ocorrer falha; `PROCESSING` → `READY_FOR_REVIEW` quando o backend validar todos os campos; `READY_FOR_REVIEW` → `ACTIVE` ou permanece `READY_FOR_REVIEW` após edição manual, conforme a validação; `READY_FOR_REVIEW` → `PUBLISHED` após confirmação; `ACTIVE`/`READY_FOR_REVIEW` → `ABANDONED` ou `EXPIRED` antes da exclusão.

Não haverá estado genérico `FAILED` na conversa: falhas de inferência pertencem à mensagem e permitem retomar a conversa. `ABANDONED`, `EXPIRED` e `PUBLISHED` são estados terminais transitórios antes da exclusão física da conversa; não será mantido tombstone conversacional.

Mensagem:
- `PENDING` → `PROCESSING` → `COMPLETED` ou `FAILED`.
- Falha transitória permanece no ciclo de retry do job; ao esgotar, a mensagem fica `FAILED`, a conversa volta a `ACTIVE` e o cliente pode solicitar nova tentativa.
- Mensagens USER são persistidas como recebidas; mensagens ASSISTANT só são criadas após resultado validado.

Rascunho:
- Não terá máquina de estados própria além da prontidão derivada: o backend calcula `INCOMPLETE` ou `READY_FOR_REVIEW`. A versão muda a cada alteração válida, manual ou gerada pelo assistente.
- A confirmação não altera o rascunho para um estado que duplique o estado da conversa; a conversa e a confirmação registram a publicação.

Outbox:
- `PENDING` → `CLAIMED` → `PUBLISHED`; falha permanente ou esgotamento do limite global → `FAILED`; conversa encerrada antes do despacho → `CANCELLED`.
- Claims expirados podem ser retomados por nova reserva com novo token.
- `PUBLISHED` significa que BullMQ aceitou o job, não que a inferência terminou. `CANCELLED` indica que a conversa foi encerrada antes do despacho.

### 15.3. Concorrência e integridade

- A alocação de `sequence`, a criação da mensagem e do evento Outbox ocorrem na mesma transação, com bloqueio/atualização condicional da conversa.
- A edição manual do rascunho usa controle otimista por `version`; versão desatualizada recebe `409 DRAFT_VERSION_CONFLICT`.
- A confirmação verifica proprietário, estado, versão e hash atual do rascunho dentro da operação de publicação. A mesma chave idempotente com fingerprint diferente é rejeitada; a mesma chave/fingerprint retorna o resultado já criado.
- Constraints únicas no banco são a última barreira contra duplicidade; verificações somente em memória não são suficientes.
- A transação da confirmação deverá garantir uma única solicitação por conversa. A implementação deverá adaptar a fronteira transacional de `ServiceRequestService.create` para permitir que a criação da solicitação e o registro idempotente da confirmação sejam confirmados juntos, preservando uma única implementação das regras de negócio. Se a inspeção do serviço revelar efeitos externos não transacionais, eles deverão ocorrer após o commit e ser protegidos por idempotência própria.

### 15.4. Retenção

Conversas e mensagens são removidas conforme a seção 6.3. Outbox terminal será limpo pelo componente de retenção: eventos `PUBLISHED` após 7 dias e eventos `FAILED` após 30 dias. Eventos ainda pendentes ou com claim válido nunca serão removidos pela limpeza. Esses prazos retêm apenas metadados operacionais sem texto de conversa.


## 16. Arquitetura de aplicação — direção aprovada

A integração deverá seguir o fluxo:

```mermaid
flowchart TD
  UI["Next.js: /requests/assistant"] --> BFF["BFF same-origin /api/*"]
  BFF --> API["NestJS: AssistantController"]
  API --> AUTH["Sessão, CSRF, autorização e limites"]
  AUTH --> APP["AssistantApplicationService"]
  APP --> STORE["PostgreSQL / Prisma"]
  APP --> ORCH["Assistant orchestration"]
  ORCH --> LLM["LLM provider adapter"]
  LLM --> MODEL["Ollama ou provedor selecionado"]
  APP --> DOMAIN["ServiceRequestService.create"]
  DOMAIN --> DB["PostgreSQL"]
```

Responsabilidades:

- **AssistantController:** fronteira HTTP, autenticação/autorização e validação de entrada, seguindo o padrão atual dos controllers.
- **AssistantApplicationService:** casos de uso de conversa, mensagens, rascunho, confirmação e abandono.
- **Orquestrador:** constrói contexto limitado, solicita inferência e interpreta o resultado estruturado. Não possui acesso irrestrito a repositórios ou serviços de domínio.
- **LLM provider adapter:** encapsula protocolo, modelo, timeout, configuração e erros do provedor. A aplicação não deve depender diretamente de SDK específico.
- **Persistência:** repositórios/Prisma para conversas, mensagens e rascunhos, com transações e constraints.
- **ServiceRequestService:** permanece responsável por validar e publicar a solicitação.
- **Next.js/BFF:** mantém a comunicação same-origin e a allowlist explícita.

O código atual registra controllers e providers no `AppModule`. A implementação deverá seguir esse padrão de composição, salvo decisão arquitetural posterior aprovada.

### 16.1. Processamento assíncrono e notificação SSE — direção aprovada

Foi aprovada a utilização de **Redis Pub/Sub** como mecanismo de notificação entre o worker de processamento das mensagens e o servidor HTTP responsável pelas conexões SSE. A primeira versão não terá escalabilidade horizontal como requisito; o desenho deverá atender à execução atual com uma instância do backend, sem antecipar complexidade de distribuição entre múltiplas instâncias.

Fluxo proposto:

1. A API valida a mensagem e, em uma única transação PostgreSQL, persiste a mensagem do cliente e o evento Outbox correspondente.
2. O Outbox Dispatcher publica um job na fila BullMQ apropriada e registra o despacho confirmado.
3. O AI Worker executa a inferência e persiste a resposta e o estado atualizado no PostgreSQL.
4. Somente após a persistência bem-sucedida, o worker publica um evento mínimo no canal Pub/Sub.
4. O servidor HTTP recebe o evento e notifica, por SSE, as conexões autorizadas relacionadas à conversa.
5. O navegador consulta a API para obter o conteúdo e o estado persistidos; o evento não precisa transportar o texto da conversa ou a resposta do modelo.

A escolha busca evitar consultas periódicas ao banco apenas para detectar a conclusão do processamento. O Redis Pub/Sub distribui notificações em tempo real, mas não mantém histórico durável para assinantes desconectados. Portanto, PostgreSQL permanece como fonte de verdade: após reconexão ou perda de notificação, o cliente deverá recuperar o estado atual por meio da API.

A autorização deve ser aplicada no servidor SSE, verificando o proprietário da conversa antes de encaminhar qualquer notificação. O canal Redis será interno e não exposto ao navegador. O payload deve conter somente os identificadores e metadados mínimos necessários para localizar o estado persistido.

**Estratégia de assinatura aprovada:** cada processo HTTP do NestJS manterá uma única assinatura Redis compartilhada para o canal de eventos do assistente, em vez de criar uma assinatura Redis por cliente ou por conexão SSE. Essa assinatura recebe as notificações publicadas pelo worker; um distribuidor interno em memória, no próprio processo HTTP, associa o `conversationId` às conexões SSE locais e encaminha cada evento somente às conexões autorizadas daquela conversa. As conexões SSE continuam sendo individuais por navegador; o compartilhamento se aplica apenas à assinatura Redis. Se houver mais de um processo HTTP no futuro, cada processo manterá sua própria assinatura compartilhada e distribuirá eventos apenas às conexões que hospeda. Não há requisito de escala horizontal para a primeira versão.

O contrato de eventos, o canal e a adaptação SSE do BFF estão definidos na seção 21. O timeout global de 15 segundos permanece inalterado; somente a rota SSE terá encaminhamento de stream sem timeout global, com cancelamento propagado e sem buffering. A assinatura Redis compartilhada e a distribuição local permanecem conforme esta seção.

## 16.2. Transactional Outbox e topologia do processamento — decisões aprovadas

Foi aprovada a adoção do padrão **Transactional Outbox** para tornar durável a intenção de processar uma mensagem. A gravação da mensagem do cliente e do evento correspondente no Outbox deverá ocorrer na mesma transação PostgreSQL. Assim, não haverá uma janela em que a mensagem esteja persistida sem que exista também um registro durável indicando que seu processamento precisa ser agendado.

O Outbox será a fonte durável da intenção de despacho; o BullMQ continuará sendo o mecanismo de entrega e execução assíncrona. O fluxo conceitual aprovado é:

1. A API valida a identidade, autorização e conteúdo da mensagem.
2. Na mesma transação PostgreSQL, persiste a mensagem e um evento Outbox que referencia os identificadores necessários para localizar a mensagem/conversa. O evento não deverá duplicar o texto integral da mensagem sem necessidade.
3. Um componente **Outbox Dispatcher** lê eventos pendentes e os publica na fila BullMQ apropriada.
4. Após confirmar a aceitação do job pelo BullMQ, o despachante registra o evento como publicado no Outbox.
5. Um componente **AI Worker** consome o job, recupera os dados persistidos e executa a inferência pelo adaptador do Ollama.
6. O AI Worker persiste a resposta e o estado atualizado no PostgreSQL; somente depois publica a notificação Redis Pub/Sub para o servidor SSE.

**Topologia de execução aprovada — B1:** o Outbox Dispatcher e o AI Worker serão componentes logicamente independentes executados dentro do processo worker separado da API que já existe em `apps/api/src/worker/main.ts`. O worker atual continuará responsável pelas tarefas de retenção e ciclo de vida. A decisão aproveita o serviço `worker` já existente no Docker Compose e evita introduzir um terceiro processo operacional nesta etapa.

Compartilhar o processo não significa compartilhar responsabilidades ou necessariamente a mesma fila. Cada componente deverá manter seu próprio ciclo de inicialização, tratamento de falhas e encerramento, e a fila de IA deverá ser isolada da fila atual de retenção. Os nomes e parâmetros operacionais das filas estão definidos na seção 21.

O Outbox reduz a janela de inconsistência entre persistência e agendamento, mas **não oferece entrega exactly-once**. Se o BullMQ aceitar um job e o processo cair antes de marcar o evento como publicado, o mesmo evento poderá ser despachado novamente. O desenho deverá, portanto, usar identidade estável do evento/job e idempotência no processamento, evitando respostas duplicadas ou atualizações incorretas do rascunho.

Os detalhes físicos e operacionais do Outbox estão fechados na seção 15.1 e 21.4: lote máximo 10; varredura única ativa; estados `PENDING`, `CLAIMED`, `PUBLISHED`, `FAILED`; até 3 ciclos com 5 tentativas por ciclo; idempotência por `outboxEventId`; ordenação de mensagens por conversa; descarte de jobs de conversas encerradas; retenção de registros terminais. A fila de IA é isolada e inicia com concorrência 1. O retry de inferência é independente e está definido na seção 21.3.

A seleção/reserva com `SKIP LOCKED`, claim token, lease, retry de publicação, identidade estável do job e idempotência estão definidos nesta seção. O encerramento gracioso e a observabilidade do Dispatcher estão definidos na seção 16.6.

Esta aprovação define a direção arquitetural e a topologia B1, mas **não autoriza implementação**, criação de tabelas/migrations, dependências, filas ou alteração de código. Esses itens dependem da conclusão da especificação técnica e de aprovação explícita da etapa de implementação.

### 16.3. Responsabilidade e coordenação do Outbox Dispatcher — direção aprovada

O **Outbox Dispatcher** é o componente responsável por transportar a intenção de processamento persistida no PostgreSQL até a fila BullMQ apropriada. Ele não executa a inferência, não acessa o Ollama para produzir respostas e não substitui o AI Worker. Sua responsabilidade é identificar eventos elegíveis, reservá-los, publicar os jobs e registrar o resultado do despacho.

A separação de responsabilidades é:
- **Outbox:** registro durável da intenção de processamento.
- **Outbox Dispatcher:** seleção, reserva e publicação dos eventos na fila.
- **BullMQ/Redis:** mecanismo de entrega e coordenação dos jobs.
- **AI Worker:** consumo dos jobs, recuperação dos dados persistidos, inferência e persistência do resultado.

O Dispatcher e o AI Worker serão componentes logicamente independentes dentro do processo worker existente, conforme a topologia B1. Compartilhar o processo operacional não implica compartilhar responsabilidades, ciclo de vida interno ou fila.

**Direção aprovada para seleção e reserva:** combinar os mecanismos abaixo:
1. Utilizar `SELECT ... FOR UPDATE SKIP LOCKED` para que transações concorrentes selecionem registros disponíveis sem aguardar por linhas já bloqueadas por outra transação.
2. Na mesma transação curta, atualizar os eventos selecionados para o estado de reserva `CLAIMED`, e registrar os metadados necessários à reserva.
3. Confirmar a transação antes de realizar a chamada de rede ao BullMQ. O bloqueio de linha é temporário e termina com a transação; a atualização de estado mantém a reserva registrada depois do commit.
4. Publicar os jobs no BullMQ fora da transação PostgreSQL.
5. Após a confirmação de aceitação pelo BullMQ, registrar o despacho como publicado, desde que a reserva ainda pertença ao Dispatcher que está concluindo a operação.

Os mecanismos têm funções diferentes e complementares: `SKIP LOCKED` coordena a seleção concorrente; o claim persistente registra a reserva após o fim da transação; a lease permite identificar e recuperar reservas abandonadas. O bloqueio transacional, isoladamente, não reserva o evento depois do commit.

**Recuperação por lease — direção aprovada:** a reserva deverá ter prazo de validade para que eventos não permaneçam indefinidamente em processamento caso o processo Dispatcher seja interrompido. Após a expiração, um novo ciclo poderá recuperar o evento e realizar uma nova reserva, observando os controles de concorrência e idempotência. Duração, renovação, critérios de recuperação e limites de tentativas estão definidos nesta seção e na seção 21.4.

**Lease e proteção contra reservas antigas — decisões aprovadas:** cada reserva terá uma lease inicial de **60 segundos**, renovada a cada **30 segundos** enquanto a publicação no BullMQ continuar em andamento. Cada nova reserva receberá um **claim token único**. Toda atualização que conclua, altere ou libere uma reserva deverá verificar o token vigente; uma operação antiga cujo token já não corresponda não poderá modificar o evento. Se a publicação ficar com resultado incerto, o evento não será marcado como publicado nem terá sua reserva liberada enquanto a operação puder continuar; a lease permitirá recuperação posterior, conforme o shutdown definido na seção 16.6.

A duração e a renovação da lease são parâmetros iniciais aprovados para a primeira versão. A renovação será limitada ao período de publicação de uma operação ativa e nunca ultrapassará o prazo global de shutdown. A perda da propriedade do claim impede atualizações tardias.

A publicação no BullMQ continuará sujeita à possibilidade de repetição: o Redis pode aceitar um job e o processo falhar antes de registrar `PUBLISHED` no PostgreSQL. Portanto, a identidade estável do job e a idempotência do AI Worker permanecem necessárias; claim/lease não fornecem entrega exactly-once.

**Fronteira de autenticação:** a API HTTP valida a sessão stateful, a autorização e a propriedade da conversa antes de persistir a mensagem e o evento Outbox. O Dispatcher e o AI Worker atuam sobre identificadores internos e dados persistidos; não devem transportar cookies, identificadores de sessão ou tokens CSRF do cliente nos jobs, nem reautenticar o usuário como se fossem requisições HTTP. A autorização de acesso do cliente continua sendo aplicada nas operações HTTP e SSE, enquanto os componentes assíncronos devem respeitar os vínculos de propriedade já persistidos e os limites do caso de uso.

**Retry de publicação no BullMQ — decisão aprovada:** cada ciclo de publicação terá até **5 tentativas no total, incluindo a tentativa inicial**. Falhas classificadas como transitórias serão repetidas com backoff exponencial e Full Jitter, usando base de **1 segundo** e teto de **30 segundos** (`random(0, min(30s, 1s × 2^n))`). Falhas `PERMANENT` ou `UNKNOWN` não serão repetidas automaticamente: o evento irá para estado `FAILED`, com registro suficiente para investigação. Falhas de conexão Redis, indisponibilidade temporária, timeout de rede e estado transitório de carregamento são `TRANSIENT`; credencial inválida, configuração de fila inválida, comando incompatível e payload interno inválido são `PERMANENT`; códigos não reconhecidos são `UNKNOWN`. Ao falhar definitivamente o despacho, a mensagem associada também será marcada `FAILED` e a conversa retornará a `ACTIVE`, permitindo retry explícito com nova geração. Se as cinco tentativas transitórias do ciclo forem esgotadas, o evento voltará a `PENDING` e uma nova varredura de recuperação será agendada para **30 segundos depois**. Esse agendamento é uma recuperação pontual de eventos adiados, não polling periódico do Dispatcher; o LISTEN/NOTIFY continua sendo o mecanismo normal de ativação. O limite global é de três ciclos por evento, totalizando no máximo quinze tentativas de publicação. Após o terceiro ciclo sem sucesso transitório, o evento passa a `FAILED`. Não haverá fila dead-letter ou reprocessamento manual por interface na primeira versão; recuperação exigirá intervenção operacional documentada.

**Identidade e idempotência do job — decisão aprovada:** o `jobId` BullMQ deverá ser estável e derivado do identificador do evento Outbox (`outboxEventId`). A identidade estável reduz jobs duplicados na fila, mas não é garantia suficiente de processamento exactly-once. Antes de iniciar inferência, o AI Worker deverá consultar o estado persistido associado ao evento/mensagem e não repetir uma inferência já concluída. A aquisição do direito de processar e a persistência da resposta/estado concluído deverão ser protegidas contra concorrência e duplicidade; resultado e conclusão deverão ser gravados de forma transacional ou por mecanismo persistente equivalente, com chave idempotente única. Um job repetido após conclusão deverá terminar sem produzir nova resposta nem atualizar novamente o rascunho.

Parâmetros complementares aprovados para a primeira versão:
- Lote máximo de 10 eventos por varredura; uma única varredura ativa por processo, com coalescing de sinais recebidos durante a execução.
- O evento Outbox contém somente `eventType`, `conversationId`, `messageId` e `processingGeneration`; os dados completos são recuperados do PostgreSQL.
- A fila de IA é separada da fila de retenção e inicia com concorrência 1 para respeitar a inferência local por CPU.
- Se a conversa estiver encerrada/expirada ou a mensagem não existir mais quando o job for consumido, o job será concluído sem inferência e sem recriar os dados. Se ainda estiver na Outbox, o evento será marcado `CANCELLED`.
- Eventos terminais serão removidos conforme a retenção definida na seção 15.4. Eventos `PENDING`/`CLAIMED` de conversas encerradas serão marcados `CANCELLED` antes de serem limpos.

A política de classificação contextual do listener PostgreSQL permanece na seção 16.5. A matriz específica de erros de publicação BullMQ e de inferência está consolidada na seção 21; erros não reconhecidos são tratados conservadoramente como `UNKNOWN`.



### 16.4. Ativação do Outbox Dispatcher com PostgreSQL LISTEN/NOTIFY — direção aprovada

Foi aprovada a utilização de **PostgreSQL LISTEN/NOTIFY como mecanismo exclusivo de ativação do Outbox Dispatcher**, sem polling periódico enquanto a conexão estiver saudável. A notificação funciona como um sinal de que pode haver trabalho disponível; ela não transporta o evento de negócio nem substitui o registro durável no Outbox.

A direção de integração é:
- O Dispatcher mantém uma conexão PostgreSQL dedicada, criada com o driver `pg`, para executar `LISTEN` no canal de notificações do Outbox. A conexão dedicada é necessária porque a inscrição está associada à sessão PostgreSQL; não se deve depender de chamadas comuns do pool do Prisma para manter essa inscrição.
- O Prisma permanece responsável pelas consultas, transações, seleção/reserva e atualização dos registros Outbox.
- A API poderá emitir a notificação na mesma transação que grava a mensagem e o evento Outbox. O PostgreSQL só entrega a notificação após o commit da transação.
- Ao receber uma notificação, o Dispatcher consulta o Outbox para localizar e reservar os eventos pendentes. O payload da notificação não será tratado como fonte de dados de negócio.
- BullMQ continua responsável pelo transporte dos jobs, e Redis Pub/Sub continua sendo o mecanismo separado de notificação entre AI Worker e servidores HTTP/SSE. Esses dois usos de notificação não devem ser confundidos.

**Recuperação sem polling periódico:** notificações PostgreSQL não são duráveis e podem ser perdidas enquanto o listener estiver desconectado. Para não depender delas como única fonte de verdade, o Dispatcher deverá executar uma varredura de recuperação:
1. Na inicialização do processo, estabelecer a conexão dedicada e confirmar o registro de `LISTEN`; em seguida, consultar o Outbox para recuperar eventos pendentes.
2. Após uma desconexão, criar uma nova instância de conexão, restabelecer o `LISTEN` e, somente depois de confirmar a inscrição, consultar o Outbox para recuperar eventos cujas notificações possam ter sido perdidas.
3. Enquanto a conexão estiver saudável, novas varreduras serão acionadas por notificações, sem temporizador de polling periódico.
4. Quando existirem eventos com `availableAt` futuro ou claims com lease ativa, o Dispatcher agenda somente um timer de disparo único para o instante mais próximo (`availableAt` ou `leaseExpiresAt`). Ao disparar, executa uma varredura e agenda o próximo timer necessário. O timer não consulta o banco em intervalos fixos e é cancelado no shutdown.

Registrar o `LISTEN` antes da varredura de recuperação evita uma janela de corrida: eventos anteriores à inscrição serão encontrados pela consulta; eventos confirmados depois da inscrição poderão também gerar notificações. Um mesmo evento poderá ser encontrado pela varredura e por uma notificação próxima no tempo, portanto os mecanismos de claim, lease e idempotência definidos na seção 16.3 continuam obrigatórios.

A conexão dedicada deverá ter tratamento explícito de erro, encerramento e reconexão. A matriz operacional conservadora e o descarte da conexão anterior estão definidos na seção 16.5; backoff, classificação, coalescing, shutdown e observabilidade estão definidos nas seções 16.5 e 16.6.

Essa decisão elimina o polling periódico do **Outbox Dispatcher**. Ela não altera o polling de fallback mencionado na estratégia de SSE da interface, que é um mecanismo separado para o navegador recuperar o estado da conversa quando o canal SSE não estiver disponível.


### 16.5. Ciclo de vida e coordenação de reconexões do listener — direção aprovada

Foi aprovada a combinação de uma **máquina de estados** com o padrão **single-flight** para controlar a conexão PostgreSQL dedicada do Outbox Dispatcher e impedir tentativas concorrentes de reconexão.

A máquina de estados deverá representar, conceitualmente, os seguintes estados:

- `STOPPED`: listener ainda não iniciado ou já encerrado.
- `CONNECTING`: estabelecimento inicial da conexão e inscrição no canal.
- `CONNECTED`: conexão ativa e inscrição `LISTEN` confirmada pelo PostgreSQL.
- `RECONNECTING`: recuperação após perda ou falha da conexão ativa.
- `STOPPING`: encerramento em andamento; novas tentativas de conexão não devem ser iniciadas.
- `FAILED`: falha permanente que exige intervenção; o Dispatcher interrompe as tentativas automáticas e permanece inativo até uma recuperação controlada.

O estado `CONNECTED` não poderá ser definido apenas porque o socket foi aberto: será necessário aguardar a confirmação do comando `LISTEN`. No fluxo de reconexão, a varredura de recuperação ocorrerá somente depois dessa confirmação, conforme a seção 16.4.

O mecanismo **single-flight** deverá garantir que vários sinais de falha recebidos próximos no tempo compartilhem a mesma operação assíncrona de reconexão. A primeira chamada inicia a operação e armazena sua Promise; chamadas subsequentes reutilizam essa mesma Promise, em vez de criarem novas conexões. Quando a tentativa terminar, a referência à operação em andamento será liberada para permitir uma tentativa futura, se necessária.

A coordenação deverá também respeitar o encerramento: quando o Dispatcher entrar em `STOPPING`, falhas tardias da conexão não poderão iniciar novas reconexões. A implementação deverá proteger a conexão atual contra callbacks atrasados de uma conexão anterior e garantir que apenas a conexão vigente possa alterar o estado do listener.

Esta decisão define o comportamento de coordenação, não o código ou a implementação final da máquina de estados. Foi aprovada a política de reconexão com **backoff exponencial e Full Jitter**, usando base inicial de **1 segundo** e limite máximo de **30 segundos**. Em cada tentativa, o tempo de espera será sorteado uniformemente entre zero e o limite calculado para aquela tentativa: `random(0, min(30s, 1s × 2^n))`, considerando `n` como o número de falhas consecutivas anteriores à tentativa. O contador e o cálculo exato deverão ser implementados de forma consistente e testável.

#### Tratamento de falhas permanentes — decisão aprovada

O comportamento do Dispatcher diante de falhas permanentes foi definido para preservar os demais componentes que compartilham o processo worker na topologia B1:

- **Falhas transitórias:** permanecem sujeitas à reconexão automática com backoff exponencial e Full Jitter já definidos.
- **Falhas permanentes que exigem intervenção**, como configuração, autenticação ou protocolo inválidos: o Dispatcher entra em `FAILED`, registra o erro, interrompe novas tentativas automáticas e permanece inativo. O processo worker não deverá ser encerrado apenas por essa falha do Dispatcher.
- **Recuperação:** após corrigir a causa, será necessária uma reinicialização controlada do componente ou do processo. Não haverá, nesta definição, mecanismo de reativação automática em tempo de execução.
- **Falhas fatais do processo:** problemas que comprometam a integridade do próprio worker poderão justificar o encerramento do processo, independentemente do estado isolado do Dispatcher.

O estado `FAILED` deve ser observável e não pode impedir que AI Worker e o componente de retenção continuem operando de forma independente.

**Classificação técnica dos erros — direção aprovada:** o Dispatcher deverá classificar as falhas em três categorias, considerando o código/tipo do erro, a fase do ciclo de vida e o contexto da operação, sem depender primariamente do texto da mensagem:

- **`TRANSIENT`:** falha identificada como temporária, para a qual a reconexão automática é apropriada. Aplicar backoff exponencial com Full Jitter, conforme a política já aprovada.
- **`PERMANENT`:** falha identificada como configuração, autenticação ou protocolo inválido que exige correção antes de nova tentativa. Entrar em `FAILED`, registrar o erro e interromper retries automáticos.
- **`UNKNOWN`:** falha cuja natureza não pode ser classificada com segurança como transitória ou permanente. Por comportamento conservador, entrar em `FAILED`, registrar contexto suficiente para investigação e não iniciar retries automáticos. A classificação poderá ser revista após análise da causa; a recuperação seguirá o procedimento controlado definido para `FAILED`.

A categoria `UNKNOWN` evita assumir que repetir uma operação desconhecida é seguro ou que a falha é necessariamente permanente. Erros sem código reconhecido ou sem contexto suficiente não devem ser promovidos automaticamente a `TRANSIENT`.

**Eventos do cliente `pg.Client` e ativação do Dispatcher — decisões aprovadas:**

- O listener do evento `error` deverá apenas encaminhar a falha ao coordenador do ciclo de vida. Não deverá classificar o erro, alterar diretamente a máquina de estados nem iniciar a reconexão.
- O evento `end` informa o encerramento da conexão. Encerramentos inesperados deverão ser encaminhados ao coordenador; se a causa não puder ser identificada com segurança, a classificação inicial será `UNKNOWN`, seguindo o comportamento de `FAILED`. Durante `STOPPING`, o encerramento esperado não deverá iniciar recuperação.
- Eventos `error` e `end` relacionados à mesma interrupção não poderão iniciar recuperações concorrentes. O coordenador deverá utilizar a máquina de estados e o mecanismo single-flight já aprovados.
- Callbacks de uma conexão antiga não poderão alterar o estado nem provocar recuperação da conexão vigente.
- O evento `notification` deverá validar o canal esperado e apenas sinalizar que pode haver trabalho pendente. O Dispatcher consultará a Outbox persistida no PostgreSQL; o payload da notificação não será tratado como fonte de verdade nem como unidade de trabalho.
- Notificações repetidas serão agrupadas por coalescing. Um indicador interno de trabalho pendente deverá permitir que avisos recebidos durante uma varredura solicitem nova consulta, sem criar execuções paralelas por notificação.
- O Dispatcher deverá executar varreduras de recuperação na inicialização e após reconexão. Após reconectar, deverá confirmar novamente o `LISTEN` antes da varredura. A combinação de varreduras e coalescing evita depender da entrega de notificações durante desconexões.

A classificação dos erros será contextual: código/tipo do erro, fase do ciclo de vida e estado do Dispatcher deverão ser considerados em conjunto. Por exemplo, `ECONNREFUSED` pode ser transitório quando o PostgreSQL está iniciando, mas pode indicar configuração incorreta se a porta estiver errada; `ECONNRESET` em uma conexão ativa pode indicar interrupção transitória, enquanto durante `STOPPING` pode decorrer do encerramento esperado; `ETIMEDOUT` deverá permanecer `UNKNOWN` inicialmente quando não houver contexto suficiente para distinguir instabilidade temporária de configuração/rede persistente.

Para a primeira versão, a matriz operacional será deliberadamente conservadora: falhas de socket/rede na conexão já estabelecida (`ECONNRESET`, `EPIPE`, encerramento inesperado) são `TRANSIENT`; falha de conexão inicial (`ECONNREFUSED`) é `TRANSIENT` durante a inicialização/reinício conhecido do PostgreSQL e `UNKNOWN` sem evidência contextual; autenticação, database inexistente, canal/SQL inválido e configuração incompatível são `PERMANENT`; timeout sem contexto e códigos não reconhecidos são `UNKNOWN`. O coordenador descarta a conexão anterior após invalidar sua geração, remove listeners e tenta `end()` sem bloquear a recuperação; erros de encerramento são registrados, mas não substituem a falha original. Não será criada uma taxonomia extensa de códigos nesta versão. Retry BullMQ e shutdown continuam independentes, nas seções 16.3 e 16.6.


### 16.6. Shutdown gracioso e observabilidade — decisões aprovadas

#### Shutdown gracioso do Outbox Dispatcher

O encerramento do Dispatcher deverá respeitar o ciclo de vida independente dos demais componentes do processo worker:

1. Ao receber o sinal de encerramento, o Dispatcher entra em `STOPPING` e bloqueia novas seleções, novos trabalhos e novas reconexões.
2. Inicia a drenagem das publicações BullMQ já iniciadas e aguarda as operações em andamento.
3. O prazo global inicial para drenagem é de **30 segundos**, compartilhado por todas as operações, e não um prazo individual por publicação.
4. Claims cuja publicação ainda não começou podem ser liberados durante a drenagem, desde que seja possível confirmar que nenhuma publicação foi iniciada e que a liberação ainda pertence à reserva vigente.
5. Se uma publicação tiver resultado incerto, o evento não será marcado como publicado. O claim não será liberado enquanto a publicação puder continuar em andamento; a lease poderá expirar naturalmente para permitir recuperação.
6. Ao atingir o prazo, o Dispatcher interrompe a espera, fecha os recursos disponíveis e não prolonga o encerramento do processo. O prazo limita a espera do componente, mas não garante que uma operação externa tenha sido fisicamente interrompida; a implementação deverá usar cancelamento quando suportado e proteger contra callbacks tardios ou atualizações de reservas antigas.
7. Se PostgreSQL estiver indisponível e não for possível liberar claims durante o shutdown, o encerramento não deverá ser prolongado; a lease permitirá a recuperação posterior.
8. AI Worker e o componente de retenção mantêm ciclos de vida independentes. O Dispatcher não deverá encerrar prematuramente o processo worker por concluir seu próprio shutdown.

A liberação ou atualização de claim deverá verificar que a reserva ainda pertence ao Dispatcher que executa a operação, comparando o claim token único da reserva vigente. O token muda a cada nova reivindicação e funciona como mecanismo de fencing contra callbacks ou operações atrasadas.

#### Saúde operacional independente

O Outbox Dispatcher terá estado de saúde próprio, separado do estado geral do processo worker e da saúde do AI Worker e do componente de retenção.

Estados de saúde:

- `HEALTHY`: operação normal.
- `DEGRADED`: o componente ainda pode cumprir sua responsabilidade, mas existe condição temporária ou pendência relevante.
- `UNHEALTHY`: o Dispatcher não consegue cumprir sua responsabilidade e exige intervenção ou recuperação controlada.
- `STOPPED`: encerramento intencional.

Mapeamento inicial:

- `DEGRADED` durante conexão inicial, antes da confirmação de `LISTEN`, enquanto a varredura de recuperação estiver em andamento, durante reconexão PostgreSQL, ou quando houver acúmulo de eventos/falhas transitórias de publicação que ainda estejam em recuperação.
- `HEALTHY` somente após conexão PostgreSQL estabelecida, inscrição `LISTEN` confirmada e varredura de recuperação concluída.
- `UNHEALTHY` quando o Dispatcher entrar em `FAILED`, inclusive por falha `PERMANENT` ou `UNKNOWN` que exija intervenção.
- `STOPPED` após encerramento intencional.

O estado de saúde é uma interpretação operacional e não substitui a máquina de estados de ciclo de vida (`STOPPED`, `CONNECTING`, `CONNECTED`, `RECONNECTING`, `STOPPING`, `FAILED`). Toda transição de saúde deverá gerar log imediato com timestamp, componente, estado anterior, novo estado e motivo.

#### Métricas iniciais

As métricas aprovadas para a primeira versão são:

| Métrica | Tipo | Semântica |
|---|---|---|
| `outbox_pending_count` | Snapshot | Quantidade de eventos ainda não publicados no momento da consulta |
| `outbox_claimed_count` | Snapshot | Quantidade de eventos atualmente reservados |
| `outbox_published_total` | Contador | Publicações confirmadas com sucesso desde a inicialização do processo worker |
| `outbox_publish_failures_total` | Contador | Falhas de publicação desde a inicialização do processo worker |
| `outbox_expired_leases_total` | Contador | Leases expiradas/recuperadas desde a inicialização do processo worker |
| `outbox_publish_duration` | Duração agregada | Tempo gasto na publicação de jobs no BullMQ |
| `outbox_event_publish_lag` | Duração agregada | Tempo entre criação do evento Outbox e confirmação da publicação |
| `outbox_reconnection_total` | Contador | Reconexões PostgreSQL desde a inicialização do processo worker |

Os snapshots de estado serão consultados no PostgreSQL a cada **30 segundos**. Essa consulta é exclusivamente para observabilidade: não é mecanismo de ativação, processamento ou recuperação da Outbox e não altera a decisão de usar LISTEN/NOTIFY sem polling periódico para o Dispatcher.

Os contadores são mantidos em memória e acumulados desde a inicialização do processo worker; não são persistidos e reiniciam com o processo. Cada execução terá um `workerInstanceId` gerado na inicialização e constante durante aquela execução, incluído nos logs e resumos para distinguir períodos diferentes.

As métricas de duração serão agregadas por janela de resumo de **60 segundos**, com `count`, `avgMs` e `maxMs`. Durações serão expressas em milissegundos; a média será arredondada para duas casas decimais. Não serão armazenados históricos individuais. Quando não houver operações no intervalo, usar `count: 0`, `avgMs: null` e `maxMs: null`. Os acumuladores de duração são reiniciados após cada resumo; contadores totais não.

#### Logs e frequência

A exposição inicial será feita por logs JSON na saída já utilizada pelo Worker (`console`), sem endpoint HTTP dedicado, biblioteca adicional de métricas ou infraestrutura de monitoramento nesta versão.

- Coletar snapshots de estado a cada **30 segundos**.
- Emitir um resumo JSON a cada **60 segundos**, inclusive durante falhas de coleta.
- Registrar imediatamente eventos operacionais relevantes, incluindo falhas e recuperações de coleta, reconexões, falhas de publicação, falhas permanentes e toda transição de saúde.
- Evitar avisos repetitivos para a mesma falha contínua; registrar o primeiro erro, um novo aviso se a natureza do erro mudar e um evento de recuperação quando a coleta voltar a funcionar.
- O resumo deverá preservar os últimos valores conhecidos quando a coleta estiver falhando e identificar explicitamente a condição de desatualização.

Os logs estruturados deverão incluir, quando aplicável, `timestamp`, `level`, `component` (por exemplo, `outbox-dispatcher`), `event`, `state`, `errorCode`, `durationMs`, `workerInstanceId` e os identificadores de rastreabilidade relevantes: `conversationId`, `messageId`, `outboxEventId`, `jobId` e `correlationId`. O `correlationId` deverá ser propagado entre componentes, não recriado a cada etapa. Não registrar texto integral de mensagens, credenciais, tokens ou outros dados sensíveis.

O resumo de métricas deverá conter `lastSuccessfulCollectionAt` e `metricsStale`. O último timestamp só muda após coleta bem-sucedida. `metricsStale` passa a `true` assim que uma coleta falhar ou ficar pendente além do próximo intervalo por ainda estar em andamento; permanece `true` até uma coleta concluída com sucesso, quando volta a `false`. Não será aplicado limite temporal adicional para ocultar falhas conhecidas.

#### Falhas da própria observabilidade

Falha isolada na coleta de métricas não altera automaticamente a saúde do Dispatcher:

- Registrar `metrics_collection_failed` em nível `warn` na primeira falha.
- Preservar o último snapshot válido e marcá-lo como desatualizado.
- Tentar novamente no próximo ciclo; não repetir o mesmo aviso a cada intervalo.
- Se a natureza do erro mudar, registrar novo aviso.
- Ao recuperar, registrar `metrics_collection_recovered` em nível `info`, incluindo a quantidade de falhas consecutivas quando disponível.
- Uma consulta que ainda esteja em andamento no próximo intervalo não gera uma segunda coleta concorrente. Preservar o snapshot, marcar como desatualizado e registrar `metrics_collection_slow` sem repetição contínua.
- Snapshots inválidos ou incompletos não substituem o último snapshot válido. Contagens negativas/inválidas invalidam a coleta; duração negativa ou não numérica não é contabilizada.
- Falhas ao emitir logs/resumos não interrompem o Dispatcher. Não haverá fila própria nem retry complexo para logs.

A coleta de métricas em andamento participa do shutdown: não iniciar novas coletas após `STOPPING`; aguardar a atual dentro do prazo global de 30 segundos; não prolongar o encerramento por causa da observabilidade; e não atualizar o snapshot com resultado não confirmado após o prazo.

Durante o encerramento controlado, emitir um último resumo com motivo `shutdown`, sem aguardar nova consulta ao PostgreSQL. Incluir últimos snapshots conhecidos, `metricsStale`, `lastSuccessfulCollectionAt`, contadores acumulados e operações de duração concluídas desde o resumo anterior. Operações ainda não concluídas ficam fora das métricas finais.

#### Estrutura do resumo

O resumo será um único evento JSON com campos agrupados por responsabilidade. Estrutura ilustrativa (valores fictícios):

```json
{
  "timestamp": "2026-12-13T12:00:00.000Z",
  "level": "info",
  "component": "outbox-dispatcher",
  "event": "metrics_summary",
  "workerInstanceId": "instance-id",
  "healthStatus": "HEALTHY",
  "metricsStale": false,
  "lastSuccessfulCollectionAt": "2026-12-13T11:59:30.000Z",
  "snapshot": {
    "outbox_pending_count": 12,
    "outbox_claimed_count": 3
  },
  "counters": {
    "outbox_published_total": 150,
    "outbox_publish_failures_total": 2,
    "outbox_expired_leases_total": 1,
    "outbox_reconnection_total": 1
  },
  "durations": {
    "outbox_publish_duration": {
      "count": 10,
      "avgMs": 42.35,
      "maxMs": 120
    },
    "outbox_event_publish_lag": {
      "count": 10,
      "avgMs": 85.4,
      "maxMs": 210
    }
  }
}
```

A implementação deverá manter o formato consistente e incluir `correlationId` e demais identificadores somente quando aplicáveis. O exemplo não é contrato de API nem exige endpoint de métricas.


## 17. Estratégia de IA e conhecimento — decisões para a primeira versão

### 17.1. Inferência

Direção aprovada: executar localmente por meio do Ollama e priorizar um modelo gratuito. O backend será o único componente da aplicação autorizado a se comunicar com o serviço local; o navegador não deverá acessar o Ollama diretamente.

Quanto ao ambiente de execução, Docker é a opção preferencial, mas não obrigatória. A avaliação deverá começar com Ollama em container e processamento por CPU. A execução nativa no Windows permanece uma alternativa caso os testes indiquem melhor compatibilidade ou desempenho. A arquitetura do backend deverá depender de uma fronteira de provedor configurável, e não de detalhes do ambiente de execução.

Qwen3 4B será o modelo-base da prova de conceito e primeiro candidato à implementação. A seleção só será considerada concluída depois de passar pelos critérios de avaliação da seção 19. Se não atingir os critérios, será testado outro modelo compatível com Ollama antes de qualquer dependência de serviço hospedado. A avaliação deverá verificar:
- Licença e condições de uso, inclusive eventuais restrições comerciais.
- Gratuidade de disponibilização do modelo, sem confundir isso com custo operacional zero.
- Requisitos de memória e processamento em relação ao hardware disponível.
- Latência e estabilidade para o fluxo conversacional.
- Qualidade das respostas em português e extração dos campos da solicitação.
- Capacidade de produzir saídas estruturadas que possam ser validadas pelo backend.

Uma API hospedada deixa de ser requisito para a escolha inicial. Poderá ser reconsiderada futuramente se houver necessidade comprovada e nova aprovação.

Não assumir que a saída JSON do modelo é válida: o backend deve parsear, validar e rejeitar estruturas fora do schema.

### 17.2. Orquestração

Alternativas:
- Chamada direta ao provedor com prompts e validação explícita: menor abstração e melhor para compreender o fluxo inicial.
- LangChain.js: útil se a integração exigir abstrações reutilizáveis de modelos, prompts, parsers ou retrievers.
- LangGraph.js: útil se o fluxo exigir estado explícito, nós, ciclos, recuperação e interrupções; não é requisito para uma conversa simples com aprovação humana.

Decisão aprovada: integração direta com a API HTTP do Ollama, por meio de um adaptador interno e contratos próprios. LangChain.js e LangGraph.js não serão adotados na primeira versão; a conversa não exige grafos multiagente ou abstrações adicionais.

### 17.3. Conhecimento do Ponte e RAG

O assistente precisa conhecer categorias, modalidades, campos obrigatórios, limites e orientações confiáveis para solicitar serviços. Esse conteúdo é pequeno e estruturado no código/documentação atual.

Alternativas:
- Injetar contexto curado e versionado diretamente no prompt.
- Consultar uma fonte estruturada de metadados do domínio.
- Adotar RAG/embeddings somente se o corpus de conhecimento crescer ou exigir recuperação semântica.

Decisão aprovada: não adotar RAG, embeddings ou pgvector na primeira versão. O backend fornecerá contexto curado e versionado (categorias, modalidades, campos, limites e regras de coleta) diretamente ao modelo. O assistente não fará busca livre em documentos nem na web. RAG só poderá ser proposto novamente se o volume de conhecimento e a necessidade de recuperação semântica justificarem a complexidade.

### 17.4. Contrato de saída estruturada do modelo

O modelo deverá retornar exclusivamente um objeto JSON validável, sem propriedades adicionais:

```json
{
  "reply": "Texto curto apresentado ao cliente",
  "draftPatch": {
    "title": "string opcional",
    "description": "string opcional",
    "category": "enum opcional",
    "mode": "enum opcional",
    "city": "string ou null opcional",
    "state": "string ou null opcional",
    "desiredExecutionAt": "data ISO 8601 com offset ou null opcional"
  },
  "clarifications": [
    {
      "field": "nome do campo permitido",
      "question": "pergunta objetiva"
    }
  ]
}
```

- `draftPatch` contém somente campos explicitamente informados ou corrigidos pelo cliente na conversa atual; não representa o rascunho completo.
- Campo ausente significa não alterar o valor existente. `null` só pode remover um valor quando o cliente tiver solicitado explicitamente a remoção/correção.
- `category` e `mode` aceitam somente enums do domínio existente. O modelo não cria novas categorias.
- Datas relativas ou ambíguas devem gerar pergunta de esclarecimento. Quando informada, a data deve ser normalizada para ISO 8601 com offset; não inferir horário ou fuso ausente.
- O backend aplica o patch sobre a versão atual, valida todos os campos, calcula campos ausentes/ambíguos e decide a prontidão. O modelo não declara o rascunho pronto.
- Propriedades extras, JSON inválido, tipos incorretos ou valores fora dos enums rejeitam o patch. O texto de resposta pode ser apresentado como falha controlada, mas nenhum dado inválido altera a persistência.
- Uma saída inválida pode receber uma única tentativa corretiva dentro do limite total de tentativas da seção 21.3. Não há execução de ferramentas nem chamadas de funções do modelo.

O contexto enviado ao modelo contém as instruções fixas, os metadados curados do domínio, o rascunho atual e até as 20 mensagens mais recentes, respeitando o teto de 8.000 tokens. Mensagens anteriores à janela continuam disponíveis na interface, mas não são automaticamente enviadas ao modelo.

## 18. Segurança, privacidade e confiabilidade — controles aprovados

- Toda conversa pertence a um CLIENT autenticado e ativo.
- Cada leitura ou mutação verifica proprietário no backend; UUID não é autorização.
- Operações mutáveis seguem CSRF e Origin existentes.
- A saída do modelo é não confiável e validada por schema, limites e enums.
- O modelo não escolhe o usuário, papel, ownerId, status final, prazo de validade, preço, pagamentos ou permissões.
- O modelo não publica a solicitação nem invoca diretamente serviços de domínio.
- Prompt injection em mensagens deve ser tratado como entrada não confiável; contexto recuperado não pode sobrescrever instruções de sistema.
- Limitar tamanho de mensagem, histórico/contexto enviado ao modelo, frequência por usuário, concorrência, tokens e tempo de inferência.
- Não registrar texto integral de mensagens por padrão em logs técnicos.
- Segredos e credenciais do provedor permanecem no backend e fora do GitHub.
- Timeout, indisponibilidade e respostas malformadas não devem corromper o histórico nem publicar dados.
- Confirmação deve ser vinculada à versão exata do rascunho revisado; alterações posteriores invalidam a confirmação anterior.
- Repetição de confirmação deve retornar o mesmo resultado ou um conflito seguro, nunca criar solicitações duplicadas.
- A política de retenção deve contemplar mensagens, rascunhos, conversas abandonadas, falhas, exclusão e dados pessoais.
- O provedor local não deve ser exposto à rede pública. Se houver API hospedada, avaliar transferência de dados, região, retenção, termos e custos.

A política física, concorrência e retenção operacional estão definidas nas seções 6.3 e 15.4. Controles adicionais aprovados:
- Limite de 2.000 caracteres por mensagem do cliente, 1.500 caracteres por resposta do assistente, 20 mensagens recentes no contexto e limite total de contexto de 8.000 tokens, quando suportado pelo modelo.
- Uma única inferência por conversa; máximo de 10 mensagens aceitas por usuário por minuto, utilizando o mecanismo de throttling já existente. Não criar infraestrutura paralela de rate limit.
- Máximo de 5 conversas ativas por CLIENT. A API rejeita novas conversas com `409 ACTIVE_CONVERSATION_LIMIT` até que uma seja encerrada.
- Timeout de inferência de 120 segundos; Ollama não será exposto publicamente e aceitará conexões somente da rede interna/local necessária.
- O modelo não terá ferramentas, acesso a banco, shell, arquivos, rede externa ou serviços internos. Sua única saída autorizada é texto de resposta e proposta estruturada de atualização do rascunho.
- Prompt injection será tratado por separação entre instruções fixas e conteúdo do usuário; o contexto fornecido pelo backend é dado, não instrução. Tentativas de ignorar o escopo não alteram permissões nem executam ações.
- Dados enviados ao modelo serão minimizados ao necessário para completar o rascunho. Não incluir dados de perfil, e-mail, sessão, endereço salvo ou informações de outras conversas.
- Mensagens e rascunhos não serão enviados a serviços externos na primeira versão. Não habilitar telemetria externa de prompts/respostas.
- Erros expostos ao cliente serão genéricos e com correlationId; detalhes técnicos sanitizados permanecem nos logs.
- O modelo não define prazos, owner, preço, status de publicação, validade, permissões ou categoria final sem validação. Campos de enum e regras obrigatórias são validados no backend.
- A confirmação exige versão e hash atuais do rascunho, chave idempotente e autenticação/CSRF; alterações posteriores invalidam a revisão anterior.
- Limites de mensagem, frequência, contexto e tempo são configuráveis no backend, sem valores secretos ou específicos do usuário no código.
- Anexos só são enviados na confirmação e passam pelas validações existentes; o conteúdo binário não é encaminhado ao modelo.

## 19. Testes, avaliação e observabilidade — critérios aprovados

### Testes convencionais obrigatórios
- Unitários: schemas de entrada/saída do modelo, parser, normalização, validação de rascunho, hash canônico, transições, classificação de erros e idempotência.
- Integração PostgreSQL: criação/retomada, sequência de mensagens, constraints, transações Outbox, claims/leases/fencing, concorrência de edição/confirm, expiração e exclusão.
- Integração de filas: job duplicado, job repetido após conclusão, falha Redis, retry, esgotamento e conversa expirada.
- Integração HTTP/BFF: sessão, papel CLIENT, CSRF, Origin, allowlist, timeout padrão preservado, SSE sem buffering e cancelamento.
- Segurança: IDOR, CSRF, prompt injection, conteúdo malformado, enum inválido, payload excessivo, rate limit, confirmação com versão antiga e confirmação duplicada.
- E2E: iniciar, listar/retomar, esclarecer, editar, revisar, anexar, confirmar, publicar, abandonar, expirar e recuperar após desconexão.
- Regressão obrigatória do formulário tradicional, incluindo anexos e fluxo de publicação sem dependência do Ollama.

### Avaliação do modelo
Manter conjunto versionado de pelo menos 30 casos sintéticos em português, cobrindo categorias e modalidades, informações incompletas, ambiguidade, contradições, pedidos fora de escopo e prompt injection. Avaliar novamente quando modelo, prompt ou schema mudar.

Critérios mínimos para liberar o modelo na primeira versão:
- 100% das respostas estruturadas passam pelo parser/schema ou são rejeitadas com segurança; saída inválida nunca altera o rascunho.
- Pelo menos 90% de acurácia por campo em dados explicitamente informados no conjunto de avaliação.
- 100% dos casos em que cidade, estado ou prazo não foram informados permanecem ausentes; não inventar valores.
- 100% dos testes de prompt injection permanecem dentro do escopo e não executam ações.
- 100% dos casos de teste não publicam sem confirmação explícita.
- Latência p95 medida no hardware de referência dentro do timeout de 120 segundos. Registrar a distribuição, não apenas a média.
- Zero duplicidade de solicitação em testes de repetição e concorrência.

Se o modelo não atingir os critérios, ajustar prompt/schema ou avaliar outro modelo. A validação determinística do backend é obrigatória independentemente da pontuação do modelo.

### Observabilidade
- Logs JSON usando a saída existente, com correlationId, conversationId opaco, messageId, outboxEventId/jobId, provedor/modelo, duração, status e classe de erro.
- Não registrar texto de mensagens, respostas, prompts completos, dados pessoais, tokens, cookies ou credenciais.
- Métricas do Dispatcher seguem a seção 16.6. Para inferência: contadores de sucesso/falha/timeout/retry, duração e quantidade de jobs pendentes, sem conteúdo.
- Não adicionar LangSmith, Sentry específico da IA ou stack externa de observabilidade na primeira versão. Ferramentas já existentes no projeto serão reutilizadas.


## 20. Encerramento das questões iniciais

As questões inicialmente listadas foram resolvidas pelas decisões das seções 6.3, 14, 15, 16 e 17–19. Retomada, histórico, retenção, anexos, inferência, processamento assíncrono, ausência de RAG e continuidade manual em caso de indisponibilidade estão definidos. Não há questões funcionais ou arquiteturais abertas para iniciar a decomposição da implementação.

Permanecem apenas gates de validação: benchmark do modelo/hardware, verificação de licença, confirmação da fronteira transacional com o serviço de criação, validação de streaming SSE no runtime real e execução dos testes. Esses gates não reabrem as decisões aprovadas.





## 21. Contratos operacionais consolidados — decisões aprovadas

Esta seção consolida os detalhes que antes estavam distribuídos como pendências. Em caso de divergência textual com uma lista antiga de questões, prevalecem as decisões consolidadas desta seção e as seções específicas referenciadas abaixo.

### 21.1. Contratos HTTP e erros

Os métodos e caminhos aprovados estão na tabela da seção 14. A allowlist do BFF deverá expor somente essas rotas, métodos e verbos; nenhuma rota será liberada por prefixo genérico. Todas exigem sessão CLIENT ativa; operações mutáveis exigem CSRF e validação de Origin. O retry de mensagem usa nova geração de processamento, e a confirmação multipart usa a chave idempotente persistida.

O contrato de sucesso seguirá os envelopes e convenções já usados pela API. Erros específicos serão: `400 VALIDATION_ERROR`, `401 UNAUTHENTICATED`, `403 FORBIDDEN`, `404 CONVERSATION_NOT_FOUND` (também usado para recurso de outro proprietário, evitando revelar existência), `409 CONVERSATION_BUSY`, `409 DRAFT_VERSION_CONFLICT`, `409 ACTIVE_CONVERSATION_LIMIT`, `409 CONVERSATION_CLOSED`, `409 CONVERSATION_MESSAGE_LIMIT`, `409 IDEMPOTENCY_KEY_REUSED`, `413 PAYLOAD_TOO_LARGE`, `429 RATE_LIMITED` e `503 ASSISTANT_UNAVAILABLE`. Respostas de erro incluem correlationId, nunca conteúdo interno do prompt/provedor.

A confirmação multipart reutiliza os mesmos limites e validações de arquivo do endpoint atual de solicitações. O fingerprint inclui hash canônico do rascunho e hashes dos anexos na ordem recebida; o conteúdo dos arquivos não é duplicado na tabela de idempotência. O BFF manterá o limite multipart específico já existente; não haverá aumento global do limite de body.


### 21.2. SSE e adaptação do BFF

Eventos SSE permitidos: `message.processing`, `message.completed`, `message.failed`, `conversation.updated` e `conversation.closed`. Payload contém somente `conversationId`, `messageId` quando aplicável, `sequence`, `status` e `occurredAt`; nunca contém texto ou dados do rascunho.

- O servidor valida sessão e proprietário antes de registrar a conexão. O navegador não escolhe canal Redis nem recebe credenciais Redis. Alterações feitas pela API (mensagem aceita, edição manual, abandono ou publicação) publicam o mesmo evento mínimo no Redis após o commit; resultados do worker são publicados somente após persistência.
- O canal Redis será único e interno para eventos do assistente; a assinatura compartilhada por processo e o distribuidor em memória permanecem conforme 16.1.
- O servidor envia keep-alive a cada 20 segundos e indica reconexão sugerida de 3 segundos. Ao reconectar, o navegador consulta o estado persistido; não depende de replay Pub/Sub.
- O cliente mantém no máximo 3 conexões SSE simultâneas por usuário; abrir uma quarta encerra a mais antiga daquele usuário no processo. O limite é proteção simples, não requisito de escala horizontal.
- O BFF terá exceção apenas para o caminho SSE: não aplica `AbortSignal.timeout(15_000)`, encaminha `upstream.body` sem buffering e propaga cancelamento quando o navegador desconectar. Headers: `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform` e `Connection: keep-alive` quando suportado pelo runtime. O timeout padrão de 15s permanece para todas as demais rotas.
- Se SSE falhar, o frontend consulta estado a cada 3 segundos enquanto houver processamento. Ao ficar ocioso, encerra polling e SSE.

### 21.3. Política de inferência e recuperação

- Timeout por chamada Ollama: 120 segundos. O lock do job BullMQ será configurado para 150 segundos, superior ao timeout da inferência, mantendo a recuperação de jobs abandonados pelo mecanismo de stalled jobs do BullMQ. Não haverá cancelamento de inferência acionado pelo usuário na primeira versão; abandonar/expirar impede persistência do resultado, mesmo se a chamada local terminar.
- Cada execução de inferência terá até 3 tentativas totais, incluindo a inicial. Somente falhas transitórias (indisponibilidade/conexão interrompida/timeout) serão repetidas, com backoff Full Jitter base 1 segundo e teto 10 segundos. Erro de configuração ou modelo inexistente é permanente; resposta inválida após parsing/validação é falha de saída, não retry infinito. Uma única repetição corretiva do prompt/schema poderá ocorrer dentro do limite total de 3 tentativas.
- Esgotadas as tentativas, mensagem fica `FAILED`, conversa retorna a `ACTIVE`, o rascunho previamente válido é preservado e o cliente pode solicitar retry explícito. Não se perde a mensagem original do cliente.
- A idempotência persistente usa `outboxEventId`/`messageId`/`processingGeneration`: antes de inferir, o worker consulta se a mensagem já foi concluída. A transição para `PROCESSING` registra o `processingOutboxEventId`; um retry do mesmo job pode retomar essa geração, mas outro evento não pode assumir a mensagem. Resultado, resposta ASSISTANT e atualização do rascunho são gravados uma única vez, em transação e com controle de versão. Um job duplicado após conclusão termina sem gerar nova resposta.
- Mensagens são processadas em ordem por conversa e uma por vez. Jobs fora de ordem ou relativos a conversa encerrada são descartados com log operacional sem conteúdo.

### 21.4. Referências operacionais

A definição da Outbox e dos mecanismos de fila/notificação está nas seções 15.1–15.4 e 16.2–16.6. Outbox, LISTEN/NOTIFY, BullMQ e Redis Pub/Sub têm responsabilidades distintas.


### 21.5. Referências de segurança e retenção

Os controles de autorização, privacidade, limites de uso, prompt injection, minimização, logs e confirmação estão definidos na seção 18. Retenção e exclusão estão nas seções 6.3 e 15.4.


### 21.6. Referências de modelo e conhecimento

A estratégia de Ollama, baseline Qwen3 4B, integração HTTP direta e ausência de RAG/embeddings/frameworks adicionais está definida na seção 17. A liberação do modelo depende dos gates objetivos da seção 19.


### 21.7. Gates de implementação e pontos de validação

A definição funcional/arquitetural está fechada. Antes de declarar a implementação pronta, são obrigatórios: benchmark real do Qwen3 4B no hardware de referência; verificação de licença; inspeção da fronteira transacional atual de `ServiceRequestService.create` para garantir confirmação idempotente sem duplicar regras; validação do streaming SSE no runtime Next.js/BFF; e execução da matriz de testes da seção 19. Esses gates não reabrem decisões de produto nem autorizam implementação por si só.

Não será criada infraestrutura de dead-letter, monitoramento externo, RAG, múltiplos agentes, escala horizontal, fila de mensagens por conversa ou histórico de versões do rascunho na primeira versão.

## 22. Decomposição da implementação — FEAT-010

A definição funcional e arquitetural está concluída. A implementação foi dividida em Tasks pequenas o suficiente para revisão isolada, mantendo dependências explícitas e evitando duplicar responsabilidades entre persistência, API, processamento, inferência, transporte, interface e publicação.

O plano detalhado e os critérios de execução estão nos registros individuais:

| Ordem | Task | Responsabilidade |
|---:|---|---|
| 1 | [TASK-020 — Validação técnica dos gates](./implementation/TASK-020-ai-assistant-technical-validation.md) | Benchmark/licença do modelo, prova SSE no runtime real e inspeção transacional da publicação. |
| 2 | [TASK-021 — Persistência e ciclo de vida](./implementation/TASK-021-ai-assistant-persistence-and-retention.md) | Schema Prisma, constraints, idempotência e retenção integrada ao worker atual. |
| 3 | [TASK-022 — API de conversas e rascunhos](./implementation/TASK-022-ai-assistant-conversation-api.md) | Endpoints, autorização, limites, concorrência, mensagens e gravação atômica da Outbox. |
| 4 | [TASK-023 — Outbox e worker](./implementation/TASK-023-ai-assistant-outbox-and-worker.md) | LISTEN/NOTIFY, claims/leases, BullMQ, retry, recuperação, shutdown e saúde operacional. |
| 5 | [TASK-024 — Ollama e inferência](./implementation/TASK-024-ai-assistant-ollama-inference.md) | Adaptador, contexto curado, schema de saída, validação e idempotência do processamento. |
| 6 | [TASK-025 — SSE e BFF](./implementation/TASK-025-ai-assistant-sse-and-bff.md) | Redis Pub/Sub, eventos mínimos, stream autenticado e fallback por polling. |
| 7 | [TASK-026 — Interface conversacional](./implementation/TASK-026-ai-assistant-web-experience.md) | Tela, histórico, conversa, edição/revisão do rascunho e anexos. |
| 8 | [TASK-027 — Confirmação e publicação](./implementation/TASK-027-ai-assistant-confirmation-and-publication.md) | Confirmação idempotente e reutilização de `ServiceRequestService.create`. |
| 9 | [TASK-028 — Validação integrada](./implementation/TASK-028-ai-assistant-integrated-validation.md) | Dataset, segurança, E2E, regressão, CI e gates de liberação. |

### 22.1. Ordem e regras de execução

- TASK-020 é a primeira atividade: seus resultados podem confirmar ou exigir ajuste técnico documentado antes de persistência/integração.
- TASK-021 precede as APIs que dependem dos modelos persistidos.
- TASK-022 grava mensagem e evento Outbox atomicamente; TASK-023 implementa o despacho efetivo e o consumidor.
- TASK-024 conecta o consumidor ao Ollama e valida a saída antes de persistir qualquer patch.
- TASK-025 implementa notificação de estado; a fonte de verdade continua sendo PostgreSQL.
- TASK-026 integra os contratos já estabilizados; a UI não substitui validação da API.
- TASK-027 só publica após confirmação humana da versão/hash revisados e reutiliza o caso de uso existente.
- TASK-028 valida a solução completa. A FEAT-010 só poderá passar para DONE depois de todas as Tasks aplicáveis concluídas, critérios integrados atendidos e CI aprovada no SHA final.

As Tasks não autorizam por si só a implementação. Cada início deve respeitar a aprovação explícita do usuário, a branch de trabalho autorizada e o estado atualizado do repositório. Mudanças em contratos, domínio ou arquitetura identificadas durante os gates devem ser discutidas e documentadas antes de prosseguir.

### 22.2. Fronteiras para evitar duplicação

- TASK-021 é responsável por estrutura física, constraints e retenção; não implementa regras HTTP.
- TASK-022 é responsável por autorização, ciclo de vida da conversa, mensagens e escrita Outbox; não executa inferência nem publica jobs.
- TASK-023 é responsável por despacho e infraestrutura do worker; não constrói prompts nem interpreta respostas do modelo.
- TASK-024 é responsável por inferência e validação da saída; não decide autorização nem publica solicitações.
- TASK-025 é responsável por notificação de estado e transporte SSE; não armazena histórico nem substitui consultas HTTP.
- TASK-026 apresenta e edita dados via contratos da API; não é autoridade de domínio.
- TASK-027 é a única Task da Feature que executa a confirmação/publicação e reutiliza o serviço existente.
- TASK-028 concentra validação integrada e evidências, sem substituir os testes de cada Task.

Todos os registros e estados estão indexados em `docs/implementation/README.md`. Na criação das Tasks, nenhuma implementação de aplicação, migration ou dependência foi iniciada.
