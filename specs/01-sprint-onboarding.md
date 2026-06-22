# Sprint 1 — Onboarding e Classe Invisível

**Sistema:** Espalhadeiras do Bem  
**Versão do documento:** 1.0  
**Escopo:** Cadastro inicial de usuárias, cálculo de maturidade do negócio e proteção de dados para perfis com tag *Classe Invisível*.

---

## 1. Visão geral

A Sprint 1 estabelece a base de identidade e perfil do sistema. Duas personas principais entram pelo onboarding:

| Persona | Descrição |
|---------|-----------|
| **Empreendedora** | Mulher em situação de vulnerabilidade que desenvolve ou deseja desenvolver um negócio (artesanato, serviços, produtos etc.). |
| **Voluntária** | Mulher que oferece apoio (mentoria, capacitação, rede) às empreendedoras. |

Um subconjunto de empreendedoras recebe a tag **`CLASSE_INVISIVEL`**, indicando risco elevado (ex.: vítimas de violência doméstica ou perseguição). Para esses perfis, **nomes reais, contatos e identificadores sensíveis nunca devem ser expostos** fora de camadas estritamente autorizadas.

---

## 2. Casos de uso — Registro de usuárias

### 2.1 UC-01 — Registro de Empreendedora

| Campo | Valor |
|-------|-------|
| **Ator principal** | Visitante (futura empreendedora) |
| **Pré-condições** | E-mail ou telefone ainda não cadastrado; termos de uso aceitos. |
| **Fluxo principal** | 1. Informa dados básicos (nome, e-mail, telefone, senha). 2. Informa dados do negócio (nome fantasia, descrição, tempo de atividade, faturamento estimado, formalização). 3. Responde questionário de maturidade (ver §3). 4. Sistema calcula score e nível de maturidade. 5. Opcionalmente, marca interesse em *Classe Invisível* ou é encaminhada por parceira (ONG). 6. Sistema cria conta, perfil de empreendedora e registro de negócio. 7. Envia e-mail/SMS de confirmação. |
| **Fluxo alternativo — Classe Invisível** | Se `requerProtecaoIdentidade = true` ou validação por parceira: sistema gera **alias público** (ex.: `Espalhadora-7F3A`), aplica mascaramento (§4) e registra auditoria de acesso. |
| **Pós-condições** | Usuária autenticável; perfil `ROLE_EMPREENDEDORA` ativo; negócio associado com nível de maturidade persistido. |
| **Regras** | Senha conforme política (mín. 8 caracteres, complexidade); CPF/documento armazenado criptografado; e-mail único. |

**Dados mínimos de entrada**

```json
{
  "nomeCompleto": "string",
  "email": "string",
  "telefone": "string",
  "senha": "string",
  "negocio": {
    "nomeFantasia": "string",
    "descricao": "string",
    "mesesAtividade": "integer",
    "faturamentoMensalEstimado": "decimal",
    "formalizado": "boolean",
    "categoria": "ARTESANATO | SERVICOS | ALIMENTOS | OUTROS"
  },
  "questionarioMaturidade": {
    "temPlanoNegocio": "boolean",
    "vendeRegularmente": "boolean",
    "temRedesSociaisNegocio": "boolean",
    "temControleFinanceiro": "boolean",
    "participouCapacitacao": "boolean"
  },
  "requerProtecaoIdentidade": "boolean"
}
```

---

### 2.2 UC-02 — Registro de Voluntária

| Campo | Valor |
|-------|-------|
| **Ator principal** | Visitante (futura voluntária) |
| **Pré-condições** | E-mail não cadastrado; aceite de código de conduta. |
| **Fluxo principal** | 1. Informa dados básicos (nome, e-mail, telefone, senha). 2. Informa áreas de atuação (mentoria, jurídico, marketing, financeiro etc.). 3. Informa disponibilidade (horas/semana, modalidade). 4. Sistema cria conta e perfil `ROLE_VOLUNTARIA`. 5. Conta inicia em status `PENDENTE_APROVACAO` até validação manual ou por parceira. 6. Envia confirmação de cadastro. |
| **Pós-condições** | Voluntária cadastrada; **não** visualiza dados sensíveis de *Classe Invisível* até match autorizado e com mascaramento ativo. |
| **Regras** | Voluntária aprovada recebe role `ROLE_VOLUNTARIA`; sem aprovação, acesso limitado ao próprio perfil. |

**Dados mínimos de entrada**

```json
{
  "nomeCompleto": "string",
  "email": "string",
  "telefone": "string",
  "senha": "string",
  "areasAtuacao": ["MENTORIA", "MARKETING", "JURIDICO"],
  "disponibilidadeHorasSemana": "integer",
  "modalidade": "ONLINE | PRESENCIAL | AMBAS"
}
```

---

### 2.3 UC-03 — Login e recuperação de senha

| Campo | Valor |
|-------|-------|
| **Atores** | Empreendedora, Voluntária |
| **Fluxo** | Autenticação por e-mail + senha (JWT); refresh token; recuperação via link temporário (expira em 30 min). |
| **Regra Classe Invisível** | Respostas de API de perfil público/intermediário **nunca** incluem `nomeCompleto`, `email`, `telefone` ou documento. |

---

### 2.4 UC-04 — Atribuição da tag Classe Invisível (pós-registro)

| Campo | Valor |
|-------|-------|
| **Atores** | Administradora, Parceira (ONG) |
| **Fluxo** | 1. Valida elegibilidade (critério operacional definido pela ONG). 2. Aplica tag `CLASSE_INVISIVEL`. 3. Gera ou confirma alias público. 4. Registra evento em `auditoria_acesso`. |
| **Efeito** | Retroativamente, todas as consultas externas passam a usar projeção mascarada (§4). |

---

## 3. Regra de negócio — Cálculo de maturidade do negócio

A maturidade é um indicador **0–100** derivado de dados objetivos do negócio e do questionário. Serve para segmentação de trilhas de capacitação e matching com voluntárias.

### 3.1 Dimensões e pesos

| Dimensão | Peso | Critério | Pontuação (0–100 por dimensão) |
|----------|------|----------|--------------------------------|
| **Tempo de atividade** | 20% | `mesesAtividade` | 0–6 meses → 20; 7–12 → 40; 13–24 → 70; >24 → 100 |
| **Formalização** | 15% | `formalizado` | false → 0; true → 100 |
| **Faturamento** | 25% | `faturamentoMensalEstimado` (R$) | 0 → 0; 1–500 → 25; 501–1500 → 50; 1501–3000 → 75; >3000 → 100 |
| **Questionário** | 40% | 5 perguntas booleanas | Cada `true` = 20 pontos (máx. 100) |

### 3.2 Fórmula

```
scoreMaturidade = round(
  (ptsTempo      * 0.20) +
  (ptsFormal     * 0.15) +
  (ptsFaturamento * 0.25) +
  (ptsQuestionario * 0.40)
)
```

Onde `ptsQuestionario = (q1 + q2 + q3 + q4 + q5) * 20`, com cada `qi ∈ {0,1}`.

### 3.3 Níveis (faixas)

| Nível | Faixa de score | Significado operacional |
|-------|----------------|-------------------------|
| `SEMENTE` | 0–24 | Ideação ou início; foco em planejamento básico. |
| `BROTO` | 25–49 | Primeiras vendas; necessita estrutura mínima. |
| `FLOR` | 50–74 | Operação recorrente; pronta para escala moderada. |
| `FRUTO` | 75–100 | Negócio consolidado; mentoria avançada. |

### 3.4 Regras adicionais

- Score recalculado **somente** quando dados de negócio ou questionário são alterados (evento explícito ou job assíncrono).
- Histórico de scores mantido em `negocio_maturidade_historico` para auditoria de evolução.
- Empreendedoras `CLASSE_INVISIVEL` seguem a **mesma fórmula**; mascaramento não altera o score, apenas a exposição de metadados identificáveis no nome do negócio (usar alias do negócio se necessário).

---

## 4. Mascaramento de dados — Classe Invisível

### 4.1 Princípios

1. **Separação de camadas:** dados identificáveis (`PII`) residem em tabelas/colunas com acesso restrito; projeções públicas usam DTOs mascarados.
2. **Deny by default:** qualquer endpoint que não esteja na whitelist de roles autorizadas retorna apenas alias e dados não identificáveis.
3. **Sem vazamento em logs:** logs de aplicação, APM e erros **não** registram nome, e-mail, telefone ou documento de perfis `CLASSE_INVISIVEL`; usar `usuarioId` + alias.
4. **Sem vazamento em URLs:** IDs expostos devem ser UUID opacos; proibido e-mail ou nome em path/query.

### 4.2 Matriz de exposição por role

| Campo | Própria usuária | Admin / ONG autorizada | Voluntária (match ativo) | Voluntária (sem match) | API pública / listagens |
|-------|-----------------|------------------------|--------------------------|------------------------|-------------------------|
| `nomeCompleto` | Sim (tela segura) | Sim (auditado) | **Não** — usar alias | **Não** | **Não** |
| `email` | Sim | Sim (auditado) | **Não** — canal interno | **Não** | **Não** |
| `telefone` | Sim | Sim (auditado) | **Não** — mensageria proxy | **Não** | **Não** |
| `documento` | Sim | Sim (auditado) | **Nunca** | **Nunca** | **Nunca** |
| `aliasPublico` | Sim | Sim | Sim | Sim (se listagem permitida) | Sim |
| `nomeFantasiaNegocio` | Sim | Sim | Alias ou nome fantasia **sem** referência pessoal | Mascarado | Alias do negócio |
| Score / nível maturidade | Sim | Sim | Sim | **Não** (sem match) | **Não** |

### 4.3 Transformações obrigatórias

| Dado original | Projeção mascarada | Exemplo |
|---------------|-------------------|---------|
| Nome completo | `aliasPublico` | `Maria Silva` → `Espalhadora-7F3A` |
| E-mail | omitido ou hash irreversível interno | — |
| Telefone | omitido; contato via `CanalProxy` (Sprint futura) | `(11) 98765-4321` → omitido |
| Nome fantasia com PII | substituir por `negocioAlias` | `Doces da Maria` → `Negocio-7F3A` |
| Endereço completo | apenas cidade/UF (opcional) | omitir logradouro e CEP |

### 4.4 Implementação técnica (Spring Boot)

- Entidade JPA `Usuario` com `@JsonView` ou mappers dedicados: `UsuarioPublicoDTO`, `UsuarioProtegidoDTO`, `UsuarioAdminDTO`.
- Filtro `@PreAuthorize` + aspecto `ClasseInvisivelMaskingAspect` aplicado em controllers de leitura.
- Consultas nativas/JPQL que unem usuário + negócio devem usar **views SQL** (`vw_usuario_publico`) sem colunas PII para listagens.
- Toda leitura de PII por admin/ONG gera registro em `auditoria_acesso` (quem, quando, qual campo, motivo).

### 4.5 Violações (resposta da API)

- Tentativa de acessar PII sem role: **403 Forbidden** (corpo genérico, sem ecoar dado sensível).
- Serialização acidental detectada em testes: build falha (testes de contrato obrigatórios).

---

## 5. Endpoints RESTful (Spring Boot)

**Base URL:** `/api/v1`  
**Autenticação:** Bearer JWT (exceto registro e login).

### 5.1 Autenticação e registro

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `POST` | `/auth/registro/empreendedora` | UC-01 | Público |
| `POST` | `/auth/registro/voluntaria` | UC-02 | Público |
| `POST` | `/auth/login` | Login | Público |
| `POST` | `/auth/refresh` | Renovar token | Refresh token |
| `POST` | `/auth/recuperar-senha` | Solicitar reset | Público |
| `POST` | `/auth/redefinir-senha` | Concluir reset | Token reset |

### 5.2 Perfil e negócio

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/usuarios/me` | Perfil da usuária logada (PII permitido para si) | JWT |
| `PATCH` | `/usuarios/me` | Atualizar dados básicos | JWT |
| `GET` | `/usuarios/{id}` | Perfil de terceiro (**projeção mascarada** conforme role) | JWT + autorização |
| `GET` | `/empreendedoras/{id}/negocio` | Dados do negócio + maturidade | JWT + autorização |
| `PUT` | `/empreendedoras/me/negocio` | Atualizar negócio; dispara recálculo maturidade | JWT `ROLE_EMPREENDEDORA` |
| `GET` | `/empreendedoras/me/maturidade` | Score atual e histórico resumido | JWT `ROLE_EMPREENDEDORA` |

### 5.3 Classe Invisível e administração

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `POST` | `/admin/usuarios/{id}/tags/classe-invisivel` | UC-04 — aplicar tag | `ROLE_ADMIN`, `ROLE_PARCEIRA_ONG` |
| `DELETE` | `/admin/usuarios/{id}/tags/classe-invisivel` | Remover tag (caso excepcional, auditado) | `ROLE_ADMIN` |
| `GET` | `/admin/usuarios/{id}/pii` | PII completo | `ROLE_ADMIN`, `ROLE_PARCEIRA_ONG` + auditoria |

### 5.4 Voluntárias

| Método | Path | Descrição | Auth |
|--------|------|-----------|------|
| `GET` | `/voluntarias/me` | Perfil da voluntária | JWT `ROLE_VOLUNTARIA` |
| `PATCH` | `/admin/voluntarias/{id}/aprovacao` | Aprovar/rejeitar cadastro | `ROLE_ADMIN` |

### 5.5 Exemplos de resposta

**GET `/usuarios/{id}` — observador sem privilégio, alvo `CLASSE_INVISIVEL`:**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "aliasPublico": "Espalhadora-7F3A",
  "tipoPerfil": "EMPREENDEDORA",
  "tags": ["CLASSE_INVISIVEL"],
  "negocio": {
    "aliasPublico": "Negocio-7F3A",
    "categoria": "ARTESANATO",
    "nivelMaturidade": "BROTO"
  }
}
```

**GET `/empreendedoras/me/maturidade` — própria usuária:**

```json
{
  "score": 42,
  "nivel": "BROTO",
  "calculadoEm": "2026-06-21T14:30:00Z",
  "dimensoes": {
    "tempoAtividade": 40,
    "formalizacao": 0,
    "faturamento": 25,
    "questionario": 60
  }
}
```

---

## 6. Modelo de dados relacional

Diagrama simplificado:

```
usuario ──┬── perfil_empreendedora ── negocio ── negocio_maturidade_historico
          ├── perfil_voluntaria
          ├── usuario_tag
          └── auditoria_acesso
```

### 6.1 Tabela `usuario`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `email` | VARCHAR(255) UNIQUE NOT NULL | |
| `senha_hash` | VARCHAR(255) NOT NULL | bcrypt/argon2 |
| `nome_completo` | VARCHAR(255) NOT NULL | PII |
| `telefone` | VARCHAR(20) | PII |
| `documento_criptografado` | BYTEA | PII; AES-256 |
| `alias_publico` | VARCHAR(50) UNIQUE | Obrigatório se tag Classe Invisível |
| `tipo_perfil` | ENUM('EMPREENDEDORA','VOLUNTARIA') NOT NULL | |
| `status` | ENUM('ATIVO','PENDENTE_APROVACAO','INATIVO') | |
| `criado_em` | TIMESTAMPTZ | |
| `atualizado_em` | TIMESTAMPTZ | |

### 6.2 Tabela `usuario_tag`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `usuario_id` | UUID FK → usuario | |
| `tag` | VARCHAR(50) | ex.: `CLASSE_INVISIVEL` |
| `aplicada_por` | UUID FK → usuario | admin/parceira |
| `aplicada_em` | TIMESTAMPTZ | |
| PK composta | `(usuario_id, tag)` | |

### 6.3 Tabela `perfil_empreendedora`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `usuario_id` | UUID PK/FK → usuario | |
| `requer_protecao_identidade` | BOOLEAN DEFAULT false | |
| `questionario_json` | JSONB | respostas UC-01 |

### 6.4 Tabela `negocio`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `empreendedora_id` | UUID FK → usuario UNIQUE | |
| `nome_fantasia` | VARCHAR(255) | pode ser mascarado na projeção |
| `alias_publico` | VARCHAR(50) | para Classe Invisível |
| `descricao` | TEXT | |
| `meses_atividade` | INT | |
| `faturamento_mensal_estimado` | DECIMAL(12,2) | |
| `formalizado` | BOOLEAN | |
| `categoria` | VARCHAR(50) | |
| `score_maturidade` | INT | 0–100 |
| `nivel_maturidade` | VARCHAR(20) | SEMENTE…FRUTO |
| `calculado_em` | TIMESTAMPTZ | |

### 6.5 Tabela `negocio_maturidade_historico`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `negocio_id` | UUID FK → negocio | |
| `score` | INT | |
| `nivel` | VARCHAR(20) | |
| `dimensoes_json` | JSONB | snapshot das quatro dimensões |
| `registrado_em` | TIMESTAMPTZ | |

### 6.6 Tabela `perfil_voluntaria`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `usuario_id` | UUID PK/FK → usuario | |
| `areas_atuacao` | JSONB | array de strings |
| `disponibilidade_horas_semana` | INT | |
| `modalidade` | VARCHAR(20) | |
| `aprovada_em` | TIMESTAMPTZ NULL | |

### 6.7 Tabela `auditoria_acesso`

| Coluna | Tipo | Observação |
|--------|------|------------|
| `id` | UUID PK | |
| `ator_id` | UUID FK → usuario | quem acessou |
| `alvo_usuario_id` | UUID FK → usuario | |
| `acao` | VARCHAR(50) | ex.: `LEITURA_PII` |
| `campos_acessados` | JSONB | |
| `motivo` | TEXT | |
| `ip_origem` | VARCHAR(45) | |
| `registrado_em` | TIMESTAMPTZ | |

### 6.8 View `vw_usuario_publico` (somente leitura)

Colunas permitidas em listagens: `id`, `alias_publico`, `tipo_perfil`, `tags` (sem PII), `negocio.alias_publico`, `negocio.categoria`, `negocio.nivel_maturidade` (omitir se política exigir).

---

## 7. Critérios de aceite da Sprint 1

- [ ] Empreendedora e voluntária concluem registro via API com validação de entrada.
- [ ] Score e nível de maturidade calculados conforme §3 e persistidos com histórico.
- [ ] Tag `CLASSE_INVISIVEL` aplicável pós-registro; alias gerado automaticamente.
- [ ] Nenhum endpoint público ou de voluntária sem match retorna PII de perfis protegidos (testes de contrato).
- [ ] Acesso admin a PII registrado em `auditoria_acesso`.
- [ ] Documentação OpenAPI publicada em `/v3/api-docs`.

---

## 8. Fora de escopo (Sprint 1)

- Matching empreendedora ↔ voluntária.
- Mensageria proxy (chat/e-mail anonimizado).
- Pagamentos, catálogo de produtos e trilhas de capacitação completas.
- App mobile nativo (apenas API REST).

---

## 9. Referências técnicas sugeridas

- Spring Boot 3.x, Spring Security 6, Spring Data JPA.
- PostgreSQL 15+ (JSONB, ENUM ou CHECK constraints).
- MapStruct para mapeamento entidade → DTO mascarado.
- Testcontainers para testes de integração de mascaramento.
