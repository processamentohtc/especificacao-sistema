# 01 — Visão Geral

## 1. O sistema de referência

O **LivreOS** é um ERP open source brasileiro voltado a micro e pequenas empresas (originalmente assistências técnicas e comércio). Ele reúne, em um único sistema web, a gestão de:

- Cadastros (clientes, fornecedores, sócios, empresas)
- Produtos e estoque
- Serviços
- **Ordens de Serviço** (seu núcleo histórico)
- Vendas / PDV e propostas comerciais
- Financeiro (contas a pagar/receber, caixa, conciliação)
- Controle de acesso por papéis e auditoria

Por ser maduro, cobrir um domínio amplo e ter arquitetura bem organizada, ele serve como **excelente modelo de referência** para desenhar um sistema novo — mesmo que o destino (um clube de tênis) seja diferente.

## 2. Stack original (apenas como referência)

| Camada | Tecnologia |
|--------|------------|
| Linguagem | PHP 8.2+ |
| Framework | Laravel 12 |
| Persistência | Banco relacional via ORM Eloquent + migrations |
| Views | Blade + Tailwind CSS |
| Build front | Vite |
| PDF | DomPDF |
| DOCX | PhpWord |
| Autenticação | Sessão (web) + token Bearer (API) |

> A stack do **novo** sistema é uma decisão em aberto (ver [12](12-adaptacao-clube-tenis.md) e [02](02-arquitetura.md)). A referência não obriga a usar Laravel.

## 3. Características arquiteturais que valem a pena herdar

1. **Camada de serviços** para a lógica de negócio (não deixar regra no controller).
2. **RBAC próprio** (papéis + permissões granulares) com conceito de "acesso operacional".
3. **Extensibilidade por plugins** via hooks (actions/filters) — permite adicionar recursos sem tocar no núcleo.
4. **API REST** com envelope JSON padronizado — habilita app móvel e portais.
5. **Acesso externo controlado**: portal para usuários externos e **links públicos por token** (sem login).
6. **Auditoria** de ações sensíveis (login, acesso a dados de clientes, cancelamentos/exclusões, financeiro).
7. **Multi-empresa / multi-tenant** como base para isolamento.

## 4. Propósito do estudo para o clube de tênis

O clube **não** é uma assistência técnica. Mas vários blocos do LivreOS se traduzem quase diretamente para a realidade de um clube:

| Conceito no LivreOS | Equivalente no clube de tênis |
|---------------------|-------------------------------|
| Cliente | **Associado** / parceiro / convidado |
| Portal do cliente | **Portal do associado** (área externa) |
| Ordem de Serviço | **Inscrição em evento** / reserva / solicitação |
| Produto / Serviço | **Evento**, aula, mensalidade, item de bar/loja |
| Pedido de venda / PDV | Venda de ingressos/itens, cobrança de inscrição |
| Contas a receber | Mensalidades, taxas de inscrição, cobranças |
| Papéis e permissões | Diretoria, funcionários, professores, associados |
| Acesso público por token | Página de inscrição aberta a convidados |

O detalhamento desse mapeamento está em [12 — Adaptação para o clube de tênis](12-adaptacao-clube-tenis.md).

## 5. O que este sistema **não** é

- Não é um clone a ser copiado.
- Não é a stack obrigatória do novo sistema.
- Não é um produto a revender: o foco é uso interno + acesso externo dos associados/parceiros/convidados.

## 6. Dimensão do sistema de referência (para calibrar expectativas)

Para dar noção do escopo coberto pelo modelo:

- **~70 entidades** de domínio (modelos de dados).
- **~160 evoluções de esquema** (migrations), sinal de um domínio detalhado e maduro.
- Dezenas de telas organizadas por módulo.
- API REST com cobertura dos principais recursos.
- Sistema de plugins com vários plugins oficiais (portal do cliente, PDV, compras, impressão térmica, etc.).

O clube usará **um recorte** disso, acrescido das funcionalidades próprias de clube (eventos e inscrições).
