# 11 — Requisitos

Requisitos consolidados para o **novo sistema do clube**, derivados do estudo de referência e do objetivo do projeto.

## 1. Requisitos funcionais (RF)

### Cadastro e sócios
- **RF01** Cadastrar associados (titulares) com dados pessoais, categoria de associação e situação (ativo, inadimplente, suspenso).
- **RF02** Cadastrar **dependentes** vinculados a um titular.
- **RF03** Cadastrar **parceiros** e **convidados**.
- **RF04** Gerenciar categorias de associação (ex.: titular, familiar, temporário) com regras próprias.

### Eventos e inscrições
- **RF05** Criar **eventos** (torneios, aulões, confraternizações) com data, vagas, valores por perfil e período de inscrição.
- **RF06** Permitir **inscrição** de associados (logados) e **convidados** (link público por token).
- **RF07** Controlar vagas, lista de espera e encerramento automático de inscrições.
- **RF08** Emitir **comprovante** de inscrição e confirmação de vaga.

### Reservas (quadras/espaços) — opcional conforme escopo
- **RF09** Reservar quadras/espaços por horário, respeitando regras por categoria.
- **RF10** Evitar conflito de horário (dupla reserva).

### Financeiro
- **RF11** Gerar **mensalidades** recorrentes por associado/categoria, com reajuste.
- **RF12** Gerar **taxas** de inscrição/evento como contas a receber.
- **RF13** Registrar **recebimentos** (PIX, cartão, dinheiro) e baixar títulos.
- **RF14** Controlar **inadimplência** e refletir na situação do associado/acesso.
- **RF15** Classificar lançamentos por **plano de contas** e **centro de custo**; emitir relatórios.
- **RF16** Integrar com **gateway de pagamento** (PIX/cartão) para cobrança online.

### Acesso externo
- **RF17** Portal do **associado** (ver inscrições, mensalidades, reservas, dependentes).
- **RF18** Portal do **parceiro**.
- **RF19** Página **pública** de inscrição para **convidados** (sem conta).
- **RF20** API REST para app/integrações.

### Administração
- **RF21** RBAC com papéis (diretoria, secretaria, financeiro, professor, associado, parceiro).
- **RF22** **Auditoria** de ações sensíveis (financeiro, cancelamentos, acesso a dados de associados).
- **RF23** Configurações parametrizáveis (categorias, valores, numeração, status).
- **RF24** **Notificações** (e-mail/WhatsApp) para confirmação de inscrição, vencimento de mensalidade, lembrete de evento.

## 2. Requisitos não funcionais (RNF)

- **RNF01 Segurança**: senhas com hash forte; proteção contra força bruta; CSRF; rate limiting; tokens com expiração/escopo; CAPTCHA em formulários públicos.
- **RNF02 Isolamento interno × externo**: portal e página pública jamais acessam a área interna; consultas externas sempre filtradas pelo dono.
- **RNF03 LGPD**: base legal e consentimento para dados pessoais (associados, dependentes, convidados); política de privacidade; direitos de acesso, correção, exportação e exclusão; minimização de dados; retenção definida; dados **nunca** em parâmetros de URL.
- **RNF04 Disponibilidade**: hospedagem web ou servidor interno; backup automático do banco e dos anexos.
- **RNF05 Desempenho**: listagens paginadas; respostas de API ágeis; picos de inscrição em evento suportados.
- **RNF06 Manutenibilidade**: MVC + camada de serviços; código testável; migrations versionadas; seeds de dados iniciais.
- **RNF07 Auditabilidade**: trilha de quem fez o quê e quando nas ações sensíveis.
- **RNF08 Licença**: código próprio sob licença permissiva (MIT) ou fechado, sem herdar obrigações AGPL (ver [00](00-metodologia-e-licenca.md)).
- **RNF09 Acessibilidade e responsividade**: portal e inscrição usáveis em celular.
- **RNF10 Observabilidade**: logs de erro e de integrações (pagamento, mensageria).

## 3. Restrições e premissas
- Uso **interno** do clube + **acesso externo** de associados/parceiros/convidados.
- Um único clube (possivelmente com unidades) — multi-tenant pode ser simplificado.
- Pagamentos online dependem de contratar um **gateway**; Claude/sistema não movimenta dinheiro sozinho.
- A stack final (Laravel novo, base MIT adaptada, etc.) é decisão do clube (ver [02 §10](02-arquitetura.md) e [12](12-adaptacao-clube-tenis.md)).

## 4. Critérios de pronto (Definition of Done) para a base
- [ ] Modelo de dados do clube implementado (associados, eventos, inscrições, mensalidades).
- [ ] RBAC com papéis e permissões semeados.
- [ ] Portal do associado funcional e isolado da área interna.
- [ ] Inscrição pública de convidado com cobrança e comprovante.
- [ ] Geração de mensalidades recorrentes.
- [ ] Auditoria das ações sensíveis.
- [ ] Conformidade LGPD mínima (consentimento, política, exclusão).
- [ ] Testes automatizados dos fluxos críticos.
