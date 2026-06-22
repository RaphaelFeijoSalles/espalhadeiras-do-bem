# Sprint 4 — Mural de Notícias (Atualizações)

**Sistema:** Espalhadeiras do Bem  
**Versão do documento:** 1.0  
**Escopo:** Publicação de links externos pelo admin e exibição em feed de "Atualizações" para todas as usuárias autenticadas.  
**Dependências:** Sprint 1 (autenticação JWT), Sprint 3 (role `ROLE_ADMIN` no painel).

---

## 1. Visão geral

O **Mural de Notícias** é um sistema deliberadamente simples: o admin cola uma **URL externa** (artigo, vídeo, edital, post), opcionalmente informa título e descrição curta, e o back-end persiste o registro. O front-end exibe os itens publicados em ordem cronológica no feed **Atualizações**, acessível a empreendedoras e voluntárias logadas.

```
Admin cola URL ──► API valida e salva ──► Feed "Atualizações" (React)
```

| Princípio | Decisão |
|-----------|---------|
| **Simplicidade** | Não há scraping nem CMS rich-text nesta sprint; conteúdo vive no site de origem. |
| **Curadoria** | Apenas `ROLE_ADMIN` cria, edita, publica e arquiva itens. |
| **Segurança** | URLs validadas (HTTPS, domínios permitidos configuráveis); `target="_blank"` com `rel="noopener noreferrer"` no front. |

---

## 2. Casos de uso

### 2.1 UC-13 — Publicar atualização (Admin)

| Campo | Valor |
|-------|-------|
| **Ator** | Admin |
| **Pré-condições** | Autenticado com role `ROLE_ADMIN`. |
| **Fluxo principal** | 1. Informa URL externa, título (opcional — fallback do domínio) e resumo (opcional). 2. API valida formato URL, esquema HTTPS e tamanho dos campos. 3. Persiste com status `PUBLICADO` ou `RASCUNHO`. 4. Retorna item criado. |
| **Fluxo alternativo** | URL inválida ou domínio bloqueado → **422 Unprocessable Entity**. |
| **Pós-condições** | Item visível no feed se `PUBLICADO`. |

---

### 2.2 UC-14 — Gerenciar atualizações (Admin CRUD)

| Campo | Valor |
|-------|-------|
| **Ator** | Admin |
| **Fluxo** | Listar todos os itens (incl. rascunhos), editar metadados, alternar status (`RASCUNHO` ↔ `PUBLICADO`), arquivar (`ARQUIVADO`). |
| **Regra** | Exclusão física proibida; usar arquivamento para manter histórico. |

---

### 2.3 UC-15 — Consumir feed de Atualizações (Usuárias)

| Campo | Valor |
|-------|-------|
| **Atores** | Empreendedora, Voluntária (autenticadas) |
| **Fluxo** | 1. Acessa seção "Atualizações" no app principal. 2. Front chama API paginada filtrando `PUBLICADO`. 3. Exibe cards com título, resumo, domínio de origem, data e link externo. |
| **Regra** | Feed **não** exige role admin; qualquer usuária `ATIVO` ou `PENDENTE_APROVACAO` autenticada pode ler. |

---

## 3. Regras de negócio

| ID | Regra |
|----|-------|
| RN-NEWS-01 | Apenas `ROLE_ADMIN` cria, edita ou altera status de itens. |
| RN-NEWS-02 | URL obrigatória; protocolo `https://` (http redirecionado ou rejeitado — configurável; padrão: rejeitar http). |
| RN-NEWS-03 | Título: 5–150 caracteres; se omitido na criação, gerar `"Atualização — {hostname}"`. |
| RN-NEWS-04 | Resumo: 0–280 caracteres. |
| RN-NEWS-05 | Máximo **100** itens `PUBLICADO` simultâneos (arquivar antigos para publicar novos — soft limit com aviso no admin). |
| RN-NEWS-06 | Itens `ARQUIVADO` não aparecem no feed público autenticado. |
| RN-NEWS-07 | Lista de domínios bloqueados configurável (`application.yml`); default bloqueia encurtadores opacos não allowlisted. |
| RN-NEWS-08 | Não armazenar conteúdo HTML embedado; apenas metadados + URL. |

---

## 4. Payloads JSON

### 4.1 Criar atualização

**`POST /api/v1/admin/atualizacoes`**

```json
{
  "urlExterna": "https://www.example.org/edital-capacitacao-2026",
  "titulo": "Edital de capacitação 2026",
  "resumo": "Inscrições abertas até 30/07 para empreendedoras da rede.",
  "status": "PUBLICADO"
}
```

| Campo | Tipo | Obrigatório |
|-------|------|-------------|
| `urlExterna` | string (URI) | Sim |
| `titulo` | string | Não |
| `resumo` | string | Não |
| `status` | enum | Não — default `RASCUNHO` |

**Resposta 201**

```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "urlExterna": "https://www.example.org/edital-capacitacao-2026",
  "titulo": "Edital de capacitação 2026",
  "resumo": "Inscrições abertas até 30/07 para empreendedoras da rede.",
  "status": "PUBLICADO",
  "hostname": "www.example.org",
  "publicadoEm": "2026-06-21T17:00:00Z",
  "criadoPor": {
    "id": "admin-uuid",
    "nomeExibicao": "Curadoria EDB"
  }
}
```

---

### 4.2 Atualizar item

**`PUT /api/v1/admin/atualizacoes/{id}`**

```json
{
  "urlExterna": "https://www.example.org/edital-capacitacao-2026",
  "titulo": "Edital de capacitação 2026 — prorrogado",
  "resumo": "Prazo estendido até 15/08.",
  "status": "PUBLICADO"
}
```

---

### 4.3 Alterar apenas status

**`PATCH /api/v1/admin/atualizacoes/{id}/status`**

```json
{
  "status": "ARQUIVADO"
}
```

Valores: `RASCUNHO`, `PUBLICADO`, `ARQUIVADO`.

---

### 4.4 Feed público autenticado

**`GET /api/v1/atualizacoes`**

**Resposta 200 (página)**

```json
{
  "content": [
    {
      "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
      "titulo": "Edital de capacitação 2026",
      "resumo": "Inscrições abertas até 30/07 para empreendedoras da rede.",
      "urlExterna": "https://www.example.org/edital-capacitacao-2026",
      "hostname": "www.example.org",
      "publicadoEm": "2026-06-21T17:00:00Z"
    }
  ],
  "page": 0,
  "size": 10,
  "totalElements": 1,
  "totalPages": 1
}
```

> O feed **omite** `criadoPor` e rascunhos; apenas itens `PUBLICADO`.

---

## 5. Endpoints RESTful (Spring Boot)

**Base URL:** `/api/v1`

### 5.1 Admin — CRUD de atualizações

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `POST` | `/admin/atualizacoes` | UC-13 — Criar item | `ROLE_ADMIN` |
| `GET` | `/admin/atualizacoes` | Listar todos (incl. rascunhos e arquivados) | `ROLE_ADMIN` |
| `GET` | `/admin/atualizacoes/{id}` | Detalhe administrativo | `ROLE_ADMIN` |
| `PUT` | `/admin/atualizacoes/{id}` | UC-14 — Editar metadados | `ROLE_ADMIN` |
| `PATCH` | `/admin/atualizacoes/{id}/status` | Publicar / arquivar / rascunho | `ROLE_ADMIN` |

**Query params — `GET /admin/atualizacoes`**

| Param | Valores |
|-------|---------|
| `status` | `RASCUNHO`, `PUBLICADO`, `ARQUIVADO` |
| `busca` | título ou hostname |
| `page`, `size`, `sort` | default sort: `publicadoEm,desc` |

---

### 5.2 Feed — usuárias autenticadas

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/atualizacoes` | UC-15 — Feed paginado | JWT (qualquer perfil autenticado) |
| `GET` | `/atualizacoes/{id}` | Detalhe de item publicado | JWT |

**Query params — `GET /atualizacoes`**

| Param | Default |
|-------|---------|
| `page` | `0` |
| `size` | `10` (máx. 30) |

---

### 5.3 Respostas de erro

| HTTP | Código | Situação |
|------|--------|----------|
| 422 | `URL_INVALIDA` | Formato ou esquema não permitido |
| 422 | `DOMINIO_BLOQUEADO` | Host na blocklist |
| 422 | `LIMITE_PUBLICADOS` | Excedeu 100 itens publicados |
| 404 | `ATUALIZACAO_NAO_ENCONTRADA` | ID inexistente ou arquivado no feed público |

---

## 6. Modelo de dados relacional

### 6.1 Tabela `atualizacao`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `url_externa` | VARCHAR(2048) NOT NULL | |
| `hostname` | VARCHAR(255) NOT NULL | extraído na criação |
| `titulo` | VARCHAR(150) NOT NULL | |
| `resumo` | VARCHAR(280) | |
| `status` | VARCHAR(20) NOT NULL | `RASCUNHO`, `PUBLICADO`, `ARQUIVADO` |
| `criado_por_id` | UUID FK → usuario NOT NULL | admin |
| `criado_em` | TIMESTAMPTZ NOT NULL | |
| `atualizado_em` | TIMESTAMPTZ | |
| `publicado_em` | TIMESTAMPTZ | preenchido na 1ª publicação |
| `arquivado_em` | TIMESTAMPTZ | |

**Índices**

- `(status, publicado_em DESC)` — feed autenticado.
- `(criado_por_id, criado_em DESC)` — admin list.

### 6.2 Diagrama

```
usuario (ADMIN) ──► atualizacao
                         │
                         └──► feed GET /atualizacoes (status = PUBLICADO)
```

---

## 7. Critérios de aceite — Back-end

- [ ] CRUD admin completo com autorização `ROLE_ADMIN` exclusiva.
- [ ] Validação de URL HTTPS e blocklist de domínios.
- [ ] Feed `/atualizacoes` retorna somente itens `PUBLICADO`, paginados.
- [ ] Transição para `PUBLICADO` preenche `publicado_em` se ainda nulo.
- [ ] Arquivamento remove item do feed sem delete físico.
- [ ] OpenAPI com exemplos de request/response.

---

## 8. Critérios de aceite — Front-end (React)

Escopo UI: **`web-app`** (usuárias) + seção admin em **`admin-web`** (Sprint 3).

### 8.1 Feed "Atualizações" — app principal (`/atualizacoes`)

- [ ] Rota acessível no menu principal com label **"Atualizações"** (ou ícone + texto).
- [ ] Consome `GET /api/v1/atualizacoes` com paginação infinite scroll ou botão "Carregar mais".
- [ ] Cada card exibe: título, resumo (truncado se longo), hostname, data relativa (`publicadoEm`).
- [ ] Link "Abrir notícia" abre URL em nova aba com `rel="noopener noreferrer"`.
- [ ] Estado vazio: mensagem amigável ("Nenhuma atualização no momento").
- [ ] Loading skeleton e tratamento de erro com retry.
- [ ] Layout responsivo mobile-first (320px+).

### 8.2 Detalhe opcional (`/atualizacoes/:id`)

- [ ] Página ou modal com metadados completos e CTA para abrir link externo.
- [ ] Deep link compartilhável dentro do app (autenticação exigida).

### 8.3 Admin — gestão de notícias (`/admin/atualizacoes`)

- [ ] Formulário "Colar link": campo URL com validação client-side (https), título, resumo, select status.
- [ ] Preview do `hostname` extraído após blur do campo URL.
- [ ] Submit `POST /admin/atualizacoes`; sucesso redireciona ou limpa form com toast.
- [ ] Tabela admin lista todos os status com badges (`RASCUNHO`, `PUBLICADO`, `ARQUIVADO`).
- [ ] Ações por linha: editar (`PUT`), publicar/arquivar (`PATCH .../status`).
- [ ] Modal de confirmação ao arquivar item publicado.
- [ ] Exibir aviso quando limite de 100 publicados estiver próximo (≥ 95).

### 8.4 Segurança e acessibilidade (front)

- [ ] URLs renderizadas como texto + link; sem `dangerouslySetInnerHTML`.
- [ ] Links externos com ícone indicando "abre em nova aba".
- [ ] Cards navegáveis por teclado; contraste WCAG AA nos textos do feed.
- [ ] Admin: usuária sem role `ROLE_ADMIN` não vê rota `/admin/atualizacoes` no menu.

### 8.5 Testes front-end

- [ ] Teste de componente: card de atualização renderiza título e link correto.
- [ ] Teste E2E smoke: admin publica URL → usuária logada vê item no feed (mock ou ambiente integrado).
- [ ] Teste de validação: submit bloqueado quando URL vazia ou sem https.

---

## 9. Integração com Sprints anteriores

| Sprint | Integração |
|--------|------------|
| Sprint 1 | JWT e perfis autenticados consomem feed. |
| Sprint 3 | Painel admin compartilha layout, auth guard e padrões de tabela/modal. |
| Sprint 2 | Sem dependência direta; feed é transversal a empreendedoras e voluntárias. |

---

## 10. Fora de escopo (Sprint 4)

- Open Graph / oEmbed fetch server-side para enriquecer preview.
- Comentários ou curtidas nas atualizações.
- Notificações push de nova publicação.
- RSS público anônimo.
- Upload de imagem de capa.

---

## 11. Referências técnicas sugeridas

- Spring Boot 3, Bean Validation (`@URL`, custom validator de domínio).
- React: componente `ExternalLink` reutilizável com `noopener`.
- TanStack Query: query key `['atualizacoes', page]`.
- `date-fns` ou `Intl.RelativeTimeFormat` para datas relativas no feed.
