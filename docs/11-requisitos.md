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
- **RF09** Reservar quadras/espaços por horário, respeitando regras por categoria. *(✅ reservas por horário, com antecedência, limite por pessoa e prazo para cancelar ajustáveis; regras por categoria ainda não, à espera do clube)*
- **RF10** Evitar conflito de horário (dupla reserva). *(✅ garantido pelo banco, por meia hora ocupada)*

### Financeiro
> **Escopo:** **mensalidades e financeiro geral permanecem no sistema atual da empresa + banco** — não serão reconstruídos. O nosso sistema trata apenas a **taxa de evento** (Fase 2) e, no futuro, **integra** (consulta) o sistema financeiro. Os itens abaixo descrevem o modelo de referência; marcados com *(externo)* quando ficam fora da construção.

- **RF11** *(externo)* Mensalidades recorrentes por associado/categoria — controladas pelo sistema financeiro atual; no nosso sistema, só via integração.
- **RF12** Gerar **taxas** de inscrição/evento como contas a receber.
- **RF13** Registrar **recebimentos** (PIX, cartão, dinheiro) e baixar títulos.
- **RF14** Refletir a **situação de inadimplência** no acesso do associado — a situação tem origem no sistema financeiro atual (**integração**); o nosso sistema a consome para liberar/restringir.
- **RF15** Classificar lançamentos por **plano de contas** e **centro de custo**; emitir relatórios.
- **RF16** Integrar com **gateway de pagamento** (PIX/cartão) para cobrança online.

### Acesso externo
- **RF17** Portal do **associado** (ver inscrições, mensalidades, reservas, dependentes).
- **RF18** Portal do **parceiro**.
- **RF19** Página **pública** de inscrição para **convidados** (sem conta, por token).
- **RF20** API REST para app/integrações.
- **RF25** **Páginas públicas de divulgação** (sem login): página do evento, informativos, calendário público, institucional — só leitura, sem dado pessoal (ver [10 §0](10-acesso-externo.md)).

### Administração
- **RF21** RBAC com papéis (diretoria, secretaria, financeiro, professor, associado, parceiro), com **motor central** e permissões declaradas por módulo (ver [08 §6](08-permissoes-e-papeis.md)).
- **RF22** **Auditoria obrigatória** de **tudo que altera dados** (e de acessos a dados pessoais), automática, imutável, em **banco separado**, com **descrição legível** para leigos (ver [15](15-auditoria.md)).
- **RF23** Configurações parametrizáveis (categorias, valores, numeração, status).
- **RF24** **Notificações** em três canais: **internas** (caixa de avisos no sistema), **push do navegador** (Web Push) e **externas** (e-mail/WhatsApp) — para confirmação de inscrição, vencimento de mensalidade, lembrete de evento (ver [04 §5.4](04-modulos.md)).
- **RF26** **Arquitetura modular**: ativar/desativar módulos sem afetar o núcleo nem os demais; implementação progressiva (ver [03](03-sistema-de-plugins.md)).

## 2. Requisitos não funcionais (RNF)

- **RNF01 Segurança**: senhas com hash forte; proteção contra força bruta; CSRF; rate limiting; tokens com expiração/escopo; CAPTCHA em formulários públicos.
- **RNF02 Negar por padrão / isolamento interno × externo**: **tudo é privado por padrão** — página, rota, módulo, campo ou dado só abre se explicitamente liberado (ver [10 §0](10-acesso-externo.md)); portal e página pública jamais acessam a área interna; consultas externas sempre filtradas pelo dono.
- **RNF03 LGPD**: base legal e consentimento para dados pessoais (associados, dependentes, convidados); política de privacidade; direitos de acesso, correção, exportação e exclusão; minimização de dados; retenção definida; dados **nunca** em parâmetros de URL.
- **RNF04 Disponibilidade**: hospedagem web ou servidor interno; backup automático do banco e dos anexos.
- **RNF05 Desempenho**: listagens paginadas; respostas de API ágeis; picos de inscrição em evento suportados.
- **RNF06 Manutenibilidade**: MVC + camada de serviços; código testável; migrations versionadas; seeds de dados iniciais.
- **RNF07 Auditabilidade**: trilha obrigatória, automática e imutável de quem fez o quê, quando, de onde (IP/S.O./navegador) e em qual módulo (ver [15](15-auditoria.md)).
- **RNF08 Licença**: código próprio sob licença permissiva (MIT) ou fechado, sem herdar obrigações AGPL (ver [00](00-metodologia-e-licenca.md)).
- **RNF09 Acessibilidade e responsividade**: **WCAG 2.1 AA**; pensado para público idoso e com baixa visão (contraste, fontes grandes e ajustáveis, alvos amplos, teclado, leitor de tela); portal e inscrição plenamente usáveis no celular (ver [14 §2](14-ux-ui-e-experiencia.md)).
- **RNF23 Celular primeiro**: todas as telas são desenhadas primeiro para o celular, com o **iPhone (Safari)** como referência de teste; nenhuma rola para o lado a partir de 320 px. Todo campo de senha tem o botão de mostrar e ocultar.
- **RNF10 Observabilidade**: logs de erro e de integrações (pagamento, mensageria).
- **RNF11 Linguagem e tom**: comunicação **refinada, educada e polida**, à altura de um público de alto padrão; sem jargão de TI; mensagens de erro humanas e úteis (ver [14 §3](14-ux-ui-e-experiencia.md)).
- **RNF12 Eficiência, feedback e offline**: nenhuma espera sem feedback de progresso; navegação fluída sem recarregar a página inteira; minimizar requisições (cache, PWA, trabalho offline no possível) (ver [14 §5](14-ux-ui-e-experiencia.md)).
- **RNF13 Usabilidade por convenção**: seguir padrões conhecidos de design; fluxos curtos, um objetivo por tela, prevenção de erro — pensado para usuários leigos (ver [14 §4](14-ux-ui-e-experiencia.md)).
- **RNF14 Auditoria isolada**: trilha em **banco de dados separado**, somente leitura pela aplicação, com retenção e backup próprios (ver [15 §4](15-auditoria.md)).
- **RNF15 Entrada hostil**: todo dado externo (pessoas, provedores, outros sistemas) é validado, normalizado e limitado na chegada, e escapado na saída conforme o destino (ver [16 §15](16-framework-proprio.md)).
- **RNF16 Meios de autenticação substituíveis**: senha, chave de acesso e outros convivem, sem alterar o núcleo nem as permissões. A exigência de um segundo fator é configurável por papel.
- **RNF17 Banco substituível**: trocar entre os bancos suportados (SQLite, PostgreSQL e MariaDB) é configuração, comprovada por testes em cada um.
- **RNF18 Convivência com o legado**: integração com o sistema em Delphi 7 (banco Firebird, que controla as mensalidades) por camada de tradução; a queda de um não derruba o outro; cada informação tem um único sistema dono. *(Base pronta no `sistema-clube`, com simulador; a ligação real aguarda o clube.)*
- **RNF19 Interface sem terceiros**: Bootstrap 5 servido pelo próprio sistema; nenhuma tela depende de CDN.
- **RNF20 Independência de máquina**: um clone limpo do repositório basta para continuar o projeto em outro computador ou conta.
- **RNF21 Confirmação de identidade em ações**: associado ou dependente confirma um pedido ou uma inscrição sem senha, inclusive por rosto no futuro. A foto nunca é guardada; o código do rosto é dado sensível (LGPD) e fica cifrado e separado; sempre há alternativa; menores dependem do responsável.
- **RNF22 Hospedagem flexível**: o mesmo sistema funciona no servidor do clube ou fora dele, sempre com HTTPS e com acesso externo dos associados.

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
- [ ] Auditoria obrigatória e automática, em banco separado, com descrição legível.
- [ ] Núcleo modular: um módulo desativado não afeta o core nem os demais.
- [x] Acessibilidade (WCAG AA) e feedback de estado verificados em cada tela *(por testes automáticos; falta o uso com leitor de tela por pessoas)*.
- [ ] Conformidade LGPD mínima (consentimento, política, exclusão).
- [ ] Testes automatizados dos fluxos críticos.
