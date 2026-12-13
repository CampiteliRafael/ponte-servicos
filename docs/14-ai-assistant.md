# Assistente conversacional para criação de solicitações

> **Status:** proposta em análise — não autoriza implementação.  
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

## 6. Estado conversacional e persistência — em definição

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

### 6.3. Definições ainda pendentes

- Se o cliente poderá listar e retomar conversas ainda ativas.
- Como implementar a limpeza confiável no backend, incluindo concorrência entre expiração, envio de mensagem e confirmação de publicação.
- Como impedir acesso cruzado entre usuários.
- Como tratar falhas, repetição de requisições e confirmação duplicada.
- Quais dados pessoais podem aparecer nas mensagens e quais medidas de minimização serão aplicadas.
- Como tratar eventual obrigação legal ou operacional de retenção de metadados não conversacionais, sem preservar o conteúdo do chat.

Estão aprovados o prazo de 24 horas e a remoção dos dados conversacionais ao encerrar a conversa. O mecanismo técnico, o modelo físico e os limites de retenção de metadados ainda precisam ser definidos.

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

## 8. Direção aprovada e tecnologias candidatas

Foi aprovada a direção inicial de executar um modelo de linguagem localmente por meio do **Ollama**, priorizando um modelo gratuito e sem dependência inicial de uma API hospedada paga. Essa decisão define a modalidade de execução, mas não seleciona ainda um modelo específico nem autoriza instalação ou alteração de infraestrutura.

A preferência de ambiente aprovada é executar o Ollama em **container Docker** durante o desenvolvimento e a operação local do assistente. Essa preferência não é um requisito obrigatório: a execução nativa no Windows poderá ser considerada se medições demonstrarem vantagem relevante de compatibilidade, desempenho ou consumo de recursos. A decisão final deverá considerar resultados no hardware disponível e a facilidade de reproduzir e manter o ambiente.

A configuração inicial deverá considerar processamento por CPU. Não se deve presumir que a GPU AMD integrada estará disponível para aceleração dentro do Docker Desktop/WSL2; essa possibilidade deverá ser verificada separadamente, sem bloquear a avaliação inicial em CPU.

Permanecem candidatas para investigação, sem aprovação de adoção:

- Qwen 3 4B como um dos modelos locais a avaliar; sua licença e adequação ao uso pretendido precisam ser verificadas.
- LangChain.js para integração com modelos e ferramentas.
- LangGraph.js para orquestração de fluxos com estado e pontos de aprovação.
- Embeddings e RAG para consultar conhecimento confiável do Ponte, caso a análise demonstre necessidade.
- PostgreSQL com pgvector, caso busca semântica seja necessária e a extensão seja compatível com a infraestrutura atual.
- Zod ou mecanismo de validação já adotado no projeto para validar dados estruturados.
- LangSmith ou alternativa local para rastreamento e avaliação, após análise de privacidade.

A seleção do modelo deverá considerar licença e condições de uso, gratuidade, compatibilidade com Ollama, desempenho no hardware disponível, consumo de memória, latência, qualidade em português, capacidade de produzir saídas estruturadas e segurança. O custo operacional da máquina local também deverá ser considerado. A arquitetura deverá manter o domínio independente do modelo e do provedor.

Não instalar dependências, habilitar extensões, alterar imagens Docker ou modificar a infraestrutura antes da aprovação da definição técnica.

## 9. Etapas de definição

1. **Auditoria do fluxo atual:** confirmar controller, DTOs, service, persistência, validações, BFF/allowlist, autenticação e testes.
2. **Contrato funcional:** definir operações de conversa, mensagens, rascunho, revisão e confirmação.
3. **Modelo de persistência:** definir entidades, relações, índices, estados, retenção e migrações necessárias.
4. **Arquitetura de integração:** definir fronteiras entre Next.js, BFF, NestJS, orquestração, provedor e domínio.
5. **Avaliação de tecnologias:** comparar alternativas e justificar dependências.
6. **Segurança e qualidade:** definir ameaças, controles, cenários de teste e critérios de aceite.
7. **Documentação e aprovação:** atualizar arquitetura, API, dados, navegação e ADRs pertinentes. Apresentar a proposta consolidada para aprovação.
8. **Implementação:** somente após aprovação explícita da solução e do escopo.

## 10. Critérios para considerar a definição concluída

A fase de definição só estará pronta quando houver:

- Fluxo conversacional e limites de atuação descritos.
- Contratos de API e integração com o BFF definidos.
- Modelo de estado e persistência revisado, incluindo retenção.
- Reutilização do caso de uso atual de criação demonstrada no desenho.
- Estratégia de autorização, privacidade e proteção contra abuso definida.
- Alternativas tecnológicas comparadas e dependências justificadas.
- Estratégia de testes e critérios de aceite definidos.
- Documentação pertinente atualizada e decisões arquiteturais submetidas à aprovação.

**Este documento é uma proposta de trabalho.** Itens marcados como em definição ou tecnologias candidatas não devem ser tratados como decisões aprovadas nem como autorização para implementar.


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

## 12. Requisitos funcionais propostos

Os requisitos abaixo são propostas para discussão. Ainda não foram incorporados ao catálogo normativo de requisitos funcionais.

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

## 14. Contratos HTTP — proposta inicial

Os caminhos abaixo são candidatos para discussão e não representam endpoints existentes.

| Método | Caminho candidato | Finalidade | Acesso |
|---|---|---|---|
| POST | `/api/v1/assistant/conversations` | Criar conversa | CLIENT + sessão + CSRF |
| GET | `/api/v1/assistant/conversations` | Listar conversas do próprio CLIENT, se retomada for aprovada | CLIENT + sessão |
| GET | `/api/v1/assistant/conversations/:conversationId` | Consultar conversa, mensagens e estado do rascunho | Proprietário + sessão |
| POST | `/api/v1/assistant/conversations/:conversationId/messages` | Enviar mensagem e iniciar turno do assistente | Proprietário + sessão + CSRF |
| PATCH | `/api/v1/assistant/conversations/:conversationId/draft` | Corrigir campos estruturados manualmente | Proprietário + sessão + CSRF |
| POST | `/api/v1/assistant/conversations/:conversationId/confirm` | Confirmar versão do rascunho e publicar | Proprietário + sessão + CSRF |
| POST | `/api/v1/assistant/conversations/:conversationId/abandon` | Abandonar conversa | Proprietário + sessão + CSRF |

O contrato final deverá especificar DTOs, schemas, limites, respostas, códigos de erro, paginação se necessária, concorrência e idempotência. A listagem e a retomada de conversas dependem da decisão sobre persistência e experiência de continuidade.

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

O processamento assíncrono não elimina erros da API nem falhas do provedor. Ele separa a aceitação da mensagem da conclusão da inferência. Ainda será necessário tratar falha ao persistir/agendar, indisponibilidade do Ollama, timeout do worker, resposta inválida, política de retry da inferência, falha definitiva, cancelamento, concorrência e idempotência. A política de retry de publicação do Outbox no BullMQ está definida na seção 16.3 e não substitui a política própria de retry da inferência. Uma falha de inferência não poderá perder a mensagem do cliente nem publicar uma solicitação.

O BFF mantém seu timeout padrão de 15 segundos; não há motivo, nesta direção, para ampliá-lo globalmente. A adoção de BullMQ deverá respeitar o ADR-0009 e a arquitetura atual: embora Redis/BullMQ já existam, a fila atual não deve ser reutilizada automaticamente. Isolamento, concorrência, política de retry, limites e operação do processamento de IA precisam ser avaliados.

Permanecem pendentes:
- Contrato HTTP para envio da mensagem e retorno de estado/identificador.
- **Server-Sent Events (SSE) é a direção preferencial aprovada para notificar a interface** sobre mudanças de estado do processamento assíncrono. O cliente continuará enviando mensagens por requisições HTTP convencionais; o canal SSE será usado no sentido servidor → navegador para informar eventos como processamento concluído ou falha.
- O SSE não será usado inicialmente para transmitir tokens da inferência. A interface receberá eventos de estado e buscará/atualizará os dados persistidos da conversa conforme o contrato definido.
- O polling permanece como alternativa de fallback caso a conexão SSE não possa ser estabelecida ou seja interrompida.
- A implementação exige uma rota SSE autenticada e limitada ao proprietário da conversa, além de reconexão, encerramento de conexão, identificação/ordenação de eventos e recuperação após recarregar a página.
- **Limitação identificada no BFF atual:** apps/web/src/lib/api-proxy.ts aplica AbortSignal.timeout(15_000) a todas as chamadas upstream. Uma conexão SSE de longa duração seria encerrada por esse timeout. Será necessário desenhar uma exceção específica e segura para a rota SSE, sem ampliar o timeout global, além de verificar propagação de cancelamento/desconexão e encaminhamento de headers/event stream.
- O BFF atualmente encaminha upstream.body em uma nova Response, mas não possui tratamento explícito de SSE. A compatibilidade real de streaming, buffering e encerramento deverá ser validada antes da implementação.
- O worker deverá persistir o estado/resultado antes de emitir a notificação. O mecanismo de comunicação entre worker e conexão SSE (por exemplo, consulta controlada ao estado persistido ou mecanismo de publicação) permanece pendente; não presumir que BullMQ, por si só, fornece o canal de eventos adequado.
- Polling, reconexão e recuperação deverão garantir que a interface não dependa de um evento transitório como única fonte de verdade: PostgreSQL continuará sendo a fonte de verdade do estado.

- Estados e transições de mensagem/conversa, incluindo falha recuperável e definitiva.
- Política de retry/backoff e falha definitiva da inferência no AI Worker; a política de publicação do Outbox Dispatcher é definida na seção 16.3.
- Comportamento quando o cliente envia outra mensagem enquanto uma inferência anterior está em andamento.
- Cancelamento, desconexão e recuperação após recarregar a página.
- Estratégia de isolamento e capacidade da fila/worker, considerando que o Ollama executará localmente no hardware disponível.

Streaming de tokens deixa de ser a estratégia inicial de transporte da inferência. Poderá ser reavaliado posteriormente como melhoria de experiência, sem alterar a decisão de manter o processamento desacoplado da requisição original.

## 15. Modelo de dados — proposta conceitual

Os nomes são conceituais e não representam models Prisma aprovados.

### AssistantConversation

Representa uma sessão de preparação de solicitação.

- Identificador UUID.
- Proprietário ligado a `User`.
- Estado da conversa.
- Referência à versão atual do rascunho.
- Instantes de criação, atualização e última atividade.
- Expiração/encerramento conforme política de retenção.
- Referência opcional à solicitação criada após publicação.

### AssistantMessage

Representa uma mensagem da conversa.

- Identificador UUID.
- Referência à conversa.
- Sequência monotônica por conversa.
- Papel controlado pelo backend: USER ou ASSISTANT; mensagens SYSTEM/TOOL não devem ser expostas como mensagens normais ao usuário.
- Conteúdo textual.
- Estado de processamento, quando inferência assíncrona for adotada.
- Metadados técnicos mínimos, como provedor/modelo e duração, sem guardar segredos.
- Instante de criação e conclusão.

### ServiceRequestDraft

Representa a preparação estruturada, separada da solicitação publicada.

- Identificador UUID e referência à conversa.
- Versão incremental.
- Campos de negócio compatíveis com `CreateServiceRequestInput`.
- Estado próprio do rascunho.
- Lista de campos ausentes/ambíguos calculada pelo backend.
- Hash da versão apresentada para confirmação.
- Instantes de criação e atualização.

A proposta favorece separar mensagens e rascunho para que o estado de negócio não dependa da releitura de todo o histórico. Ainda será necessário decidir se cada versão do rascunho será preservada ou somente a versão atual.

### Relações e integridade propostas

- USER 1:N AssistantConversation.
- AssistantConversation 1:N AssistantMessage.
- AssistantConversation 1:N ServiceRequestDraft (se versões forem persistidas) ou 1:1 (se somente a versão atual for mantida).
- AssistantConversation 0:1 ServiceRequest após publicação.
- Todas as consultas e mutações devem filtrar pelo proprietário no backend.
- Exclusão de usuário/conversa deve respeitar a política de retenção e integridade definida; não adotar cascade sem avaliar auditoria e dados vinculados.

### Estados candidatos

Conversa: `ACTIVE`, `PROCESSING`, `READY_FOR_REVIEW`, `PUBLISHED`, `ABANDONED`, `EXPIRED`, `FAILED`.

Rascunho: `INCOMPLETE`, `READY_FOR_REVIEW`, `CONFIRMED`, `PUBLISHED`, `DISCARDED`.

Mensagem, caso haja processamento assíncrono: `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED`.

Esses estados são candidatos. A modelagem final deve evitar estados redundantes ou combinações impossíveis. A transição para PUBLISHED deverá ser atômica com a criação da solicitação ou recuperável por mecanismo idempotente.

## 16. Arquitetura de aplicação — proposta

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

Esta decisão não define ainda o contrato final dos eventos, o nome/canal, a estrutura interna do distribuidor, a política de reconexão, nem o tratamento de falhas e duplicidades. Também não autoriza ampliar o timeout global de 15 segundos do BFF. A adaptação específica do BFF para SSE e os mecanismos de cancelamento/desconexão permanecem pendentes de detalhamento.

## 16.2. Transactional Outbox e topologia do processamento — direção aprovada

Foi aprovada a adoção do padrão **Transactional Outbox** para tornar durável a intenção de processar uma mensagem. A gravação da mensagem do cliente e do evento correspondente no Outbox deverá ocorrer na mesma transação PostgreSQL. Assim, não haverá uma janela em que a mensagem esteja persistida sem que exista também um registro durável indicando que seu processamento precisa ser agendado.

O Outbox será a fonte durável da intenção de despacho; o BullMQ continuará sendo o mecanismo de entrega e execução assíncrona. O fluxo conceitual aprovado é:

1. A API valida a identidade, autorização e conteúdo da mensagem.
2. Na mesma transação PostgreSQL, persiste a mensagem e um evento Outbox que referencia os identificadores necessários para localizar a mensagem/conversa. O evento não deverá duplicar o texto integral da mensagem sem necessidade.
3. Um componente **Outbox Dispatcher** lê eventos pendentes e os publica na fila BullMQ apropriada.
4. Após confirmar a aceitação do job pelo BullMQ, o despachante registra o evento como publicado no Outbox.
5. Um componente **AI Worker** consome o job, recupera os dados persistidos e executa a inferência pelo adaptador do Ollama.
6. O AI Worker persiste a resposta e o estado atualizado no PostgreSQL; somente depois publica a notificação Redis Pub/Sub para o servidor SSE.

**Topologia de execução aprovada — B1:** o Outbox Dispatcher e o AI Worker serão componentes logicamente independentes executados dentro do processo worker separado da API que já existe em `apps/api/src/worker/main.ts`. O worker atual continuará responsável pelas tarefas de retenção e ciclo de vida. A decisão aproveita o serviço `worker` já existente no Docker Compose e evita introduzir um terceiro processo operacional nesta etapa.

Compartilhar o processo não significa compartilhar responsabilidades ou necessariamente a mesma fila. Cada componente deverá manter seu próprio ciclo de inicialização, tratamento de falhas e encerramento, e a fila de IA deverá ser isolada da fila atual de retenção. A definição de nomes, contratos e configuração das filas permanece parte do detalhamento técnico.

O Outbox reduz a janela de inconsistência entre persistência e agendamento, mas **não oferece entrega exactly-once**. Se o BullMQ aceitar um job e o processo cair antes de marcar o evento como publicado, o mesmo evento poderá ser despachado novamente. O desenho deverá, portanto, usar identidade estável do evento/job e idempotência no processamento, evitando respostas duplicadas ou atualizações incorretas do rascunho.

Permanecem pendentes de definição:
- Modelo físico do Outbox, tipos de evento, payload mínimo, índices, constraints e política de limpeza.
- Estados finais e transições permitidas, incluindo os metadados físicos do claim e da lease.
- Tamanho dos lotes e detalhes de serialização das varreduras, mantendo o coalescing já aprovado.
- Limite global de ciclos de retry, dead-letter e recuperação/reprocessamento após indisponibilidade prolongada do Redis/BullMQ.
- Detalhes físicos da idempotência no AI Worker, incluindo chave única, aquisição concorrente do processamento e persistência transacional do resultado.
- Ordenação de mensagens por conversa e comportamento quando uma conversa expirar ou for encerrada antes da execução.
- Política de retry da inferência no AI Worker, distinta do retry de publicação do Outbox Dispatcher.
- Limites de concorrência, configuração da fila isolada de IA e integração operacional dos componentes.

A seleção/reserva com `SKIP LOCKED`, claim token e lease; retry de publicação; identidade estável do job; e direção de idempotência estão definidos na seção 16.3. O encerramento gracioso e a observabilidade do Dispatcher estão definidos na seção 16.6.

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
2. Na mesma transação curta, atualizar os eventos selecionados para um estado de reserva, conceitualmente `PROCESSING`, e registrar os metadados necessários à reserva.
3. Confirmar a transação antes de realizar a chamada de rede ao BullMQ. O bloqueio de linha é temporário e termina com a transação; a atualização de estado mantém a reserva registrada depois do commit.
4. Publicar os jobs no BullMQ fora da transação PostgreSQL.
5. Após a confirmação de aceitação pelo BullMQ, registrar o despacho como publicado, desde que a reserva ainda pertença ao Dispatcher que está concluindo a operação.

Os mecanismos têm funções diferentes e complementares: `SKIP LOCKED` coordena a seleção concorrente; o claim persistente registra a reserva após o fim da transação; a lease permite identificar e recuperar reservas abandonadas. O bloqueio transacional, isoladamente, não reserva o evento depois do commit.

**Recuperação por lease — direção aprovada:** a reserva deverá ter prazo de validade para que eventos não permaneçam indefinidamente em processamento caso o processo Dispatcher seja interrompido. Após a expiração, um novo ciclo poderá recuperar o evento e realizar uma nova reserva, observando os controles de concorrência e idempotência. Duração, renovação, critérios de recuperação e limites de tentativas ainda não foram definidos.

**Lease e proteção contra reservas antigas — decisões aprovadas:** cada reserva terá uma lease inicial de **60 segundos**, renovada a cada **30 segundos** enquanto a publicação no BullMQ continuar em andamento. Cada nova reserva receberá um **claim token único**. Toda atualização que conclua, altere ou libere uma reserva deverá verificar o token vigente; uma operação antiga cujo token já não corresponda não poderá modificar o evento. Se a publicação ficar com resultado incerto, o evento não será marcado como publicado nem terá sua reserva liberada enquanto a operação puder continuar; a lease permitirá recuperação posterior, conforme o shutdown definido na seção 16.6.

A duração e a renovação da lease são parâmetros iniciais aprovados para a primeira versão. A implementação deverá garantir que a renovação não prolongue indefinidamente uma publicação travada e que a perda da propriedade do claim impeça atualizações tardias.

A publicação no BullMQ continuará sujeita à possibilidade de repetição: o Redis pode aceitar um job e o processo falhar antes de registrar `PUBLISHED` no PostgreSQL. Portanto, a identidade estável do job e a idempotência do AI Worker permanecem necessárias; claim/lease não fornecem entrega exactly-once.

**Fronteira de autenticação:** a API HTTP valida a sessão stateful, a autorização e a propriedade da conversa antes de persistir a mensagem e o evento Outbox. O Dispatcher e o AI Worker atuam sobre identificadores internos e dados persistidos; não devem transportar cookies, identificadores de sessão ou tokens CSRF do cliente nos jobs, nem reautenticar o usuário como se fossem requisições HTTP. A autorização de acesso do cliente continua sendo aplicada nas operações HTTP e SSE, enquanto os componentes assíncronos devem respeitar os vínculos de propriedade já persistidos e os limites do caso de uso.

**Retry de publicação no BullMQ — decisão aprovada:** cada ciclo de publicação terá até **5 tentativas no total, incluindo a tentativa inicial**. Falhas classificadas como transitórias serão repetidas com backoff exponencial e Full Jitter, usando base de **1 segundo** e teto de **30 segundos** (`random(0, min(30s, 1s × 2^n))`). Falhas `PERMANENT` ou `UNKNOWN` não serão repetidas automaticamente: o evento irá para estado `FAILED`, com registro suficiente para investigação. Se as cinco tentativas transitórias do ciclo forem esgotadas, o evento voltará a `PENDING` e uma nova varredura de recuperação será agendada para **30 segundos depois**. Esse agendamento é uma recuperação pontual de eventos adiados, não polling periódico do Dispatcher; o LISTEN/NOTIFY continua sendo o mecanismo normal de ativação. O limite global de ciclos/tentativas e eventual dead-letter/reprocessamento manual ainda precisam ser definidos, portanto não se deve interpretar cinco tentativas como limite total de vida do evento.

**Identidade e idempotência do job — decisão aprovada:** o `jobId` BullMQ deverá ser estável e derivado do identificador do evento Outbox (`outboxEventId`). A identidade estável reduz jobs duplicados na fila, mas não é garantia suficiente de processamento exactly-once. Antes de iniciar inferência, o AI Worker deverá consultar o estado persistido associado ao evento/mensagem e não repetir uma inferência já concluída. A aquisição do direito de processar e a persistência da resposta/estado concluído deverão ser protegidas contra concorrência e duplicidade; resultado e conclusão deverão ser gravados de forma transacional ou por mecanismo persistente equivalente, com chave idempotente única. Um job repetido após conclusão deverá terminar sem produzir nova resposta nem atualizar novamente o rascunho.

Permanecem pendentes:
- Modelo físico do Outbox, payload, índices, estados e política de limpeza.
- Tamanho do lote e detalhes de serialização/coalescing para evitar varreduras concorrentes.
- Matriz de classificação dos erros de publicação BullMQ (`TRANSIENT`, `PERMANENT`, `UNKNOWN`) por código e contexto operacional.
- Limite global de ciclos de retry, dead-letter e procedimento de reprocessamento após falha definitiva.
- Política de retry específica da inferência no AI Worker, distinta do retry de publicação.
- Ordenação de mensagens por conversa e comportamento quando uma conversa expirar/for encerrada antes da execução.
- Detalhes físicos da chave idempotente, aquisição concorrente do processamento e constraints/transações correspondentes.
- Recuperação quando Redis/BullMQ estiver indisponível por período prolongado.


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

Registrar o `LISTEN` antes da varredura de recuperação evita uma janela de corrida: eventos anteriores à inscrição serão encontrados pela consulta; eventos confirmados depois da inscrição poderão também gerar notificações. Um mesmo evento poderá ser encontrado pela varredura e por uma notificação próxima no tempo, portanto os mecanismos de claim, lease e idempotência definidos na seção 16.3 continuam obrigatórios.

A conexão dedicada deverá ter tratamento explícito de erro, encerramento e reconexão, com espera progressiva e limite para evitar tentativas agressivas. O backoff/jitter, a classificação de falhas, o coalescing, o shutdown e a observabilidade estão definidos nas seções 16.5 e 16.6. Permanecem pendentes a matriz completa de erros do listener e os detalhes físicos de descarte da conexão anterior.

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

Permanecem pendentes a matriz completa de códigos e condições por fase (`connect`, `LISTEN/query`, eventos `error` e `end`), critérios para outros erros ambíguos e a política física de descarte/encerramento da conexão anterior. O retry de publicação BullMQ é independente e está definido na seção 16.3; shutdown e observabilidade estão definidos na seção 16.6.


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


## 17. Estratégia de IA e conhecimento — alternativas

### 17.1. Inferência

Direção aprovada: executar localmente por meio do Ollama e priorizar um modelo gratuito. O backend será o único componente da aplicação autorizado a se comunicar com o serviço local; o navegador não deverá acessar o Ollama diretamente.

Quanto ao ambiente de execução, Docker é a opção preferencial, mas não obrigatória. A avaliação deverá começar com Ollama em container e processamento por CPU. A execução nativa no Windows permanece uma alternativa caso os testes indiquem melhor compatibilidade ou desempenho. A arquitetura do backend deverá depender de uma fronteira de provedor configurável, e não de detalhes do ambiente de execução.

O modelo específico ainda não foi escolhido. Qwen 3 4B permanece como candidato, não como decisão. A avaliação deverá comparar modelos locais compatíveis com Ollama e verificar:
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

A recomendação inicial é provar o fluxo com integração direta e contratos próprios. Adotar LangChain/LangGraph somente quando um problema concreto justificar a abstração.

### 17.3. Conhecimento do Ponte e RAG

O assistente precisa conhecer categorias, modalidades, campos obrigatórios, limites e orientações confiáveis para solicitar serviços. Esse conteúdo é pequeno e estruturado no código/documentação atual.

Alternativas:
- Injetar contexto curado e versionado diretamente no prompt.
- Consultar uma fonte estruturada de metadados do domínio.
- Adotar RAG/embeddings somente se o corpus de conhecimento crescer ou exigir recuperação semântica.

Não há justificativa confirmada para introduzir pgvector ou uma pipeline de embeddings nesta primeira etapa. RAG não deve ser adotado apenas para demonstrar tecnologia.

## 18. Segurança, privacidade e confiabilidade — controles a especificar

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

A política funcional de retenção foi aprovada: mensagens, rascunhos e dados exclusivos da conversa existem somente enquanto ela estiver ativa e são removidos ao abandono, à expiração após 24 horas sem interação do cliente ou após a publicação concluída. A solicitação publicada permanece no domínio de solicitações. O mecanismo físico de exclusão, concorrência com operações em andamento e eventual retenção de metadados não conversacionais continuam pendentes, conforme a seção 6.

## 19. Testes, avaliação e observabilidade — plano proposto

### Testes convencionais

- Unitários: parser/schema da saída, validação de rascunho, campos ausentes, transições e política de confirmação.
- Integração PostgreSQL: criação/recuperação de conversas, ordenação de mensagens, versões do rascunho, constraints, transações, expiração e isolamento por proprietário.
- Integração HTTP: sessão, CSRF, Origin, BFF allowlist, códigos HTTP, limites e erros do provedor.
- Contrato do provedor: timeout, indisponibilidade, resposta inválida, JSON incompleto e cancelamento.
- E2E: iniciar conversa, esclarecer informações, editar rascunho, revisar, confirmar e encontrar a solicitação criada.
- Segurança: IDOR entre usuários, prompt injection, conteúdo malicioso, tentativa de forçar publicação, dados extras, enums inválidos e confirmação duplicada.
- Regressão: formulário tradicional continua publicando pelo fluxo atual sem depender do assistente.

### Avaliação de qualidade da IA

Manter conjunto versionado de casos sintéticos em português cobrindo diferentes categorias, modalidades, descrições incompletas, ambiguidade, informações conflitantes, tentativas de manipulação e pedidos fora de escopo.

Métricas candidatas:
- Precisão dos campos extraídos.
- Taxa de campos obrigatórios corretamente identificados como ausentes.
- Taxa de dados inventados.
- Taxa de respostas estruturadas válidas.
- Taxa de conclusão sem intervenção desnecessária.
- Latência p50/p95 e taxa de timeout.
- Consumo de tokens/custo quando aplicável.
- Taxa de publicação duplicada (meta zero).

A avaliação deverá separar qualidade do modelo de validação determinística do backend. Nenhuma métrica isolada substitui revisão humana.

### Observabilidade

Registrar metadados operacionais mínimos: identificador de correlação, conversa (identificador opaco), provedor/modelo, duração, contagem de tokens quando disponível, status, timeout e classe de erro. Evitar conteúdo integral de mensagens e dados pessoais em logs.

LangSmith é uma alternativa candidata, não aprovada. Antes de adotá-lo, avaliar envio de prompts/respostas a terceiros, retenção, mascaramento e opção de execução local.

## 20. Questões que precisam de decisão antes da especificação final

1. **Retomada:** o cliente poderá listar e retomar conversas anteriores ou cada acesso iniciará uma nova conversa?
2. **Histórico:** mensagens completas serão persistidas ou será mantido apenas contexto resumido e rascunho estruturado?
3. **Retenção:** qual prazo para conversas abandonadas, mensagens e rascunhos? A solicitação publicada deve permanecer no domínio de negócio e não ser apagada junto com o histórico do assistente.
4. **Anexos — decisão funcional aprovada:** os arquivos não serão enviados durante a conversa; o cliente poderá adicioná-los ou removê-los na etapa de revisão, antes da confirmação da publicação. O fluxo deverá reutilizar o mecanismo multipart e as validações existentes.
5. **Inferência — direção aprovada:** utilizar Ollama localmente e priorizar um modelo gratuito. A escolha do modelo específico permanece pendente e deverá ser baseada em licença, compatibilidade, hardware, latência e qualidade em português.
6. **Processamento:** síncrono, streaming ou assíncrono? A decisão depende da medição de latência e do timeout atual de 15 segundos do BFF.
7. **RAG:** o conteúdo inicial será pequeno o suficiente para contexto curado, deixando embeddings/pgvector para uma necessidade comprovada?
8. **Falha do provedor:** o cliente poderá continuar editando o rascunho manualmente e publicar pelo mesmo fluxo mesmo quando o modelo estiver indisponível?

As respostas devem ser registradas como decisões aprovadas somente após discussão explícita.

## 21. Documentos que deverão ser atualizados ao concluir a definição

| Documento | Alteração prevista |
|---|---|
| `docs/02-functional-requirements.md` | Requisitos funcionais AI-RF, atores, regras e limites do assistente |
| `docs/04-architecture.md` | Fronteiras, fluxo de inferência, integração com domínio e worker se aprovado |
| `docs/06-api-guidelines.md` | Contratos finais de conversa, mensagem, rascunho e confirmação, identificados como planejados até implementação |
| `docs/07-data-model.md` | Entidades, relações, índices, constraints, estados e retenção |
| `docs/08-testing-and-ci.md` | Matriz de cenários convencionais, segurança e avaliação da IA |
| `docs/09-environment-and-operations.md` | Configuração local do provedor, segredos, execução e troubleshooting |
| `docs/10-security.md` | Ameaças, dados enviados ao modelo, prompt injection, limites e logs |
| `docs/12-screen-map-and-navigation.md` | Rota, perfil CLIENT, estados e navegação |
| `docs/adr/README.md` | Índice de ADRs propostas/aceitas, quando houver decisão arquitetural |
| `docs/implementation/README.md` | Registro da Feature e Tasks |
| `README.md` | Referência à documentação do assistente, quando a especificação estiver consolidada |

As ADRs só serão criadas para decisões arquiteturais relevantes após comparação de alternativas e aprovação. A documentação técnica poderá conter propostas sem transformá-las em decisões Accepted.

## 22. Critério de conclusão da fase de definição

A fase de definição será considerada concluída quando:

- O escopo funcional e os requisitos estiverem revisados e vinculados às regras atuais.
- As questões abertas da seção 20 estiverem respondidas ou explicitamente adiadas com impacto conhecido.
- Os contratos HTTP estiverem especificados com schemas, respostas, erros, autorização e idempotência.
- O modelo de persistência e a política de retenção estiverem definidos.
- A estratégia de inferência e o tratamento de latência estiverem escolhidos com evidência ou critérios de validação.
- A necessidade de RAG, filas, streaming e bibliotecas estiver justificada.
- A integração com `ServiceRequestService.create` estiver descrita sem duplicar regras.
- A estratégia de segurança, testes, avaliação e observabilidade estiver documentada.
- Todos os documentos pertinentes estiverem atualizados e coerentes entre si.
- As decisões relevantes estiverem registradas em ADRs com estado correto.
- O responsável pelo projeto tiver revisado e aprovado explicitamente a especificação.

Até esse ponto, todo o conteúdo permanece proposta de desenho. Nenhuma dependência, migration, infraestrutura ou código de aplicação está autorizado por este documento.
