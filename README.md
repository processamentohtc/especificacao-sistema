# Especificação do Sistema — Clube de Tênis

Base de especificação funcional para a construção de um **sistema de gestão do clube de tênis**, com **estudo de referência** do ERP open source **LivreOS**.

> **Objetivo deste repositório:** documentar *o que* um sistema desse tipo faz — arquitetura, módulos, fluxos, telas, modelo de dados e regras — de forma independente de código, para que o novo sistema seja **construído do zero**, com os padrões adequados e sob **licença própria (permissiva)**, sem herdar obrigações da licença AGPL do LivreOS.

---

## Como este repositório foi feito (importante)

Esta documentação é uma **especificação clean-room**. Ela descreve **funcionalidades, fluxos e conceitos** (que não são protegidos por direito autoral) com texto escrito de forma independente. **Nenhum código-fonte, trecho de view ou texto literal do LivreOS foi copiado** para cá. Entenda o porquê em [docs/00-metodologia-e-licenca.md](docs/00-metodologia-e-licenca.md).

O LivreOS é licenciado sob **AGPL-3.0**. Este repositório e o sistema a ser construído a partir dele são **MIT** (ver [LICENSE](LICENSE)). A separação entre "estudar a funcionalidade" e "copiar o código" é o que torna isso legalmente seguro.

---

## Índice da documentação

| # | Documento | Conteúdo |
|---|-----------|----------|
| 00 | [Metodologia e licença](docs/00-metodologia-e-licenca.md) | Clean-room, limites legais, o que pode e o que não pode |
| 01 | [Visão geral](docs/01-visao-geral.md) | O que é o sistema de referência, escopo, stack, propósito |
| 02 | [Arquitetura](docs/02-arquitetura.md) | Camadas, padrões, RBAC, API, PDF/DOCX; arquitetura recomendada |
| 03 | [Sistema de plugins](docs/03-sistema-de-plugins.md) | Mecanismo de extensibilidade por hooks (conceitual) |
| 04 | [Módulos](docs/04-modulos.md) | Inventário de módulos e mapa de interações |
| 05 | [Modelo de dados](docs/05-modelo-de-dados.md) | Entidades, atributos e relacionamentos (ERD) |
| 06 | [Fluxos de negócio](docs/06-fluxos-de-negocio.md) | Fluxos principais passo a passo |
| 07 | [Telas](docs/07-telas.md) | Inventário de telas por módulo |
| 08 | [Permissões e papéis](docs/08-permissoes-e-papeis.md) | RBAC: papéis, permissões, matriz de acesso |
| 09 | [API REST](docs/09-api-rest.md) | Contrato da API, autenticação, padrões |
| 10 | [Acesso externo](docs/10-acesso-externo.md) | Portais e acesso público por token (central para o clube) |
| 11 | [Requisitos](docs/11-requisitos.md) | Requisitos funcionais e não-funcionais |
| 12 | [Adaptação para o clube de tênis](docs/12-adaptacao-clube-tenis.md) | O que reusar, mudar, remover e acrescentar |
| 13 | [Glossário](docs/13-glossario.md) | Termos de domínio |
| 14 | [UX/UI e experiência](docs/14-ux-ui-e-experiencia.md) | Acessibilidade, linguagem, usabilidade, eficiência e offline |
| 15 | [Auditoria](docs/15-auditoria.md) | Trilha obrigatória, banco separado, formato legível |
| 16 | [Framework próprio](docs/16-framework-proprio.md) | Stack decidida: PHP + framework próprio (PSR/DDD/data-driven) |
| 17 | [MVP](docs/17-mvp.md) | Primeiro recorte a construir e critérios de pronto |
| 18 | [Ordem de construção](docs/18-ordem-de-construcao.md) | Quais módulos construir primeiro e por quê |

---

## Para quem vai construir o novo sistema

1. Leia **00** (metodologia/licença) antes de tudo — é a regra do jogo.
2. Use **01–11** como o modelo de referência já maduro (um ERP real e completo).
3. Use **12** como o filtro: o clube de tênis não precisa de tudo; ele precisa de um recorte + funcionalidades novas (eventos, inscrições, perfis de associado/parceiro/convidado).
4. Trate **14** (experiência) e **15** (auditoria) como **inegociáveis**: público leigo e de alto padrão, e trilha obrigatória de tudo.
5. Implemente do zero seguindo o **framework próprio (16)**, começando pelo **MVP (17)**, com os requisitos de **11** e os padrões de **02**.

## Status

| Item | Situação |
|------|----------|
| Estudo de referência (LivreOS) | ✅ concluído |
| Especificação funcional | ✅ documentada |
| Decisão de stack do novo sistema | ✅ PHP + framework próprio (ver [16](docs/16-framework-proprio.md)) |
| Escopo do MVP | ✅ definido (ver [17](docs/17-mvp.md)) |
| Ordem de construção | ✅ definida (ver [18](docs/18-ordem-de-construcao.md)) |
| Implementação | ✅ **MVP completo** — core + Associados + Portal + Auditoria + API (token Bearer) + LGPD/acessibilidade (repo `processamentohtc/sistema-clube`). 🚧 **Fase 2 em andamento**: módulos **Eventos** (cadastro + divulgação pública) e **Inscrições** (associado logado pelo portal + **convidado por token**, link público com LGPD) e **Pagamentos** da taxa (completo com provedor simulado); falta ligar o provedor de pagamento real |
