# 04 — Módulos e suas Interações

Inventário funcional dos módulos do sistema de referência. Cada módulo descreve **o que faz** (não como o código é escrito).

## Mapa geral

```mermaid
flowchart TB
    subgraph Cadastros
        CLI[Clientes / Sócios]
        FOR[Fornecedores / Contatos]
        EMP[Empresas / Grupos]
    end
    subgraph Catalogo[Catálogo & Estoque]
        PRD[Produtos + variações]
        SRV[Serviços]
        DEP[Depósitos / Estoque]
    end
    subgraph Operacao[Operação]
        OS[Ordens de Serviço]
        PV[Pedidos de Venda / PDV]
        PROP[Propostas Comerciais]
        EQP[Equipamentos]
    end
    subgraph Financeiro
        CR[Contas a Receber]
        CP[Contas a Pagar]
        MOV[Movimentações / Caixa]
        PLAN[Plano de Contas / Centros de Custo]
    end
    subgraph Gestao[Administração]
        RBAC[Usuários / Papéis / Permissões]
        AUD[Auditoria]
        CFG[Configurações]
        NOT[Notificações]
    end

    CLI --> OS
    CLI --> PV
    CLI --> PROP
    PRD --> OS
    PRD --> PV
    SRV --> OS
    PRD --> DEP
    OS --> CR
    PV --> CR
    PROP --> PV
    CR --> MOV
    CP --> MOV
    MOV --> PLAN
    EQP --> OS
    RBAC -.controla.-> Operacao
    RBAC -.controla.-> Financeiro
    AUD -.registra.-> Operacao
    AUD -.registra.-> Financeiro
    NOT -.avisa.-> CLI
```

---

## 1. Cadastros

### 1.1 Clientes e Sócios
Cadastro central de pessoas/empresas atendidas. Suporta **pessoa física, jurídica e estrangeira**, dados comerciais, endereços e contatos múltiplos, vínculo a **grupo econômico** (matriz/filiais) e a marcação de atributos (ex.: condomínio, dados empresariais). "Sócio" é um cadastro relacionado (quadro societário / responsáveis).

### 1.2 Fornecedores e Contatos
Fornecedores são **contatos** marcados como tal (podendo ou não estar ligados a um cliente). Contatos guardam telefone, e-mail, WhatsApp.

### 1.3 Empresas e Grupos Econômicos
Suporte a **múltiplas empresas** (emitentes) e agrupamento de clientes em **grupos econômicos** para visão consolidada.

### 1.4 Documentos
Anexos documentais categorizados, associáveis a cadastros.

**Interações:** alimenta Operação (OS, vendas, propostas) e Financeiro (quem paga/recebe).

---

## 2. Catálogo e Estoque

### 2.1 Produtos
Cadastro rico: categorias, código/SKU, preços, **variações** (atributos como cor/tamanho), **composições** (produto formado por outros), **fornecedores** do produto, **imagens**, **tabelas de preço** múltiplas e código fiscal (NCM).

### 2.2 Serviços
Cadastro de serviços com categorias, preço, tipo de comissão e imagens.

### 2.3 Depósitos / Estoque
Controle de quantidade por **depósito**; baixa de estoque nas vendas/OS.

**Interações:** produtos e serviços entram em OS, pedidos de venda e propostas; estoque é movimentado por essas operações.

---

## 3. Operação

### 3.1 Ordens de Serviço (núcleo)
Entidade central do sistema de referência. Uma OS reúne:
- Cliente, equipamento e responsáveis técnicos
- **Produtos** e **serviços** aplicados (com quantidades, preços, horas)
- **Status configurável** (o clube pode definir o próprio ciclo)
- **Anexos**, **apontamentos** (registro de execução), **logs** (histórico), **tags**, **documentos**
- **Assinatura digital** do cliente (com token, eventos de auditoria da assinatura)
- **Termo de garantia** e prazo de garantia
- **Checklist** (modelo de checklist + respostas)
- Vínculo a **contas a receber** (cobrança)
- Marcação de "coberto por contrato" e controle de reabertura/edição de OS encerrada

### 3.2 Pedidos de Venda / PDV
Venda de produtos/serviços: itens, descontos (com **limite de desconto** por papel), **tabela de preço**, numeração configurável, logs, cancelamento (total/parcial), geração de cobrança. O **PDV** é a frente de caixa (venda rápida).

### 3.3 Propostas Comerciais
Orçamentos formais: itens, numeração sequencial, **modelos de documento** (DOCX/HTML com variáveis), conversão em pedido de venda. Validade de orçamento configurável.

### 3.4 Equipamentos
Bens associados a clientes/OS, com **acesso público por token** (consulta externa sem login).

**Interações:** Operação consome Catálogo, movimenta Estoque e gera títulos no Financeiro.

---

## 4. Financeiro

### 4.1 Contas a Receber e a Pagar
Títulos com vencimento, status, vínculo à origem (OS, venda, etc.), anexos, **centro de custo** e **plano de contas**, categorias/tags financeiras, e versões **recorrentes** (geração automática periódica, com reajuste).

### 4.2 Movimentações / Caixa
Lançamentos em **contas bancárias**, **baixas** de títulos (quitação), **transferências** entre contas, **conciliação** bancária, estorno/desconciliação, e taxas (ex.: taxa de recebimento de cartão).

### 4.3 Formas de Pagamento e Adquirentes
Formas de pagamento (incluindo **PIX** com chaves) e **adquirentes** (maquininhas) com contas, bandeiras e **taxas** por bandeira/parcelamento.

### 4.4 Estrutura contábil
**Plano de contas** e **centros de custo** para classificar entradas/saídas; **relatórios** e **simulador**.

**Interações:** recebe títulos da Operação; registra tudo em movimentações; classifica por plano/centro; é fortemente auditado.

---

## 5. Administração

### 5.1 Usuários, Papéis e Permissões
RBAC completo (ver [08](08-permissoes-e-papeis.md)): usuários com perfil, papéis, permissões granulares, administrador com acesso total, e conceito de acesso operacional.

### 5.2 Auditoria
Registro de ações sensíveis: **login/acessos**, **acesso a dados de clientes**, **cancelamentos/exclusões**, e **movimentações financeiras**.

### 5.3 Configurações do Sistema
Parâmetros globais (chave-valor), **status de OS**, limites de desconto, termos de garantia, configurações de pedidos/propostas, estoque, notificações e **gestão de plugins**.

### 5.4 Notificações
Módulo de comunicação do sistema. No clube, deve cobrir **três canais**:

1. **Notificações internas** — uma "caixa de avisos" dentro do sistema (sino com contador, lista de lidas/não lidas), semelhante a **mensagens internas**. Usada para avisar associados e funcionários sobre inscrições confirmadas, mensalidade a vencer, reserva confirmada, mudança em evento, etc.
2. **Push do navegador** — *push notifications* via Web Push (com consentimento do usuário), para alcançar a pessoa **mesmo com o sistema fechado** (ex.: "Sua vaga no Torneio de Verão foi confirmada"). Requer PWA/Service Worker (ver [14 §5.2](14-ux-ui-e-experiencia.md)).
3. **Externos** — e-mail e, no futuro, WhatsApp, para confirmações e lembretes (ver [11 RF24](11-requisitos.md)).

**Mensagens internas (definido pelo clube em 08/12/2026):** funcionam como **e-mails internos**, no modelo do Adianti Framework, e **não como chat em tempo real**. Três usos:
- **Sistema → usuários:** avisos gerados por um fato ("o funcionário X realizou o pedido de compra nº 1213"), entregues ao **responsável do setor**, com acesso direto ao registro.
- **Entre usuários da empresa:** registro, documentação e acompanhamento de processos internos. A mensagem pode ficar ligada a um registro e não se apaga.
- **Secretaria ↔ associado:** pouco uso; a conversa do dia a dia continua no WhatsApp.

Regras e perguntas em aberto no ADR 0017 do `sistema-clube`. Depende dos **setores** (módulo pronto no `sistema-clube`) e dos **responsáveis** por eles, a definir. Setores atuais: Secretaria, Portaria, Limpeza, Cozinha, Bar, Manutenção e Quadras; o clube precisa poder criar outros.

Características desejadas: **preferências por usuário** (quais avisos recebe e por qual canal), envio **assíncrono** (fila), modelos de mensagem com a linguagem refinada do clube (ver [14 §3](14-ux-ui-e-experiencia.md)), e registro de entrega. É um **módulo** como os demais — pode evoluir por partes sem afetar o núcleo (ver [03](03-sistema-de-plugins.md)).

---

## 6. Como os módulos conversam (resumo)

1. **Cadastros** são a base: quase tudo aponta para um cliente/associado.
2. **Catálogo** fornece o que é vendido/aplicado; **Estoque** é movimentado por Operação.
3. **Operação** (OS/venda/proposta) é onde o valor é gerado; ela cria **títulos** no Financeiro.
4. **Financeiro** quita títulos em **movimentações**, classificadas por plano/centro.
5. **RBAC** controla quem faz o quê (motor central — ver [08 §6](08-permissoes-e-papeis.md)); **Auditoria** registra **tudo** que muda, de forma obrigatória e em banco separado (ver [15](15-auditoria.md)); **Notificações** avisam os envolvidos por canal interno, push e externo.
6. **Configurações** parametrizam o comportamento (status, limites, numeração) sem mexer no código.

> Para o clube, o eixo "Operação → Financeiro" se traduz em **Inscrição/Reserva → Cobrança**, e "Cadastros" vira o **quadro de associados/parceiros/convidados**. Ver [12](12-adaptacao-clube-tenis.md).
