# Sprint 2 — Motor de Matchmaking (LUPE)

**Sistema:** Espalhadeiras do Bem  
**Versão do documento:** 1.0  
**Escopo:** Criação de demandas por empreendedoras, aceite por voluntárias, ciclo de vida do match e controle de concorrência.  
**Dependências:** Sprint 1 (Onboarding, perfis, maturidade, mascaramento *Classe Invisível*).

---

## 1. Visão geral

**LUPE** (*Ligação Unida de Proposta e Execução*) é o motor de matchmaking que conecta **Demandas** publicadas por empreendedoras a **Ofertas** aceitas por voluntárias aprovadas, gerando um **Match** rastreável até a conclusão.

```
Empreendedora ──► Demanda (ABERTA) ──► Voluntária aceita ──► Match (EM_ANDAMENTO) ──► CONCLUIDO
```

| Conceito | Descrição |
|----------|-----------|
| **Demanda** | Pedido de apoio publicado pela empreendedora (ex.: "preciso de uma logo"). |
| **Oferta** | Ato da voluntária de aceitar uma demanda aberta; materializa o vínculo inicial do match. |
| **Match (LUPE)** | Registro persistente que une demanda + empreendedora + voluntária e governa o fluxo de status. |

### 1.1 Premissas herdadas da Sprint 1

- Empreendedora com perfil `ATIVO` pode criar demandas.
- Voluntária com `aprovada_em` preenchido e status `ATIVO` pode visualizar demandas abertas e aceitá-las.
- Empreendedoras com tag `CLASSE_INVISIVEL`: listagens de demandas expõem **alias** da empreendedora e do negócio; PII permanece mascarada até match **EM_ANDAMENTO** conforme matriz da Sprint 1 §4.2.

---

## 2. Casos de uso

### 2.1 UC-05 — Criar Demanda (Empreendedora)

| Campo | Valor |
|-------|-------|
| **Ator principal** | Empreendedora autenticada |
| **Pré-condições** | Perfil `ROLE_EMPREENDEDORA`, status `ATIVO`; no máximo **5 demandas ABERTAS** simultâneas por empreendedora. |
| **Fluxo principal** | 1. Informa título, descrição, categoria de apoio, urgência e prazo desejado. 2. Sistema valida campos e compatibilidade mínima com áreas do ecossistema. 3. Persiste `demanda` com status `ABERTA`. 4. Demanda entra no feed de oportunidades para voluntárias (com mascaramento se aplicável). 5. Retorna `demandaId` e metadados. |
| **Fluxo alternativo — validação** | Campos obrigatórios ausentes → **400 Bad Request** com erros de campo. |
| **Pós-condições** | Demanda visível para voluntárias aprovadas; nenhum match associado ainda. |
| **Regras** | Título 10–120 caracteres; descrição 30–2000 caracteres; categoria deve existir no catálogo `CATEGORIA_APOIO`. |

---

### 2.2 UC-06 — Visualizar Demandas abertas (Voluntária)

| Campo | Valor |
|-------|-------|
| **Ator principal** | Voluntária autenticada e aprovada |
| **Pré-condições** | Perfil `ROLE_VOLUNTARIA`, `aprovada_em` NOT NULL, status `ATIVO`. |
| **Fluxo principal** | 1. Consulta feed paginado de demandas `ABERTAS`. 2. Filtros opcionais: categoria, urgência, modalidade, nível de maturidade do negócio. 3. Sistema prioriza demandas cuja categoria intersecta `areas_atuacao` da voluntária (score LUPE interno, não bloqueante). 4. Retorna projeção mascarada da empreendedora quando `CLASSE_INVISIVEL`. |
| **Regras de visibilidade** | Voluntária **não** vê PII da empreendedora protegida; vê `aliasPublico`, resumo do negócio e texto da demanda. |

---

### 2.3 UC-07 — Aceitar Demanda / Registrar Oferta (Voluntária)

| Campo | Valor |
|-------|-------|
| **Ator principal** | Voluntária autenticada e aprovada |
| **Pré-condições** | Demanda em status `ABERTA`; voluntária não é a própria empreendedora; voluntária não possui outro match **EM_ANDAMENTO** com a mesma demanda. |
| **Fluxo principal** | 1. Voluntária envia aceite com mensagem opcional e confirmação de disponibilidade. 2. LUPE executa transação com **controle de concorrência** (§6). 3. Se demanda ainda `ABERTA`: cria registro `match`, registra evento `OFERTA_ACEITA`, altera demanda para `EM_ANDAMENTO`, match para `EM_ANDAMENTO`. 4. Notifica empreendedora (canal assíncrono; Sprint futura). 5. Retorna payload do match criado. |
| **Fluxo alternativo — corrida perdida** | Outra voluntária aceitou milissegundos antes → **409 Conflict** (`DEMANDA_JA_ACEITA`); corpo indica `matchId` **omitido** ou apenas `demandaId` para idempotência. |
| **Pós-condições** | Exatamente **um** match ativo por demanda; demanda indisponível para novos aceites. |

---

### 2.4 UC-08 — Conduzir e concluir Match

| Campo | Valor |
|-------|-------|
| **Atores** | Empreendedora, Voluntária (participantes do match) |
| **Fluxo — conclusão** | 1. Voluntária ou empreendedora solicita conclusão (`POST .../concluir`). 2. Sistema valida match `EM_ANDAMENTO`. 3. Transiciona match → `CONCLUIDO` e demanda → `CONCLUIDA`; registra `concluido_em` e opcional `feedbackResumo`. |
| **Fluxo — cancelamento (exceção)** | Admin ou participante cancela match `EM_ANDAMENTO` → match `CANCELADO`, demanda retorna a `ABERTA` **somente** se política permitir reabertura (configurável; padrão: **não** reabrir automaticamente — nova demanda exigida). |
| **Regras** | Apenas participantes do match ou admin podem concluir/cancelar. |

---

## 3. Fluxo de status

### 3.1 Máquina de estados — Demanda

```mermaid
stateDiagram-v2
    [*] --> ABERTA: Empreendedora cria
    ABERTA --> EM_ANDAMENTO: Voluntária aceita (LUPE)
    EM_ANDAMENTO --> CONCLUIDA: Match concluído
    ABERTA --> CANCELADA: Empreendedora cancela
    EM_ANDAMENTO --> CANCELADA: Cancelamento admin/participantes
    CONCLUIDA --> [*]
    CANCELADA --> [*]
```

| Status | Significado | Aceite permitido? |
|--------|-------------|-----------------|
| `ABERTA` | Aguardando voluntária | Sim |
| `EM_ANDAMENTO` | Match ativo vinculado | Não |
| `CONCLUIDA` | Entrega registrada | Não |
| `CANCELADA` | Encerrada sem conclusão | Não |

### 3.2 Máquina de estados — Match (LUPE)

```mermaid
stateDiagram-v2
    [*] --> EM_ANDAMENTO: Oferta aceita (criação atômica)
    EM_ANDAMENTO --> CONCLUIDO: UC-08 concluir
    EM_ANDAMENTO --> CANCELADO: Cancelamento
    CONCLUIDO --> [*]
    CANCELADO --> [*]
```

| Status | Significado |
|--------|-------------|
| `EM_ANDAMENTO` | Trabalho em execução entre empreendedora e voluntária. |
| `CONCLUIDO` | Demanda atendida; ciclo encerrado com sucesso. |
| `CANCELADO` | Interrompido antes da conclusão. |

> **Nota:** O status `ABERTO` citado no escopo funcional mapeia-se à **Demanda `ABERTA`** (oportunidade no feed). O match nasce diretamente em `EM_ANDAMENTO` no aceite, evitando estado intermediário inconsistente.

### 3.3 Diagrama de sequência — Aceite com concorrência

```mermaid
sequenceDiagram
    participant V1 as Voluntária A
    participant V2 as Voluntária B
    participant API as LUPE API
    participant DB as PostgreSQL

    V1->>API: POST /demandas/{id}/aceitar
    V2->>API: POST /demandas/{id}/aceitar
    API->>DB: BEGIN; SELECT demanda FOR UPDATE
    DB-->>API: row status=ABERTA
    API->>DB: UPDATE demanda SET status=EM_ANDAMENTO, version=version+1 WHERE id=? AND status=ABERTA AND version=?
    DB-->>API: 1 row updated
    API->>DB: INSERT match ...
    API->>DB: COMMIT
    API-->>V1: 201 Created (match)

    API->>DB: BEGIN; SELECT demanda FOR UPDATE
    DB-->>API: row status=EM_ANDAMENTO
    API->>DB: ROLLBACK
    API-->>V2: 409 DEMANDA_JA_ACEITA
```

---

## 4. Payload JSON — Criação e aceite

### 4.1 Criar Demanda

**`POST /api/v1/demandas`**

```json
{
  "titulo": "Preciso de uma logo para minha marca de doces",
  "descricao": "Quero uma logo simples, cores quentes, que funcione em etiqueta e Instagram. Orçamento simbólico ou voluntário.",
  "categoriaApoio": "DESIGN",
  "urgencia": "MEDIA",
  "modalidadePreferida": "ONLINE",
  "prazoDesejadoDias": 14,
  "anexosReferencia": [
    {
      "url": "https://storage.example/ref/abc123",
      "tipo": "IMAGEM"
    }
  ]
}
```

| Campo | Tipo | Obrigatório | Validação |
|-------|------|-------------|-----------|
| `titulo` | string | Sim | 10–120 chars |
| `descricao` | string | Sim | 30–2000 chars |
| `categoriaApoio` | enum | Sim | Ver catálogo §4.4 |
| `urgencia` | enum | Sim | `BAIXA`, `MEDIA`, `ALTA` |
| `modalidadePreferida` | enum | Não | `ONLINE`, `PRESENCIAL`, `INDIFERENTE` (default) |
| `prazoDesejadoDias` | integer | Não | 1–90 |
| `anexosReferencia` | array | Não | Máx. 5 itens |

**Resposta 201**

```json
{
  "demandaId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "status": "ABERTA",
  "criadaEm": "2026-06-21T15:00:00Z",
  "empreendedora": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "aliasPublico": "Espalhadora-7F3A",
    "tags": ["CLASSE_INVISIVEL"]
  }
}
```

---

### 4.2 Aceitar Demanda (Oferta → Match)

**`POST /api/v1/demandas/{demandaId}/aceitar`**

```json
{
  "mensagemApresentacao": "Tenho experiência em identidade visual para pequenos negócios alimentícios.",
  "horasDisponiveisSemana": 4,
  "idempotencyKey": "f47ac10b-58cc-4372-a567-0e02b2c3d479"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `mensagemApresentacao` | string | Não | 0–500 chars |
| `horasDisponiveisSemana` | integer | Sim | 1–40 |
| `idempotencyKey` | UUID | Sim | Evita duplicata em retry de rede (§6.3) |

**Resposta 201 — Match criado**

```json
{
  "match": {
    "matchId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "demandaId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "status": "EM_ANDAMENTO",
    "criadoEm": "2026-06-21T15:05:00Z",
    "demanda": {
      "titulo": "Preciso de uma logo para minha marca de doces",
      "categoriaApoio": "DESIGN",
      "status": "EM_ANDAMENTO"
    },
    "empreendedora": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "aliasPublico": "Espalhadora-7F3A"
    },
    "voluntaria": {
      "id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
      "nomeExibicao": "Ana Voluntária"
    }
  }
}
```

---

### 4.3 Concluir Match

**`POST /api/v1/matches/{matchId}/concluir`**

```json
{
  "resumoEntrega": "Logo entregue em PNG/SVG; arquivos enviados pelo canal acordado.",
  "avaliacaoInterna": 5
}
```

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| `resumoEntrega` | string | Sim, 10–1000 chars |
| `avaliacaoInterna` | integer | Não, 1–5 |

**Resposta 200**

```json
{
  "matchId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "CONCLUIDO",
  "demandaStatus": "CONCLUIDA",
  "concluidoEm": "2026-06-28T10:00:00Z"
}
```

---

### 4.4 Catálogo `CATEGORIA_APOIO`

| Valor | Descrição |
|-------|-----------|
| `DESIGN` | Logo, identidade visual, peças gráficas |
| `MARKETING` | Redes sociais, copy, divulgação |
| `FINANCEIRO` | Precificação, fluxo de caixa |
| `JURIDICO` | MEI, contratos, orientação legal |
| `MENTORIA` | Planejamento e estratégia geral |
| `TECNOLOGIA` | Site, ferramentas digitais |
| `OUTROS` | Demandas não categorizadas |

---

## 5. Regras de negócio — LUPE

| ID | Regra |
|----|-------|
| RN-LUPE-01 | Uma demanda `ABERTA` aceita **no máximo uma** voluntária (1:1). |
| RN-LUPE-02 | Voluntária não pode aceitar demanda da própria conta (mesmo `usuario_id`). |
| RN-LUPE-03 | Voluntária deve estar aprovada (`aprovada_em` preenchido). |
| RN-LUPE-04 | Empreendedora pode cancelar demanda **somente** enquanto `ABERTA`. |
| RN-LUPE-05 | Match `CONCLUIDO` é terminal; não reabre a mesma demanda. |
| RN-LUPE-06 | Feed ordenado por: `urgencia` DESC, alinhamento de categoria com `areas_atuacao`, `criada_em` ASC. |
| RN-LUPE-07 | Empreendedora `CLASSE_INVISIVEL`: aceite concede à voluntária visão ampliada **sem PII direto** (alias + canal proxy futuro); telefone/e-mail continuam proibidos na API desta sprint. |
| RN-LUPE-08 | Limite de 5 demandas `ABERTAS` por empreendedora evita spam no feed. |

---

## 6. Controle de concorrência

Objetivo: garantir que **duas voluntárias aceitando a mesma demanda ao mesmo tempo** resultem em **exatamente um** match persistido.

### 6.1 Estratégia em camadas (defesa em profundidade)

| Camada | Mecanismo | Responsabilidade |
|--------|-----------|------------------|
| **1 — Transação + lock pessimista** | `SELECT ... FROM demanda WHERE id = ? FOR UPDATE` dentro de `@Transactional` | Serializa aceites na mesma linha. |
| **2 — Update condicional** | `UPDATE demanda SET status = 'EM_ANDAMENTO', version = version + 1 WHERE id = ? AND status = 'ABERTA' AND version = ?` | Falha se estado mudou (0 rows). |
| **3 — Constraint única** | Índice parcial único em `match(demanda_id) WHERE status IN ('EM_ANDAMENTO')` | Última barreira no banco. |
| **4 — Idempotência** | Unique `(demanda_id, voluntaria_id, idempotency_key)` ou tabela `aceite_idempotente` | Retry seguro da **mesma** voluntária. |

### 6.2 Fluxo algorítmico (pseudocódigo)

```
função aceitarDemanda(demandaId, voluntariaId, idempotencyKey):
  SE existe match retornado por idempotencyKey:
    RETORNAR 200 com match existente

  INICIAR TRANSAÇÃO
  demanda ← SELECT * FROM demanda WHERE id = demandaId FOR UPDATE

  SE demanda.status ≠ ABERTA:
    ROLLBACK
    RETORNAR 409 DEMANDA_JA_ACEITA

  linhas ← UPDATE demanda
           SET status = EM_ANDAMENTO, version = version + 1, aceita_em = now()
           WHERE id = demandaId AND status = ABERTA

  SE linhas = 0:
    ROLLBACK
    RETORNAR 409 DEMANDA_JA_ACEITA

  match ← INSERT INTO match (demanda_id, empreendedora_id, voluntaria_id, status, ...)
  INSERT INTO match_evento (tipo = OFERTA_ACEITA, ...)
  COMMIT

  RETORNAR 201 com match
```

### 6.3 Idempotência

- Header alternativo: `Idempotency-Key: {uuid}` (espelha corpo).
- Mesma voluntária + mesma demanda + mesma chave dentro de **24h** → retorna o match já criado (**200**), não cria duplicata.
- Chave diferente na mesma demanda já aceita → **409**.

### 6.4 Respostas de erro padronizadas

```json
{
  "codigo": "DEMANDA_JA_ACEITA",
  "mensagem": "Esta demanda já possui uma voluntária vinculada.",
  "demandaId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "timestamp": "2026-06-21T15:05:00.123Z"
}
```

| HTTP | Código | Situação |
|------|--------|----------|
| 409 | `DEMANDA_JA_ACEITA` | Demanda já em andamento ou concluída |
| 409 | `ACEITE_DUPLICADO` | Constraint única de match violada (fallback) |
| 403 | `VOLUNTARIA_NAO_APROVADA` | Aceite sem aprovação |
| 422 | `LIMITE_DEMANDAS_ABERTAS` | Empreendedora excedeu 5 demandas abertas |

### 6.5 Testes obrigatórios

- Teste de integração com **duas threads** / requisições paralelas contra o mesmo `demandaId`: exatamente um 201, demais 409.
- Teste de retry com mesmo `idempotencyKey`: um único registro em `match`.

---

## 7. Endpoints RESTful (Spring Boot)

**Base URL:** `/api/v1`  
**Autenticação:** Bearer JWT.

### 7.1 Demandas

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `POST` | `/demandas` | UC-05 — Criar demanda | `ROLE_EMPREENDEDORA` |
| `GET` | `/demandas` | Feed de demandas abertas (voluntária) ou minhas (empreendedora) | JWT |
| `GET` | `/demandas/{id}` | Detalhe da demanda (projeção conforme role) | JWT |
| `PATCH` | `/demandas/{id}/cancelar` | Cancelar demanda `ABERTA` | `ROLE_EMPREENDEDORA` (dona) |
| `POST` | `/demandas/{id}/aceitar` | UC-07 — Aceitar / criar match | `ROLE_VOLUNTARIA` aprovada |

**Query params — `GET /demandas` (voluntária)**

| Param | Exemplo |
|-------|---------|
| `status` | `ABERTA` (default no feed) |
| `categoriaApoio` | `DESIGN` |
| `urgencia` | `ALTA` |
| `page`, `size` | paginação |

### 7.2 Matches (LUPE)

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/matches` | Listar matches do usuário logado | JWT |
| `GET` | `/matches/{id}` | Detalhe do match | Participante ou admin |
| `POST` | `/matches/{id}/concluir` | UC-08 — Concluir | Participante |
| `POST` | `/matches/{id}/cancelar` | Cancelar match | Participante ou admin |

### 7.3 Admin

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/admin/matches` | Visão operacional com filtros | `ROLE_ADMIN` |
| `POST` | `/admin/matches/{id}/cancelar` | Cancelamento forçado | `ROLE_ADMIN` |

---

## 8. Modelo de dados relacional

Extensão do modelo da Sprint 1:

```
demanda ──► match ──► match_evento
   │           │
   │           ├── usuario (voluntaria_id)
   └── usuario (empreendedora_id)
```

### 8.1 Tabela `demanda`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `empreendedora_id` | UUID FK → usuario NOT NULL | |
| `titulo` | VARCHAR(120) NOT NULL | |
| `descricao` | TEXT NOT NULL | |
| `categoria_apoio` | VARCHAR(30) NOT NULL | |
| `urgencia` | VARCHAR(10) NOT NULL | |
| `modalidade_preferida` | VARCHAR(20) | |
| `prazo_desejado_dias` | INT | |
| `anexos_json` | JSONB | |
| `status` | VARCHAR(20) NOT NULL | ABERTA, EM_ANDAMENTO, CONCLUIDA, CANCELADA |
| `version` | INT NOT NULL DEFAULT 0 | Optimistic lock |
| `criada_em` | TIMESTAMPTZ NOT NULL | |
| `aceita_em` | TIMESTAMPTZ | preenchido no aceite |
| `atualizada_em` | TIMESTAMPTZ | |

**Índices**

- `(status, categoria_apoio, criada_em)` — feed.
- `(empreendedora_id, status)` — limite de demandas abertas.

### 8.2 Tabela `match`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | matchId exposto na API |
| `demanda_id` | UUID FK → demanda NOT NULL | |
| `empreendedora_id` | UUID FK → usuario NOT NULL | denormalizado para consulta |
| `voluntaria_id` | UUID FK → usuario NOT NULL | |
| `status` | VARCHAR(20) NOT NULL | EM_ANDAMENTO, CONCLUIDO, CANCELADO |
| `mensagem_apresentacao` | TEXT | oferta |
| `horas_disponiveis_semana` | INT | |
| `resumo_entrega` | TEXT | preenchido na conclusão |
| `avaliacao_interna` | SMALLINT | 1–5 |
| `idempotency_key` | UUID NOT NULL | |
| `criado_em` | TIMESTAMPTZ NOT NULL | |
| `concluido_em` | TIMESTAMPTZ | |
| `cancelado_em` | TIMESTAMPTZ | |

**Constraints**

```sql
CREATE UNIQUE INDEX uq_match_demanda_ativa
  ON match (demanda_id)
  WHERE status = 'EM_ANDAMENTO';

CREATE UNIQUE INDEX uq_match_idempotency
  ON match (demanda_id, voluntaria_id, idempotency_key);
```

### 8.3 Tabela `match_evento`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `match_id` | UUID FK → match | |
| `demanda_id` | UUID FK → demanda | |
| `tipo` | VARCHAR(30) | `OFERTA_ACEITA`, `CONCLUIDO`, `CANCELADO` |
| `ator_id` | UUID FK → usuario | |
| `payload_json` | JSONB | snapshot opcional |
| `registrado_em` | TIMESTAMPTZ | |

### 8.4 Tabela `aceite_idempotente` (opcional)

Alternativa à coluna em `match` para retries longos:

| Coluna | Tipo |
|--------|------|
| `idempotency_key` | UUID PK |
| `demanda_id` | UUID |
| `voluntaria_id` | UUID |
| `match_id` | UUID |
| `criado_em` | TIMESTAMPTZ |
| `expira_em` | TIMESTAMPTZ |

---

## 9. Integração com mascaramento (Sprint 1)

| Contexto | Comportamento |
|----------|---------------|
| Feed de demandas | Empreendedora `CLASSE_INVISIVEL` → somente `aliasPublico` + categoria do negócio. |
| Detalhe pós-aceite | Voluntária participante vê alias ampliado; **sem** e-mail/telefone nesta sprint. |
| Listagem admin | PII permitido com registro em `auditoria_acesso`. |
| Eventos LUPE | Logs estruturados usam `demandaId`, `matchId`, aliases — nunca `nome_completo`. |

---

## 10. Critérios de aceite da Sprint 2

- [ ] Empreendedora cria demanda via API com validação e limite de 5 abertas.
- [ ] Voluntária aprovada lista e aceita demandas; match criado atomicamente.
- [ ] Fluxo de status demanda/match conforme §3.
- [ ] Payloads JSON conforme §4 documentados no OpenAPI.
- [ ] Teste de concorrência: N aceites paralelos → 1 sucesso, N−1 conflitos 409.
- [ ] IdempotencyKey evita matches duplicados em retry.
- [ ] Mascaramento de `CLASSE_INVISIVEL` preservado em feed e respostas de match.

---

## 11. Fora de escopo (Sprint 2)

- Chat in-app e canal proxy de mensagens.
- Pagamento ou remuneração simbólica.
- Matching automático por IA / score LUPE avançado (apenas ordenação simples).
- Avaliações públicas e reputação de voluntárias.
- Notificações push/e-mail (filas assíncronas — sprint futura).

---

## 12. Referências técnicas sugeridas

- Spring Boot 3.x, `@Transactional(isolation = READ_COMMITTED)`.
- JPA `@Version` em `Demanda` alinhado à coluna `version`.
- PostgreSQL: `FOR UPDATE`, índices parciais únicos.
- Resilience4j ou testes com `ExecutorService` para cenários de corrida.
- OpenAPI 3.1 com exemplos de 201/409.
