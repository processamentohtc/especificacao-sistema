# 00 — Metodologia e Licença

## 1. Por que este documento existe

O sistema de referência estudado (**LivreOS**) é distribuído sob a licença **GNU AGPL-3.0**. Essa licença tem uma cláusula de rede (seção 13): quem **modifica** o software e o disponibiliza a usuários **pela rede** é obrigado a oferecer a esses usuários o **código-fonte** da versão modificada.

Como o sistema do clube terá **acesso externo** (associados, parceiros e convidados) e será **customizado**, usar o código do LivreOS diretamente acionaria essa obrigação. Para manter o novo sistema sob **licença própria permissiva (MIT)** e com o código fechado, adotamos a abordagem **clean-room**: estudamos *o que* o sistema faz e documentamos a **funcionalidade**, sem copiar o **código**.

## 2. A distinção que torna isto legal

O direito autoral protege a **expressão** (o código-fonte, o texto literal, o markup das telas), **não** protege:

- **Ideias** e conceitos
- **Funcionalidades** e comportamento
- **Fluxos** de trabalho
- **Métodos** e padrões de arquitetura (MVC, camada de serviços, RBAC, etc.)
- **Estruturas de dados** enquanto conceito (quais entidades e relacionamentos fazem sentido no domínio)

Logo, é **legal** reimplementar as mesmas funcionalidades, com código próprio, a partir de uma especificação funcional. É o que fazem projetos como Wine e ReactOS.

## 3. Regras seguidas na produção desta documentação

**✅ Feito:**
- Descrição de funcionalidades, fluxos e regras com texto **escrito de forma independente**.
- Modelo de dados **conceitual** (entidades, atributos de domínio, relacionamentos), descrito como requisito — não como cópia das migrations.
- Inventário de telas por **propósito, campos e ações** — não o HTML/Blade original.
- Padrões de arquitetura descritos como **recomendação técnica**.

**❌ Não feito (e não deve ser feito na implementação):**
- Copiar e colar código PHP, Blade, CSS ou JavaScript do LivreOS.
- Transcrever literalmente a prosa da documentação original.
- Copiar nomes de arquivo/estrutura de pastas 1:1 como se fosse um port.
- Importar `vendor/`, assets ou qualquer artefato do repositório AGPL.

## 4. Regras para a fase de implementação

Quem for construir o novo sistema deve:

1. **Implementar a partir desta especificação**, não com o código do LivreOS aberto para copiar.
2. Escrever **todo o código do zero** (ou partir de uma base já permissiva — ver 12).
3. Usar **nomes, estrutura e organização próprios** — inspiração no domínio, não no arquivo.
4. Manter o repositório do novo sistema **sem nenhum arquivo** oriundo do repositório AGPL.
5. Em caso de dúvida sobre um ponto específico, consultar esta spec — **não** o código original.

## 5. Licença desta documentação e do sistema

- **Este repositório:** MIT (ver [LICENSE](../LICENSE)).
- **Novo sistema:** à escolha do clube (MIT ou mesmo fechado/proprietário) — a abordagem clean-room preserva essa liberdade.
- **Dados do clube** (associados, financeiro, eventos): sempre privados; nenhuma licença de software afeta isso.

> ⚠️ **Aviso:** este material é orientação técnica, não parecer jurídico. Para um sistema em produção com dados pessoais de associados, vale uma validação com advogado de software e atenção à LGPD (ver [11 — Requisitos](11-requisitos.md)).
