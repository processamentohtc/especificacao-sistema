# 14 — UX/UI, Acessibilidade, Linguagem e Eficiência

> **Estado:** ✅ **acessibilidade implementada e medida em todas as telas** do `sistema-clube`, a cada envio: teclado, foco visível, contraste, letra ampliada, texto espaçado, alvos de toque, avisos ditos pelo leitor de tela e sessão que avisa antes de terminar. Detalhes em `framework-docs/acessibilidade-e-lgpd.md`. **Falta** o uso por pessoas, com leitor de tela e com um iPhone. Cache e uso sem internet (§5) ainda não existem.

Este documento define os **princípios de experiência** do sistema do clube. Eles não são "enfeite": são **requisitos de primeira classe**, no mesmo nível das regras de negócio, porque o público do clube é majoritariamente **leigo em tecnologia** e **exigente em padrão de atendimento**.

> Regra geral: entre uma solução mais "poderosa" e uma mais **simples e previsível**, escolher a simples. O sistema deve parecer óbvio para quem nunca usou software de gestão.

## 1. Quem usa o sistema (personas)

| Perfil | Característica | Implicação de design |
|--------|---------------|----------------------|
| **Associado de prestígio** | classe A/A+ (delegados, médicos, juízes, empresários); pouco tempo, alta exigência | fluxo curto, linguagem impecável, zero fricção |
| **Associado de idade avançada** | baixa familiaridade com apps; possível baixa visão | fontes grandes, alto contraste, alvos de toque amplos |
| **Secretaria/Recepção** | usa o dia inteiro | eficiência, atalhos, menos cliques |
| **Diretoria/Financeiro** | decisão e conferência | clareza de números, relatórios legíveis |
| **Convidado** | acesso único, sem conta | uma página, um objetivo, sem aprender nada |

## 2. Acessibilidade (obrigatória)

Alvo mínimo: **WCAG 2.1 nível AA**. Em especial, para público idoso e com baixa visão:

- **Contraste** mínimo 4.5:1 em texto normal e 3:1 em texto grande; nunca transmitir informação **só** por cor (usar ícone + texto).
- **Tipografia legível**: corpo base ≥ 16px, com opção de **aumentar a fonte** sem quebrar o layout; evitar fontes finas/condensadas.
- **Alvos de toque/clique** ≥ 44×44px, com espaçamento confortável.
- **Teclado**: tudo navegável por `Tab`, foco **visível**, ordem lógica.
- **Leitores de tela**: HTML semântico, rótulos (`label`) em todos os campos, textos alternativos em imagens, regiões ARIA onde necessário.
- **Sem dependência de gestos finos** ou de precisão (nada de "arrastar exato", "clicar no x minúsculo").
- **Respeitar preferências do sistema**: `prefers-reduced-motion` (reduzir animações), modo de alto contraste, tamanho de fonte do dispositivo.

## 3. Linguagem e tom

O sistema atende um público de **alto padrão**. A escrita deve ser **refinada, educada e polida** — nunca técnica, nunca seca, nunca íntima demais.

- **Trate com cortesia**, sem informalidade excessiva. Preferir "Prezado(a)" / "Olá" conforme o contexto; evitar gírias e emojis em comunicação formal.
- **Sem jargão de TI** para o usuário final: nada de "erro 500", "token inválido", "registro não encontrado". Traduzir para linguagem humana ("Não foi possível concluir agora. Já estamos verificando.").
- **Mensagens de erro ajudam**, não culpam: dizem o que aconteceu e o que fazer em seguida.
- **Confirmações claras** antes de ações relevantes (cancelar inscrição, excluir), em português natural.
- **Consistência de termos**: usar sempre o mesmo nome para a mesma coisa (associado, mensalidade, reserva) — ver [13 — Glossário](13-glossario.md).
- **Padronização**: um guia de microcopy (títulos, botões, confirmações, e-mails) deve ser mantido junto ao projeto.

## 4. Padrões de usabilidade (convenções)

Seguir convenções conhecidas reduz a curva de aprendizado:

- **Navegação previsível**: menu estável, sempre no mesmo lugar; "onde estou" sempre visível (título + trilha).
- **Um objetivo por tela**; ação principal destacada (um botão primário claro por tela).
- **Formulários curtos**: pedir só o essencial, agrupar campos, validar **na hora** com mensagem gentil ao lado do campo.
- **Padrões de mercado** para datas, telefone, moeda, CPF (máscaras e formatos brasileiros).
- **Estados vazios** explicativos ("Você ainda não tem inscrições. Veja os próximos eventos.") em vez de telas em branco.
- **Prevenção de erro** antes de correção: desabilitar o que não se pode fazer, confirmar o que é irreversível.
- **Celular primeiro**: as telas são usadas principalmente no **celular**, e boa parte das pessoas tem **iPhone** (informado pelo clube em 08/12/2026). Cada tela é pensada primeiro para ele; o computador acrescenta. Regras no ADR 0014 do `sistema-clube`, aprovado.
- **Senha visível quando a pessoa quiser**: todo campo de senha tem o botão de mostrar e ocultar (ícone de olho), por padrão.
- **Padrão visual único**: todas as telas usam o mesmo conjunto de cores, cantos, campos e botões, com a identidade do **Harmonia Tênis Clube** (logotipo e [site](https://www.harmoniatenisclube.com.br/)). O guia é o `framework-docs/design-system.md` do `sistema-clube`, conferido por testes.

## 5. Eficiência e fluidez (feedback sempre)

O sistema deve ser **rápido e nunca "mudo"**. O usuário sempre sabe o que está acontecendo.

### 5.1 Feedback de estado — regra inegociável
- **Nenhuma tela "carregando" sem feedback.** Toda espera mostra progresso: *skeleton*, barra/indicador, ou texto ("Confirmando seu pagamento…").
- **Resposta imediata ao toque**: botão clicado muda de estado na hora (evita clique duplo e sensação de travamento).
- **Operações longas** (gerar relatório, processar pagamento) mostram **progresso** e, se possível, rodam em segundo plano com aviso ao concluir.
- **Confirmação visível** do que deu certo ("Inscrição confirmada", com comprovante à mão).

### 5.2 Menos requisições, mais "offline"
- **Evitar idas desnecessárias ao servidor**: cachear o que é estável (catálogo de eventos, dados do próprio associado, categorias) e revalidar em segundo plano.
- **Otimista quando seguro**: refletir a ação na tela antes da confirmação do servidor quando o risco é baixo, revertendo com aviso se falhar.
- **Trabalhar offline no que der**: considerar **PWA** (instalável, com *cache* de assets e das telas já visitadas) para o portal e a página de evento abrirem mesmo com conexão ruim; sincronizar quando voltar a rede.
- **Carregamento sob demanda**: paginação/rolagem infinita em listas; não baixar tudo de uma vez.
- **Navegação sem recarregar a página inteira** (transições suaves, sem "piscar" a tela a cada clique).

### 5.3 Desempenho percebido
- Priorizar o **tempo até o conteúdo útil** aparecer, não o carregamento total.
- Imagens otimizadas e dimensionadas; nada de travar a interface para carregar banner de evento.
- Metas sugeridas: ação comum responde em **< 1s**; picos de inscrição em evento não derrubam a experiência (ver [11 RNF05](11-requisitos.md)).

## 6. Como isto vira requisito

Estes princípios estão refletidos em requisitos não-funcionais em [11 — Requisitos](11-requisitos.md): **RNF09** (acessibilidade e responsividade), **RNF11** (linguagem/tom), **RNF12** (eficiência, feedback e offline) e **RNF13** (padrões de usabilidade). A implementação deve tratá-los como **critérios de aceite**, verificáveis em cada tela entregue.
