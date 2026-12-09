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

Ainda precisam ser definidos antes da implementação:

- Se o histórico completo será persistido ou se parte do contexto poderá ser reconstruída a partir do rascunho.
- Prazo de retenção, expiração, exclusão e eventual anonimização das mensagens.
- Como retomar conversas interrompidas e impedir acesso cruzado entre usuários.
- Como tratar falhas, repetição de requisições e confirmação duplicada.
- Quais dados pessoais podem aparecer nas mensagens e quais medidas de minimização serão aplicadas.

Nenhuma política de retenção ou modelo físico está aprovado nesta versão.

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

## 8. Tecnologias e alternativas — não aprovadas

As tecnologias abaixo são candidatas para investigação, não decisões de implementação:

- Ollama e um modelo local para experimentação inicial.
- Qwen 3 4B como candidato de modelo de linguagem.
- LangChain.js para integração com modelos e ferramentas.
- LangGraph.js para orquestração de fluxos com estado e pontos de aprovação.
- Embeddings e RAG para consultar conhecimento confiável do Ponte, caso a análise demonstre necessidade.
- PostgreSQL com pgvector, caso busca semântica seja necessária e a extensão seja compatível com a infraestrutura atual.
- Zod ou mecanismo de validação já adotado no projeto para validar dados estruturados.
- LangSmith ou alternativa local para rastreamento e avaliação, após análise de privacidade.

A seleção deverá considerar compatibilidade com Node.js/NestJS, maturidade, manutenção, custo, execução local, desempenho no hardware disponível, segurança, privacidade e possibilidade de manter o domínio independente dessas bibliotecas.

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
