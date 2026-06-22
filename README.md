# 🌸 Espalhadeiras do Bem

### Plataforma de matchmaking e apoio a mulheres em vulnerabilidade — com proteção rigorosa para a *Classe Invisível*

---

Repositório oficial de **especificações técnicas** do sistema **Espalhadeiras do Bem**: uma plataforma que conecta empreendedoras em situação de vulnerabilidade a voluntárias qualificadas, mediando demandas de apoio (design, mentoria, jurídico, marketing e mais) por meio do motor **LUPE**, enquanto garante que perfis protegidos — mulheres classificadas como **Classe Invisível** (vítimas de violência ou perseguição) nunca tenham identidade ou contato expostos indevidamente.

> 📋 Este repositório documenta **o quê** construir e **por quê**. A implementação (código-fonte) vive em repositórios separados de back-end e front-end.

---

## 🏗️ Arquitetura e Stack Tecnológica

| Camada | Tecnologia | Papel |
|--------|------------|-------|
| **Back-end** | Spring Boot 3 · Spring Security 6 · Spring Data JPA | API REST, autenticação JWT, regras de negócio e mascaramento |
| **Front-end** | React 18 · React Router · TanStack Query | App das usuárias (`web-app`) e painel de curadoria (`admin-web`) |
| **Banco de dados** | PostgreSQL 15+ | Persistência relacional, JSONB, índices parciais e auditoria |
| **Integração** | OpenAPI 3.1 | Contrato único entre back-end, front-end e testes de contrato |

```
┌─────────────────┐     HTTPS / JWT      ┌──────────────────────┐
│  React (web-app │ ◄──────────────────► │  Spring Boot 3       │
│  + admin-web)   │     /api/v1          │  LUPE · Moderação    │
└─────────────────┘                      └──────────┬───────────┘
                                                    │
                                         ┌──────────▼───────────┐
                                         │  PostgreSQL 15+      │
                                         │  usuarios · demandas │
                                         │  matches · auditoria │
                                         └──────────────────────┘
```

---

## 🌍 Ecossistema em resumo

| Conceito | Definição |
|----------|-----------|
| 👩‍💼 **Empreendedora** | Mulher em vulnerabilidade que desenvolve ou deseja desenvolver um negócio (artesanato, serviços, alimentos etc.). Passa por onboarding com cálculo de **maturidade do negócio** (níveis *Semente* → *Fruto*) e pode publicar **Demandas** de apoio. |
| 🤝 **Voluntária** | Mulher aprovada pela curadoria que oferece apoio em áreas como mentoria, design, jurídico e marketing. Visualiza demandas abertas e **aceita** uma oportunidade, originando um match. |
| ⚙️ **Motor LUPE** | *Ligação Unida de Proposta e Execução* — engine de matchmaking que gerencia o ciclo **Demanda → Oferta → Match** (`ABERTA` → `EM_ANDAMENTO` → `CONCLUÍDO`), com controle de concorrência para garantir um único aceite por demanda. |
| 🛡️ **Classe Invisível** | Tag de proteção aplicada a empreendedoras em risco elevado. Ativa **mascaramento de dados** (alias público, sem PII em listagens) e auditoria de qualquer acesso administrativo a dados sensíveis. |

---

## 🗺️ Roadmap de Sprints

| Sprint | Escopo | Especificação |
|--------|--------|---------------|
| **Sprint 1** | Onboarding e Proteção de Dados | [📄 specs/01-sprint-onboarding.md](specs/01-sprint-onboarding.md) |
| **Sprint 2** | Motor de Matchmaking — LUPE | [📄 specs/02-sprint-matchmaking.md](specs/02-sprint-matchmaking.md) |
| **Sprint 3** | Painel de Curadoria (Admin) | [📄 specs/03-sprint-admin.md](specs/03-sprint-admin.md) |
| **Sprint 4** | Mural de Atualizações | [📄 specs/04-sprint-noticias.md](specs/04-sprint-noticias.md) |

### Visão sequencial

```
Sprint 1          Sprint 2              Sprint 3              Sprint 4
Identidade   ──►  Matchmaking LUPE  ──►  Moderação Admin  ──►  Feed de Notícias
+ Mascaramento     Demandas/Matches      Aprovar/Bloquear      URLs curadas
```

| Sprint | Entregáveis principais |
|--------|------------------------|
| 1 | Registro de empreendedoras e voluntárias · score de maturidade · tag Classe Invisível · data masking |
| 2 | CRUD de demandas · aceite com concorrência · máquina de estados de match |
| 3 | Dashboard admin · aprovação de voluntárias · bloqueio de usuárias · cancelamento de matches |
| 4 | Admin publica links externos · feed **Atualizações** para usuárias autenticadas |

---

## 🔒 Princípios de Segurança

A proteção de mulheres em situação de risco não é um recurso opcional — é **requisito arquitetural** presente em todas as sprints.

### 🚫 Deny by default

- Nenhum endpoint retorna dados identificáveis (**PII**) salvo autorização explícita para a role da chamadora.
- Perfis com tag `CLASSE_INVISIVEL` expõem apenas **`aliasPublico`** em listagens, feeds e respostas intermediárias.
- Tentativa de acesso não autorizado → **403 Forbidden** com corpo genérico (sem ecoar dado sensível).
- Logs, APM e stack traces **nunca** registram nome, e-mail, telefone ou documento de perfis protegidos.

### 🎭 Mascaramento de Dados (Data Masking)

| Dado real | Projeção pública | Exemplo |
|-----------|------------------|---------|
| Nome completo | `aliasPublico` | `Maria Silva` → `Espalhadora-7F3A` |
| E-mail / telefone | omitidos | contato via canal proxy (sprint futura) |
| Nome fantasia com PII | `negocioAlias` | `Doces da Maria` → `Negocio-7F3A` |

- Implementação via DTOs dedicados (`UsuarioPublicoDTO`, `UsuarioProtegidoDTO`, `UsuarioAdminDTO`) e views SQL sem colunas PII.
- Toda leitura de PII por admin ou parceira ONG gera registro em **`auditoria_acesso`**.
- Testes de contrato obrigatórios: build falha se serialização acidental vazar PII.

> 📖 Detalhes completos de matriz de exposição por role, transformações e endpoints → [Sprint 1 — §4 Mascaramento](specs/01-sprint-onboarding.md)

---

## 📁 Estrutura do repositório

```
espalhadeiras-do-bem/
├── README.md                        ← você está aqui
└── specs/
    ├── 01-sprint-onboarding.md      ← identidade, maturidade, Classe Invisível
    ├── 02-sprint-matchmaking.md     ← LUPE, demandas, concorrência
    ├── 03-sprint-admin.md           ← painel de curadoria
    └── 04-sprint-noticias.md        ← mural de atualizações
```

---

## 🤝 Como usar este repositório

1. **Product / ONG** — leia o resumo de ecossistema e o roadmap para alinhar escopo e prioridades.
2. **Back-end** — siga os endpoints, payloads JSON e modelos de dados de cada sprint; contrato OpenAPI em `/v3/api-docs`.
3. **Front-end** — cada sprint inclui **Critérios de Aceite para React**; implemente guards, estados vazios e fluxos de moderação conforme especificado.
4. **QA** — use os critérios de aceite e cenários de concorrência (Sprint 2) e mascaramento (Sprint 1) como base de testes.

---

## 📌 Convenções

- **Base URL da API:** `/api/v1`
- **Autenticação:** Bearer JWT (exceto registro, login e recuperação de senha)
- **Roles:** `ROLE_EMPREENDEDORA` · `ROLE_VOLUNTARIA` · `ROLE_ADMIN` · `ROLE_PARCEIRA_ONG`
- **Idioma das specs:** português (BR); identificadores de código em português/camelCase

---

*Espalhadeiras do Bem — especificações técnicas · versão documental alinhada às Sprints 1–4*

---
## ✍️ Autoria e Arquitetura

O modelo de dados, o diagrama de arquitetura e todas as especificações técnicas (Spec-Driven Development) detalhadas neste repositório foram desenhados e estruturados por:

**Raphael Feijó Salles**
*Tech Lead & Full-Stack Software Engineer*
* [LinkedIn](https://linkedin.com/in/raphaelfeijosalles)
* [GitHub](https://github.com/RaphaelFeijoSalles)

*Desenvolvido em Londrina, Paraná — 2026.*
