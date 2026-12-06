# 17 — MVP (primeiro recorte a construir)

Define **o que construir primeiro** sobre o framework próprio ([16](16-framework-proprio.md)), seguindo os requisitos ([11](11-requisitos.md)) e a adaptação ao clube ([12](12-adaptacao-clube-tenis.md)).

> Princípio do MVP: entregar **a espinha dorsal funcionando de ponta a ponta** — um associado real, pagando mensalidade real, com acesso externo real e **auditoria de tudo** — antes de abrir o leque de funcionalidades. Fundação sólida primeiro; funcionalidades em cima dela.

## 1. Objetivo do MVP

Colocar no ar, para uso real da secretaria e dos associados:

1. **Cadastro de associados** (titulares + dependentes + categorias + situação).
2. **Mensalidades** recorrentes com recebimento e controle de inadimplência.
3. **Portal do associado** (acesso externo autenticado, privado e isolado).
4. **RBAC central** com papéis semeados.
5. **Auditoria obrigatória** funcionando em tudo.
6. Experiência (acessibilidade + feedback) e **LGPD mínimo** desde o primeiro dia.

Tudo isso **já sobre o framework próprio**, que é entregue junto (é o item 0).

## 2. Escopo do MVP

### 2.0 Fundação (framework) — pré-requisito
- Kernel: container (PSR-11), pipeline HTTP (PSR-7/15), router, config data-driven.
- Autenticação (sessão + token), **RBAC central**, **negar por padrão**.
- **Auditoria automática** via eventos, em banco separado.
- Migrations, Unit of Work, fila de jobs, log, cache, envio de e-mail.
- Layout base acessível (Twig), componentes de UI, feedback de estado.
- `framework-docs/` iniciado (guia + convenções + ADRs).

### 2.1 Módulo Associados
- **Titular**: dados pessoais, documento, contato, categoria, **situação** (ativo/inadimplente/suspenso).
- **Dependentes** vinculados ao titular.
- **Categorias de associação** (data-driven: nome, regras, valor).
- Consentimento LGPD no cadastro.

### 2.2 Módulo Financeiro (mínimo)
- **Mensalidade recorrente** por associado/categoria (tarefa agendada gera a cobrança do mês).
- **Cobrança** (conta a receber) com vencimento e status.
- **Recebimento/baixa** manual (PIX, dinheiro) pela secretaria/financeiro.
- **Inadimplência**: vencido muda a **situação** do associado e reflete no acesso.
- Plano de contas/centro de custo em versão simples (classificação básica).

### 2.3 Portal do associado (acesso externo)
- Login próprio (externo, **sem** acesso operacional).
- Ver **seus** dados, **dependentes**, **mensalidades** (pagas/em aberto) e **comprovantes**.
- Escopo por dono: jamais vê dado de terceiros nem telas internas.
- Responsivo e acessível (celular em primeiro lugar).

### 2.4 Administração
- **Usuários, papéis e permissões** (motor central), com papéis semeados: **Administrador, Secretaria, Financeiro, Associado (portal)**.
- **Auditoria**: tela de consulta com a **descrição legível** (ver [15](15-auditoria.md)).
- **Configurações**: categorias, valores, numeração, parâmetros.

## 3. Fora do MVP (próximas fases)

| Fase | Entrega | Observação |
|------|---------|------------|
| **Fase 2** | **Eventos + Inscrições** (associado logado e **convidado por token**) + **gateway de pagamento online** | é o "coração" do pedido original; vem logo após a fundação |
| **Fase 2** | **Páginas públicas** de divulgação de eventos/informativos | depende do módulo Eventos |
| **Fase 3** | **Reservas de quadra/espaço** (calendário, anti-conflito, regras por categoria) | |
| **Fase 3** | **Notificações** push e WhatsApp (no MVP, só e-mail e internas básicas) | |
| **Fase 4** | **API pública completa** + app do associado + integrações (catraca, sistema externo) | API-first já previsto no framework |

> **Decisão em aberto:** se o clube quiser **priorizar eventos/convidados** (o pedido original) e enxugar o financeiro no primeiro corte, dá para antecipar parte da Fase 2 para o MVP. O recorte acima prioriza a **fundação + associados + mensalidades** por ser a base de tudo o mais.

## 4. Entidades do MVP (recorte de [05](05-modelo-de-dados.md)/[12](12-adaptacao-clube-tenis.md))

```mermaid
erDiagram
    ASSOCIADO ||--o{ DEPENDENTE : tem
    ASSOCIADO }o--|| CATEGORIA_ASSOCIACAO : pertence
    ASSOCIADO ||--o{ MENSALIDADE : deve
    MENSALIDADE ||--o{ COBRANCA : "gera"
    COBRANCA ||--o{ BAIXA : "quitada por"
    USUARIO }o--o| ASSOCIADO : "portal"
    USUARIO }o--o{ PAPEL : tem
    PAPEL }o--o{ PERMISSAO : concede
```

Entidades: **Associado, Dependente, CategoriaAssociacao, Mensalidade, Cobranca, Baixa, Usuario, Papel, Permissao** — mais a trilha de **Auditoria** (banco separado).

## 5. Telas do MVP

**Internas:** login; dashboard; lista e ficha de associado (com dependentes); categorias; geração/consulta de mensalidades; recebimento/baixa; usuários/papéis/permissões; consulta de auditoria; configurações.
**Portal (externo):** login; painel do associado; minhas mensalidades + comprovante; meus dados e dependentes.

## 6. Critérios de pronto do MVP (Definition of Done)

- [ ] Framework rodando com kernel, RBAC central e **auditoria automática**.
- [ ] Associado + dependentes + categorias cadastráveis.
- [ ] Mensalidade recorrente gerada, recebida e com inadimplência refletida na situação.
- [ ] Portal do associado funcional, **isolado** e acessível no celular.
- [ ] Papéis e permissões **semeados** por migration/seed.
- [ ] Auditoria registrando tudo, com descrição legível.
- [ ] Acessibilidade (WCAG AA) e feedback de estado verificados nas telas.
- [ ] LGPD mínimo (consentimento, política, exclusão/exportação).
- [ ] Testes automatizados dos fluxos críticos (cadastro, mensalidade, acesso ao portal).
- [ ] `framework-docs/` com guia de início e convenções.

## 7. Próximos passos sugeridos

1. Criar o **repositório do sistema** (separado desta especificação) e o esqueleto do framework (`src/Kernel`, `composer.json`, bibliotecas da [§11 do doc 16](16-framework-proprio.md)).
2. Subir o **kernel + auth + RBAC + auditoria** (a fundação) com um módulo "olá mundo".
3. Implementar o **módulo Associados**, depois o **Financeiro mínimo**, depois o **Portal**.
4. Fechar o MVP pela Definition of Done e partir para a **Fase 2 (Eventos/Inscrições/Convidados)**.
