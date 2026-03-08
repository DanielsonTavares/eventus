# Especificacao Tecnica

## SaaS de Gerenciamento de Eventos para Igrejas

## 1. Objetivo
Este documento traduz os requisitos de `EspecificacaoFuncional.md` em uma especificacao tecnica implementavel para um produto SaaS multi-tenant de gerenciamento de eventos com carteira virtual e interacao por WhatsApp.

## 2. Escopo Tecnico
O sistema deve entregar:
- Portal administrativo para igrejas (organizacao de eventos, barracas, voluntarios e relatorios)
- Aplicacao operacional para voluntarios registrarem consumo
- Backend API multi-tenant
- Integracao WhatsApp para cadastro de convidados, consulta e compra de creditos
- Motor de carteira virtual com ledger transacional e auditoria
- Integracao com provedor de pagamento para compra de creditos

## 3. Premissas e Restricoes
- Cada igreja e um tenant logico isolado por `tenant_id`
- Todas as operacoes financeiras sao rastreaveis e auditaveis
- WhatsApp e o unico canal para convidado final (sem app proprio no MVP)
- Creditos sao vinculados ao evento
- Operacao deve tolerar picos em horario de evento

## 4. Arquitetura de Alto Nivel
### 4.1 Componentes
- `admin-web`: frontend para administradores
- `volunteer-web` ou `pos-web`: frontend simplificado para barracas/voluntarios
- `api-core`: API principal (autenticacao, eventos, barracas, voluntarios, convidados, relatorios)
- `wallet-service`: servico de ledger e saldos
- `payments-service`: orquestracao de cobranca e conciliacao
- `whatsapp-gateway`: recepcao/envio de mensagens e menu conversacional
- `reporting-worker`: agregacoes e geracao de relatorios
- `db-relacional`: persistencia transacional
- `cache`: sessao, rate limit e aceleracao de leitura
- `queue`: processamento assincrono (webhooks, notificacoes, reconciliacao)

### 4.2 Estilo arquitetural
- Backend modular orientado a dominios
- APIs REST para interfaces web
- Eventos internos assíncronos para fluxos nao bloqueantes
- Idempotencia obrigatoria para operacoes financeiras e webhooks

## 5. Modelo Multi-tenant
### 5.1 Isolamento
- Todas as tabelas de negocio contem `tenant_id`
- Filtros por tenant aplicados no nivel de repositorio e middleware
- Chaves unicas compostas com `tenant_id` quando aplicavel

### 5.2 Seguranca entre tenants
- Validacao de escopo em toda requisicao autenticada
- Proibicao de consultas sem filtro de tenant
- Testes automatizados de isolamento de dados

## 6. Modulos Funcionais
- `Identity & Access`: autenticacao, autorizacao por perfil (admin, voluntario)
- `Event Management`: cadastro e ciclo de vida do evento
- `Stall Management`: barracas, itens e alocacao de voluntarios
- `Guest & Wallet`: cadastro por WhatsApp, saldo, extrato, ledger
- `Sales & Consumption`: registro de consumo e debito de creditos
- `Payments`: compra de creditos e confirmacao de pagamento
- `Reporting`: indicadores financeiros e operacionais

## 7. Modelo de Dados (Entidades Principais)
### 7.1 Entidades
- `Tenant(id, nome, status, created_at)`
- `User(id, tenant_id, nome, telefone, email, role, password_hash, status)`
- `Event(id, tenant_id, nome, descricao, local, data_evento, inicio, fim, tema, status)`
- `Stall(id, tenant_id, event_id, nome, descricao, tipo, responsavel_user_id)`
- `Product(id, tenant_id, stall_id, nome, descricao, preco_creditos, ativo)`
- `VolunteerAssignment(id, tenant_id, event_id, stall_id, user_id, funcao, turno_inicio, turno_fim)`
- `Guest(id, tenant_id, nome, telefone_whatsapp, status_verificacao, created_at)`
- `Wallet(id, tenant_id, guest_id, event_id, saldo_atual, status)`
- `WalletEntry(id, tenant_id, wallet_id, tipo, valor, referencia_tipo, referencia_id, idempotency_key, created_at)`
- `CreditPurchase(id, tenant_id, wallet_id, valor_creditos, valor_monetario, status, payment_provider, payment_ref)`
- `Sale(id, tenant_id, event_id, stall_id, volunteer_user_id, guest_id, wallet_id, total_creditos, created_at)`
- `SaleItem(id, tenant_id, sale_id, product_id, quantidade, preco_unit_creditos, subtotal_creditos)`
- `AuditLog(id, tenant_id, actor_type, actor_id, acao, entidade, entidade_id, metadata, created_at)`

### 7.2 Regras de consistencia
- `WalletEntry` e a fonte da verdade financeira
- `Wallet.saldo_atual` e derivado e mantido por transacao atomica
- Nao permitir saldo negativo
- Toda `Sale` deve gerar ao menos um `WalletEntry` de debito
- `CreditPurchase` so credita apos webhook confirmado do provedor

## 8. Estados e Regras de Negocio
### 8.1 Evento
- `PLANEJAMENTO` -> `ABERTO_CREDITOS` -> `EM_ANDAMENTO` -> `ENCERRADO`
- Bloqueios:
- Nao registrar consumo fora de `EM_ANDAMENTO`
- Nao comprar creditos se evento nao estiver em `ABERTO_CREDITOS` ou `EM_ANDAMENTO`

### 8.2 Carteira
- `ATIVA`, `BLOQUEADA`, `ENCERRADA`
- Debito somente em `ATIVA`

### 8.3 Compra de creditos
- Criacao de intencao de pagamento
- Confirmacao via webhook
- Credito idempotente por `idempotency_key`

## 9. Contratos de API (Resumo)
### 9.1 Administracao
- `POST /v1/events`
- `GET /v1/events/:id`
- `PATCH /v1/events/:id/status`
- `POST /v1/events/:id/stalls`
- `POST /v1/stalls/:id/products`
- `POST /v1/volunteers/assignments`

### 9.2 Operacao de venda
- `POST /v1/sales` (cria venda + itens + debito da carteira em transacao unica)
- `GET /v1/wallets/:id/balance`

### 9.3 WhatsApp convidado
- `POST /v1/whatsapp/webhook` (entrada do provedor)
- `POST /v1/guests/register`
- `POST /v1/wallets/:id/purchases`
- `GET /v1/wallets/:id/statement`

### 9.4 Relatorios
- `GET /v1/reports/events/:id/financial-summary`
- `GET /v1/reports/events/:id/stalls`
- `GET /v1/reports/events/:id/products`
- `GET /v1/reports/events/:id/operations`

## 10. Fluxos Tecnicos Criticos
### 10.1 Cadastro de convidado via WhatsApp
1. Mensagem inicial no WhatsApp
2. Criacao/atualizacao de `Guest`
3. Envio de token/codigo de verificacao
4. Confirmacao do numero
5. Criacao de `Wallet` para evento ativo

### 10.2 Compra de creditos
1. Convidado escolhe valor no menu
2. API cria `CreditPurchase` com status `PENDENTE`
3. Provedor processa pagamento
4. Webhook confirma pagamento
5. Sistema cria `WalletEntry` de credito e atualiza saldo
6. WhatsApp notifica sucesso

### 10.3 Consumo em barraca
1. Voluntario seleciona convidado e itens
2. API calcula total e valida saldo
3. Grava `Sale` e `SaleItem`
4. Cria `WalletEntry` de debito
5. Retorna comprovante operacional

## 11. Seguranca e Compliance
- Autenticacao com JWT de curta duracao + refresh token
- Controle de acesso por papel e escopo de tenant
- Criptografia em transito (TLS) e dados sensiveis em repouso
- Assinatura e validacao de webhooks
- Trilha de auditoria para eventos sensiveis
- Adequacao LGPD:
- minimizacao de dados
- base legal e consentimento quando aplicavel
- mecanismo para anonimizar/excluir dados de convidado

## 12. Requisitos Nao Funcionais
- Disponibilidade alvo: 99.5% no MVP
- Tempo de resposta:
- p95 < 400 ms para consultas comuns
- p95 < 800 ms para registro de venda
- Escalabilidade horizontal de API e workers
- Backup diario com politica de retencao
- RPO ate 24h e RTO ate 4h (MVP)

## 13. Observabilidade e Operacao
- Logs estruturados com `request_id`, `tenant_id`, `event_id`
- Metricas:
- vendas/minuto
- latencia por endpoint
- falhas de webhook
- divergencia de conciliacao
- Alertas para erro de pagamento, fila acumulada e degradacao de latencia

## 14. Estrategia de Testes
- Unitarios para regras de negocio (estado de evento, saldo, ledger)
- Integracao para API + banco + fila
- Contrato para webhooks de pagamento e WhatsApp
- E2E para jornadas principais:
- cadastro convidado
- compra de creditos
- consumo em barraca
- relatorio financeiro
- Testes de carga pre-evento

## 15. Plano de Entrega (MVP)
### Fase 1 - Fundacao
- autenticacao, tenants, eventos, barracas, produtos, voluntarios

### Fase 2 - Carteira e pagamentos
- carteira, ledger, compra de creditos, webhook, extrato

### Fase 3 - Operacao de evento
- fluxo de venda em barraca e debito em tempo real

### Fase 4 - WhatsApp e relatorios
- menu conversacional, consultas, relatorios financeiros/operacionais

## 16. Criterios de Aceite Tecnicos
- Isolamento entre tenants validado por testes automatizados
- Nenhuma operacao gera saldo negativo
- Operacoes de compra e debito sao idempotentes
- Relatorio financeiro fecha com ledger do evento
- Fluxos criticos funcionam ponta a ponta sob carga prevista do evento

## 17. Itens para detalhamento na proxima iteracao
- Definicao do provedor de WhatsApp e modelo de template
- Definicao do provedor de pagamento e estrategia de conciliacao
- Politica de estorno e expiracao de creditos
- Estrategia offline/contingencia para barracas sem internet
- Modelo final de permissao (RBAC detalhado)
