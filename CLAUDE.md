# CLAUDE.md — Especificação do Sistema (Clube de Tênis)

Este repositório é a **especificação funcional** do sistema de gestão do clube de tênis. É
**documentação**, não código. A implementação vive no repositório separado
`processamentohtc/sistema-clube` (privado, MIT), que tem o seu próprio `CLAUDE.md`.

> **Leia primeiro:** `README.md` (índice) e `docs/00-metodologia-e-licenca.md` (as regras do jogo).

## 1. Regra inviolável: clean-room

Esta spec descreve **funcionalidades, fluxos e conceitos** (não protegidos por direito autoral), com
texto **independente**, a partir do estudo do ERP **LivreOS** (licenciado **AGPL-3.0**).

- **NUNCA** copiar código-fonte, trecho de view ou texto literal do LivreOS para cá nem para o sistema.
- Este repo e o sistema derivado são **MIT**. A separação "estudar a funcionalidade" × "copiar o código"
  é o que mantém isso legalmente seguro. Em dúvida, reescrever com as próprias palavras.

## 2. Diretrizes não-negociáveis do produto (refletir em toda doc nova)

1. Tudo **privado por padrão** (negar por omissão); RBAC central.
2. **Auditoria** obrigatória, automática, imutável, em **banco separado** e **legível para leigos** (doc 15).
3. **Modularidade real** (módulo desligado não afeta o núcleo).
4. **UX** para público leigo/idoso (**WCAG AA**) e **linguagem refinada**; feedback de estado sempre (doc 14).
5. **Mensalidades/financeiro FORA do escopo** — só integração de consulta no futuro.
6. **Entrada hostil**, meios de login e banco substituíveis, legado por camada de tradução, interface sem CDN e
   independência de máquina (doc 11, RNF15–RNF22; doc 16 §15).

## 3. Índice (docs/)

`00` metodologia/licença · `01` visão geral · `02` arquitetura · `03` plugins · `04` módulos ·
`05` modelo de dados · `06` fluxos · `07` telas · `08` permissões/papéis · `09` API REST ·
`10` acesso externo · `11` requisitos · `12` adaptação ao clube · `13` glossário · `14` UX/UI ·
`15` auditoria · `16` framework próprio · `17` MVP · `18` ordem de construção.

## 4. Estado

- **Especificação:** ✅ documentada (00–18).
- **Stack decidida:** PHP + framework próprio (PSR/DDD/data-driven) — doc 16.
- **Implementação:** **MVP completo** no repo `sistema-clube`; **Fase 2 em andamento** (Eventos,
  Inscrições, Convidado por token e Pagamentos prontos; falta o provedor de pagamento real) — escopo em `docs/17` §3, ordem em `docs/18`.

- **Próximo trabalho:** a "ordem sugerida" (concluídas: E5.1, E5.2, E8, que dá a cada módulo a própria pasta e um gerador; E7.1, com as telas de usuários e papéis, E5.4, com a auditoria detalhada, E5.3, com as telas da equipe, E6, com a base de integração, E7, pronta para publicar, e E5.5, com a acessibilidade; a fundação está concluída). Fase 3: F3.1, quadras e reservas, concluída; a seguir, mensagens internas (F3.2). Tudo em `framework-docs/planejamento.md`, no `sistema-clube`.

## 5. Ao editar

- Manter os docs **consistentes com o que foi implementado** (os cabeçalhos "Estado:" apontam o que já
  existe no `sistema-clube`). Quando o comportamento do sistema mudar, atualizar a spec **junto**.
- Usar os termos do **glossário (13)**; linguagem clara, sem jargão desnecessário.
- Ao concluir, **commitar e dar push** — e, quando a mudança espelha código, atualizar os dois repos.
