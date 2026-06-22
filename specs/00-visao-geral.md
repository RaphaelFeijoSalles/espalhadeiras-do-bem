# Espalhadeiras do Bem — Dossiê do Produto

**Documento:** Visão Geral e Estratégia de Longo Prazo  
**Versão:** 1.0  
**Arquiteto de Software e Desenvolvedor:** Raphael Feijó Salles
**Público-alvo:** Liderança, ONGs parceiras, Product, Engenharia e Investidores sociais  
**Status:** Documento vivo — orienta decisões além das Sprints 1–4

---

## Por que este documento existe

Antes de endpoints, tabelas ou componentes React, existe uma **dor humana concreta**. O Espalhadeiras do Bem nasce para responder a ela com tecnologia responsável: conectar mulheres que empreendem em contextos de vulnerabilidade a uma rede de apoio qualificado — **sem expor quem não pode ser vista**.

Este dossiê traduz essa intenção em **direção de produto** e **direção arquitetural** para os próximos anos. As especificações táticas das Sprints 1 a 4 detalham *como* entregamos o núcleo inicial; este documento explica *para onde* o sistema caminha.

---

## 1. Contexto de Negócio

### 1.1 A dor que não aparece nos números

Milhares de mulheres no Brasil empreendem para sobreviver, sustentar filhos e reconquistar autonomia — muitas vezes a partir de abrigos, projetos sociais ou comunidades em situação de violência. Elas produzem, vendem, criam marcas e sonham em crescer. O que falta, com frequência, não é vontade ou talento: **é conexão segura com quem pode ajudar** — uma voluntária de marketing, uma orientação jurídica, um par de olhos experientes sobre precificação ou uma identidade visual que abra portas.

Ao mesmo tempo, existe um grupo ainda mais frágil: a **Classe Invisível** — mulheres em risco elevado, muitas vítimas de violência doméstica ou perseguição, para quem **visibilidade equivale a perigo**. Qualquer plataforma que exponha nome, telefone ou endereço reproduz, em escala digital, a mesma lógica de exposição que elas fogem na vida real.

> **Problema central:** Como criar uma rede de apoio empreendedor que **gera conexão real** sem **gerar risco real** para quem precisa permanecer invisível?

### 1.2 A resposta que o produto propõe

O Espalhadeiras do Bem é uma **plataforma de matchmaking social**: empreendedoras publicam **demandas** de apoio; voluntárias qualificadas e curadas **aceitam** essas demandas; o motor **LUPE** (*Ligação Unida de Proposta e Execução*) formaliza o vínculo e acompanha o ciclo até a conclusão.

A proteção da Classe Invisível não é um adicional de compliance — é **condição de existência do produto**. Sem mascaramento de dados, curadoria humana e arquitetura *privacy by design*, a plataforma falha em sua promessa social antes mesmo de escalar.

### 1.3 Stakeholders e valor entregue

| Stakeholder | Valor percebido |
|-------------|-----------------|
| **Empreendedora** | Acesso a apoio prático e humano para destravar o negócio, com dignidade e segurança. |
| **Voluntária** | Canal estruturado de impacto, com demandas claras e curadoria que reduz ruído. |
| **ONG / Parceira** | Visibilidade operacional, moderação e proteção de beneficiárias em programas existentes. |
| **Sociedade** | Fortalecimento de microeconomias femininas e inclusão produtiva com salvaguardas. |

---

## 2. Mapa do Produto (Macro-Visão)

O produto evolui em **fases**. Cada fase adiciona capacidade sem comprometer os princípios estabelecidos na origem.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ES PALHADEIRAS DO BEM — MAPA DE FASES                 │
├─────────────────────────────────────────────────────────────────────────────┤
│  FASE 1 (atual)          FASE 2              FASE 3           FASE 4        │
│  Núcleo transacional  →  Ecossistema      →  Comunicação   →  Inteligência  │
│  Sprints 1–4             externo + mapa      segura           analítica     │
│  LUPE · Admin · Feed                                                       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Fase 1 — Núcleo transacional (Sprints 1 a 4) ✅ *Em especificação*

A Fase 1 entrega o **coração operacional** da plataforma: quem entra, como se protege, como se conecta e como se governa.

| Sprint | Capacidade | Papel no produto |
|--------|------------|------------------|
| **1 — Onboarding e Proteção de Dados** | Identidade, maturidade do negócio, tag Classe Invisível, data masking | Fundação de confiança |
| **2 — Motor LUPE** | Demandas, ofertas, matches, concorrência | Valor central: conexão que acontece |
| **3 — Painel de Curadoria** | Aprovar, bloquear, moderar usuárias e matches | Governança humana escalável |
| **4 — Mural de Atualizações** | Feed de links curados pelo admin | Comunicação institucional leve |

**Resultado da Fase 1:** uma plataforma utilizável ponta a ponta — da inscrição ao match concluído — com moderação administrativa e canal de notícias, pronta para pilotos controlados com ONGs parceiras.

> 📎 Especificações táticas: [Sprint 1](01-sprint-onboarding.md) · [Sprint 2](02-sprint-matchmaking.md) · [Sprint 3](03-sprint-admin.md) · [Sprint 4](04-sprint-noticias.md)

### 2.2 O que a Fase 1 deliberadamente *não* resolve

A Fase 1 assume limites conscientes: sem chat interno, sem integrações governamentais, sem mapas de feiras, sem recomendação por IA. Esses gaps **não são omissões** — são degraus seguintes, dependentes de dados, confiança e tração do núcleo LUPE.

---

## 3. Visão de Futuro — Fases 2, 3 e 4

As fases abaixo descrevem **funcionalidades e outcomes**, não implementação. Detalhes técnicos serão especificados quando cada fase for priorizada.

---

### 3.1 Fase 2 — Ecossistema e presença no território

**Objetivo estratégico:** ampliar o valor da plataforma **além do match digital**, conectando empreendedoras a oportunidades reais de mercado, crédito e presença física — sem abandonar o princípio de proteção da Classe Invisível.

#### Integração com APIs externas (Inovacil / VALUE)

- **Inovacil:** integração com ecossistemas de inovação e capacitação pública/privada, permitindo que empreendedoras elegíveis sejam sinalizadas para editais, trilhas formativas ou mentorias institucionais compatíveis com seu nível de maturidade (*Semente* → *Fruto*).
- **VALUE (ou equivalentes de valorização produtiva):** sincronização de dados de produto, cadastro econômico ou indicadores de impacto, reduzindo retrabalho para empreendedoras já validadas na plataforma.

**Outcome de produto:** a empreendedora deixa de preencher os mesmos formulários em cinco lugares; a plataforma passa a ser **hub de identidade produtiva** para parceiros autorizados.

#### Geolocalização de Feiras (PostGIS)

- Mapa interativo de **feiras, mutirões, pontos de venda coletivos e eventos** relevantes para microempreendedoras.
- Empreendedoras podem descobrir oportunidades **próximas** com filtros por data, tipo de evento e categoria de produto.
- Para perfis **Classe Invisível**, localização exibida em **granularidade reduzida** (bairro, cidade ou região — nunca endereço exato) até política explícita de opt-in seguro.

**Outcome de produto:** o empreendimento ganha **perna no mundo físico**; a plataforma deixa de ser apenas marketplace de apoio e vira **infraestrutura de presença territorial**.

---

### 3.2 Fase 3 — Comunicação segura (Canal Proxy)

**Objetivo estratégico:** permitir que empreendedoras e voluntárias **conversem e coordenem entregas** sem trocar telefone, e-mail ou redes pessoais — especialmente crítico para a Classe Invisível.

#### Mensageria anonimizada

- **Chat interno** mediado pela plataforma: mensagens associadas ao **match**, não à identidade civil.
- **Canal Proxy:** encaminhamento de notificações (e-mail/SMS/push) sem revelar contatos reais de nenhuma das partes.
- Moderação assistida: flags de conteúdo, bloqueio de tentativas de compartilhar PII (números, @ de redes, links pessoais) e trilha auditável para a curadoria.

**Outcome de produto:** o match deixa de morrer no limite *"aceitei a demanda, e agora?"* — a colaboração acontece **dentro de um ambiente controlado**, alinhado ao mascaramento da Fase 1.

---

### 3.3 Fase 4 — Inteligência analítica e matchmaking assistido

**Objetivo estratégico:** transformar dados operacionais (com consentimento e anonimização) em **decisões melhores** — para ONGs, curadoria e as próprias usuárias — sem automatizar riscos sobre perfis protegidos.

#### Painéis de performance

- Dashboards para **admin e parceiras**: volume de matches, taxa de conclusão, tempo médio de atendimento, distribuição por categoria de apoio e evolução de maturidade dos negócios.
- Visões agregadas que **nunca** reidentifiquem integrantes da Classe Invisível em cohorts pequenos (k-anonymity operacional).

#### Data Warehouse e histórico analítico

- Pipeline ETL/ELT a partir do PostgreSQL operacional para um **repositório analítico** separado.
- Dados sensíveis permanecem no OLTP com mascaramento; o DW trabalha com **pseudônimos, agregações e dimensões temporais**.

#### Recomendação automática de matches

- Motor de sugestão que ordena demandas para voluntárias (e vice-versa) com base em: áreas de atuação, histórico de conclusão, urgência, maturidade do negócio e disponibilidade.
- **Human-in-the-loop:** sugestão, não substituição — a voluntária ainda aceita explicitamente; curadoria pode auditar viés e exceções.

**Outcome de produto:** a rede escala com **qualidade mensurável** e menos fricção, mantendo o LUPE como árbitro final das conexões.

---

### 3.4 Linha do tempo evolutiva (referência)

| Fase | Horizonte indicativo | Marco de sucesso |
|------|----------------------|------------------|
| **1 — Núcleo LUPE** | 0–6 meses | Pilotos com ONG; matches concluídos com moderação |
| **2 — Ecossistema + Mapa** | 6–12 meses | Integrações ativas; feiras georreferenciadas em produção |
| **3 — Comunicação Proxy** | 12–18 meses | Chat interno adotado em >70% dos matches ativos |
| **4 — Inteligência** | 18–24 meses | DW operacional; sugestões de match mensuravelmente eficazes |

*Horizontes são orientativos e dependem de funding, parcerias e aprendizados dos pilotos.*

---

## 4. Requisitos Não-Funcionais (NFRs) Arquiteturais

Os NFRs abaixo orientam **todas** as fases. Nenhuma funcionalidade futura pode violá-los sem revisão explícita de risco.

### 4.1 APIs RESTful stateless

| Princípio | Implicação |
|-----------|------------|
| **Stateless** | Nenhuma sessão de negócio presa a um nó específico; autenticação via JWT com refresh controlado. |
| **RESTful** | Recursos nomeados, verbos HTTP semânticos, contratos OpenAPI versionados (`/api/v1`). |
| **Idempotência** | Operações críticas (aceite de demanda, publicação, moderação) suportam chaves de idempotência. |
| **Contrato estável** | Front-end e integrações externas consomem DTOs versionados; breaking changes exigem nova versão de API. |

**Por quê:** statelessness permite **escalar horizontalmente** o back-end Spring Boot atrás de load balancers, essencial para eventos e campanhas de ONGs.

### 4.2 Privacidade by Design

| Princípio | Implicação |
|-----------|------------|
| **Deny by default** | PII só sai com role e contexto explícitos; projeções públicas usam alias. |
| **Minimização** | Coletar apenas o necessário; campos sensíveis criptografados em repouso. |
| **Separação OLTP / analítico** | Fase 4 exige boundary claro entre operação e DW. |
| **Auditoria** | Acesso admin a PII e ações de moderação são rastreáveis. |
| **Privacy impact first** | Toda feature nova passa por checklist: *isso expõe quem não pode ser exposta?* |

**Por quê:** a Classe Invisível não é edge case estatístico — é **caso de uso fundador**. Privacidade mal implementada não gera débito técnico; gera **dano irreversível**.

### 4.3 Escalabilidade horizontal e resiliência

| Princípio | Implicação |
|-----------|------------|
| **Horizontal scaling** | Múltiplas instâncias da API; PostgreSQL com read replicas quando necessário. |
| **Picos em eventos** | Feiras, lives e mutirões podem multiplicar acessos; filas assíncronas para notificações e integrações (Fase 2+). |
| **Degradação graceful** | Feed de notícias e listagens públicas podem usar cache; operações críticas (match, mascaramento) permanecem consistentes. |
| **Observabilidade sem PII** | Métricas e traces correlacionados por IDs opacos, nunca por nome ou telefone. |

**Por quê:** o crescimento virá em **ondas** — campanhas, parcerias públicas, cobertura de mídia — não de forma linear. A arquitetura deve absorver picos sem reescrever fundações.

### 4.4 Resumo NFR — compromissos de longo prazo

```
┌──────────────────┬────────────────────────────────────────────────────────┐
│ Dimensão         │ Compromisso                                              │
├──────────────────┼────────────────────────────────────────────────────────┤
│ Segurança        │ Privacy by design · deny by default · auditoria          │
│ Escalabilidade   │ API stateless · scale-out · filas para trabalho assínc.  │
│ Manutenibilidade │ OpenAPI · specs por sprint · testes de contrato PII      │
│ Inclusão         │ Mascaramento territorial (Fase 2) · chat proxy (Fase 3)    │
│ Evolução         │ Fases desacopladas · DW separado (Fase 4)                │
└──────────────────┴────────────────────────────────────────────────────────┘
```

---

## 5. Princípios de decisão de produto

Quando houver conflito entre velocidade e proteção, use esta ordem:

1. **Segurança da usuária em risco** — especialmente Classe Invisível.  
2. **Utilidade do match** — conexão que se completa, não que se abandona.  
3. **Governança humana** — curadoria como parte do produto, não overhead.  
4. **Escala técnica** — só depois que 1–3 estão atendidos.

---

## 6. Glossário estratégico

| Termo | Significado |
|-------|-------------|
| **Empreendedora** | Usuária que publica demandas e desenvolve negócio na plataforma. |
| **Voluntária** | Usuária aprovada que aceita demandas e presta apoio. |
| **LUPE** | Motor transacional Demanda → Oferta → Match. |
| **Classe Invisível** | Perfil com proteção reforçada de identidade e contato. |
| **Demanda** | Pedido de apoio publicado por empreendedora. |
| **Match** | Vínculo formalizado entre demanda, empreendedora e voluntária. |
| **Curadoria** | Moderação humana (admin / ONG) sobre pessoas e conexões. |

---

## 7. Próximos passos documentais

| Prioridade | Ação |
|------------|------|
| Imediato | Implementar e validar Fase 1 conforme specs das Sprints 1–4. |
| Curto prazo | Discovery com ONGs parceiras para escopo detalhado da Fase 2 (Inovacil / VALUE / feiras). |
| Médio prazo | RFC de privacidade para Canal Proxy (Fase 3) antes de qualquer linha de código de chat. |
| Longo prazo | Política de dados analíticos e k-anonymity para Fase 4. |

---

*Espalhadeiras do Bem — Dossiê do Produto v1.0*  
*Conectar com propósito. Proteger com arquitetura. Escalar com responsabilidade.*
