# 07 — Inventário de Telas

Telas do sistema de referência, por módulo, descritas por **propósito, conteúdo e ações**. Não é o HTML/Blade original — é o requisito de interface.

> Padrão recorrente de CRUD: **Listagem** (busca, filtros, ordenação, paginação, ações em linha), **Formulário** (criar/editar com validação) e **Detalhe** (visualização + ações). Onde isso se aplica, descreve-se só o que é específico.

## 1. Autenticação e base
- **Login**: e-mail/senha; proteção contra força bruta.
- **Layout base**: cabeçalho (usuário, notificações, busca) + menu lateral por módulo + área de conteúdo.
- **Dashboard**: cartões de indicadores e atalhos; dados injetáveis por módulo.
- **Ajuda**: central de ajuda/onboarding.

## 2. Cadastros
- **Clientes**: listagem com filtro por tipo de pessoa/nome/documento; formulário com dados pessoais/comerciais, endereços e contatos (múltiplos); detalhe com histórico (OS, títulos) e seção de portal.
- **Fornecedores**: listagem/CRUD (contatos marcados como fornecedor).
- **Grupos econômicos**: CRUD; associação de clientes.
- **Sócios**: dados do quadro societário ligados ao cliente.

## 3. Catálogo e estoque
- **Produtos**: listagem (busca por nome/SKU/categoria, ordenação); formulário com preços, variações, composição, fornecedores, imagens, tabelas de preço; categorias de produtos (CRUD).
- **Serviços**: CRUD + **categorias de serviços**.
- **Depósitos**: CRUD de locais de estoque.

## 4. Operação
- **Ordens de Serviço**:
  - Listagem com filtros (cliente, status, código) e ações.
  - Formulário: cliente, equipamento, técnicos, itens (produtos/serviços), garantia, checklist.
  - Detalhe: linha do tempo/logs, anexos, apontamentos, **assinatura**, impressão (PDF/cupom), geração de cobrança.
  - **Assinatura**: tela/fluxo de captura de assinatura do cliente.
- **Equipamentos**: CRUD; página **pública** de consulta por token.
- **Pedidos de Venda / PDV**: tela de venda (seleção de cliente/tabela, itens, desconto, fechamento, pagamento); listagem e detalhe; cancelamento.
- **Propostas Comerciais**: CRUD; geração de documento por **modelo**; gestão de **modelos de documento**; conversão em venda.

## 5. Financeiro
- **Dashboard financeiro**: indicadores de caixa, a receber/pagar, gráficos.
- **Contas a Receber** e **Contas a Pagar**: listagem com filtros (cliente/fornecedor, status, vencimento), formulário, baixa, anexos; versões **recorrentes**.
- **Movimentações**: extrato por conta bancária; baixas, estornos, conciliação.
- **Transferências**: entre contas bancárias.
- **Contas bancárias**, **Formas de pagamento** (incl. PIX), **Adquirentes** e **Taxas**: CRUD de configuração.
- **Plano de contas** e **Centros de custo**: estrutura de classificação.
- **Categorias/Tags financeiras**: CRUD com cores.
- **Pagamentos recorrentes** e **Tarefas recorrentes**: gestão das recorrências.
- **Relatórios** e **Simulador**: análises e simulação.

## 6. Administração
- **Usuários**: CRUD; atribuição de papéis; vínculo a cliente para portal.
- **Papéis**: CRUD; seleção de permissões por papel.
- **Permissões**: catálogo de permissões.
- **Auditorias**: telas de consulta — login/acessos, acesso a clientes, cancelar/excluir, financeiro.

## 7. Configurações do Sistema
- **Plugins**: listar, ativar/desativar, abrir configurações do plugin.
- **Status de OS**: CRUD de status (nome, cor).
- **Limites de desconto**: teto por papel.
- **Termos de garantia**: modelos.
- **Pedidos/Propostas**: parâmetros (numeração, validade).
- **Estoque**: parâmetros.
- **Notificações de OS / Fila de notificações**: canais e modelos de aviso.
- **Utilidades**: ferramentas administrativas.

## 8. Notificações
- **Central de notificações** do usuário (listar, marcar como lida, excluir).
- Avisos no cabeçalho.

## 9. Portal externo (plugin)
- **Dashboard do portal**: lista das OS do próprio cliente/grupo, com filtros.
- **Detalhe da OS** (visão do cliente).
- **Chamados**: listar, abrir novo (assunto, descrição, prioridade, anexo), acompanhar.
- **Perfil**: dados do usuário externo.

## 10. Componentes de UI reutilizáveis (observados)
Biblioteca de componentes: formulários, tabelas, cartões, cabeçalho, elementos de UI, perfil, blocos de e-commerce. **Recomendação:** o novo sistema deve ter sua própria biblioteca de componentes para consistência visual.

---

### Nota de implementação (clean-room)
Este inventário diz **quais telas existem e para quê**. O **layout, o HTML e o CSS do novo sistema devem ser criados do zero** — não transcrever o markup original. Use este documento para planejar as telas equivalentes do clube (ver [12](12-adaptacao-clube-tenis.md)).
