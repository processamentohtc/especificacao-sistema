# 06 — Fluxos de Negócio

Fluxos principais do sistema de referência, descritos passo a passo. Servem de modelo para os fluxos equivalentes do clube (ver [12](12-adaptacao-clube-tenis.md)).

## 1. Ciclo de vida de uma Ordem de Serviço

```mermaid
flowchart LR
    A[Abertura da OS] --> B[Atribui cliente,<br/>equipamento e técnicos]
    B --> C[Adiciona produtos<br/>e serviços]
    C --> D[Execução +<br/>apontamentos]
    D --> E[Checklist e anexos]
    E --> F[Assinatura do cliente<br/>por token]
    F --> G[Encerramento]
    G --> H[Gera conta a receber]
    G --> I[Inicia garantia]
    D -.notifica.-> J[Cliente avisado<br/>de mudança de status]
```

**Passos:**
1. Abertura: cria-se a OS com cliente, equipamento e status inicial.
2. Composição: adicionam-se produtos (baixa de estoque) e serviços (com horas/cobrança).
3. Execução: técnicos registram apontamentos; status muda ao longo do caminho; cada mudança pode notificar o cliente.
4. Validação: checklist respondido, anexos adicionados.
5. Assinatura: cliente assina digitalmente (link por token, com trilha de auditoria).
6. Encerramento: OS finalizada; gera-se a cobrança (conta a receber) e inicia-se a garantia.
7. Pós: edição de OS encerrada é controlada por permissão específica.

## 2. Venda (Pedido de Venda / PDV)

```mermaid
flowchart LR
    A[Novo pedido] --> B[Seleciona cliente<br/>e tabela de preço]
    B --> C[Adiciona itens]
    C --> D{Desconto<br/>dentro do limite?}
    D -- não --> E[Bloqueia / exige<br/>papel autorizado]
    D -- sim --> F[Fecha pedido]
    F --> G[Baixa estoque]
    F --> H[Gera cobrança]
    H --> I[Recebe pagamento<br/>forma + adquirente]
```

**Regras:** desconto respeita o **limite por papel**; cancelamento pode ser total ou parcial e é auditado; a numeração é sequencial e configurável.

## 3. Orçamento → Proposta → Venda

```mermaid
flowchart LR
    A[Cria proposta] --> B[Adiciona itens]
    B --> C[Gera documento<br/>DOCX/HTML por modelo]
    C --> D[Envia ao cliente]
    D --> E{Aprovada?}
    E -- sim --> F[Converte em pedido de venda]
    E -- não --> G[Expira pela validade]
```

## 4. Recebimento financeiro (baixa de título)

```mermaid
flowchart LR
    A[Conta a receber<br/>em aberto] --> B[Registrar baixa]
    B --> C[Informa valor,<br/>forma e conta bancária]
    C --> D{Cartão?}
    D -- sim --> E[Aplica taxa do<br/>adquirente/bandeira]
    D -- não --> F[Sem taxa]
    E --> G[Gera movimentação]
    F --> G
    G --> H[Classifica por plano<br/>de conta e centro de custo]
    H --> I[Conta quitada<br/>total ou parcialmente]
```

Estorno e desconciliação revertem a baixa, com auditoria.

## 5. Geração recorrente (mensalidades/assinaturas)

```mermaid
flowchart LR
    A[Regra recorrente<br/>ativa] --> B[Tarefa agendada roda]
    B --> C{Chegou o dia<br/>do ciclo?}
    C -- sim --> D[Gera conta a receber/pagar<br/>do período]
    D --> E[Aplica reajuste<br/>se configurado]
    C -- não --> F[Aguarda próximo ciclo]
```

Este fluxo é a base direta para **mensalidades de associados** no clube.

## 6. Portal externo — acompanhamento e chamado (base do portal do associado)

```mermaid
sequenceDiagram
    actor C as Usuário externo (cliente)
    participant P as Portal
    participant S as Sistema
    C->>P: Login (e-mail + senha)
    P->>S: Autentica usuário vinculado a um cliente
    S-->>P: Mostra apenas o menu do portal
    C->>P: Vê suas OS (e do grupo econômico)
    C->>P: Abre chamado (assunto, descrição, prioridade, anexo)
    P->>S: Registra chamado ligado ao cliente
    S-->>C: Acompanhamento e respostas
```

**Pontos-chave para o clube:**
- O usuário externo vê **apenas** o que é dele (suas OS/inscrições) — nunca a área interna.
- Suporte a **grupo** (matriz/filiais) → no clube, um titular pode ver os **dependentes**.
- Abertura de solicitações (chamados) → no clube, **inscrição em evento** ou **reserva**.

## 7. Acesso público por token (sem login)

```mermaid
sequenceDiagram
    actor V as Visitante (sem conta)
    participant S as Sistema
    V->>S: Acessa URL com token único
    S->>S: Valida token e localiza o recurso
    S-->>V: Mostra só aquele recurso (ex.: assinar OS, consultar equipamento)
    V->>S: Executa a ação permitida
    S->>S: Registra o acesso (auditoria)
```

**Para o clube:** base da **página pública de inscrição em evento** aberta a convidados — um link por evento, sem exigir conta.

## 8. Autorização em toda ação

Transversal a todos os fluxos: antes de executar, o sistema verifica **login + acesso operacional + permissão específica** (administrador ignora a checagem). Ações sensíveis (cancelar, excluir, mexer no financeiro) são **auditadas**. Ver [08](08-permissoes-e-papeis.md).
