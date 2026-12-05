# 05 — Modelo de Dados (conceitual)

Modelo **conceitual** de entidades e relacionamentos, descrito como requisito de domínio. Não é a cópia das migrations originais — é a estrutura lógica que o novo sistema deve representar (com nomes e tipos próprios na implementação).

> Convenções: todas as entidades têm identificador próprio e datas de criação/atualização. Entidades sensíveis usam **exclusão lógica** (soft delete). Campos monetários em decimal; datas em formato ISO.

## 1. ERD do núcleo

```mermaid
erDiagram
    CLIENTE ||--o{ ENDERECO : possui
    CLIENTE ||--o{ CONTATO : possui
    CLIENTE ||--o{ SOCIO : "tem no quadro"
    CLIENTE }o--o| GRUPO_ECONOMICO : pertence
    CLIENTE ||--o{ ORDEM_SERVICO : "é titular"
    CLIENTE ||--o{ PEDIDO_VENDA : compra
    CLIENTE ||--o{ CONTA_RECEBER : deve

    ORDEM_SERVICO ||--o{ OS_PRODUTO : contem
    ORDEM_SERVICO ||--o{ OS_SERVICO : contem
    ORDEM_SERVICO ||--o{ OS_TECNICO : "atribui"
    ORDEM_SERVICO ||--o{ OS_ANEXO : anexa
    ORDEM_SERVICO ||--o{ OS_LOG : registra
    ORDEM_SERVICO ||--o{ OS_ASSINATURA : assina
    ORDEM_SERVICO }o--|| STATUS_OS : "está em"
    ORDEM_SERVICO }o--o| EQUIPAMENTO : refere
    ORDEM_SERVICO ||--o{ CONTA_RECEBER : gera

    PRODUTO ||--o{ OS_PRODUTO : usado_em
    PRODUTO ||--o{ PRODUTO_VARIACAO : tem
    PRODUTO }o--|| CATEGORIA_PRODUTO : classifica
    SERVICO ||--o{ OS_SERVICO : usado_em

    PEDIDO_VENDA ||--o{ PEDIDO_ITEM : contem
    PEDIDO_VENDA ||--o{ CONTA_RECEBER : gera
    PROPOSTA ||--o{ PROPOSTA_ITEM : contem

    CONTA_RECEBER ||--o{ BAIXA_TITULO : quitada_por
    CONTA_PAGAR ||--o{ BAIXA_TITULO : quitada_por
    BAIXA_TITULO }o--|| MOVIMENTACAO : gera
    MOVIMENTACAO }o--|| CONTA_BANCARIA : afeta
    MOVIMENTACAO }o--o| PLANO_CONTA : classifica
    MOVIMENTACAO }o--o| CENTRO_CUSTO : classifica

    USUARIO }o--o{ PAPEL : tem
    PAPEL }o--o{ PERMISSAO : concede
    USUARIO }o--o| CLIENTE : "portal (externo)"
```

## 2. Entidades por módulo (atributos de domínio principais)

### Cadastros
- **Cliente**: tipo de pessoa (F/J/estrangeiro), nome/razão, documento (CPF/CNPJ), dados comerciais, flags (ex.: condomínio), vínculo a grupo econômico, flag de portal externo.
- **Sócio**: dados do sócio/responsável ligado a um cliente.
- **Endereço**: logradouro, número, complemento, bairro, cidade, UF, CEP; vários por cliente.
- **Contato**: nome, cargo, telefone, e-mail, WhatsApp; flag "é fornecedor".
- **Empresa**: emitente (razão social, documento, dados de contato).
- **Grupo Econômico**: nome; agrupa clientes.
- **Documento / Categoria de Documento**: anexos documentais classificados.

### Catálogo e Estoque
- **Produto**: nome, SKU, categoria, preços, NCM, estoque; relações com variações, composições, fornecedores, imagens, tabelas de preço.
- **Produto Variação / Atributo de Variação**: combinações (ex.: tamanho/cor) com preço/estoque próprios.
- **Produto Composição**: produto formado por outros (kit).
- **Serviço / Categoria de Serviço**: nome, preço, comissão, imagens.
- **Depósito**: local de estoque; quantidade por depósito.
- **Tabela de Preço**: preços alternativos por contexto; associação produto↔tabela.

### Operação
- **Ordem de Serviço**: código, cliente, equipamento, status, datas (abertura/prazo/encerramento), garantia, totais, flags de controle (reabertura, coberta por contrato).
- **OS Produto / OS Serviço**: itens da OS (quantidade, preço, horas, tipo de cobrança).
- **OS Técnico**: responsáveis atribuídos.
- **OS Anexo / OS Documento / OS Log / OS Apontamento**: anexos, histórico e registro de execução.
- **OS Assinatura / Token / Evento**: assinatura digital do cliente e trilha de auditoria da assinatura.
- **Status OS**: status configurável (nome, cor, regras).
- **Checklist Model / Answer**: modelos de checklist e respostas por OS.
- **Termo de Garantia**: texto/condições de garantia.
- **Equipamento**: bem do cliente; token de acesso público e registro de acessos.
- **Pedido de Venda / Item / Log**: venda com itens, descontos, numeração, histórico.
- **Proposta Comercial / Item**: orçamento com itens, numeração sequencial, validade.
- **Proposta Documento Modelo**: modelos (DOCX/HTML) com variáveis para gerar a proposta.
- **Limite de Desconto**: teto de desconto por papel; trava de alteração de preço.

### Financeiro
- **Conta a Receber / Pagar**: valor, vencimento, status, origem (OS/venda), centro de custo, plano de conta, categoria/tags, anexos.
- **Conta a Receber/Pagar Recorrente**: regra de geração periódica (+ reajuste).
- **Movimentação Financeira**: lançamento em conta bancária (entrada/saída/transferência/taxa), com classificação e campos de conciliação.
- **Baixa de Título**: quitação (total/parcial) de um título, gerando movimentação; pode ter taxa associada.
- **Conta Bancária**: contas/carteiras do clube.
- **Forma de Pagamento**: dinheiro, cartão, PIX (com chaves), etc.; vínculo a adquirente.
- **Adquirente / Conta / Taxa**: maquininhas, bandeiras e taxas por parcelamento.
- **Plano de Contas / Centro de Custo**: estrutura de classificação contábil/gerencial.
- **Categoria Financeira**: categorias (com cores) para títulos.
- **Pagamento Recorrente**: assinaturas/mensalidades recorrentes.

### Administração
- **Usuário**: nome, e-mail, senha, perfil, flag admin, token de API, vínculo opcional a cliente (portal), soft delete.
- **Papel (Role)**: nome; agrupa permissões; alguns são "operacionais".
- **Permissão**: identificador granular (ex.: ver/criar/editar/excluir por recurso).
- **Configuração**: parâmetros chave-valor globais.
- **Auditorias**: login/acessos, acesso a clientes, cancelar/excluir, financeiro — cada uma com quem, quando, o quê.
- **Notificação ao Usuário / Envio de Notificação de OS**: mensagens internas e envios ao cliente.
- **Tenant**: unidade/locatário para isolamento multi-tenant.
- **Assinatura de Usuário**: imagem/traço de assinatura do funcionário.

## 3. Padrões de dados a herdar

1. **Exclusão lógica** (soft delete) em entidades que não podem sumir do histórico (clientes, OS, títulos).
2. **Campos de origem** nos títulos financeiros (tipo de origem + entidade + id + metadados) para rastrear de onde veio cada cobrança — essencial para relatórios e integrações consistentes.
3. **Status configuráveis** em vez de fixos no código (ex.: status de OS) — dá flexibilidade de negócio.
4. **Numeração sequencial configurável** para documentos (pedidos, propostas).
5. **Tabelas de associação** explícitas para relações N:N (produto↔tabela de preço, usuário↔papel, papel↔permissão, OS↔tag).
6. **Tokens** para acessos públicos (assinatura, consulta de equipamento) com trilha de acesso.

## 4. Observação para o clube

O novo modelo **não** precisa de boa parte das entidades fiscais/industriais (NCM, composição de produto, adquirentes complexos) no início. Precisa, porém, de entidades **novas** próprias de clube: **Associado/Categoria de Associação**, **Evento**, **Inscrição**, **Dependente**, **Convidado**, **Reserva de Quadra**, **Mensalidade**. O de-para completo está em [12 — Adaptação para o clube de tênis](12-adaptacao-clube-tenis.md).
