# 12 — Adaptação para o Clube de Tênis

Como transformar o modelo de referência (ERP) no **sistema do clube**. Este é o documento de ponte entre "estudar o LivreOS" e "construir o nosso".

## 1. De-para de conceitos

| LivreOS (referência) | Clube de tênis | Observação |
|----------------------|----------------|------------|
| Cliente | **Associado** (titular) | centro do cadastro |
| Grupo econômico (matriz/filiais) | **Titular + dependentes** | mesma lógica de "vê o do grupo" |
| Contato / Sócio | **Dependente / responsável** | |
| (novo) | **Parceiro** | pessoa/empresa parceira |
| (novo) | **Convidado** | sem conta; acesso por token |
| Ordem de Serviço | **Inscrição em evento** / **Reserva** / solicitação | o "processo" central muda de natureza |
| Status de OS | **Status de inscrição/reserva** | configurável (pendente, confirmada, cancelada, lista de espera) |
| Produto | **Item** (bar, loja, material) | opcional |
| Serviço | **Evento / Aula / Mensalidade** | o "serviço" vira oferta do clube |
| Pedido de Venda / PDV | **Venda** (bar/bilheteria) | opcional |
| Proposta comercial | (geralmente não se aplica) | pode virar "convite formal" |
| Conta a receber | **Mensalidade / Taxa de inscrição / Cobrança** | |
| Pagamento recorrente | **Mensalidade recorrente** | direto |
| Equipamento | (opcional) **Armário/ativo do associado** | |
| Portal do cliente | **Portal do associado/parceiro** | |
| Acesso público por token | **Inscrição pública de convidado** | |

## 2. O que **reusar** (traduzir quase direto)

- **Cadastro central** com múltiplos contatos/endereços → Associado + dependentes.
- **RBAC + acesso operacional** → separar diretoria/funcionários dos associados (externos).
- **Recorrência financeira** → mensalidades.
- **Geração de cobrança a partir de uma operação** → inscrição gera taxa.
- **Baixa de títulos + movimentações + plano de contas/centros de custo** → tesouraria do clube.
- **Portal externo isolado** → portal do associado.
- **Acesso público por token** → inscrição de convidado.
- **Auditoria** de ações sensíveis.
- **Notificações** (confirmações, lembretes, vencimentos).
- **Status configuráveis** e **numeração sequencial**.

## 3. O que **adaptar** (muda de natureza)

- O "processo central" deixa de ser **Ordem de Serviço** e passa a ser **Evento + Inscrição** e **Reserva**. A mecânica (itens, status, anexos, logs, geração de cobrança) é parecida, mas o domínio é outro.
- "Serviço" vira **oferta do clube** (evento/aula/plano).
- "Grupo econômico" vira **titular ↔ dependentes**.

## 4. O que **remover** (não é de clube)

- NCM/fiscal industrial, composição de produto, variações complexas.
- Adquirentes/taxas de maquininha detalhados (manter simples no início; o gateway online cobre muito).
- Compras/importação de NF, impressão térmica de OS (a menos que haja bar/loja).
- Multi-empresa complexo (o clube é um só; usar unidades se necessário).

## 5. O que **acrescentar** (novo, próprio de clube)

- **Categoria de associação** (titular, familiar, temporário, etc.) com regras e valores.
- **Evento** (torneio, aulão, festa): vagas, período de inscrição, valores por perfil, lista de espera.
- **Inscrição**: quem, qual evento, status, pagamento, convidados trazidos.
- **Reserva de quadra/espaço**: calendário, regras por categoria, anti-conflito.
- **Mensalidade** e **situação do associado** (adimplente/inadimplente/suspenso) ligada ao acesso.
- **Carteirinha / controle de acesso físico** (futuro; integração com catraca).
- **Convite** (associado convida; gera link/token para o convidado).

## 6. Esboço do modelo de dados do clube

```mermaid
erDiagram
    ASSOCIADO ||--o{ DEPENDENTE : tem
    ASSOCIADO }o--|| CATEGORIA_ASSOCIACAO : pertence
    ASSOCIADO ||--o{ MENSALIDADE : deve
    ASSOCIADO ||--o{ INSCRICAO : faz
    ASSOCIADO ||--o{ RESERVA : faz
    ASSOCIADO ||--o{ CONVITE : emite

    EVENTO ||--o{ INSCRICAO : recebe
    EVENTO }o--|| STATUS_EVENTO : "está em"
    INSCRICAO }o--o| CONVIDADO : "pode trazer"
    INSCRICAO ||--o{ COBRANCA : gera
    CONVITE ||--o| CONVIDADO : gera
    CONVIDADO ||--o{ INSCRICAO : "faz (por token)"

    MENSALIDADE ||--o{ COBRANCA : "é"
    COBRANCA ||--o{ BAIXA : quitada_por
    BAIXA }o--|| MOVIMENTACAO : gera
    MOVIMENTACAO }o--|| CONTA : afeta

    RESERVA }o--|| QUADRA : ocupa

    USUARIO }o--o| ASSOCIADO : "portal"
    USUARIO }o--o{ PAPEL : tem
    PAPEL }o--o{ PERMISSAO : concede
```

Entidades novas essenciais: **Associado, Dependente, CategoriaAssociacao, Parceiro, Convidado, Convite, Evento, Inscricao, Reserva, Quadra, Mensalidade**. As financeiras (**Cobranca/Conta a Receber, Baixa, Movimentacao, Conta, PlanoConta, CentroCusto**) vêm quase direto da referência.

## 7. Fluxos próprios do clube (derivados de [06](06-fluxos-de-negocio.md))

1. **Inscrição de associado em evento**: logado → escolhe evento → confirma → gera taxa → paga → comprovante.
2. **Inscrição de convidado**: link público (token) → formulário + LGPD → cria inscrição + taxa → pagamento online → comprovante. (ver [10 §4](10-acesso-externo.md))
3. **Mensalidade**: tarefa recorrente gera cobrança mensal por associado/categoria → associado paga pelo portal → baixa automática → situação atualizada.
4. **Reserva de quadra**: associado escolhe horário → sistema valida conflito e regra da categoria → confirma.
5. **Inadimplência**: mensalidade vencida → notifica → após prazo, muda situação e restringe acesso/inscrições.

## 8. Caminho de implementação (decidido)

**Stack definida:** **PHP puro com framework próprio e enxuto** (PSR + DDD + data-driven, apoiado em bibliotecas consagradas), documentado por si só para a integração futura com outro sistema. Ver [16 — Framework próprio](16-framework-proprio.md) e [02 §10](02-arquitetura.md).

Implementar **a partir desta spec** (não copiando o LivreOS), sob **licença própria (MIT)**, escrevendo do zero apenas o **domínio do clube** e reusando bibliotecas PSR maduras para a infraestrutura.

## 9. Faseamento sugerido (MVP → completo)

1. **MVP**: Associados + Categorias + Dependentes + Portal do associado + RBAC + Auditoria (ver [17](17-mvp.md)).
2. **Fase 2**: Eventos + Inscrições (associado e **convidado por token**) + cobrança online da taxa de evento.
3. **Fase 3**: Reservas de quadra + notificações (e-mail/WhatsApp).
4. **Fase 4**: App (API), relatórios avançados, integrações (gateway, **sistema financeiro**, controle de acesso físico).

> **Mensalidades/financeiro não entram no escopo de construção**: já são controladas pela empresa em outro sistema e pelo banco. A relação com o nosso sistema será por **integração** (consulta), não por reconstrução.
