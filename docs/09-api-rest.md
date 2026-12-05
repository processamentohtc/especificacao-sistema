# 09 — API REST (contrato)

Contrato da API do sistema de referência, descrito como **padrão** a replicar (não é o código original). Habilita app móvel, portais e integrações.

## 1. Convenções gerais
- **Base:** `/api` (recomenda-se versionar: `/api/v1`).
- **Formato:** sempre JSON. `Content-Type: application/json` no corpo; `Accept: application/json`.
- **Envelope padrão de sucesso:**
  ```json
  { "success": true, "message": "OK", "data": { } }
  ```
- **Envelope padrão de erro:**
  ```json
  { "success": false, "message": "Descrição", "errors": { "campo": ["mensagem"] } }
  ```
- Em **403**, incluir a permissão exigida quando aplicável.

## 2. Autenticação
- **Login:** `POST /api/auth/login` com e-mail e senha → retorna **token Bearer** + dados do usuário.
- **Uso:** header `Authorization: Bearer <token>` nas rotas protegidas.
- **Logout:** `POST /api/auth/logout` (invalida o token).
- **Usuário logado:** `GET /api/auth/me`.
- **Trocar senha:** `POST /api/auth/alterar-senha` (senha atual + nova + confirmação).
- **Rate limiting** no login (ex.: 5 falhas por e-mail+IP em 5 min → 429 com `Retry-After`).

> **Recomendação para o novo sistema:** tokens com **expiração e escopos** (ex.: Laravel Sanctum ou JWT com refresh), não token perpétuo.

## 3. Códigos HTTP
| Código | Uso |
|--------|-----|
| 200 / 201 | sucesso / criado |
| 400 | requisição inválida |
| 401 | não autenticado |
| 403 | sem permissão |
| 404 | não encontrado |
| 422 | validação |
| 429 | muitas tentativas |
| 500 | erro interno |

## 4. Paginação
Listagens aceitam `per_page` (1–100, padrão 15) e `page`. A resposta traz `data.data` (itens) e `data.meta` (`current_page`, `last_page`, `per_page`, `total`).

## 5. Recursos cobertos (no sistema de referência)
Padrão REST por recurso (listar, ver, criar, editar, excluir), gated por permissão:

| Recurso | Permissão base |
|---------|----------------|
| Clientes | `view/create/edit/delete-clients` |
| Produtos | `...-products` |
| Serviços | `...-services` |
| Categorias (produto/serviço) | `view-products` / `view-services` |
| Fornecedores | `view-products` |
| Grupos econômicos | `view-clients` |
| Ordens de Serviço (consulta) | `view-os-history` |
| Status de OS / Tags | `view-os-history` |
| Notificações do usuário | qualquer operacional |
| Financeiro (contas, movimentações, plano, centros, adquirentes) | `access-financeiro` |

Filtros comuns: busca por nome/documento/código, intervalos de data (`*_de`, `*_ate` em `Y-m-d`), `ativo_only`, ordenação (`order_by`/`direction`).

## 6. Extensibilidade
Módulos podem **registrar novas rotas de API** via hook, reutilizando os mesmos middlewares de autenticação/autorização — mantendo o padrão de segurança.

## 7. Para o clube
A API é o que permitirá, no futuro:
- **App do associado** (ver inscrições, mensalidades, reservar quadra).
- **Página pública de inscrição** consumindo endpoints de eventos.
- **Integrações** (gateway de pagamento, e-mail/WhatsApp, catraca/controle de acesso físico).

Recursos de API equivalentes para o clube: `associados`, `eventos`, `inscricoes`, `reservas`, `mensalidades`, `convidados`. Ver [12](12-adaptacao-clube-tenis.md).
