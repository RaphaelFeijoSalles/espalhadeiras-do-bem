# Sprint 3 — Painel da Curadoria (Admin)

**Sistema:** Espalhadeiras do Bem  
**Versão do documento:** 1.0  
**Escopo:** Painel administrativo para moderação de usuárias, voluntárias, demandas e matches.  
**Dependências:** Sprint 1 (identidade, Classe Invisível, auditoria), Sprint 2 (LUPE — demandas e matches).

---

## 1. Visão geral

O **Painel da Curadoria** centraliza operações de moderação realizadas por perfis **`ROLE_ADMIN`** e, em escopo limitado, **`ROLE_PARCEIRA_ONG`**. A curadoria não substitui fluxos self-service das usuárias; complementa-os com visibilidade operacional, aprovação, bloqueio e intervenção em matches.

| Capacidade | Descrição |
|------------|-----------|
| **Aprovar** | Liberar voluntárias pendentes e reativar contas. |
| **Bloquear** | Impedir login e ações (status `BLOQUEADO`). |
| **Alterar status** | Transições controladas em usuárias, demandas e matches. |
| **Auditoria** | Toda ação de moderação gera registro rastreável. |

### 1.1 Roles e permissões

| Ação | `ROLE_ADMIN` | `ROLE_PARCEIRA_ONG` |
|------|---------|----------------|
| Listar / filtrar usuárias e matches | Sim | Sim (somente leitura de PII mascarada onde aplicável) |
| Aprovar / rejeitar voluntária | Sim | Não |
| Bloquear / desbloquear usuária | Sim | Não |
| Cancelar match / demanda | Sim | Não |
| Tag `CLASSE_INVISIVEL` | Sim | Sim (aplicar; remover só admin) |
| Ler PII completo | Sim | Sim (auditado) |

---

## 2. Casos de uso

### 2.1 UC-09 — Dashboard de curadoria

| Campo | Valor |
|-------|-------|
| **Ator** | Admin |
| **Fluxo** | Acessa painel com contadores: voluntárias pendentes, usuárias bloqueadas, matches `EM_ANDAMENTO`, demandas `ABERTAS`. |
| **Pós-condição** | Métricas carregadas via API agregada (§5.1). |

---

### 2.2 UC-10 — Moderar usuárias

| Campo | Valor |
|-------|-------|
| **Ator** | Admin |
| **Fluxo principal** | 1. Lista usuárias com filtros (tipo, status, tags). 2. Abre detalhe (PII conforme role + auditoria). 3. Executa ação: aprovar voluntária, bloquear, desbloquear ou inativar. 4. Sistema persiste transição válida e registra `moderacao_evento`. |
| **Regras** | Admin não pode bloquear a si mesma; bloqueio invalida tokens JWT ativos (blacklist ou `versao_sessao` incrementada). |

**Máquina de estados — `usuario.status`**

```mermaid
stateDiagram-v2
    [*] --> PENDENTE_APROVACAO: Voluntária registra
    [*] --> ATIVO: Empreendedora registra
    PENDENTE_APROVACAO --> ATIVO: Admin aprova
    PENDENTE_APROVACAO --> INATIVO: Admin rejeita
    ATIVO --> BLOQUEADO: Admin bloqueia
    BLOQUEADO --> ATIVO: Admin desbloqueia
    ATIVO --> INATIVO: Admin inativa
    INATIVO --> ATIVO: Admin reativa
```

| Status | Efeito |
|--------|--------|
| `PENDENTE_APROVACAO` | Login permitido; ações de voluntária bloqueadas. |
| `ATIVO` | Operação normal. |
| `BLOQUEADO` | Login negado; sessões revogadas. |
| `INATIVO` | Conta arquivada; login negado. |

---

### 2.3 UC-11 — Moderar matches e demandas

| Campo | Valor |
|-------|-------|
| **Ator** | Admin |
| **Fluxo** | 1. Lista matches com filtros (status, datas, empreendedora, voluntária). 2. Visualiza timeline de `match_evento`. 3. Cancela match `EM_ANDAMENTO` ou demanda `ABERTA`/`EM_ANDAMENTO` com motivo obrigatório. |
| **Regras** | Cancelamento admin de match → match `CANCELADO`, demanda `CANCELADA` (não reabre automaticamente — RN-LUPE-05 Sprint 2). |

---

### 2.4 UC-12 — Consultar trilha de auditoria

| Campo | Valor |
|-------|-------|
| **Ator** | Admin |
| **Fluxo** | Filtra eventos por ator, alvo, período e tipo (`LEITURA_PII`, `BLOQUEIO`, `APROVACAO`, etc.). |
| **Regra** | Retenção mínima 12 meses. |

---

## 3. Payloads JSON — Moderação

### 3.1 Aprovar voluntária

**`PATCH /api/v1/admin/voluntarias/{id}/aprovacao`**

```json
{
  "acao": "APROVAR",
  "observacao": "Documentação e áreas de atuação conferidas."
}
```

| `acao` | Efeito |
|--------|--------|
| `APROVAR` | `status` → `ATIVO`, `aprovada_em` preenchido |
| `REJEITAR` | `status` → `INATIVO`, motivo registrado |

---

### 3.2 Alterar status de usuária

**`PATCH /api/v1/admin/usuarios/{id}/status`**

```json
{
  "novoStatus": "BLOQUEADO",
  "motivo": "Violação repetida do código de conduta.",
  "revogarSessoes": true
}
```

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| `novoStatus` | enum | Sim — `ATIVO`, `BLOQUEADO`, `INATIVO` |
| `motivo` | string | Sim se `BLOQUEADO` ou `INATIVO` (10–500 chars) |
| `revogarSessoes` | boolean | Default `true` para bloqueio |

---

### 3.3 Cancelar match (admin)

**`POST /api/v1/admin/matches/{id}/cancelar`**

```json
{
  "motivo": "Conflito reportado; match encerrado pela curadoria.",
  "notificarParticipantes": true
}
```

---

### 3.4 Cancelar demanda (admin)

**`POST /api/v1/admin/demandas/{id}/cancelar`**

```json
{
  "motivo": "Conteúdo inadequado na descrição."
}
```

---

## 4. Endpoints RESTful (Spring Boot)

**Base URL:** `/api/v1`  
**Autenticação:** Bearer JWT com role `ROLE_ADMIN` ou `ROLE_PARCEIRA_ONG` (onde indicado).

### 4.1 Dashboard e métricas

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/admin/dashboard/resumo` | Contadores agregados do painel | `ROLE_ADMIN`, `ROLE_PARCEIRA_ONG` |

**Resposta exemplo**

```json
{
  "voluntariasPendentes": 12,
  "usuariasBloqueadas": 3,
  "matchesEmAndamento": 45,
  "demandasAbertas": 28,
  "atualizadoEm": "2026-06-21T16:00:00Z"
}
```

---

### 4.2 Usuárias — moderação

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/admin/usuarios` | Lista paginada com filtros | `ROLE_ADMIN`, `ROLE_PARCEIRA_ONG` |
| `GET` | `/admin/usuarios/{id}` | Detalhe administrativo | `ROLE_ADMIN`, `ROLE_PARCEIRA_ONG` |
| `GET` | `/admin/usuarios/{id}/pii` | PII completo (+ auditoria) | `ROLE_ADMIN`, `ROLE_PARCEIRA_ONG` |
| `PATCH` | `/admin/usuarios/{id}/status` | UC-10 — bloquear, desbloquear, inativar | `ROLE_ADMIN` |
| `POST` | `/admin/usuarios/{id}/tags/classe-invisivel` | Aplicar tag | `ROLE_ADMIN`, `ROLE_PARCEIRA_ONG` |
| `DELETE` | `/admin/usuarios/{id}/tags/classe-invisivel` | Remover tag | `ROLE_ADMIN` |

**Query params — `GET /admin/usuarios`**

| Param | Valores |
|-------|---------|
| `tipoPerfil` | `ROLE_EMPREENDEDORA`, `ROLE_VOLUNTARIA` |
| `status` | `ATIVO`, `PENDENTE_APROVACAO`, `BLOQUEADO`, `INATIVO` |
| `tag` | `CLASSE_INVISIVEL` |
| `busca` | alias ou e-mail (admin only) |
| `page`, `size`, `sort` | paginação |

---

### 4.3 Voluntárias — aprovação

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/admin/voluntarias/pendentes` | Fila de aprovação | `ROLE_ADMIN` |
| `PATCH` | `/admin/voluntarias/{id}/aprovacao` | UC-10 — aprovar / rejeitar | `ROLE_ADMIN` |

> Endpoint já previsto na Sprint 1; Sprint 3 formaliza payload e integração ao painel.

---

### 4.4 Demandas — moderação

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/admin/demandas` | Lista operacional | `ROLE_ADMIN` |
| `GET` | `/admin/demandas/{id}` | Detalhe + histórico | `ROLE_ADMIN` |
| `POST` | `/admin/demandas/{id}/cancelar` | Cancelamento forçado | `ROLE_ADMIN` |

---

### 4.5 Matches — moderação

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/admin/matches` | Lista operacional | `ROLE_ADMIN` |
| `GET` | `/admin/matches/{id}` | Detalhe + `match_evento` | `ROLE_ADMIN` |
| `POST` | `/admin/matches/{id}/cancelar` | UC-11 — cancelamento admin | `ROLE_ADMIN` |

---

### 4.6 Auditoria

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/admin/auditoria` | UC-12 — eventos filtrados | `ROLE_ADMIN` |
| `GET` | `/admin/auditoria/usuarios/{id}` | Histórico por usuária alvo | `ROLE_ADMIN` |

---

## 5. Modelo de dados (extensões)

### 5.1 Alteração em `usuario`

| Coluna nova | Tipo | Observação |
|-------------|------|------------|
| `status` | ENUM estendido | incluir `BLOQUEADO` |
| `bloqueado_em` | TIMESTAMPTZ | |
| `bloqueado_por` | UUID FK → usuario | |
| `motivo_bloqueio` | TEXT | |
| `versao_sessao` | INT DEFAULT 0 | incremento invalida JWT |

### 5.2 Tabela `moderacao_evento`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `tipo` | VARCHAR(40) | `APROVACAO`, `REJEICAO`, `BLOQUEIO`, `DESBLOQUEIO`, `CANCELAMENTO_MATCH`, etc. |
| `ator_id` | UUID FK → usuario | admin |
| `alvo_tipo` | VARCHAR(20) | `USUARIO`, `MATCH`, `DEMANDA` |
| `alvo_id` | UUID | |
| `payload_antes` | JSONB | snapshot |
| `payload_depois` | JSONB | snapshot |
| `motivo` | TEXT | |
| `registrado_em` | TIMESTAMPTZ | |

---

## 6. Critérios de aceite — Back-end

- [ ] Todas as rotas `/admin/**` retornam **403** para roles não autorizadas.
- [ ] Transições de status inválidas retornam **422** com código `TRANSICAO_INVALIDA`.
- [ ] Bloqueio incrementa `versao_sessao` e impede refresh token.
- [ ] Toda alteração de status e cancelamento gera `moderacao_evento`.
- [ ] Leitura de PII via `/admin/usuarios/{id}/pii` gera `auditoria_acesso`.
- [ ] OpenAPI documenta filtros, payloads e respostas de erro.

---

## 7. Critérios de aceite — Front-end (React)

Escopo UI: app **`admin-web`** (React 18+, React Router, TanStack Query ou equivalente).

### 7.1 Autenticação e roteamento

- [ ] Rotas sob `/admin/*` protegidas por guard que exige JWT com role `ROLE_ADMIN` (ou `ROLE_PARCEIRA_ONG` onde aplicável).
- [ ] Usuária sem permissão é redirecionada para `/acesso-negado` com mensagem clara.
- [ ] Token expirado dispara refresh ou logout com feedback toast.

### 7.2 Dashboard (`/admin`)

- [ ] Cards exibem métricas de `GET /admin/dashboard/resumo` com skeleton loading e estado de erro retry.
- [ ] Atualização automática a cada 60s ou botão "Atualizar" manual.

### 7.3 Lista de usuárias (`/admin/usuarias`)

- [ ] Tabela paginada consome `GET /admin/usuarios` com filtros: tipo, status, tag.
- [ ] Colunas: alias/nome, tipo, status (badge colorido), tags, data cadastro.
- [ ] Ação "Ver detalhe" abre drawer ou página `/admin/usuarias/:id`.

### 7.4 Detalhe e moderação de usuária

- [ ] Exibe dados administrativos; botão "Ver PII" chama `/admin/usuarios/{id}/pii` com confirmação modal ("ação auditada").
- [ ] Formulário de status: select `ATIVO` / `BLOQUEADO` / `INATIVO` + campo motivo obrigatório quando aplicável.
- [ ] Submit chama `PATCH /admin/usuarios/{id}/status`; sucesso atualiza lista e exibe toast.
- [ ] Tag Classe Invisível: toggle ou botões aplicar/remover conforme permissão da role logada.

### 7.5 Fila de voluntárias (`/admin/voluntarias/pendentes`)

- [ ] Lista `GET /admin/voluntarias/pendentes` com áreas de atuação e data de cadastro.
- [ ] Botões "Aprovar" e "Rejeitar" abrem modal com observação opcional/obrigatória.
- [ ] Após ação, item some da fila sem reload completo (invalidate query).

### 7.6 Matches e demandas (`/admin/matches`, `/admin/demandas`)

- [ ] Listagens com filtros de status e busca por ID.
- [ ] Detalhe de match exibe timeline de eventos (`match_evento`).
- [ ] Cancelamento admin exige motivo (mín. 10 caracteres) antes de habilitar botão confirmar.
- [ ] Estados vazios ("Nenhum match em andamento") tratados com ilustração ou texto amigável.

### 7.7 Auditoria (`/admin/auditoria`)

- [ ] Filtros por período, tipo de evento e ID de usuária alvo.
- [ ] Tabela read-only; export CSV opcional (nice-to-have, não bloqueante).

### 7.8 UX transversal

- [ ] Layout responsivo mínimo: usable em tablet (768px+).
- [ ] Feedback consistente: loading, empty, error em todas as telas de lista.
- [ ] Nenhum dado PII exibido em listagens públicas do DOM antes da ação explícita "Ver PII".
- [ ] Testes E2E (Playwright/Cypress): fluxo aprovar voluntária + bloquear usuária (smoke).

---

## 8. Fora de escopo (Sprint 3)

- RBAC granular por permissão individual (além de `ROLE_ADMIN` / `ROLE_PARCEIRA_ONG`).
- Edição em massa (bulk) de status.
- Relatórios exportáveis PDF.
- Notificações por e-mail aos participantes (integração assíncrona — sprint futura).

---

## 9. Referências técnicas sugeridas

- Spring Boot 3, `@PreAuthorize("hasRole('ADMIN')")`.
- React Admin ou Ant Design / MUI para tabelas e modais.
- TanStack Query para cache e invalidação pós-mutação.
- Playwright para E2E do painel.
