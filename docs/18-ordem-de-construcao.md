# 18 — Ordem de Construção dos Módulos

Em que ordem construir, começando pelos módulos **mais críticos e reutilizados** (os que os demais dependem). Complementa o faseamento de [12 §9](12-adaptacao-clube-tenis.md) e o MVP de [17](17-mvp.md).

## 1. Todos os módulos (agrupados)

**Transversais / fundação** (sustentam o resto)
- Persistência (ORM/mapper + migrations) · Identidade & Acesso (Auth) · RBAC/Permissões · Auditoria · Configurações/Parâmetros · Notificações

**Cadastros (domínio)**
- Associados (titular) + Dependentes + Categorias · Parceiros · Convidados/Convites · Quadras/Espaços

**Operação (domínio)**
- Eventos → Inscrições → Taxa de evento · Reservas

**Acesso externo / conteúdo**
- Portal (associado/parceiro) · Páginas públicas de divulgação

**Apoio**
- Relatórios/Dashboard · Integrações (sistema financeiro, gateway, catraca)

## 2. Criticidade (quem é usado por quem)

```
Persistência ┐
Auth ────────┤
RBAC ────────┼──> usados por QUASE TODOS   ← mais críticos
Config ──────┤
Auditoria ───┘

Associados ──┬──> Portal, Inscrições, Reservas, Convites, Parceiros   ← hub do domínio
             └─  (tudo que é "de alguém" aponta para o associado)

Notificações ──> Eventos/Inscrições/Reservas (médio)
Eventos ──> Inscrições ──> Taxa/Pagamento
Quadras ──> Reservas
Relatórios/Integrações ──> dependem de todos (por último)
```

## 3. Estratégia: fatia vertical

Os transversais (Auth, RBAC, Config, Persistência) **não são telas que se "usa"** — só provam que funcionam quando um módulo real passa por eles. Por isso a recomendação é a **fatia vertical**: construir o primeiro módulo de domínio de ponta a ponta, introduzindo os transversais como **serviços reutilizáveis do kernel** na medida necessária — em vez de construir camadas horizontais isoladas antes de qualquer funcionalidade.

## 4. Ordem recomendada

1. **Associados** (titular + dependentes + categorias + situação) — 1ª fatia vertical; assenta Persistência, **RBAC em banco**, **Auth**, **Configurações** e **Auditoria** ligada a eventos de domínio.
2. **Portal do associado** — reusa Auth + Associados (acesso externo isolado).
3. **Notificações** (serviço) — pronto para os módulos seguintes consumirem.
4. **Eventos → Inscrições → Taxa/pagamento** — o "coração" do pedido original.
5. **Convidados/Convites** + **Páginas públicas** de divulgação.
6. **Quadras → Reservas**.
7. **Relatórios/Dashboard** e **Integrações** (financeiro, catraca).

> **Por que Associados primeiro:** é o módulo mais simples que exercita a pilha inteira e o mais referenciado pelos demais. Construí-lo é construir os trilhos.

## 5. Estado da implementação

- ✅ **Core do framework** + **módulo Associados** + **Portal** + **Auditoria** + **API (token Bearer)** + **LGPD/acessibilidade** — **MVP completo** no repositório `processamentohtc/sistema-clube`.
- ✅ **Fase 2 em andamento** (passo 4 da ordem acima): módulo **Eventos** (cadastro interno + **divulgação pública**, taxa por perfil, exclusão lógica) e módulo **Inscrições** — **associado logado** (portal, escopo por dono, lista de espera, cancelamento) e **convidado por token** (página pública, sem conta, com LGPD e comprovante); a gestão vê os inscritos e gera o link de convite. O módulo **Pagamentos** cobra a taxa online e confirma a inscrição, por enquanto com **provedor simulado** (só desenvolvimento). Tudo auditado.
- ⏳ Falta na Fase 2: ligar o **provedor de pagamento real** (escolha do clube).
- 🧭 **Antes da Fase 3**, a **fundação evolutiva** (fases E0–E7: entrada hostil, banco substituível, meios de autenticação, Bootstrap local, base para integrar o legado em Delphi 7, verificação automática e preparo para publicar). **Concluída.** O sistema está pronto para ser instalado; falta o clube escolher onde. Plano e situação em `sistema-clube/framework-docs/planejamento.md`.
- ✅ **Fase 3 começou** (passo 6): módulos **Quadras** e **Reservas**. O associado reserva pelo portal; a equipe vê a agenda do dia, reserva por quem ligou, bloqueia horários e cancela com motivo; as regras (antecedência, reservas por pessoa, prazo para cancelar) são ajustáveis pela tela. O banco impede dupla reserva. Faltam as quadras e as regras reais do clube, e avisar quem teve a reserva cancelada (Notificações).
- Depois: mensagens e avisos internos, notificações fora do sistema, páginas públicas ampliadas e Relatórios/Integrações.
