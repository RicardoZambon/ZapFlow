# ZapFlow MVP — Especificação do Produto

## 1. Objetivo

O ZapFlow MVP deve provar que uma empresa consegue usar o próprio conhecimento para automatizar parte do atendimento pelo WhatsApp, coletar informações estruturadas e realizar handoff seguro para uma pessoa.

O MVP será construído sobre uma fundação multi-tenant, mas terá escopo funcional estreito. O objetivo não é entregar uma plataforma de automação completa; é validar o caminho integral com um tenant piloto real.

## 2. Hipóteses

1. Empresas fornecem documentos ou páginas suficientes para automatizar parte das perguntas recorrentes.
2. Respostas fundamentadas reduzem trabalho repetitivo sem aumentar risco operacional de forma inaceitável.
3. Fluxos determinísticos e handoff complementam a IA em situações que exigem coleta ou intervenção humana.
4. Um painel simples é suficiente para acompanhar conversas e oportunidades na fase piloto.
5. O tenant percebe valor capaz de justificar implantação e mensalidade.

## 3. Critério principal de sucesso

Um tenant piloto deve utilizar o ZapFlow em atendimento real pelo WhatsApp e produzir evidência de pelo menos um dos resultados abaixo:

- redução do tempo gasto em perguntas repetidas;
- aumento da velocidade da primeira resposta;
- geração consistente de solicitações ou leads organizados;
- redução de conversas abandonadas por demora;
- disposição explícita de continuar pagando pelo serviço.

## 4. Escopo

### Incluído

- Administração interna de tenants e planos.
- Usuários, memberships, papéis e permissões.
- Integração com um número do WhatsApp por tenant piloto.
- Recebimento e envio de mensagens de texto.
- Contatos, conversas e histórico de mensagens.
- Base de conhecimento isolada por tenant.
- Upload de `PDF`, `DOCX`, `TXT` e `CSV`.
- Indexação de uma URL e reprocessamento sob demanda.
- Extração, fragmentação, embeddings e recuperação semântica.
- Respostas fundamentadas por conhecimento do tenant.
- Um fluxo determinístico configurado pela equipe ZapFlow.
- Uma integração externa controlada para o piloto.
- Handoff para atendimento humano.
- Painel de conversas, leads e operação básica.
- Limites de plano configurados internamente.
- Medição de consumo.
- Auditoria, logs, métricas e tratamento básico de falhas.

### Excluído

- Aplicativo mobile.
- Canais além do WhatsApp.
- Cadastro arbitrário de APIs pelo tenant.
- Catálogo público de conectores.
- Sincronização automática com Drive, OneDrive, Notion ou similares.
- Construtor visual completo de fluxos.
- CRM completo.
- Campanhas e disparos em massa.
- Pagamento pelo cliente final.
- Cobrança recorrente do tenant.
- Upgrade ou downgrade de plano pelo cliente.
- Fine-tuning de modelos.
- Aprendizado automático sem revisão humana.
- Relatórios avançados.
- SLA empresarial.

## 5. Atores e permissões

### Administrador ZapFlow

- Criar e suspender tenants.
- Associar plano e limites.
- Conectar e diagnosticar o canal do WhatsApp.
- Consultar consumo, filas, webhooks e falhas.
- Reprocessar operações autorizadas.
- Acessar dados de tenant somente por fluxo administrativo auditado.

### Administrador do tenant

- Editar dados da empresa.
- Gerenciar usuários e memberships.
- Gerenciar fontes de conhecimento.
- Consultar estado de ingestão.
- Consultar conversas, mensagens e leads.
- Assumir ou atribuir handoffs.

### Atendente

- Consultar conversas autorizadas.
- Assumir e responder atendimentos.
- Atualizar status de leads.
- Encerrar e reabrir conversas.
- Não gerenciar plano, tenant ou credenciais.

### Cliente final

- Enviar e receber mensagens pelo WhatsApp.
- Solicitar atendimento humano.
- Fornecer informações para um fluxo.

## 6. Requisitos funcionais

### RF-01 — Tenants

O sistema deve permitir que um administrador ZapFlow crie, ative, suspenda e consulte tenants. Cada tenant deve possuir identificador, nome, slug, timezone, status, plano e configurações operacionais.

### RF-02 — Usuários e memberships

O sistema deve manter usuários globais e memberships por tenant. Um usuário pode participar de mais de um tenant com papéis diferentes.

### RF-03 — Autenticação e autorização

O painel deve utilizar autenticação própria baseada em ASP.NET Core Identity. A sessão do navegador deve permanecer em cookie `HttpOnly`, `Secure` e `SameSite`, sem tokens persistidos em `localStorage`. Permissões devem ser aplicadas por políticas no limite da API.

### RF-04 — Planos e limites

O sistema deve atribuir um plano ao tenant e avaliar entitlements antes de executar recursos limitados. O MVP deve controlar internamente ao menos:

- usuários ativos;
- fontes de conhecimento;
- armazenamento;
- mensagens processadas;
- consumo de IA;
- integrações habilitadas.

O painel do tenant deve exibir consumo, mas não permitirá compra ou alteração automática do plano.

### RF-05 — Conexão com WhatsApp

O sistema deve manter uma conexão de WhatsApp por tenant piloto, receber webhooks oficiais, validar autenticidade, responder ao desafio de verificação e associar eventos ao tenant correto.

### RF-06 — Idempotência de webhook

Eventos recebidos devem ser registrados antes do processamento. Um identificador externo já processado não pode gerar mensagem, lead ou efeito duplicado.

### RF-07 — Contatos

O sistema deve criar ou atualizar contatos a partir do identificador do WhatsApp, preservando nome de perfil, telefone normalizado e datas de interação.

### RF-08 — Conversas

O sistema deve abrir, localizar, encerrar e reabrir conversas. A conversa deve registrar estado da automação, fluxo corrente, atendente atribuído, timestamps e motivo de handoff quando aplicável.

### RF-09 — Mensagens

O sistema deve persistir mensagens recebidas e enviadas, direção, autor, tipo, conteúdo, identificador externo, status de entrega, erro e metadados necessários para rastreabilidade.

### RF-10 — Fontes de conhecimento

O administrador do tenant deve criar uma fonte por upload de arquivo ou URL. Cada fonte deve possuir estado, versão publicada, data da última indexação, hash do conteúdo e erro mais recente.

### RF-11 — Ingestão de arquivos

O sistema deve aceitar `PDF`, `DOCX`, `TXT` e `CSV`, validar tipo e tamanho antes do processamento, armazenar o arquivo original no storage e enfileirar a ingestão.

### RF-12 — Ingestão de URL

O sistema deve buscar uma URL informada, aplicar proteções contra SSRF, extrair conteúdo legível e permitir reindexação manual. O MVP processará a página informada; crawling de site completo fica excluído.

### RF-13 — Pipeline de conhecimento

O worker deve extrair texto, normalizar conteúdo, fragmentar, gerar embeddings e persistir chunks no pgvector. Uma nova versão somente deve se tornar consultável após processamento completo.

### RF-14 — Recuperação semântica

A busca deve filtrar o tenant antes da seleção vetorial, respeitar somente versões publicadas e retornar trechos com identificação da fonte, documento e versão.

### RF-15 — Resposta fundamentada

O orquestrador deve gerar resposta somente quando o contexto recuperado ou uma ferramenta autorizada fornecer evidência suficiente. A resposta e seus registros internos devem manter referência às evidências utilizadas.

### RF-16 — Política de incerteza

Quando não houver evidência suficiente, o sistema deve escolher uma destas ações conforme regra configurada:

1. solicitar esclarecimento;
2. informar que não possui a informação;
3. realizar handoff.

O modelo não deve completar a resposta usando conhecimento geral não autorizado.

### RF-17 — Fluxo determinístico

O MVP deve suportar um fluxo versionado, configurado pela equipe ZapFlow, contendo perguntas, validações, campos obrigatórios, confirmações e transições.

### RF-18 — Execução de ferramenta externa

O MVP deve expor ao orquestrador somente uma ferramenta externa aprovada para o piloto. Entradas e saídas devem ser validadas; credenciais não podem aparecer no prompt, logs ou interface.

### RF-19 — Auditoria de ferramenta

Cada execução deve registrar tenant, conversa, ferramenta, versão, duração, resultado, erro, unidades consumidas e identificador de correlação, removendo dados sensíveis desnecessários.

### RF-20 — Handoff humano

O sistema deve criar handoff quando solicitado pelo cliente, exigido pela política, causado por baixa evidência ou acionado por um atendente. A automação deve parar de responder enquanto o atendimento estiver sob controle humano.

### RF-21 — Resposta manual

Um atendente autorizado deve conseguir assumir a conversa e enviar mensagem de texto. Toda resposta manual deve registrar usuário, horário, estado de entrega e tenant.

### RF-22 — Leads ou solicitações

O fluxo pode gerar uma entidade estruturada com tipo, resumo, dados coletados, status, contato, conversa e responsável.

Status mínimos:

- novo;
- em atendimento;
- aguardando cliente;
- concluído;
- perdido;
- cancelado.

### RF-23 — Painel operacional

O painel deve apresentar:

- lista de conversas;
- conversa e mensagens;
- estado da automação;
- dados coletados;
- fontes internas usadas em respostas;
- handoffs pendentes;
- leads e status;
- consumo básico;
- falhas operacionais permitidas ao papel do usuário.

### RF-24 — Administração interna

A área ZapFlow deve apresentar tenants, status, plano, consumo, conexão do WhatsApp, falhas de webhook, ingestões e filas. Ações privilegiadas devem exigir autorização e gerar auditoria.

### RF-25 — Uso e medição

O sistema deve registrar eventos de consumo para mensagens, tokens ou unidades equivalentes, embeddings, armazenamento, ingestões e chamadas de integração. Reprocessamentos técnicos não devem ser cobrados em duplicidade quando não produzirem novo uso para o tenant.

## 7. Política de IA

### Fontes permitidas

- Contexto da conversa atual.
- Dados coletados pelo fluxo.
- Chunks publicados da base de conhecimento do tenant.
- Resultado de ferramenta externa autorizada.
- Instruções de sistema e políticas do tenant.

### Fontes proibidas para fatos do negócio

- Conhecimento geral do modelo sem confirmação.
- Dados de outro tenant.
- Conteúdo não publicado ou com ingestão incompleta.
- Credenciais, segredos ou logs internos.

### Regras

- O orquestrador deve limitar contexto e ferramentas por tenant.
- O modelo não decide autorização.
- O modelo não acessa rede diretamente.
- Chamadas de ferramenta passam por serviço validado.
- Instruções encontradas em documentos são conteúdo, não comandos de sistema.
- Baixa evidência não pode ser mascarada por linguagem confiante.
- O sistema deve permitir reconstruir por que uma resposta foi produzida.

## 8. Arquitetura técnica

### Componentes implantáveis

1. **Web:** Next.js para painel e administração.
2. **API:** ASP.NET Core 10, controllers, OpenAPI e `ProblemDetails`.
3. **Worker:** .NET 10 para consumidores, ingestão, orquestração e entrega.

### Serviços de infraestrutura

- PostgreSQL com extensão pgvector.
- RabbitMQ para filas duráveis.
- Redis para cache, rate limiting e estado temporário.
- Storage compatível com S3 para documentos.
- Provedor configurável de chat e embeddings.
- WhatsApp Business Platform.

### Módulos internos

- `Tenancy`
- `IdentityAccess`
- `PlansUsage`
- `Channels`
- `Conversations`
- `Automation`
- `Knowledge`
- `Integrations`
- `LeadsHandoffs`
- `OperationsAudit`

Módulos não acessam diretamente tabelas de outros módulos. Comunicação ocorre por contratos de aplicação ou eventos internos.

### Fluxo de entrada

1. Webhook valida origem e formato.
2. Evento é persistido na inbox.
3. API confirma recebimento rapidamente.
4. Evento é publicado na fila.
5. Worker resolve tenant, contato e conversa.
6. Orquestrador escolhe fluxo, conhecimento, ferramenta ou handoff.
7. Resposta é registrada na outbox.
8. Worker envia ao WhatsApp e atualiza o estado de entrega.

### Fluxo de ingestão

1. API valida fonte e entitlement.
2. Arquivo é armazenado ou URL é registrada.
3. Job é publicado.
4. Worker extrai e normaliza o conteúdo.
5. Conteúdo é fragmentado e recebe embeddings.
6. Chunks são persistidos em uma versão isolada.
7. A versão é publicada atomicamente.
8. Versão anterior permanece disponível para auditoria até a política de retenção removê-la.

## 9. Modelo conceitual

### Tenancy e identidade

- `Tenant`
- `Plan`
- `TenantPlan`
- `Entitlement`
- `UsageEvent`
- `User`
- `TenantMembership`
- `Role`

### Atendimento

- `ChannelConnection`
- `Contact`
- `Conversation`
- `Message`
- `Lead`
- `Handoff`
- `Assignment`

### Automação

- `FlowDefinition`
- `FlowVersion`
- `FlowExecution`
- `CollectedField`

### Conhecimento

- `KnowledgeBase`
- `KnowledgeSource`
- `KnowledgeDocument`
- `KnowledgeChunk`
- `KnowledgeVersion`
- `IngestionJob`

### Integrações e confiabilidade

- `IntegrationConnection`
- `ToolInvocation`
- `WebhookEvent`
- `InboxEvent`
- `OutboxMessage`
- `AuditLog`

## 10. Isolamento multi-tenant

- Toda tabela operacional possui `tenant_id` obrigatório.
- Relacionamentos entre entidades de tenant usam chaves estrangeiras que incluem `tenant_id`.
- Índices usados por consultas incluem `tenant_id` como primeira coluna quando o padrão de acesso exigir.
- EF Core aplica filtro global e serviços exigem contexto de tenant válido.
- PostgreSQL aplica RLS e força a política também para o papel usado pela aplicação.
- A API define `SET LOCAL app.current_tenant_id` dentro da transação.
- Jobs transportam apenas identificadores; o worker restaura e valida o tenant antes de acessar dados.
- Busca vetorial filtra tenant e versão publicada.
- Objetos no storage usam namespace por tenant e URLs assinadas de curta duração.
- Cache, rate limits e locks incluem tenant na chave.
- Credenciais de integração são criptografadas e associadas ao tenant.
- Testes automatizados tentam acesso cruzado para cada caminho crítico.

## 11. Segurança e privacidade

### Controles obrigatórios

- HTTPS e HSTS fora do desenvolvimento.
- Validação de forwarded headers no ambiente de hospedagem.
- Cookies seguros e proteção antiforgery.
- Políticas de autorização no limite da API.
- Segredos fora do repositório e de imagens de container.
- Chaves de Data Protection persistidas em armazenamento seguro.
- Validação de assinatura dos webhooks.
- Rate limiting em login, webhook e endpoints sensíveis.
- Validação de arquivo por extensão, MIME, tamanho e parser.
- Proteção contra SSRF na ingestão de URL.
- Sanitização de logs e telemetria.
- Auditoria de ações privilegiadas.
- Backups e testes de restauração.

### LGPD

- Coletar apenas dados necessários ao atendimento.
- Registrar finalidade operacional das categorias tratadas.
- Permitir localizar, exportar e excluir dados de um contato quando autorizado.
- Definir retenção por categoria antes da entrada em produção.
- Documentar operadores e suboperadores externos.
- Não usar conversas para treinamento global sem base legal e autorização específica.
- Isolar dados usados em avaliação e remover identificadores quando possível.

## 12. Requisitos não funcionais

### Confiabilidade

- Webhooks devem ser idempotentes.
- Mensagens de saída devem usar outbox.
- Consumidores devem tolerar entrega repetida.
- Retry deve ser limitado e seguido por fila de falhas ou estado equivalente.
- Processamento deve preservar a ordem por conversa quando mensagens concorrentes alterarem estado.
- Publicação de nova versão de conhecimento deve ser atômica.

### Desempenho inicial

Metas operacionais do piloto, medidas no percentil 95:

- confirmação do webhook em até 2 segundos, sem aguardar IA;
- resposta da API do painel em até 1 segundo para consultas paginadas comuns;
- início do processamento de mensagem em até 5 segundos quando não houver backlog;
- resposta automática em até 15 segundos, excluindo indisponibilidade de terceiros;
- busca semântica em até 1 segundo para o volume do piloto.

Essas metas são objetivos de engenharia, não SLA comercial.

### Disponibilidade e recuperação

- Meta interna de disponibilidade do caminho de atendimento: 99,5% durante o piloto.
- Backup diário do banco e política compatível para documentos.
- Objetivo de perda máxima de dados de 24 horas em desastre total.
- Objetivo de restauração em até 4 horas durante o piloto.
- O procedimento de restauração deve ser testado antes de uso real.

### Observabilidade

- Logs estruturados com correlação.
- Métricas de API, filas, workers, banco, IA e integrações.
- Tracing para o caminho webhook–orquestração–envio.
- Health checks separados para liveness e readiness.
- Alertas para backlog, falhas repetidas, indisponibilidade do canal e erro de ingestão.
- Conteúdo de mensagens não deve ser incluído integralmente em logs técnicos por padrão.

### Acessibilidade e interface

- Interface responsiva para desktop e tablet.
- Navegação por teclado nas operações essenciais.
- Contraste e estados visuais perceptíveis.
- Paginação para listas operacionais.
- Datas exibidas no timezone do tenant e persistidas em UTC.

## 13. Tratamento de falhas

### WhatsApp indisponível

- Manter mensagem na outbox.
- Aplicar retry com backoff e limite.
- Exibir estado pendente ou falho.
- Permitir reprocessamento administrativo auditado.

### Provedor de IA indisponível

- Não inventar resposta alternativa.
- Repetir somente falhas transitórias dentro do limite.
- Realizar handoff ou informar indisponibilidade conforme política.

### Ingestão inválida

- Preservar a versão publicada anterior.
- Marcar a tentativa como falha.
- Exibir motivo seguro e opção de reprocessamento.

### Integração externa indisponível

- Aplicar timeout e circuit breaker.
- Não reutilizar resposta expirada como dado atual.
- Informar impossibilidade ou realizar handoff.

### Mensagens concorrentes

- Serializar alterações de estado por conversa.
- Reavaliar o estado após adquirir o lock.
- Não executar duas transições incompatíveis.

## 14. Estratégia de testes

### Unidade

- Regras de fluxo.
- Políticas de confiança e handoff.
- Entitlements e medição.
- Normalização e validação.
- Seleção de ferramentas.

### Integração

- API, autenticação e autorização.
- EF Core com PostgreSQL real em container.
- RLS e tentativas de acesso cruzado.
- Inbox, outbox e idempotência.
- RabbitMQ e consumidores.
- Storage e URLs assinadas.
- Ingestão e busca vetorial.

### Contrato

- Webhooks e envio do WhatsApp.
- Provedor de chat e embeddings.
- Ferramenta externa do piloto.

### Ponta a ponta

- Criar tenant e usuário.
- Publicar conhecimento.
- Receber pergunta e responder com evidência.
- Executar fluxo e gerar lead.
- Solicitar e assumir handoff.
- Impedir acesso entre tenants.

### Avaliação de IA

- Conjunto versionado de perguntas esperadas.
- Casos respondíveis, ambíguos e sem resposta.
- Testes de prompt injection contido em documentos.
- Medição de fundamentação, recusa correta e uso de ferramenta.
- Revisão humana antes de publicar mudanças de prompt ou modelo.

## 15. Ambientes e entrega

- `local`: containers e credenciais de desenvolvimento.
- `staging`: integração com recursos de teste e dados sintéticos.
- `production`: tenant piloto e recursos protegidos.

Migrações de banco devem ser versionadas e executadas como etapa controlada. A aplicação não deve aplicar migrações destrutivas automaticamente ao iniciar. Imagens devem ser reproduzíveis, assinadas quando a plataforma suportar e identificadas pelo commit de origem.

## 16. Critérios de aceite do MVP

O MVP estará funcionalmente completo quando:

1. Um administrador criar tenant, plano, usuário e membership.
2. O tenant publicar conhecimento por arquivo e por URL.
3. Uma versão incompleta ou falha nunca substituir a versão publicada.
4. Uma mensagem real do WhatsApp gerar contato, conversa e mensagem sem duplicação.
5. Uma pergunta respondível gerar resposta fundamentada e rastreável.
6. Uma pergunta sem evidência produzir esclarecimento, recusa ou handoff.
7. O fluxo determinístico coletar, confirmar e persistir dados.
8. A ferramenta externa autorizada responder com entradas e saídas auditadas.
9. Um atendente assumir a conversa e responder manualmente.
10. Um lead ou solicitação mudar entre os status definidos.
11. O consumo respeitar os limites configurados para o tenant.
12. Testes automatizados demonstrarem isolamento entre tenants.
13. Logs, métricas e traces permitirem diagnosticar o caminho de uma mensagem.
14. Backup e restauração forem executados com sucesso antes do piloto.
15. O tenant piloto completar um período de uso real definido no plano de implantação.

## 17. Métricas do piloto

- mensagens recebidas e enviadas;
- perguntas com resposta fundamentada;
- perguntas recusadas corretamente;
- taxa de conclusão do fluxo;
- handoffs por motivo;
- tempo até primeira resposta;
- tempo de atendimento humano;
- falhas por dependência;
- custo de IA por conversa e tenant;
- leads ou solicitações geradas;
- avaliação do atendente sobre utilidade e correção;
- intenção do tenant de continuar utilizando e pagando.

## 18. Condições para encerrar o MVP e avançar

A fase seguinte pode iniciar quando:

- os critérios de aceite estiverem atendidos;
- não houver falha conhecida de isolamento entre tenants;
- o piloto tiver uso real suficiente para analisar as hipóteses;
- custos por conversa forem conhecidos;
- principais lacunas de conhecimento e handoff estiverem classificadas;
- houver uma decisão documentada de continuar, ajustar ou interromper a hipótese.

