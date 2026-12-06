# 02 — Arquitetura

Este documento descreve os **padrões arquiteturais** do sistema de referência e a **arquitetura recomendada** para o novo sistema. São padrões genéricos de engenharia (não protegidos por direito autoral).

## 1. Visão em camadas

```
┌─────────────────────────────────────────────────────────┐
│  Apresentação                                            │
│  • Telas web (server-rendered) + componentes de UI       │
│  • API REST (JSON) para app/portais/integrações          │
│  • Páginas públicas por token (sem login)                │
├─────────────────────────────────────────────────────────┤
│  Controle / Aplicação                                    │
│  • Controllers por módulo (web e API separados)          │
│  • Middlewares de autenticação e autorização (RBAC)      │
│  • Validação de entrada                                  │
├─────────────────────────────────────────────────────────┤
│  Domínio / Negócio                                       │
│  • Serviços (regras de negócio, transações)              │
│  • Modelos de domínio + eventos de ciclo de vida         │
│  • Regras e validadores reutilizáveis                    │
├─────────────────────────────────────────────────────────┤
│  Infraestrutura                                          │
│  • ORM / repositório + migrations                        │
│  • Fila/jobs, e-mail, geração de PDF/DOCX                │
│  • Armazenamento de arquivos e cache                     │
├─────────────────────────────────────────────────────────┤
│  Extensibilidade (transversal)                           │
│  • Sistema de plugins por hooks (ver doc 03)             │
└─────────────────────────────────────────────────────────┘
```

**Princípio central:** a regra de negócio vive na **camada de serviços**, não nos controllers. Controllers coordenam (recebem requisição, validam, chamam serviço, devolvem resposta).

## 2. Organização dos controllers (por área)

O sistema de referência separa os controllers por contexto, o que ajuda a manter o código navegável:

- **Web** (telas): um controller por entidade/módulo (ex.: Clientes, Produtos, Serviços, Ordens de Serviço, Pedidos de Venda, Propostas).
- **`Financeiro/`**: subárea com seus próprios controllers (contas a pagar/receber, movimentações, transferências, conciliação, relatórios, simulador).
- **`Admin/`**: administração (usuários, papéis, permissões, auditorias, dashboard).
- **`ConfiguracoesSistema/`**: configurações (plugins, status de OS, limites de desconto, notificações, etc.).
- **`Api/`**: controllers REST, espelhando os recursos, com respostas JSON.
- **`Concerns/`**: *traits* reutilizáveis entre controllers (ganchos de entidade, busca de catálogo).

**Recomendação para o novo sistema:** manter essa separação por contexto (operacional, financeiro, administração, configuração, API). Facilita permissões e manutenção.

## 3. Autenticação

Duas formas coexistem:

1. **Sessão (web):** login por e-mail/senha, cookie de sessão, CSRF nas requisições de escrita.
2. **Token Bearer (API):** cada usuário possui um token; enviado em `Authorization: Bearer ...`. Rate limiting no login (ex.: 5 falhas por e-mail+IP em 5 minutos → bloqueio temporário com `Retry-After`).

**Recomendação:** para a API do novo sistema, usar tokens com **expiração e escopos** (no ecossistema Laravel, Sanctum; em outras stacks, JWT com refresh). Ver [09 — API REST](09-api-rest.md).

## 4. Autorização (RBAC)

Controle de acesso baseado em **papéis** e **permissões granulares** (ver [08](08-permissoes-e-papeis.md)):

- Entidades: `usuários`, `papéis` (roles), `permissões`, e as associações usuário↔papel e papel↔permissão.
- Conceito de **acesso operacional**: um subconjunto de papéis que pode usar a área interna do sistema (separando, por exemplo, funcionários de usuários externos de portal).
- **Administrador** (`is_admin`): atalho que concede todas as permissões.
- Aplicado por **middlewares**: exige login, exige papel, exige permissão específica, exige acesso operacional — com variantes para web e para API.

## 5. Acesso externo (resumo; detalhe em [10](10-acesso-externo.md))

Três modos de exposição externa:

1. **Portal autenticado para usuários externos** (ex.: portal do cliente): usuário comum vinculado a uma entidade de negócio (um "cliente"), com menu e telas próprios, sem acesso à área interna.
2. **Links públicos por token**: páginas acessíveis sem login, protegidas por um token único na URL (ex.: acompanhar um item, assinar um documento). O token identifica o recurso e limita o acesso.
3. **API REST**: para app móvel ou integrações.

Esse é o ponto mais importante para o clube (associados, parceiros e convidados acessam de fora).

## 6. Geração de documentos

- **PDF** (comprovantes, recibos, relatórios) via biblioteca de renderização HTML→PDF.
- **DOCX** (propostas/modelos) via biblioteca de geração de Word, com variáveis substituíveis em modelos.

## 7. Integração e tarefas

- **Jobs / fila** para trabalho assíncrono (envio de e-mail, notificações).
- **Tarefas recorrentes** (ex.: gerar contas recorrentes, pagamentos recorrentes) disparadas por agendamento.
- **Serviços de integração** (ex.: consulta pública de CNPJ, conciliação).

## 8. Multi-empresa / multi-tenant

O sistema de referência prevê múltiplas empresas e um conceito de *tenant*, base para isolar dados por unidade. Para um clube único, isso pode ser simplificado — mas é útil se houver **sedes/unidades** distintas.

## 9. Arquitetura recomendada para o novo sistema

Independente da stack escolhida, recomenda-se:

1. **MVC + camada de serviços** (regra de negócio fora do controller).
2. **Transações de banco** em toda operação que grava mais de uma tabela (ex.: inscrição + cobrança + movimentação).
3. **Negar por padrão**: tudo privado e sem acesso até ser explicitamente liberado (ver [10 §0](10-acesso-externo.md)).
4. **RBAC central desde o início** — motor único de autorização; permissões declaradas por módulo (ver [08 §6](08-permissoes-e-papeis.md)).
5. **Separação clara entre área interna e área externa (portal)** — inclusive em rotas e middlewares.
6. **API versionada** (`/api/v1/...`) se houver app ou integrações.
7. **Auditoria obrigatória e automática**, em **banco separado** e imutável, capturada numa camada central — não espalhada manualmente (ver [15](15-auditoria.md)).
8. **Arquitetura modular real**: núcleo independente; módulo desativado não afeta o core nem os demais; implementação progressiva (ver [03](03-sistema-de-plugins.md)).
9. **Experiência de primeira classe**: acessibilidade (WCAG AA), feedback de estado sempre, eficiência/offline (cache, PWA) e linguagem refinada — tratados como requisitos, não enfeite (ver [14](14-ux-ui-e-experiencia.md)).
10. **Notificações** multicanal (internas, push, e-mail) como módulo próprio (ver [04 §5.4](04-modulos.md)).
11. **LGPD por design**: minimizar dados, registrar consentimento, permitir exclusão/exportação (ver [11](11-requisitos.md)).

## 10. Decisão de stack (definida)

**Decisão:** **PHP puro com framework próprio e enxuto**, apoiado em bibliotecas consagradas (Composer), seguindo **PSR + DDD + data-driven** e documentado por si só (o sistema terá integração futura com outro sistema). O detalhamento está em [16 — Framework próprio](16-framework-proprio.md).

Opções consideradas e por que não:

| Opção | Por que não foi escolhida |
|-------|---------------------------|
| Laravel novo | ótimo, mas traz peso full-stack e convenções de terceiros; menos controle para a integração futura |
| Base MIT (aureuserp/OSPOS) + adaptação | herda escopo de ERP que não é de clube; amarra a decisões externas |
| **PHP puro + framework próprio** ✅ | **transparência e controle totais, leve, licença própria, integração futura sob medida — sem reinventar infraestrutura (usa bibliotecas PSR maduras)** |

> O risco (construir infraestrutura) é mitigado usando bibliotecas PSR consagradas para tudo que já é resolvido; escrevemos do zero só o **domínio do clube**. Ver [16](16-framework-proprio.md).
