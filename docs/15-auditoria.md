# 15 — Auditoria

> **Estado:** ✅ **implementado** no repositório `processamentohtc/sistema-clube` — trilha obrigatória, automática e imutável (append-only) em **banco separado** (`AUDIT_DB_DSN`), capturada no núcleo (acessos + eventos de domínio), com usuário, data/hora, IP, S.O., navegador, dispositivo, módulo, operação e **descrição legível**, mais uma **tela de consulta** (`/auditoria`, permissão `auditoria.ver`). Detalhes técnicos em `framework-docs/modulos/auditoria.md` e ADR 0003. Pendente: alvo e antes/depois (§2), redução de ruído (§5), período, linha do tempo e exportação (§6), CPF mascarado na frase (§7) e escrita assíncrona (fila). Proposta para quase tudo isso no ADR 0015 do `sistema-clube`, a partir das referências visuais enviadas pelo clube; **aguarda aprovação**.
>
> **Guarda definida pelo clube (08/12/2026): 5 anos**, inclusive do antes e depois de cada alteração (ADR 0015 do `sistema-clube`, etapa E5.4).

A auditoria é um **requisito obrigatório e transversal** do sistema do clube: **tudo que altera dados é registrado**, sem exceção e sem depender de o programador "lembrar" de registrar. O objetivo é responder sempre a: **quem fez o quê, quando, de onde e em qual módulo** — de forma que **até um leigo entenda**.

## 1. Princípios

1. **Obrigatória por padrão** — nasce ligada no núcleo; nenhuma operação sensível fica de fora. O registro não é opcional por módulo.
2. **Automática** — capturada numa camada central (middleware + eventos de ciclo de vida das entidades), não espalhada manualmente por cada tela. Esquecer de auditar não pode ser possível.
3. **Imutável** — o log **não** é editável nem apagável pela aplicação (somente leitura via interface). Append-only.
4. **Separada** — gravada em um **banco de dados próprio**, isolado do banco operacional (ver §4).
5. **Legível** — cada evento tem uma **descrição em português claro**, pensada para quem não é de TI, além dos dados técnicos.
6. **Rastreável** — permite reconstruir o histórico de um registro, de um usuário ou de um período.

## 2. O que cada evento guarda

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Usuário** | quem executou (nome + identificador) | João Pereira |
| **Data/hora** | quando (com fuso) | 05/12/2026 08:45 |
| **IP** | origem da requisição | 198.127.0.98 |
| **Sistema operacional** | S.O. do dispositivo | Windows 10 |
| **Navegador** | navegador + versão | Chrome 123 |
| **Dispositivo** | tipo (desktop/celular/tablet) | Desktop |
| **Módulo** | área do sistema | Permissões |
| **Operação** | ação realizada | Alterou permissão |
| **Alvo** | sobre quem/o quê | Usuário Juquinha |
| **Detalhe** | o que mudou (de → para) | Controle de Estoque: leitura → escrita |
| **Descrição legível** | frase pronta para humanos | ver §3 |
| **Dados técnicos** | *antes/depois*, entidade, id, rota | (JSON, para TI) |

> O IP, S.O. e navegador vêm do cabeçalho da requisição (`User-Agent` + IP de origem, respeitando proxy/`X-Forwarded-For`). Guardar também o **User-Agent bruto** para perícia, além da versão interpretada.

## 3. Descrição legível (o diferencial)

Cada evento gera uma frase que **qualquer pessoa entende**, montada a partir dos campos acima. Formato sugerido:

> **João**, em **05/12/2026 às 08:45**, no módulo **Permissões**, **alterou a permissão** do usuário **Juquinha** para **Controle de Estoque: escrita**.
> *Windows 10 · Chrome 123 · IP 198.127.0.98*

Outros exemplos:

> **Maria**, em **05/12/2026 às 14:10**, no módulo **Financeiro**, **registrou o pagamento** da mensalidade de **novembro** do associado **Carlos Andrade** (R$ 450,00).
> *iPhone · Safari 17 · IP 201.9.44.12*

> **Secretaria (Ana)**, em **06/12/2026 às 09:02**, no módulo **Eventos**, **cancelou a inscrição** de **Roberto Lima** no **Torneio de Verão**.
> *Windows 11 · Edge 120 · IP 177.12.8.3*

A interface de auditoria mostra a **frase** por padrão (para diretoria/secretaria) e permite **expandir** para os dados técnicos (para TI).

## 4. Banco de dados separado

- A auditoria grava em um **banco próprio** (ou, no mínimo, um esquema/conexão separada), por três motivos:
  1. **Integridade**: comprometer o banco operacional não apaga a trilha.
  2. **Desempenho**: o volume de auditoria não pesa nas consultas do dia a dia.
  3. **Retenção e backup próprios**: a trilha pode ter política de retenção e backup diferentes.
- A escrita é **assíncrona quando possível** (fila/evento), para não atrasar a resposta ao usuário — mas **garantida** (não se perde se a fila falhar: reprocessar).
- A aplicação tem acesso **somente leitura** ao banco de auditoria pela interface; a escrita passa só pela camada central.

## 5. O que é auditado

Por padrão, **toda** operação de escrita. Em especial (nível "sensível", nunca desligável):

- **Acessos**: login, logout, tentativas falhas, acesso por token público.
- **Dados pessoais**: visualização/edição de dados de associados, dependentes e convidados (LGPD).
- **Financeiro**: lançamentos, baixas, estornos, cancelamentos, alteração de valores.
- **Permissões e usuários**: criação/alteração de papéis, permissões, ativação/desativação de usuários.
- **Configuração**: ativar/desativar módulos, mudar parâmetros, status, numeração.
- **Exclusões e cancelamentos**: qualquer remoção (lógica ou física) e cancelamento.

Leitura de listas comuns (ex.: ver o catálogo de eventos) **não** precisa gerar evento — evitar ruído. O corte é: **mudou algo** ou **acessou dado pessoal/sensível** → audita.

## 6. Consulta e uso

- **Filtros**: por usuário, período, módulo, operação, alvo, IP.
- **Linha do tempo de um registro**: ver todo o histórico de uma inscrição/mensalidade/associado.
- **Exportação** para PDF/planilha (relatório de auditoria para a diretoria).
- **Alertas** (futuro): padrões suspeitos (muitas falhas de login, acesso fora de horário).

## 7. LGPD

> **Estado:** mínimo de LGPD ✅ implementado — consentimento no cadastro (com validação no servidor), página pública de Política de Privacidade (`/privacidade`), exportação de dados pelo associado (portal) e pela administração, e exclusão lógica que preserva o histórico. Detalhes em `framework-docs/acessibilidade-e-lgpd.md`.

A trilha de auditoria **contém dados pessoais** (quem acessou o quê). Portanto:
- Tem **base legal** (legítimo interesse / obrigação) e **retenção definida**.
- É protegida com os mesmos cuidados dos demais dados (acesso restrito a quem tem permissão de auditoria).
- Não expõe dados sensíveis desnecessários na descrição legível.

## 8. Requisito relacionado

Formalizado em [11 — Requisitos](11-requisitos.md): **RF22** (auditoria obrigatória), **RNF07** (auditabilidade) e **RNF14** (banco de auditoria separado e imutável).
