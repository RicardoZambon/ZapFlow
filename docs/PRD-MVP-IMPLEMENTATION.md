# ZapFlow MVP — PRD de Implementação

> **Status:** proposta para revisão. Este documento não deve ser commitado nem enviado ao repositório remoto antes da aprovação do responsável pelo produto.

**Objetivo:** decompor o MVP do ZapFlow em incrementos pequenos, verificáveis e aprováveis, até que um tenant piloto opere atendimento real pelo WhatsApp com conhecimento, automação e handoff humano.

**Arquitetura:** monólito modular com frontend Next.js, API ASP.NET Core 10 e worker .NET separado. PostgreSQL/pgvector mantém dados e embeddings; RabbitMQ processa trabalho durável; Redis mantém cache e controles temporários; storage compatível com S3 armazena documentos.

**Documentos de origem:**

- [`PROJECT-VISION.md`](PROJECT-VISION.md)
- [`MVP-SPECIFICATION.md`](MVP-SPECIFICATION.md)

---

## 1. Resultado esperado

Ao final deste PRD, o ZapFlow deve permitir que um tenant piloto:

1. configure usuários, plano e conexão com o WhatsApp;
2. publique conhecimento a partir de arquivos e de uma URL;
3. receba mensagens reais sem duplicar efeitos;
4. responda somente com evidência do tenant ou de ferramenta autorizada;
5. execute um fluxo determinístico e gere uma solicitação estruturada;
6. transfira a conversa para um atendente;
7. acompanhe conversas, leads, consumo e falhas em um painel;
8. opere com isolamento multi-tenant, auditoria e recuperação verificadas.

## 2. Princípios de execução

### 2.1 Uma fase por vez

- Nenhuma fase inicia antes da aprovação da fase anterior.
- Cada fase deve produzir software executável ou um artefato validável.
- O escopo de uma fase não pode absorver entregas de fases posteriores.
- Descobertas que alterem o produto retornam à revisão do PRD antes de virar código.

### 2.2 Plano detalhado por fase

Antes de implementar cada fase, deve ser criado um plano em:

`docs/plans/PHASE-<numero>-<slug>.md`

Esse plano deve conter arquivos exatos, testes, passos TDD, comandos de verificação e critérios de aceite. O plano da fase será revisado junto com a implementação antes do commit.

### 2.3 Regra de commit e push

A instrução do responsável pelo produto prevalece sobre a prática de commits intermediários:

1. iniciar a fase com a árvore de trabalho limpa;
2. criar o plano detalhado da fase;
3. implementar e testar sem criar commit;
4. apresentar diff, evidências e resultado funcional;
5. receber revisão e aplicar ajustes;
6. aguardar aprovação explícita;
7. criar um commit coeso da fase;
8. executar verificação pós-commit;
9. enviar `main` para `origin`;
10. somente então iniciar a fase seguinte.

As fases foram dimensionadas para que um único commit revisado permaneça compreensível. Se uma fase crescer além disso, ela deve ser dividida antes da implementação.

### 2.4 Critérios transversais

Toda fase que introduzir comportamento deve incluir:

- testes automatizados proporcionais ao risco;
- autorização e isolamento aplicáveis;
- tratamento explícito de falhas;
- logs e métricas necessários para diagnóstico;
- atualização da documentação afetada;
- verificação de que não houve expansão indevida de escopo.

Segurança e isolamento não ficam adiados para a última fase. A fase de hardening valida e fortalece controles já implementados.

## 3. Estrutura prevista do repositório

Esta estrutura será confirmada no plano detalhado da fundação:

```text
ZapFlow/
├── apps/
│   └── web/                         # Next.js
├── src/
│   ├── ZapFlow.Api/                 # API ASP.NET Core
│   ├── ZapFlow.Worker/              # consumidores e jobs
│   ├── ZapFlow.SharedKernel/        # primitivas realmente compartilhadas
│   └── Modules/
│       ├── Tenancy/
│       ├── IdentityAccess/
│       ├── PlansUsage/
│       ├── Channels/
│       ├── Conversations/
│       ├── Automation/
│       ├── Knowledge/
│       ├── Integrations/
│       ├── LeadsHandoffs/
│       └── OperationsAudit/
├── tests/
│   ├── Unit/
│   ├── Integration/
│   ├── Architecture/
│   └── EndToEnd/
├── infra/
│   ├── compose.yaml
│   └── containers/
└── docs/
    ├── plans/
    └── bugs/
```

Os módulos não acessam tabelas de outros módulos diretamente. Integração interna ocorre por contratos de aplicação ou eventos.

## 4. Fases de implementação

## Fase 0 — Definição do produto

**Estado:** concluída e aprovada.

**Objetivo:** consolidar visão, escopo, requisitos, arquitetura e roadmap.

**Artefatos:**

- `docs/PROJECT-VISION.md`
- `docs/MVP-SPECIFICATION.md`

**Registro atual:** commit local `986b37a` (`docs: define project vision and MVP`). Esse commit ainda deve ser enviado ao remoto no próximo gate documental aprovado.

---

## Fase 1 — Descoberta visual e frontend com mocks

**Objetivo:** definir a experiência do produto e validar navegação, hierarquia de informação e linguagem visual antes de conectar o frontend ao backend.

### Fluxo obrigatório de design

1. usar `product-design:get-context` para montar e confirmar o brief;
2. usar `product-design:ideate` para apresentar exatamente três direções visuais;
3. aguardar a escolha de uma direção pelo responsável pelo produto;
4. usar a direção escolhida como alvo visual;
5. implementar com `product-design:image-to-code` e práticas de React/Next.js;
6. testar no navegador e executar QA visual contra o alvo selecionado;
7. revisar cada fluxo com o responsável pelo produto antes do commit.

Não será iniciado código visual antes da confirmação do brief e da seleção de uma direção.

### Telas e fluxos mockados

- login;
- seleção de tenant quando o usuário possuir mais de um;
- dashboard operacional;
- lista e detalhe de conversas;
- fila de handoffs;
- lista e detalhe de leads;
- fontes de conhecimento e estados de ingestão;
- configuração do WhatsApp;
- usuários e permissões;
- consumo e limites do plano;
- administração interna de tenants e falhas.

### Entregáveis

- brief de design aprovado;
- três opções visuais e registro da escolhida;
- tokens de cor, tipografia, espaçamento, radius e estados;
- componentes essenciais e padrões de formulário, tabela, filtros e feedback;
- frontend Next.js navegável com dados mockados realistas;
- adaptação para desktop, tablet e viewport móvel relevante;
- estados de loading, vazio, erro, sucesso, bloqueio por plano e falta de permissão;
- inventário dos contratos de dados esperados do backend.

### Fora de escopo

- autenticação real;
- banco de dados;
- WhatsApp real;
- chamadas de IA;
- ingestão real;
- integrações externas;
- painel conectado à API.

### Critérios de aceite

- Todos os fluxos principais podem ser demonstrados sem backend.
- Nenhum controle essencial é meramente decorativo.
- Os dados mockados cobrem estados normais e de exceção.
- A navegação e a hierarquia são compreensíveis para o responsável pelo produto.
- As telas principais são aprovadas visualmente nos viewports definidos.
- O frontend possui uma fronteira clara entre UI e adaptadores de dados mockados.
- Não existem segredos, endpoints reais ou dependências de produção.

**Gate:** aprovação explícita do layout e dos fluxos mockados.

---

## Fase 2 — Fundação de engenharia

**Objetivo:** criar a base executável e verificável para frontend, API, worker e infraestrutura local.

### Entregáveis

- monorepo com estrutura aprovada;
- solução .NET 10 com API, worker, módulos e testes;
- workspace Next.js preservando o design aprovado;
- PostgreSQL/pgvector, RabbitMQ, Redis e storage local em containers;
- configuração tipada e validação de opções;
- `ProblemDetails`, OpenAPI, health checks, correlação e logs estruturados;
- pipeline de CI para restore, build, lint e testes;
- convenções de migrations, versionamento e secrets locais;
- testes de arquitetura para impedir dependências proibidas entre módulos.

### Fora de escopo

- regras de negócio;
- autenticação;
- tabelas operacionais;
- integração com provedores externos.

### Critérios de aceite

- Um comando documentado inicia toda a infraestrutura local.
- API, worker e web executam localmente.
- Liveness e readiness distinguem processo ativo de dependências prontas.
- Builds e testes passam em ambiente limpo.
- Configuração inválida falha no startup com mensagem acionável.
- A CI reproduz os comandos locais obrigatórios.

**Gate:** fundação executável sem comportamento de produto.

---

## Fase 3 — Tenancy, identidade e limites

**Cobertura:** RF-01, RF-02, RF-03 e RF-04.

**Objetivo:** estabelecer a fronteira de segurança que todas as demais fases utilizarão.

### Entregáveis

- tenants, status e timezone;
- usuários globais e memberships por tenant;
- autenticação própria com ASP.NET Core Identity;
- sessão em cookie seguro, sem token persistido em `localStorage`;
- papéis e políticas para administrador ZapFlow, administrador do tenant e atendente;
- planos, entitlements e limites configurados internamente;
- contexto obrigatório de tenant na API e no worker;
- filtros EF Core, chaves compostas e PostgreSQL RLS;
- UI real para login, seleção de tenant e administração básica;
- medição inicial para operações limitadas.

### Fora de escopo

- cobrança recorrente;
- autosserviço de plano;
- SSO empresarial;
- MFA obrigatório no piloto.

### Critérios de aceite

- Um usuário pode participar de vários tenants com papéis diferentes.
- Usuários não acessam operações fora de suas políticas.
- Consultas sem contexto de tenant falham de forma segura.
- Testes tentam leitura e escrita cruzadas por API, EF Core e SQL.
- O banco bloqueia acesso cruzado mesmo quando um filtro de aplicação é omitido no teste.
- Limites desabilitados bloqueiam a operação e retornam erro de domínio estável.

**Gate:** isolamento multi-tenant demonstrado por testes automatizados.

---

## Fase 4 — Núcleo de contatos, conversas e mensagens

**Cobertura:** RF-07, RF-08 e RF-09.

**Objetivo:** implementar o modelo operacional do atendimento sem depender ainda do WhatsApp real.

### Entregáveis

- contatos normalizados por tenant e canal;
- conversas com ciclo de vida explícito;
- mensagens recebidas e enviadas com status;
- timeline paginada;
- máquina de estados para abrir, encerrar e reabrir conversa;
- inbox e outbox persistentes;
- ordenação de mudanças concorrentes por conversa;
- API real e painel substituindo os mocks desse domínio;
- adapter de canal fake para testes e demonstração.

### Fora de escopo

- webhook oficial;
- envio pelo WhatsApp;
- IA e conhecimento;
- resposta manual real em canal externo.

### Critérios de aceite

- Eventos repetidos não criam contatos, conversas ou mensagens duplicadas.
- Duas mensagens concorrentes preservam uma ordem consistente de estado.
- A timeline é paginada e isolada por tenant.
- O painel exibe dados reais da API para esse domínio.
- Inbox e outbox podem ser reprocessadas sem duplicar efeitos.

**Gate:** uma conversa completa funciona através do adapter fake.

---

## Fase 5 — Canal WhatsApp

**Cobertura:** RF-05 e RF-06.

**Objetivo:** conectar o núcleo de conversas à WhatsApp Business Platform.

### Entregáveis

- configuração isolada da conexão por tenant;
- desafio de verificação do webhook;
- validação de autenticidade e formato;
- tradução de eventos externos para contratos internos;
- envio assíncrono de texto;
- atualização de status de entrega;
- retries limitados, backoff e fila de falhas;
- diagnóstico administrativo da conexão;
- testes de contrato com payloads versionados.

### Fora de escopo

- templates de campanhas;
- disparo em massa;
- múltiplos números por tenant;
- mídia além do necessário para o piloto.

### Critérios de aceite

- Uma mensagem real cria contato, conversa e mensagem no tenant correto.
- Reentrega do mesmo webhook não duplica efeitos.
- A API confirma o webhook sem aguardar processamento pesado.
- Uma resposta sai pela outbox e atualiza seu estado de entrega.
- Falha permanente fica visível e pode ser reprocessada de forma auditada.

**Gate:** conversa de texto bidirecional real pelo WhatsApp.

---

## Fase 6 — Base de conhecimento e ingestão

**Cobertura:** RF-10, RF-11, RF-12, RF-13 e RF-14.

**Objetivo:** publicar conhecimento consultável e versionado por tenant.

### Entregáveis

- bases, fontes, documentos, versões e jobs de ingestão;
- upload validado de `PDF`, `DOCX`, `TXT` e `CSV`;
- captura de uma URL com proteção contra SSRF;
- storage isolado por tenant;
- extração, normalização e fragmentação;
- embeddings por adapter de provedor;
- índices pgvector filtrados por tenant e versão;
- publicação atômica e preservação da versão anterior em falha;
- painel real para fontes, progresso, erros e reprocessamento;
- testes com parsers, arquivos malformados e URLs proibidas.

### Fora de escopo

- crawling de site completo;
- sincronização automática;
- Drive, OneDrive ou Notion;
- resposta conversacional com IA.

### Critérios de aceite

- Cada formato suportado produz chunks rastreáveis ao documento original.
- Uma ingestão parcial nunca se torna versão publicada.
- Uma URL privada, local ou proibida é bloqueada antes da requisição.
- Busca vetorial não retorna chunks de outro tenant ou versão não publicada.
- Exclusão autorizada remove acesso e agenda limpeza física conforme retenção.

**Gate:** conhecimento publicado pode ser pesquisado por uma API interna segura.

---

## Fase 7 — Respostas fundamentadas e política de IA

**Cobertura:** RF-15 e RF-16.

**Objetivo:** responder perguntas usando somente contexto permitido e decisões auditáveis.

### Entregáveis

- abstrações para chat e embeddings;
- orquestrador de recuperação e geração;
- montagem de contexto com limites por tenant e plano;
- prompt de sistema versionado;
- referências internas às fontes utilizadas;
- política de evidência, esclarecimento, recusa e indicação de handoff;
- proteção contra instruções hostis presentes nos documentos;
- conjunto versionado de avaliações;
- medição de latência, consumo e resultado por conversa;
- UI mostrando fontes e decisão operacional para usuários autorizados.

### Fora de escopo

- fine-tuning;
- aprendizado automático;
- ferramenta externa em tempo real;
- sugestão livre para atendente;
- handoff operacional completo.

### Critérios de aceite

- Pergunta respondível usa apenas fontes publicadas do tenant.
- Pergunta sem evidência não recebe fato inventado.
- Prompt injection em documento não altera políticas nem libera ferramentas.
- Cada resposta permite identificar fontes, versão do prompt e provedor configurado.
- O conjunto de avaliação cobre respostas, recusas e ambiguidades.
- Custos e unidades são atribuídos ao tenant correto.

**Gate:** respostas fundamentadas passam pela avaliação aprovada.

---

## Fase 8 — Fluxo determinístico e leads

**Cobertura:** RF-17 e RF-22.

**Objetivo:** coletar dados estruturados sem delegar regras críticas ao modelo.

### Entregáveis

- definição e versão imutável de fluxo publicado;
- execução com etapa atual, dados coletados e histórico;
- tipos de campo, obrigatoriedade e validação;
- confirmação de dados antes da conclusão;
- geração idempotente de lead ou solicitação;
- status e transições de lead;
- resumo operacional;
- painel real para dados coletados e atualização de status;
- um fluxo do piloto configurado pela equipe ZapFlow.

### Fora de escopo

- construtor visual de fluxos;
- edição de fluxo pelo tenant;
- múltiplos templates comerciais;
- roteamento por IA sem política determinística.

### Critérios de aceite

- Conversa iniciada em uma versão continua nela após nova publicação.
- Campo inválido não avança a execução.
- Reprocessamento não gera lead duplicado.
- Dados confirmados aparecem no lead e na conversa.
- Transições de status inválidas são rejeitadas.

**Gate:** o fluxo piloto gera uma solicitação completa pelo WhatsApp.

---

## Fase 9 — Uma integração externa controlada

**Cobertura:** RF-18 e RF-19.

**Objetivo:** provar o contrato de ferramentas em tempo real sem permitir APIs arbitrárias.

### Entregáveis

- catálogo interno de ferramentas permitidas;
- uma ferramenta escolhida conforme a necessidade do piloto;
- schema validado de entrada e saída;
- credencial criptografada e isolada por tenant;
- autorização por tenant e entitlement;
- timeout, retry restrito e circuit breaker;
- auditoria sanitizada de cada invocação;
- decisão explícita do orquestrador sobre quando chamar a ferramenta;
- testes de sucesso, timeout, indisponibilidade e resposta inválida.

### Fora de escopo

- cadastro de APIs pelo cliente;
- marketplace de conectores;
- execução de código fornecido pelo tenant;
- acesso livre do modelo à rede.

### Critérios de aceite

- O modelo não acessa a integração sem passar pelo serviço autorizado.
- Credenciais não aparecem em prompt, resposta, log ou auditoria.
- Entradas e saídas inválidas são rejeitadas.
- Resultado desatualizado não é apresentado como informação em tempo real.
- Consumo e falhas são atribuídos ao tenant.

**Gate:** a ferramenta do piloto funciona com trilha de auditoria completa.

---

## Fase 10 — Handoff e atendimento humano

**Cobertura:** RF-20 e RF-21.

**Objetivo:** permitir transição segura entre automação e pessoa.

### Entregáveis

- handoff por solicitação, política, falha ou ação administrativa;
- fila de handoffs pendentes;
- atribuição e tomada de posse;
- pausa efetiva da automação;
- resposta manual pelo WhatsApp;
- transferência, encerramento e reabertura;
- auditoria de ações do atendente;
- polling do painel para novos eventos no MVP;
- estados visuais claros de automação e controle humano.

### Fora de escopo

- SignalR;
- SLA por fila;
- roteamento avançado por equipe;
- aplicativo mobile.

### Critérios de aceite

- Após handoff, a automação não envia resposta concorrente.
- Somente um atendente assume a mesma conversa por vez.
- Resposta manual registra usuário e estado de entrega.
- Encerramento e reabertura respeitam a máquina de estados.
- A política da fase 7 consegue acionar o handoff operacional.

**Gate:** atendente assume e conclui uma conversa iniciada pela automação.

---

## Fase 11 — Painel operacional, administração e consumo

**Cobertura:** RF-23, RF-24 e RF-25.

**Objetivo:** concluir as superfícies de operação do tenant e do time ZapFlow.

### Entregáveis

- dashboard com métricas essenciais;
- filtros, paginação e estados operacionais;
- consumo por mensagens, IA, embeddings, storage, ingestão e ferramentas;
- bloqueio e aviso por limite;
- administração de tenants, planos e status;
- diagnóstico de WhatsApp, ingestões, filas e integrações;
- reprocessamento privilegiado e auditado;
- exportações estritamente necessárias ao piloto;
- substituição dos mocks restantes por APIs reais.

### Fora de escopo

- billing;
- upgrade ou downgrade pelo tenant;
- relatórios avançados;
- BI e dashboards customizáveis.

### Critérios de aceite

- Não permanece dado mockado em rota operacional do MVP.
- Consumo é reconciliável com eventos técnicos amostrados.
- Um limite atingido impede somente a capacidade correspondente.
- Ações administrativas exigem política e geram auditoria.
- O tenant não visualiza diagnóstico interno ou dados de outro tenant.

**Gate:** todas as jornadas operacionais do MVP estão disponíveis no painel.

---

## Fase 12 — Hardening e prontidão para piloto

**Objetivo:** verificar o MVP completo em condições próximas da operação real.

### Entregáveis

- testes ponta a ponta das jornadas críticas;
- suíte de isolamento multi-tenant;
- avaliação de IA aprovada;
- testes de carga dos caminhos definidos no MVP;
- revisão de permissões, secrets, cookies, CORS, antiforgery e headers;
- backup e restauração executados;
- liveness, readiness, métricas, traces e alertas;
- filas de falha e procedimentos de reprocessamento;
- ambientes de staging e produção;
- checklist de onboarding e operação do piloto;
- runbooks para dependências indisponíveis;
- registro das métricas iniciais do piloto.

### Critérios de aceite

- Todos os 15 critérios de aceite de `MVP-SPECIFICATION.md` estão comprovados.
- Não existe falha conhecida de isolamento ou autorização.
- Webhook, painel e busca atendem às metas operacionais definidas.
- Falhas de WhatsApp, IA, integração e ingestão têm comportamento verificado.
- Backup é restaurado em ambiente isolado.
- Alertas críticos chegam ao canal operacional definido.
- O tenant piloto pode ser ativado por um checklist repetível.

**Gate:** autorização explícita para iniciar o piloto real.

---

## Fase 13 — Implantação e validação do piloto

**Objetivo:** validar as hipóteses do MVP com uso real, sem expandir o produto durante a observação.

### Entregáveis

- tenant piloto configurado;
- conhecimento inicial publicado;
- fluxo e integração do piloto ativados;
- treinamento dos atendentes;
- período de observação com métricas;
- registro de dúvidas, recusas, handoffs, falhas e resultados;
- decisão documentada de continuar, ajustar ou interromper a hipótese.

### Regras

- Bugs seguem o processo separado da seção 6.
- Pedidos de nova funcionalidade não entram automaticamente no MVP.
- Ajustes de conteúdo podem ocorrer com versionamento e auditoria.
- Mudanças de arquitetura exigem revisão do PRD.

### Critérios de aceite

- O piloto processa conversas reais com consentimentos e configurações aplicáveis.
- Custos por conversa e tenant são conhecidos.
- Qualidade de respostas e recusas é revisada por amostragem.
- Handoffs e solicitações geradas são mensurados.
- O tenant fornece avaliação objetiva e intenção de continuidade.

**Gate:** encerramento formal do MVP e decisão sobre a Fase 3 do roadmap de produto.

## 5. Dependências entre fases

```text
Fase 0  Definição aprovada
   ↓
Fase 1  Design e frontend mockado
   ↓
Fase 2  Fundação de engenharia
   ↓
Fase 3  Tenancy e identidade
   ↓
Fase 4  Conversas e mensagens
   ↓
Fase 5  WhatsApp
   ↓
Fase 6  Conhecimento
   ↓
Fase 7  IA fundamentada
   ↓
Fase 8  Fluxos e leads
   ↓
Fase 9  Integração externa
   ↓
Fase 10 Handoff humano
   ↓
Fase 11 Operação e consumo
   ↓
Fase 12 Hardening
   ↓
Fase 13 Piloto
```

A ordem reduz retrabalho: o frontend valida a experiência antes dos contratos reais, e cada capacidade do backend substitui mocks já conhecidos.

## 6. Processo separado para bugs

### 6.1 Princípio

Um bug não altera silenciosamente o PRD nem o plano da fase. Ele recebe um documento próprio, permitindo reproduzir, priorizar, corrigir e verificar sem reescrever a intenção original do MVP.

### 6.2 Local e nomenclatura

Cada bug será registrado em:

`docs/bugs/BUG-<ano>-<sequencial>-<slug>.md`

Exemplo:

`docs/bugs/BUG-2026-001-duplicate-whatsapp-message.md`

### 6.3 Conteúdo obrigatório

Cada arquivo deve conter:

- identificador, título, status e severidade;
- fase e commit em que foi identificado;
- ambiente e pré-condições;
- passos mínimos de reprodução;
- comportamento esperado e observado;
- evidências sem segredos ou dados pessoais desnecessários;
- impacto e frequência;
- análise da causa raiz;
- teste de regressão que falha antes da correção;
- correção proposta e limites;
- comandos e resultados de verificação;
- decisão de release e commit associado.

### 6.4 Fluxo

1. reproduzir e registrar o bug;
2. classificar severidade;
3. decidir se bloqueia a fase atual;
4. escrever teste de regressão;
5. implementar a correção mínima;
6. verificar o teste e a suíte afetada;
7. apresentar arquivo, diff e evidências para revisão;
8. após aprovação, criar commit próprio e push;
9. não misturar funcionalidades ou refactors não relacionados.

### 6.5 Bugs durante e depois de uma fase

- **Antes da aprovação da fase:** o bug bloqueia o gate quando viola critério de aceite; seu arquivo acompanha o diff da fase, mas permanece separado do plano.
- **Depois do commit da fase:** o bug recebe commit próprio após revisão, preservando o histórico da fase já aprovada.
- **Mudança de requisito:** não é classificada como bug; exige revisão do PRD ou criação de uma fase adicional aprovada.

## 7. Matriz de cobertura do MVP

| Requisito | Fase principal |
| --- | --- |
| RF-01 a RF-04 | Fase 3 — Tenancy, identidade e limites |
| RF-05 e RF-06 | Fase 5 — Canal WhatsApp |
| RF-07 a RF-09 | Fase 4 — Contatos, conversas e mensagens |
| RF-10 a RF-14 | Fase 6 — Conhecimento e ingestão |
| RF-15 e RF-16 | Fase 7 — IA fundamentada |
| RF-17 | Fase 8 — Fluxo determinístico |
| RF-18 e RF-19 | Fase 9 — Integração externa |
| RF-20 e RF-21 | Fase 10 — Handoff humano |
| RF-22 | Fase 8 — Leads |
| RF-23 a RF-25 | Fase 11 — Operação, administração e consumo |
| Segurança e isolamento | Fases 2 a 12, com gate principal na Fase 12 |
| Critérios finais do MVP | Fase 12 |
| Hipóteses de valor | Fase 13 |

## 8. Kickoff após aprovação deste PRD

Após a aprovação deste documento:

1. criar commit documental contendo este PRD;
2. enviar para `origin/main` o commit atual da visão/MVP e o commit do PRD;
3. iniciar somente a Fase 1;
4. executar `product-design:get-context` e apresentar o brief para confirmação;
5. gerar três direções visuais com `product-design:ideate`;
6. aguardar a escolha antes de criar o frontend mockado.

Nenhuma fase de backend será iniciada antes da aprovação do frontend mockado e do gate da Fase 1.
