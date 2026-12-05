# 13 — Glossário

Termos de domínio usados nesta especificação.

## Negócio — clube
- **Associado (titular)**: pessoa com vínculo associativo, responsável por dependentes e mensalidade.
- **Dependente**: pessoa vinculada a um titular (familiar), com direitos próprios.
- **Parceiro**: pessoa/empresa com relação de parceria com o clube (benefícios/eventos).
- **Convidado**: pessoa externa sem conta, que acessa uma inscrição por **link público/token**.
- **Convite**: autorização emitida por um associado que gera acesso a um convidado.
- **Categoria de associação**: classificação do associado (titular, familiar, temporário...) com regras e valores.
- **Evento**: atividade do clube com inscrição (torneio, aulão, festa).
- **Inscrição**: registro da participação de alguém em um evento.
- **Reserva**: ocupação de uma quadra/espaço por horário.
- **Mensalidade**: cobrança recorrente do associado.
- **Situação do associado**: adimplente, inadimplente, suspenso — afeta acesso.

## Negócio — referência (LivreOS)
- **Ordem de Serviço (OS)**: processo central do ERP de referência (atendimento/serviço).
- **Pedido de Venda / PDV**: venda de itens; frente de caixa.
- **Proposta comercial**: orçamento formal com documento gerado por modelo.
- **Conta a receber/pagar**: título financeiro com vencimento.
- **Baixa de título**: quitação de um título.
- **Movimentação financeira**: lançamento em conta bancária.
- **Plano de contas / Centro de custo**: classificação contábil/gerencial.
- **Adquirente**: operadora de cartão (maquininha).
- **Grupo econômico**: agrupamento de clientes (matriz/filiais).

## Técnico
- **RBAC**: controle de acesso baseado em papéis e permissões.
- **Papel (role)**: conjunto nomeado de permissões.
- **Permissão**: autorização granular para uma ação sobre um recurso.
- **Acesso operacional**: direito de usar a área interna (separa interno de externo).
- **Portal**: área externa autenticada, restrita ao próprio usuário.
- **Token público**: identificador único em URL que libera acesso sem login a um recurso/ação específicos.
- **API REST**: interface HTTP em JSON para app/integrações.
- **Hook (action/filter)**: ponto de extensão do sistema de plugins.
- **Plugin/Módulo**: extensão isolada que se conecta por hooks sem alterar o núcleo.
- **Migration**: evolução versionada do esquema do banco.
- **Seed**: carga de dados iniciais (papéis, permissões, configurações).
- **Soft delete (exclusão lógica)**: marcar como removido sem apagar do banco.
- **Multi-tenant**: isolamento de dados por unidade/locatário.

## Licenciamento
- **AGPL-3.0**: licença copyleft do LivreOS; obriga disponibilizar o código-fonte a usuários que acessam pela rede uma versão modificada.
- **MIT**: licença permissiva; permite uso, modificação e código fechado, exigindo apenas manter o aviso de copyright.
- **Clean-room**: método de reimplementar funcionalidade a partir de especificação, sem copiar o código original — preserva a liberdade de licença.
