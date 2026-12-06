# 03 — Sistema de Plugins (extensibilidade por hooks)

Descrição **conceitual** do mecanismo de extensibilidade do sistema de referência. É um padrão inspirado no WordPress: o núcleo expõe pontos de extensão (hooks) e módulos externos se conectam a eles **sem modificar o núcleo**.

## 1. Por que existe

Permite adicionar funcionalidades (um novo item de menu, um campo extra num formulário, um relatório, um portal) **sem alterar o código central**. Ao desativar o módulo, o sistema volta ao estado anterior sem quebrar.

Para o clube isto é **essencial**, não opcional: as implementações serão **progressivas** e as **regras de negócio podem mudar** ao longo do caminho. Por isso o sistema deve ser modular de verdade — ligar e desligar partes sem risco para o restante.

### Princípio: módulo desativado não interfere no core

> Um módulo **desativado** (ou nunca instalado) **não pode** afetar o núcleo nem os outros módulos: não aparece no menu, não registra rotas, não roda tarefas, não injeta nada em telas, e suas permissões saem do catálogo. O sistema funciona exatamente como se ele não existisse.

Consequências de projeto:

- O **núcleo não depende de módulo nenhum**: ele só expõe pontos de extensão (hooks) e segue funcionando sozinho.
- Nenhum módulo chama outro **diretamente**; a comunicação entre módulos é por **eventos/hooks** ou por uma **interface pública estável**. Assim, se o módulo B estiver desligado, o módulo A não quebra — apenas não recebe a reação de B.
- **Dependências declaradas**: se um módulo realmente precisa de outro, ele declara a dependência no manifesto e o sistema avisa (não deixa ativar quebrado).
- As **permissões** do módulo são **declaradas ao motor central de RBAC** na ativação e **removidas** na desativação (ver [08 §6](08-permissoes-e-papeis.md)) — sem o núcleo conhecer o módulo pelo nome.
- **Dados preservados** na desativação (pode reativar); só a desinstalação remove dados (ver §4).

## 2. Conceitos centrais

### Actions e Filters

| Tipo | O núcleo faz | O módulo faz | Retorno |
|------|--------------|--------------|---------|
| **Action** | dispara um evento em um ponto do código | executa código quando o evento ocorre | nenhum |
| **Filter** | pede que um valor seja "filtrado" antes de usá-lo | recebe o valor e devolve uma versão (modificada ou não) | o valor filtrado |

O núcleo **não conhece** os módulos pelo nome: só dispara hooks genéricos. Os módulos escutam e reagem. É o que garante o isolamento.

### Prioridade

Cada registro de hook tem uma **prioridade** (inteiro; menor roda antes). Permite ordenar quando vários módulos reagem ao mesmo ponto.

## 3. Estrutura de um módulo (plugin)

Um módulo é uma pasta própria com:

- Um **arquivo de manifesto** (metadados: nome, descrição, versão, autor, requisitos de versão e dependências de outros módulos).
- **Rotas próprias**, automaticamente prefixadas por um caminho do módulo (ex.: `/plugin/<slug>/...`).
- **Views próprias** em um *namespace* isolado (evita colisão com o núcleo).
- **Classes próprias** (controllers, modelos) em namespace próprio.
- Scripts opcionais de **ciclo de vida** (ativação, desativação, desinstalação).

**Regra de ouro:** todas as rotas, classes e links do módulo ficam **dentro do módulo**. O núcleo nunca referencia o módulo pelo nome; quando precisa de algo dele (ex.: um link no cabeçalho), usa um **filter** que o módulo responde se estiver ativo.

## 4. Ciclo de vida

| Momento | Uso típico |
|---------|------------|
| **Ativação** | criar tabelas próprias, inserir dados iniciais, gravar opções padrão |
| **Desativação** | limpar cache, pausar tarefas — **sem** remover dados (pode reativar) |
| **Desinstalação** | remover tabelas, opções e arquivos do módulo |

Convenção importante: tabelas criadas por um módulo usam **prefixo próprio** (ex.: `plugin_<slug>_...`) para não colidir com o núcleo, sempre verificando se já existem antes de criar.

## 5. Pontos de extensão típicos (hooks)

Categorias de hooks oferecidas pelo sistema de referência (nomes ilustrativos do padrão):

- **Menu:** inserir grupos e itens no menu lateral; inclusive **substituir** o menu inteiro para um tipo de usuário (base do portal externo).
- **Ciclo de vida dos modelos:** reagir a criação/atualização/remoção de qualquer entidade (`criando`, `criado`, `salvando`, `salvo`, `removendo`, `removido`).
- **Validação:** acrescentar ou alterar regras de validação de formulários por rota.
- **Listagens:** alterar a consulta de uma listagem (ex.: filtrar por um atributo customizado).
- **Formulários e telas de detalhe:** injetar blocos extras de conteúdo/campos em telas de criar/editar/visualizar de cada entidade.
- **Dashboard:** acrescentar cartões e dados aos painéis.
- **Views:** alterar os dados passados a uma view antes de renderizar.
- **API:** registrar novas rotas de API respeitando os mesmos middlewares de autenticação/autorização.
- **Autenticação:** reagir a login bem-sucedido e alterar o redirecionamento pós-login.

## 6. Configurações por módulo (Options API)

O sistema oferece uma API simples de **opções por módulo** (ler, criar, atualizar, remover) e **cache temporário** (transients). Útil para guardar configurações (ex.: uma chave de integração) sem criar tabelas.

## 7. Plugins oficiais observados (como inspiração de recortes)

| Módulo | Função | Relevância para o clube |
|--------|--------|--------------------------|
| **Portal do cliente** | área externa para o cliente acompanhar suas OS e abrir chamados | 🟢 **alta** — base do portal do associado |
| **PDV** | frente de caixa / venda rápida | 🟡 média — bar/loja/bilheteria |
| **Compras** | importação de notas, entrada de estoque | 🔴 baixa |
| **Impressão térmica de OS** | cupom térmico | 🟡 média — comprovantes |
| **Importação de sistema externo** | migração de dados de outro sistema | 🟡 média — migração inicial |
| **Boas-vindas / Atendimento** | onboarding e atendimento | 🟡 média |

## 8. Recomendação para o novo sistema

- Se a equipe for pequena e o escopo estável: **módulos internos** bem isolados (sem a complexidade de um motor de plugins).
- Se houver intenção de evoluir por partes, contratar terceiros ou ligar/desligar recursos: adotar um **mecanismo de hooks** semelhante (pode-se usar o sistema de eventos nativo do framework, sem reinventar tudo).
- Em qualquer caso, manter a **regra do isolamento**: um módulo não deve quebrar o resto ao ser desativado.
