# ZapFlow — Visão Geral do Projeto

## 1. Resumo

O ZapFlow é uma plataforma multi-tenant de atendimento pelo WhatsApp. Ela utiliza o conhecimento de cada empresa, consulta integrações autorizadas e organiza conversas para automação ou continuidade humana.

O produto combina três capacidades:

1. Responder com base em informações fornecidas pelo próprio cliente da plataforma.
2. Executar fluxos determinísticos para coletar dados estruturados.
3. Consultar ferramentas externas quando uma resposta depender de informação em tempo real.

O sistema não deve se comportar como uma IA irrestrita. Respostas automáticas precisam estar apoiadas pela base de conhecimento do tenant ou por uma integração autorizada. Quando não houver evidência suficiente, o atendimento deve pedir esclarecimento ou realizar handoff para uma pessoa.

## 2. Proposta de valor

### Definição do produto

ZapFlow é uma plataforma de atendimento pelo WhatsApp que utiliza o conhecimento de cada empresa, consulta integrações autorizadas e organiza conversas para automação ou continuidade humana.

### Promessa principal

Seu cliente chama no WhatsApp. O ZapFlow consulta as informações da sua empresa, responde com segurança, coleta os dados necessários e encaminha o atendimento quando uma pessoa precisa assumir.

### Tagline

**ZapFlow — transforme conversas em clientes.**

### Pilares de valor

- Atendimento fundamentado no conhecimento do negócio.
- Informações atualizadas por integrações autorizadas.
- Automação controlada, com handoff humano.
- Conversas, solicitações e oportunidades organizadas.
- Isolamento completo entre clientes da plataforma.

### O que o ZapFlow não é

- Um chatbot genérico que responde qualquer assunto.
- Uma IA com autonomia irrestrita.
- Um CRM completo no MVP.
- Uma ferramenta de campanhas em massa.
- Um substituto obrigatório para o atendimento humano.

## 3. Público-alvo

O produto é genérico por arquitetura, sem depender de um único nicho. O público inicial é composto por pequenos e médios negócios que:

- recebem muitas solicitações pelo WhatsApp;
- repetem respostas diariamente;
- possuem informações espalhadas em documentos ou sites;
- precisam consultar sistemas externos durante o atendimento;
- perdem oportunidades por demora ou falta de organização;
- precisam de uma transição segura entre automação e atendimento humano.

Nichos específicos podem ser atendidos por meio de bases de conhecimento, fluxos, mensagens, integrações e políticas configuradas por tenant.

## 4. Princípios do produto

1. **Arquitetura genérica, entrega estreita:** os fundamentos suportam evolução, mas cada fase entrega somente o necessário para validar a próxima hipótese.
2. **Conhecimento antes de improvisação:** o sistema responde a partir de fontes controladas.
3. **Determinismo onde importa:** coleta de dados, confirmações e regras críticas usam fluxos fixos.
4. **Humano no controle:** baixa confiança, exceções e pedidos explícitos geram handoff.
5. **Tenant como fronteira de segurança:** dados, arquivos, vetores, credenciais e consumo são isolados.
6. **Integrações explícitas:** ferramentas externas são autorizadas, auditadas e limitadas por plano.
7. **Evidência antes de automação:** novas capacidades entram no produto quando uso real justificar custo e complexidade.
8. **Observabilidade por padrão:** mensagens, decisões, fontes, ferramentas e falhas precisam ser rastreáveis.

## 5. Conceito de treinamento

No ZapFlow, treinamento não significa inicialmente alterar os pesos de um modelo.

### MVP

- Ingestão de documentos e páginas web.
- Extração, fragmentação e indexação automática.
- Embeddings e recuperação semântica por tenant.
- Reprocessamento controlado quando a fonte mudar.

### Evolução

- Sugestões de melhoria a partir de conversas reais.
- Transformação de respostas aprovadas em conhecimento revisável.
- Detecção de lacunas, perguntas frequentes e conteúdo desatualizado.
- Fine-tuning somente quando volume, qualidade dos dados e benefício mensurável justificarem.

## 6. Atores

- **Administrador ZapFlow:** cria tenants, configura planos, acompanha consumo e diagnostica falhas.
- **Administrador do tenant:** gerencia empresa, usuários, conhecimento, fluxos e conexão com o WhatsApp.
- **Atendente:** acompanha conversas, assume handoffs e atualiza solicitações ou leads.
- **Cliente final:** conversa com a empresa pelo WhatsApp.

## 7. Capacidades da plataforma

### Atendimento

- Receber e enviar mensagens pelo WhatsApp.
- Manter contatos, conversas e histórico de mensagens.
- Executar fluxos de coleta estruturada.
- Responder a perguntas com base em conhecimento.
- Consultar integrações autorizadas.
- Transferir a conversa para atendimento humano.

### Conhecimento

- Organizar bases de conhecimento por tenant.
- Ingerir `PDF`, `DOCX`, `TXT` e `CSV`.
- Indexar uma URL e reprocessá-la sob demanda.
- Versionar fontes e conteúdo processado.
- Registrar quais trechos fundamentaram cada resposta.

### Operação

- Acompanhar conversas, mensagens, leads e handoffs.
- Consultar falhas e reprocessamentos.
- Auditar ações administrativas e chamadas externas.
- Medir consumo por tenant e por recurso.

### Plataforma

- Isolar tenants.
- Gerenciar usuários, papéis e permissões.
- Aplicar planos, funcionalidades e limites.
- Evoluir para cobrança recorrente e autosserviço.

## 8. Direção arquitetural

### Stack principal

- Frontend: Next.js.
- Backend: ASP.NET Core em .NET 10.
- API: controllers, OpenAPI e respostas `ProblemDetails`.
- Processamento assíncrono: worker .NET separado.
- Arquitetura: monólito modular.
- Banco relacional: PostgreSQL.
- Busca vetorial: pgvector.
- Arquivos: storage compatível com S3.
- Cache e controles temporários: Redis.
- Filas duráveis: RabbitMQ.
- Execução: containers.

### Módulos

- Tenants, planos e consumo.
- Identidade, usuários e permissões.
- Canais e WhatsApp.
- Contatos, conversas e mensagens.
- Fluxos e automações.
- Conhecimento e recuperação semântica.
- Integrações externas.
- Leads e handoffs.
- Auditoria e observabilidade.

### Estratégia de evolução

O MVP utiliza um banco e um conjunto pequeno de processos implantáveis. Os módulos mantêm contratos internos claros para permitir extração futura somente quando escala, disponibilidade ou organização da equipe justificarem serviços separados.

## 9. Roadmap preliminar

Este roadmap registra a visão completa. Cada fase será revisada e aprovada separadamente antes de gerar um plano de implementação.

### Fase 0 — Definição do produto

**Objetivo:** consolidar produto, requisitos, arquitetura, riscos e critérios de sucesso.

**Entregáveis:**

- visão e posicionamento;
- escopo do MVP;
- requisitos funcionais e não funcionais;
- arquitetura e modelo conceitual;
- estratégia de segurança, isolamento e LGPD;
- roadmap e critérios de validação.

**Saída:** documentação suficiente para preparar a validação e os planos de implementação.

### Fase 1 — Validação e protótipo semiautomático

**Objetivo:** validar entendimento, proposta de valor e disposição de uso antes do produto completo.

**Entregáveis:**

- landing page;
- demonstração navegável;
- simulação do atendimento e do painel;
- roteiro comercial e oferta piloto;
- lista de potenciais clientes;
- registro manual ou semiautomático dos testes.

**Critério de avanço:** três negócios interessados, um piloto comprometido ou cinco demonstrações realizadas com feedback registrado.

### Fase 2 — MVP técnico

**Objetivo:** operar o fluxo completo com um cliente piloto real.

**Entregáveis:**

- fundação multi-tenant;
- integração com WhatsApp;
- conhecimento por arquivos e URL;
- IA fundamentada;
- fluxos determinísticos;
- uma integração externa controlada;
- painel operacional;
- handoff humano;
- limites configurados internamente;
- observabilidade e auditoria essenciais.

**Critério de avanço:** um tenant piloto utiliza o sistema em atendimento real e produz evidência mensurável de valor.

### Fase 3 — Confiabilidade e produto piloto

**Objetivo:** estabilizar o uso real e reduzir dependência operacional da equipe ZapFlow.

**Entregáveis:**

- onboarding repetível;
- gestão aprimorada de conhecimento;
- avaliação de qualidade das respostas;
- dashboards de operação e consumo;
- ferramentas de reprocessamento;
- políticas de retenção e exportação;
- alertas e runbooks operacionais.

**Critério de avanço:** três a cinco tenants operando com configuração própria e suporte previsível.

### Fase 4 — Autosserviço multiempresa

**Objetivo:** permitir que clientes configurem partes centrais do produto com menor intervenção manual.

**Entregáveis:**

- onboarding guiado;
- gestão de usuários e permissões pelo tenant;
- templates e versionamento de fluxos;
- configuração de mensagens e horários;
- conectores de conhecimento sincronizados;
- gestão de planos e limites pelo painel administrativo.

**Critério de avanço:** novos tenants conseguem concluir o onboarding padrão com assistência mínima.

### Fase 5 — Monetização recorrente

**Objetivo:** automatizar cobrança e ciclo comercial.

**Entregáveis:**

- catálogo de planos;
- assinatura e cobrança recorrente;
- upgrade e downgrade;
- medição de excedentes;
- inadimplência e suspensão controlada;
- relatórios de faturamento;
- termos, suporte e processo de cancelamento.

**Critério de avanço:** receita recorrente processada pelo produto e reconciliação operacional confiável.

### Fase 6 — Ecossistema de integrações

**Objetivo:** ampliar dados em tempo real e ações executáveis.

**Entregáveis:**

- catálogo de conectores;
- credenciais isoladas por tenant;
- políticas de autorização por ferramenta;
- conectores para fontes de conhecimento;
- conectores operacionais, como rastreio, cotações e sistemas de negócio;
- webhooks e APIs públicas com limites e auditoria.

**Critério de avanço:** integrações reutilizáveis atendem múltiplos tenants sem código específico por cliente.

### Fase 7 — Inteligência assistida

**Objetivo:** melhorar atendimento e gestão do conhecimento usando dados reais revisados.

**Entregáveis:**

- classificação de intenção;
- resumo de conversas;
- sugestões de resposta;
- detecção de lacunas de conhecimento;
- aprendizado assistido por aprovações;
- follow-up controlado;
- avaliação automática e revisão humana por amostragem.

**Critério de avanço:** redução mensurável de tempo de atendimento ou aumento de resolução sem perda de qualidade.

### Fase 8 — Escala e expansão de canais

**Objetivo:** atender maior volume e novos canais sem comprometer isolamento e confiabilidade.

**Entregáveis:**

- escalabilidade independente dos componentes críticos;
- recuperação de desastre aprimorada;
- SLOs por plano;
- canais adicionais selecionados por demanda;
- recursos empresariais de identidade, auditoria e conformidade;
- opções regionais de dados quando comercialmente necessárias.

**Critério de avanço:** escala e novos canais sustentam crescimento com métricas operacionais e comerciais saudáveis.

## 10. Métricas de sucesso

### Produto

- mensagens recebidas e processadas;
- taxa de respostas fundamentadas;
- taxa de conclusão de fluxos;
- taxa e motivo de handoff;
- tempo até primeira resposta;
- conversas abandonadas;
- falhas por dependência;
- perguntas sem conhecimento suficiente;
- leads ou solicitações geradas;
- resultados informados pelo tenant.

### Plataforma

- consumo por tenant e por recurso;
- duração e falhas de ingestão;
- latência de recuperação e geração;
- entregas duplicadas evitadas;
- backlog e idade das filas;
- disponibilidade dos caminhos críticos;
- incidentes de segurança e isolamento.

### Comercial

- clientes interessados e pilotos;
- conversão de demonstrações;
- tempo de onboarding;
- receita recorrente;
- ticket médio;
- churn;
- custo de suporte por tenant.

## 11. Riscos principais

### Produto amplo demais

Mitigação: arquitetura genérica com entregas estreitas e critérios objetivos entre fases.

### Resposta incorreta da IA

Mitigação: recuperação por tenant, limiar de evidência, regras de recusa, rastreabilidade e handoff.

### Vazamento entre tenants

Mitigação: `tenant_id` obrigatório, chaves compostas, filtros no EF Core, PostgreSQL RLS, políticas de storage e testes de isolamento.

### Complexidade operacional

Mitigação: monólito modular, poucos processos implantáveis, serviços gerenciados e observabilidade desde o MVP.

### Dependência de terceiros

Mitigação: adapters, filas, idempotência, retries limitados, circuit breaker e estados visíveis de degradação.

### Custo imprevisível de IA

Mitigação: medição por tenant, limites por plano, cache seguro, controle de contexto e modelos configuráveis.

### Conhecimento desatualizado

Mitigação: versionamento, data de indexação visível, reprocessamento e evolução para sincronização automática.

## 12. Decisões aprovadas

- Plataforma genérica com MVP estreito.
- Roadmap completo incluindo pós-MVP.
- Treinamento inicial por ingestão e indexação, não por fine-tuning.
- Arquivos e URL como fontes do MVP.
- Uma integração externa controlada no MVP.
- IA limitada a conhecimento e ferramentas autorizadas.
- Multi-tenancy desde a fundação.
- Next.js no frontend.
- ASP.NET Core em .NET 10 no backend.
- Monólito modular com API e worker separados.
- PostgreSQL, pgvector, storage S3, Redis e RabbitMQ.

