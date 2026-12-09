# 17 — MVP (primeiro recorte a construir)

Define **o que construir primeiro** sobre o framework próprio ([16](16-framework-proprio.md)), seguindo os requisitos ([11](11-requisitos.md)) e a adaptação ao clube ([12](12-adaptacao-clube-tenis.md)).

> Princípio do MVP: entregar **a espinha dorsal funcionando de ponta a ponta** — um associado real, pagando mensalidade real, com acesso externo real e **auditoria de tudo** — antes de abrir o leque de funcionalidades. Fundação sólida primeiro; funcionalidades em cima dela.

## 1. Objetivo do MVP

Colocar no ar, para uso real da secretaria e dos associados:

1. **Cadastro de associados** (titulares + dependentes + categorias + situação).
2. **Portal do associado** (acesso externo autenticado, privado e isolado).
3. **RBAC central** com papéis semeados.
4. **Auditoria obrigatória** funcionando em tudo.
5. Experiência (acessibilidade + feedback) e **LGPD mínimo** desde o primeiro dia.

> **Mensalidades/financeiro ficam de fora**: esse controle já é feito pela empresa em **outro sistema e pelo banco**. O nosso sistema não reconstrói cobrança recorrente; no futuro, apenas **integra** (consulta a situação, ver [13 §13 do doc 16](16-framework-proprio.md)).

Tudo isso **já sobre o framework próprio**, que é entregue junto (é o item 0).

## 2. Escopo do MVP

### 2.0 Fundação (framework) — pré-requisito
- Kernel: container (PSR-11), pipeline HTTP (PSR-7/15), router, config data-driven.
- Autenticação (sessão + **token Bearer para API** ✅), **RBAC central**, **negar por padrão**.
- **Auditoria automática** via eventos, em banco separado.
- Migrations, Unit of Work, fila de jobs, log, cache, envio de e-mail.
- Layout base acessível (Twig), componentes de UI, feedback de estado.
- `framework-docs/` iniciado (guia + convenções + ADRs).

### 2.1 Módulo Associados
- **Titular**: dados pessoais, documento, contato, categoria, **situação** (ativo/inadimplente/suspenso).
- **Dependentes** vinculados ao titular.
- **Categorias de associação** (data-driven: nome, regras, valor).
- Consentimento LGPD no cadastro.

### 2.2 Portal do associado (acesso externo)
- Login próprio (externo, **sem** acesso operacional).
- Ver **seus** dados cadastrais e **dependentes**.
- Escopo por dono: jamais vê dado de terceiros nem telas internas.
- Responsivo e acessível (celular em primeiro lugar).
- *(A situação das mensalidades já tem tela no portal e na ficha, com um simulador. A ligação com o sistema financeiro atual aguarda decisão do clube.)*

### 2.3 Administração
- **Usuários, papéis e permissões** (motor central), com papéis semeados: **Administrador, Secretaria, Associado (portal)**.
- **Auditoria**: tela de consulta com a **descrição legível** (ver [15](15-auditoria.md)).
- **Configurações**: categorias, numeração, parâmetros.

## 3. Fora do MVP (próximas fases)

| Fase | Entrega | Observação |
|------|---------|------------|
| **—** | **Mensalidades / financeiro** | **não será construído**; permanece no sistema atual + banco. Só **integração** de consulta no futuro |
| **Fase 2** | **Eventos + Inscrições** (associado logado e **convidado por token**) + **gateway de pagamento online** (taxa de evento) | é o "coração" do pedido original; **em andamento** — **Eventos ✅**, **Inscrição do associado logado ✅** e **Inscrição de convidado por token ✅** (link público, sem conta, com LGPD e comprovante); **pagamento online** pronto com provedor simulado — falta ligar o **provedor real** |
| **Fase 2** | **Páginas públicas** de divulgação de eventos/informativos | depende do módulo Eventos |
| **Fase 3** | **Reservas de quadra/espaço** (calendário, anti-conflito, regras por categoria) | ✅ feito, menos regras por categoria e convidados; quadras e regras reais à espera do clube |
| **Fase 3** | **Mensagens e avisos internos** (como e-mails internos, não chat; ver [04 §5.4](04-modulos.md)) | pede cadastro de setores e responsáveis |
| **Fase 3** | **Notificações** push e WhatsApp (no MVP, só e-mail e internas básicas) | |
| **Fase 4** | **API pública completa** + app do associado + integrações (catraca, **sistema financeiro**) | API-first já previsto no framework |

> **Decisão em aberto:** se o clube quiser **priorizar eventos/convidados** (o pedido original) e enxugar o financeiro no primeiro corte, dá para antecipar parte da Fase 2 para o MVP. O recorte acima prioriza a **fundação + associados + mensalidades** por ser a base de tudo o mais.

## 4. Entidades do MVP (recorte de [05](05-modelo-de-dados.md)/[12](12-adaptacao-clube-tenis.md))

```mermaid
erDiagram
    ASSOCIADO ||--o{ DEPENDENTE : tem
    ASSOCIADO }o--|| CATEGORIA_ASSOCIACAO : pertence
    USUARIO }o--o| ASSOCIADO : "portal"
    USUARIO }o--o{ PAPEL : tem
    PAPEL }o--o{ PERMISSAO : concede
```

Entidades: **Associado, Dependente, CategoriaAssociacao, Usuario, Papel, Permissao** — mais a trilha de **Auditoria** (banco separado).

## 5. Telas do MVP

**Internas:** login; dashboard; lista e ficha de associado (com dependentes); categorias; usuários/papéis/permissões; consulta de auditoria; configurações.
**Portal (externo):** login; painel do associado; meus dados e dependentes.

## 6. Critérios de pronto do MVP (Definition of Done)

- [x] Framework rodando com kernel, RBAC central e **auditoria automática**.
- [x] Associado + dependentes + categorias cadastráveis.
- [x] Portal do associado funcional, **isolado** e com escopo por dono *(responsividade mobile a refinar nas telas)*.
- [x] Papéis e permissões **semeados** por migration/seed.
- [x] Auditoria registrando tudo (acessos + eventos de domínio) **em banco separado e imutável**, com descrição legível e tela de consulta.
- [x] Acessibilidade: baseline no layout (skip-link, foco visível, `prefers-reduced-motion`, rótulos, `role="alert"`) *(QA tela a tela segue como refinamento)*.
- [x] LGPD mínimo: consentimento no cadastro, página de política, exportação de dados (portal + admin) e exclusão lógica.
- [x] Testes automatizados dos fluxos críticos (cadastro de associado, autorização de área, acesso ao portal).
- [x] `framework-docs/` com guia de início e convenções.

## 7. Próximos passos sugeridos

1. Criar o **repositório do sistema** (separado desta especificação) e o esqueleto do framework (`src/Kernel`, `composer.json`, bibliotecas da [§11 do doc 16](16-framework-proprio.md)). ✅
2. Subir o **kernel + auth + RBAC + auditoria** (a fundação) com um módulo "olá mundo". ✅
3. Implementar o **módulo Associados** (cadastro + categorias + dependentes + **edição/exclusão**) ✅, depois o **Portal** ✅.
4. Fechar o MVP pela Definition of Done ✅ e partir para a **Fase 2 (Eventos/Inscrições/Convidados)** — **em andamento**: **Eventos ✅**, **Inscrição do associado logado ✅** e **Inscrição de convidado por token ✅**; **pagamento online** com provedor simulado ✅; falta o provedor real.

> **Estado:** itens 1–2, o **módulo Associados completo** (cadastro, edição e **exclusão lógica**) e o **Portal do associado** (item 3) estão **feitos** no repositório `processamentohtc/sistema-clube` (23 testes). O portal é externo, **isolado** da área interna (separação por *acesso operacional*) e com **escopo por dono**; a exclusão é **lógica** (preserva histórico e auditoria). A **auditoria** já está em **banco separado e imutável**, com descrição legível e tela de consulta ([15](15-auditoria.md)). Há também **API de integração** com **token Bearer** (`/api/v1/associados`), autorização pelo mesmo RBAC e respostas JSON — a fundação da integração futura ([16](16-framework-proprio.md)). O **mínimo de LGPD** está feito (consentimento no cadastro, página pública de privacidade, exportação de dados pelo associado e pela administração, exclusão lógica) sobre um layout com **baseline de acessibilidade** (skip-link, foco visível, reduced-motion). **O MVP está completo**, tudo verificado de ponta a ponta. Com ele fechado, a **Fase 2 está em andamento**: o módulo **Eventos** (cadastro + **divulgação pública**, taxa por perfil, exclusão lógica) e o módulo **Inscrições** — o **associado logado** se inscreve pelo portal (escopo por dono; pendente/confirmada/lista de espera; cancelamento) **e o convidado se inscreve por link público por token** (sem conta, com consentimento LGPD e comprovante — doc [10](10-acesso-externo.md) §4); a equipe inscreve quem ligou, confirma quem pagou no balcão, chama da lista de espera, cancela com motivo e gera o link — já estão no ar, auditados e testados. O **pagamento online** da taxa também está construído: ao ser confirmado, a inscrição pendente vira confirmada. Funciona com um **provedor simulado**, aceito só em desenvolvimento; falta o clube escolher o provedor real. Refinamentos (auditoria assíncrona, QA de acessibilidade tela a tela) seguem em paralelo. Ordem completa em [18](18-ordem-de-construcao.md).
