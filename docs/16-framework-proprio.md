# 16 — Framework Próprio (arquitetura de engenharia)

Decisão de stack do novo sistema: **PHP puro com um framework próprio, enxuto**, apoiado em **bibliotecas consagradas** (Composer) para o que já é problema resolvido, seguindo **PSR**, **DDD**, **design orientado a dados (data-driven)** e boas práticas de engenharia. O framework é **documentado por si só**, porque o sistema terá **integração com outro sistema no futuro**.

> Filosofia: **não reinventar o que já é resolvido** (roteamento, ORM, log, fila), e **ser dono do que é regra do negócio** (domínio, módulos, auditoria, RBAC). O framework é a "cola" fina e bem definida entre componentes maduros e o domínio do clube.

## 1. Por que framework próprio (e não Laravel/base pronta)

| Motivo | Consequência |
|--------|--------------|
| **Transparência e controle total** | nada escondido; a diretoria/TI entende cada decisão |
| **Leveza** | só o que o clube usa; sem peso de um ERP ou framework full-stack |
| **Integração futura** | contratos próprios e estáveis, API-first, sem amarras de convenções de terceiros |
| **Licença própria** | sem herdar obrigações; bibliotecas escolhidas são permissivas (MIT/BSD/Apache) |
| **Longevidade** | PSR + DDD tornam o código portável e substituível peça a peça |

Risco assumido e mitigado: construir infraestrutura dá trabalho. Mitigação: **usar bibliotecas PSR maduras** para toda a infraestrutura (ver §11) — o "framework próprio" é principalmente **arquitetura, convenções e kernel de integração**, não código de baixo nível reescrito.

## 2. Padrões PSR adotados

| PSR | Assunto | Uso no projeto |
|-----|---------|----------------|
| **PSR-4** | Autoload | organização de namespaces por módulo |
| **PSR-12** / PER-CS | Estilo de código | padrão único, verificado por ferramenta |
| **PSR-7** | Mensagens HTTP | request/response imutáveis |
| **PSR-15** | Middleware | *pipeline* de requisição (auth, RBAC, CSRF, auditoria de acesso) |
| **PSR-17** | Fábricas HTTP | criação de request/response |
| **PSR-18** | Cliente HTTP | integração com sistemas externos |
| **PSR-11** | Container | injeção de dependência; gestão de instâncias únicas |
| **PSR-14** | Event Dispatcher | eventos de domínio/integração; base de auditoria e notificações |
| **PSR-3** | Log | logging estruturado |
| **PSR-6 / PSR-16** | Cache | cache de objetos e simples |

## 3. DDD — camadas e dependências

O sistema é um **monólito modular**: um só executável, dividido em **bounded contexts** (módulos). Cada módulo tem quatro camadas, com a **regra da dependência apontando para dentro** (o domínio não conhece ninguém de fora):

```
┌────────────────────────────────────────────────┐
│ Presentation  (HTTP: controllers, views, rotas) │  ← framework/Twig/HTTP
├────────────────────────────────────────────────┤
│ Application   (casos de uso, DTOs, handlers)     │  ← orquestra o domínio
├────────────────────────────────────────────────┤
│ Domain        (entidades, VOs, agregados,        │  ← PHP puro, sem framework
│                repositórios[interface], eventos) │
├────────────────────────────────────────────────┤
│ Infrastructure(ORM, repos concretos, gateways)   │  → implementa o domínio
└────────────────────────────────────────────────┘
```

- **Domain**: 100% PHP puro, **sem** dependência de framework ou banco. Contém **Entidades**, **Objetos de Valor** (CPF, Dinheiro, Email, Período), **Agregados**, **Eventos de Domínio** e **interfaces de Repositório**.
- **Application**: **Casos de Uso** (ex.: `InscreverAssociadoEmEvento`), recebe/retorna **DTOs**, abre transação, dispara eventos. Nunca expõe entidade para fora.
- **Infrastructure**: implementações concretas — repositórios com ORM, gateways de pagamento/mensageria, envio de e-mail.
- **Presentation**: controllers web e de API, templates, rotas e **declaração de permissões** do módulo.

## 4. Estrutura de pastas

```
/
├── public/                  # index.php (ponto de entrada único) + assets
├── config/                  # configuração data-driven (ver §7)
├── database/migrations/
├── resources/views/         # layout base + componentes (Twig)
├── storage/                 # logs, cache, uploads
├── framework-docs/          # documentação do PRÓPRIO framework (ver §12)
├── src/
│   ├── Kernel/              # o framework próprio
│   │   ├── Http/            # pipeline PSR-7/15, router
│   │   ├── Container/       # DI (PSR-11)
│   │   ├── Config/          # carregamento de configuração
│   │   ├── Database/        # conexão, Unit of Work, migrations
│   │   ├── Events/          # dispatcher (PSR-14)
│   │   ├── Auth/            # autenticação (sessão + token)
│   │   ├── Rbac/            # motor central de autorização
│   │   ├── Audit/           # auditoria automática (listener global)
│   │   ├── Console/         # CLI (tarefas, migrations, workers)
│   │   └── Support/         # helpers, tipos-base de VO/Entidade
│   ├── Shared/              # Shared Kernel (VOs comuns a vários módulos)
│   └── Modules/             # bounded contexts plugáveis
│       ├── Associados/{Domain,Application,Infrastructure,Presentation}
│       ├── Eventos/...
│       ├── Financeiro/...
│       ├── Reservas/...
│       └── Notificacoes/...
├── tests/                   # unit (domínio), integração (casos/repos), e2e (fluxos)
└── composer.json
```

## 5. Núcleo (Kernel) e ciclo de uma requisição

1. `public/index.php` cria o **Container** (PSR-11) e carrega a **configuração**.
2. A requisição vira um objeto **PSR-7**.
3. Passa por um **pipeline de middleware PSR-15**, na ordem: tratamento de erros → sessão → autenticação → **negar por padrão** → **RBAC** → CSRF → **auditoria de acesso** → roteamento.
4. O **router** resolve o controller do módulo; o container injeta as dependências.
5. O controller chama um **Caso de Uso** (Application) passando um **DTO**.
6. O caso de uso executa a regra via **domínio**, dentro de uma **transação (Unit of Work)**, e dispara **eventos de domínio**.
7. **Listeners** reagem: auditoria grava a trilha, notificações são enfileiradas, outros módulos reagem (sem acoplamento).
8. A resposta (HTML via Twig ou JSON via API) volta pelo pipeline.

## 6. Design patterns aplicados

| Padrão | Onde | Para quê |
|--------|------|----------|
| **Entity / Value Object / Aggregate** | Domain | modelar o negócio com invariantes protegidas |
| **Repository** (interface no Domain, impl na Infra) | Domain/Infra | isolar persistência; domínio não sabe de SQL |
| **Use Case / Application Service** | Application | um caso de uso por intenção do usuário |
| **DTO** | Application/Presentation | dados de entrada/saída; nunca expor entidade na API |
| **Factory** | Domain | criar agregados complexos válidos |
| **Observer / Domain Events (PSR-14)** | transversal | base de **auditoria**, notificações e conversa entre módulos |
| **Middleware (PSR-15)** | Kernel/Http | transversais do request (auth, RBAC, auditoria) |
| **Container / DI (PSR-11)** | Kernel | injeção e **instâncias únicas** (ver nota sobre *singleton*) |
| **Strategy** | vários | numeração, formas de pagamento, cálculo de valor por perfil |
| **Specification** | Domain | regras combináveis ("associado adimplente pode reservar?") |
| **Unit of Work** | Infra | consistência transacional de uma operação |
| **Anti-Corruption Layer** | Infra | falar com o sistema externo sem contaminar o domínio |

> **Sobre *Singleton*:** usamos **instância única gerenciada pelo Container** (escopo *shared*), **não** o *singleton* clássico com estado global estático (anti-padrão, difícil de testar). O container garante uma única instância por requisição, mantendo testabilidade e injeção explícita.

## 7. Design orientado a dados (data-driven)

O comportamento é dirigido por **dados e configuração**, não por código fixo — muda-se regra **sem** novo deploy sempre que possível:

- **Status configuráveis** (inscrição, reserva, cobrança) definidos em dados.
- **Numeração sequencial** por tipo de documento, parametrizada.
- **Categorias de associação, valores e regras** em tabela, não em código.
- **Permissões declaradas** pelos módulos e semeadas (ver [08 §6](08-permissoes-e-papeis.md)).
- **Parâmetros do sistema** (chave-valor) para ajustes globais.
- **Configuração por ambiente** (`.env` + arquivos em `config/`), nunca segredo no código.

Isso reduz código condicional, facilita a parametrização pela secretaria/diretoria e torna o sistema adaptável às regras do clube, que podem mudar.

## 8. Persistência

> **Decisão atual:** data-mapper próprio sobre **Doctrine DBAL**, sem ORM (ADR 0007 do `sistema-clube`). O texto abaixo é a recomendação original.

- **ORM data-mapper** (entidades puras, mapeadas por fora) — recomendado **Doctrine ORM** (maduro, data-mapper, migrations) ou **Cycle ORM** (mais leve, também DDD-friendly). **Não** usar *active record* (acopla domínio ao banco).
- **Migrations versionadas** (Doctrine Migrations ou Phinx) — o banco nasce e evolui por script.
- **Repositórios** expõem intenções do domínio (`porAssociado`, `inadimplentesDoMes`), não SQL cru.
- **Banco**: recomendado **PostgreSQL** (robustez, constraints, JSON) — MySQL 8/MariaDB também servem. **Auditoria em banco/esquema separado** (ver [15 §4](15-auditoria.md)).

## 9. Transversais embutidos no kernel

Nascem no núcleo, obrigatórios e automáticos — o desenvolvedor de módulo não precisa "lembrar":

- **Autenticação**: senha com `password_hash` (**argon2id**); sessão para web, **token** para API (JWT via `lcobucci/jwt`, com expiração e escopo).
- **RBAC central**: motor único de autorização; módulos **declaram** suas permissões (ver [08 §6](08-permissoes-e-papeis.md)).
- **Auditoria automática**: um **listener global** assina os eventos de domínio e o Unit of Work e grava a trilha legível no banco separado — **sem chamada manual** (ver [15](15-auditoria.md)).
- **Negar por padrão**: middleware que exige autorização explícita (ver [10 §0](10-acesso-externo.md)).
- **Log** (Monolog/PSR-3), **cache** (PSR-6/16), **fila/jobs** (envio de e-mail, push, PDF em segundo plano).

## 10. Sistema de módulos

Cada módulo é um **bounded context plugável** (ver [03](03-sistema-de-plugins.md)):

- Registra, ao ativar: **rotas**, **permissões**, **listeners** de evento, **migrations**, itens de **menu**.
- **Não** chama outro módulo diretamente: conversa por **eventos** (PSR-14) ou por uma **interface pública** publicada.
- **Desativar** não quebra o núcleo nem os outros (dados preservados; só desinstalar remove).
- O núcleo **não** conhece módulos pelo nome.

## 11. Bibliotecas escolhidas (não reinventar)

Todas com licença permissiva (MIT/BSD/Apache), compatível com licença própria:

| Necessidade | Biblioteca | Padrão |
|-------------|-----------|--------|
| Autoload e pacotes | **Composer** | PSR-4 |
| Roteamento | **nikic/fast-route** | — |
| Container DI | **php-di/php-di** | PSR-11 |
| HTTP (mensagens/pipeline) | **nyholm/psr7** + pipeline PSR-15 | PSR-7/15/17 |
| Cliente HTTP (integração) | **guzzlehttp/guzzle** | PSR-18 |
| ORM (data-mapper) | **doctrine/orm** (ou cycle/orm) | — |
| Migrations | **doctrine/migrations** (ou phinx) | — |
| Templates | **twig/twig** | — |
| Validação | **respect/validation** (ou symfony/validator) | — |
| Eventos | **symfony/event-dispatcher** (ou league/event) | PSR-14 |
| Log | **monolog/monolog** | PSR-3 |
| Cache | **symfony/cache** | PSR-6/16 |
| Config/env | **vlucas/phpdotenv** | — |
| JWT (API) | **lcobucci/jwt** | — |
| UUID/ULID | **ramsey/uuid** / **symfony/uid** | — |
| Fila/jobs | **symfony/messenger** | — |
| E-mail | **symfony/mailer** | — |
| PDF (comprovantes) | **dompdf/dompdf** (ou mpdf) | — |
| CLI | **symfony/console** | — |
| Testes | **phpunit/phpunit** + **pestphp/pest** | — |
| Estilo / análise estática | **php-cs-fixer** (PSR-12) + **phpstan** | PSR-12 |

> Sempre que um problema novo surgir, a regra é: **existe biblioteca madura e permissiva que resolve? Use.** Só escrevemos do zero o que é **domínio do clube**.

## 12. Documentação do próprio framework

Como o sistema vai **integrar com outro sistema**, o framework precisa de documentação própria (em `framework-docs/` no repositório do sistema), contendo:

1. **Guia de início** — instalar, rodar, criar um módulo "olá mundo".
2. **Convenções** — estrutura de pastas, nomes, camadas DDD, o que vai em cada uma.
3. **Referência do kernel** — container, pipeline, eventos, auth, RBAC, auditoria, como registrar um módulo.
4. **Contrato de integração** — API (ver [09](09-api-rest.md)), autenticação de máquina, **eventos de integração**, webhooks, versionamento e compatibilidade.
5. **ADRs** (Architecture Decision Records) — registrar cada decisão relevante e o porquê.
6. **Padrões de teste e qualidade** — como testar domínio, casos de uso e fluxos; metas de cobertura.

## 13. Integração futura (requisito explícito)

Preparar desde já, mesmo que só se use depois:

- **API-first**: todo caso de uso relevante exposto também por API versionada (`/api/v1`), com contrato estável (ver [09](09-api-rest.md)).
- **Eventos de integração** separados dos eventos de domínio: publicáveis por **webhook** ou fila para outro sistema consumir.
- **Autenticação de máquina** (API key / client credentials) além de usuário.
- **Idempotência** em operações de escrita expostas, **paginação** e **versionamento** para não quebrar o consumidor.
- **Anti-Corruption Layer** para traduzir o modelo do sistema externo ao nosso, sem contaminar o domínio.

## 14. Qualidade de engenharia

- **PSR-12** verificado por ferramenta no CI.
- **PHPStan** em nível alto (idealmente *max* no domínio).
- **Testes**: unitários no domínio (puros, rápidos), de integração nos casos de uso/repositórios, e **e2e** nos fluxos críticos (inscrição, cobrança) — ver [11 DoD](11-requisitos.md).
- **CI** rodando estilo + análise + testes a cada mudança.
- **Imutabilidade** onde fizer sentido (VOs imutáveis; request PSR-7 imutável).

## 15. Evolução planejada do framework

O projeto vai crescer, trocar peças e ser escrito principalmente por IA. Oito decisões preparam o framework para isso. A análise completa, com prós e contras e fases, está no `sistema-clube`, em `framework-docs/planejamento.md`.

| Tema | Decisão | ADR |
|---|---|---|
| Entrada do usuário | toda entrada é **hostil**: um leitor único valida e normaliza na chegada; o escape acontece na saída | 0006 |
| Banco de dados | Doctrine DBAL sem ORM; mesma bateria de testes em SQLite, PostgreSQL e MariaDB | 0007 |
| Autenticação | um adaptador por meio (senha, chave de acesso); sessão e permissões não mudam | 0008 |
| Confirmação facial | porta própria para confirmar ações; compara com a pessoa indicada; sem guardar a foto; construção futura | 0012 |
| Integrações e Delphi 7 (Firebird) | base preparada, sem conexão por enquanto: camada de tradução, um dono por informação, troca por filas, adaptador simulado | 0009 |
| Interface | Bootstrap 5 minificado no repositório, sem CDN, usado por componentes Twig | 0010 |
| Continuidade | GitHub como fonte de verdade, verificação automática em clone limpo e regras transformadas em testes | 0011 |
| Hospedagem | no clube ou fora, com o mesmo código, HTTPS e um só endereço | 0013 |

> Esta é a base técnica. O **recorte do que construir primeiro** está em [17 — MVP](17-mvp.md).
