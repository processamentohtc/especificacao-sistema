# 08 — Permissões e Papéis (RBAC)

Modelo de controle de acesso do sistema de referência e recomendação para o novo sistema.

## 1. Conceitos

- **Usuário**: quem acessa o sistema (interno ou externo de portal).
- **Papel (role)**: agrupamento nomeado de permissões (ex.: "vendedor", "atendente", "financeiro").
- **Permissão**: autorização granular para uma ação sobre um recurso (ex.: `ver-clientes`, `criar-produtos`, `access-financeiro`).
- **Administrador** (`is_admin`): concede **todas** as permissões, ignorando as checagens.
- **Acesso operacional**: um conjunto de papéis marcados como "operacionais" que podem usar a **área interna**. Usuários de portal (externos) **não** têm acesso operacional.

## 2. Como a autorização é aplicada

Toda rota/ação protegida passa por middlewares que verificam, em ordem:

1. **Autenticado?** (login válido / token válido)
2. **Tem acesso operacional?** (ou é admin) — separa interno de externo
3. **Tem a permissão específica** do recurso? (ou é admin)

Para a API, as mesmas checagens existem em versões próprias; a resposta de negação é **403** com, quando aplicável, a indicação da permissão exigida.

## 3. Padrão de permissões por recurso

A convenção observada é **verbo-recurso** para CRUD:

| Verbo | Exemplo |
|-------|---------|
| ver / listar | `view-clients` |
| criar | `create-clients` |
| editar | `edit-clients` |
| excluir | `delete-clients` |

E permissões de **área** para blocos sensíveis, ex.: `access-financeiro`. Além disso, há permissões **específicas de ação** para operações delicadas, por exemplo:
- cancelar/estornar títulos
- cancelar transferências
- editar OS já encerrada
- aplicar desconto acima do padrão
- corrigir datas de baixa
- gerenciar plugins

> **Boa prática herdada:** operações irreversíveis ou sensíveis têm **permissão própria**, não ficam embutidas numa permissão genérica de "editar".

## 4. Matriz de acesso (exemplo, recurso × ação)

| Recurso | Ver | Criar | Editar | Excluir | Observações |
|---------|-----|-------|--------|---------|-------------|
| Clientes | ✔ | ✔ | ✔ | ✔ | acesso a dados é auditado |
| Produtos | ✔ | ✔ | ✔ | ✔ | |
| Serviços | ✔ | ✔ | ✔ | ✔ | |
| Ordens de Serviço | ✔ | ✔ | ✔ | — | editar encerrada = permissão extra |
| Financeiro | área: `access-financeiro` | | | | baixar/estornar = permissões próprias |
| Usuários/Papéis/Permissões | admin | admin | admin | admin | área administrativa |
| Configurações/Plugins | admin / `manage-plugins` | | | | |

## 5. Papéis típicos (exemplos)

No sistema de referência aparecem papéis como "vendedor" e "atendente" (operacionais). Para o **clube de tênis**, um conjunto inicial sugerido:

| Papel | Acesso | Para quê |
|-------|--------|----------|
| **Administrador** | total | diretoria/TI |
| **Secretaria/Recepção** | operacional: associados, inscrições, reservas, cobrança | dia a dia |
| **Financeiro** | área financeira | mensalidades, taxas, conciliação |
| **Professor/Instrutor** | agenda de aulas, presença | quadras e turmas |
| **Associado** (portal) | **externo**: só seus dados, inscrições e dependentes | acesso de fora |
| **Parceiro** (portal) | **externo**: inscrições específicas | acesso de fora |
| **Convidado** | **público por token** (sem conta) ou conta mínima | inscrição em evento |

## 6. Recomendações para o novo sistema

1. **RBAC desde o primeiro dia** — não deixar autorização para depois.
2. **Separar nitidamente interno × externo** via o conceito de "acesso operacional" (ou equivalente). O portal do associado jamais deve alcançar telas internas.
3. **Permissões granulares por recurso** + **permissões específicas** para ações sensíveis.
4. **Admin como atalho**, mas com parcimônia (poucas contas admin).
5. **Auditar** quem acessou dados de associados e quem executou ações financeiras/destrutivas (ver [04 §5.2](04-modulos.md) e [11](11-requisitos.md)).
6. **Semear papéis e permissões** por migration/seed, para o sistema já nascer com os perfis prontos.
