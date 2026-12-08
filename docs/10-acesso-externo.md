# 10 — Acesso Externo

Este é o documento mais importante para o clube: **associados, parceiros e convidados acessam de fora**. O sistema de referência oferece três mecanismos que se traduzem diretamente para essa necessidade.

## 0. O padrão é privado (negar por omissão)

Antes de qualquer detalhe, a regra que rege **todo** o sistema:

> **Tudo é privado por padrão.** Uma página, rota, módulo, campo ou dado só é acessível se **explicitamente** liberado. Na dúvida, nega. Isso vale também para módulos: um módulo novo nasce **fechado** e só abre o que declarar.

As páginas do sistema se classificam em três tipos:

| Tipo | Quem acessa | Exemplos | Regra |
|------|-------------|----------|-------|
| **Pública (aberta)** | qualquer pessoa, **sem login** | divulgações, **página de evento**, informativos, calendário público, landing do clube | só conteúdo **institucional/divulgação**; nunca dado pessoal ou operação |
| **Pública por token** | quem tem o **link único**, sem login | inscrição de convidado, comprovante, confirmação de presença | acesso a **um** recurso específico; auditado; token difícil de adivinhar, com validade |
| **Privada (padrão)** | **usuário logado**, respeitando o **nível de acesso** (RBAC) | toda a área interna e o portal do associado/parceiro | exige autenticação **e** permissão; é o padrão de tudo que não for explicitamente público |

**Páginas públicas abertas** (divulgação de eventos, informativos) existem para **atrair e informar** — são só leitura, sem dados pessoais, e podem ser cacheadas agressivamente (ver [14 §5.2](14-ux-ui-e-experiencia.md)). A partir do momento em que há **dado pessoal, inscrição ou pagamento**, deixa de ser página aberta e passa a ser **por token** (convidado) ou **privada** (associado logado).

## 1. Os três modos de acesso externo

```mermaid
flowchart TB
    subgraph Externo[Fora do clube]
        A1[Associado / Parceiro<br/>com conta]
        A2[Convidado<br/>sem conta]
        A3[App / integração]
    end
    subgraph Sistema
        P[Portal autenticado]
        T[Página pública por token]
        API[API REST]
        INT[Área interna<br/>funcionários/diretoria]
    end
    A1 --> P
    A2 --> T
    A3 --> API
    P -. nunca acessa .-> INT
    T -. nunca acessa .-> INT
```

### 1.1 Portal autenticado (para quem tem conta)
Um usuário **externo** faz login e vê **apenas** uma área restrita a ele — nunca a área interna. No sistema de referência, isso é feito vinculando o usuário a uma entidade de negócio (um "cliente") e, quando esse usuário entra, o **menu é substituído** pelo menu do portal (prioridade no hook de menu).

Características:
- Usuário externo **não tem acesso operacional** → middlewares barram as telas internas.
- Vê somente seus próprios dados (e, opcionalmente, do seu **grupo** — ex.: matriz/filiais → no clube, **dependentes**).
- Pode executar ações limitadas (acompanhar, abrir solicitações/chamados).

**No clube:** portal do **associado** e do **parceiro**. O associado vê suas inscrições, mensalidades, reservas e dependentes; o parceiro vê o que lhe cabe.

### 1.2 Página pública por token (para quem não tem conta)
Uma URL contém um **token único** que identifica um recurso específico. Sem login, o visitante acessa **apenas aquele recurso** e executa uma ação permitida (ex.: assinar um documento, consultar um item). Cada acesso é **registrado** (auditoria).

**No clube:** **página pública de inscrição em evento** aberta a **convidados**. Um link por evento (ou por convite), sem exigir conta. Também útil para confirmação de presença e comprovantes.

### 1.3 API REST (para app e integrações)
Token Bearer, JSON padronizado, permissões por recurso (ver [09](09-api-rest.md)). Base para app móvel do associado e integrações (pagamento, mensageria, controle de acesso físico).

## 2. Princípios de segurança do acesso externo

1. **Separação forte interno × externo**: rotas, middlewares e menus distintos. O externo jamais alcança telas internas, mesmo que tente adivinhar URLs.
2. **Menor privilégio**: o externo só vê e faz o estritamente necessário.
3. **Escopo por dono**: toda consulta do portal é filtrada pelo "dono" (o associado logado) — nunca retornar dados de terceiros.
4. **Tokens públicos**: únicos, difíceis de adivinhar, idealmente com **validade** e escopo a um único recurso/ação; acesso auditado; considerar expiração e revogação.
5. **Proteções**: rate limiting em login e em endpoints públicos; CSRF nas ações web; CAPTCHA em formulários públicos de inscrição para conter abuso. *(Estado: CSRF ✅ no `sistema-clube`, por verificação de origem em toda ação de escrita; limite de tentativas ✅ no login e na inscrição de convidado, com aviso à equipe quando convidados são barrados; CAPTCHA só se o limite não bastar.)*
6. **LGPD**: dados pessoais de convidados coletados na inscrição exigem base legal, consentimento e política clara (ver [11](11-requisitos.md)).

## 3. Mapeamento para os perfis do clube

| Perfil | Como acessa | O que vê/faz |
|--------|-------------|--------------|
| **Associado** | Portal autenticado | inscrições, mensalidades, reservas, dependentes, dados cadastrais |
| **Dependente** | Portal (sob o titular) ou conta própria vinculada | inscrições próprias, carteirinha |
| **Parceiro** | Portal autenticado | eventos/benefícios que lhe cabem; inscrição de seus indicados |
| **Convidado** | Página pública por token (sem conta) | inscrição em evento específico, pagamento da taxa, comprovante |
| **Funcionário/Diretoria** | Área interna | gestão completa conforme papel |

## 4. Fluxo recomendado: inscrição de convidado em evento (sem conta)

```mermaid
sequenceDiagram
    actor G as Convidado
    participant L as Link público (token do evento)
    participant S as Sistema
    participant PAG as Gateway de pagamento
    G->>L: Abre link do evento
    L->>S: Valida token e carrega o evento
    S-->>G: Formulário de inscrição (dados mínimos + LGPD)
    G->>S: Envia inscrição
    S->>S: Cria inscrição + taxa a receber
    S->>PAG: Inicia cobrança (PIX/cartão)
    PAG-->>S: Confirma pagamento
    S-->>G: Comprovante + confirmação de vaga
    S->>S: Registra acesso (auditoria) e notifica a secretaria
```

**Regras do pagamento (implementadas no `sistema-clube`):**

- Só o **aviso autenticado** do provedor confirma o pagamento; a volta da pessoa ao site não confirma nada.
- O mesmo aviso recebido duas vezes não tem efeito, e cada inscrição tem no máximo **uma cobrança em aberto**.
- Valor diferente do cobrado não confirma a inscrição e fica registrado na auditoria.
- Dinheiro recebido para inscrição cancelada ou já paga é sinalizado à gestão para **avaliar devolução**.
- O convidado tem um **comprovante em endereço próprio** (código não adivinhável), por onde também paga.
- Dados de cartão ou conta nunca passam pelo sistema.

> Ainda não implementado deste fluxo: o provedor real (hoje há um simulado, só para desenvolvimento) e o aviso à secretaria (depende de Notificações).

Este fluxo reúne os três mecanismos (token público + geração de cobrança + integração) e é o **coração** do requisito do clube: acesso externo de associados, parceiros e convidados para inscrição em eventos.
