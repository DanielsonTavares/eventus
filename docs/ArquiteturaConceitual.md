# Arquitetura Conceitual

## SaaS de Gerenciamento de Eventos para Igrejas

## 1. Objetivo
Definir a arquitetura conceitual do produto a partir da especificacao funcional e tecnica, com foco em visao de negocio, dominios, componentes e relacoes entre eles.

## 2. Visao do Sistema
Plataforma SaaS multi-tenant para igrejas organizarem eventos de arrecadacao, com operacao de vendas em barracas, carteira virtual por convidado e interacao do convidado via WhatsApp.

Resultados esperados:
- controle financeiro auditavel
- reducao de dinheiro fisico
- operacao de evento mais organizada
- acompanhamento de arrecadacao em tempo real

## 3. Atores e Canais
- Administrador (portal administrativo web)
- Voluntario (aplicacao operacional/POS web)
- Convidado (canal exclusivo WhatsApp)
- Sistemas externos (provedor de pagamento e provedor WhatsApp)

## 4. Dominios de Negocio
- Governanca de Tenant: isolamento de dados por igreja
- Gestao de Evento: ciclo de vida, configuracao e status
- Gestao de Barracas e Catalogo: barracas, produtos e servicos
- Gestao de Voluntarios: cadastro, alocacao e escala
- Guest & Wallet: cadastro de convidado, carteira e saldo
- Vendas e Consumo: registro de venda e debito de creditos
- Pagamentos: compra de creditos e conciliacao por webhook
- Relatorios e Auditoria: visao financeira e operacional

## 5. Camadas Conceituais
1. Canais de Interacao
- Admin Web
- Volunteer/POS Web
- WhatsApp (menu conversacional)

2. Camada de Aplicacao
- API de negocio (com regras e orquestracao)
- Modulo de autenticacao/autorizacao
- Modulo de tenant context

3. Camada de Dominio
- Servicos de Evento, Barraca, Voluntario, Venda, Carteira, Pagamento, Relatorio
- Regras de estado e consistencia (status de evento, saldo, idempotencia)

4. Camada de Integracao
- Gateway WhatsApp (mensagens e webhooks)
- Integracao de pagamento (intencao, confirmacao, reconciliacao)
- Fila/eventos internos assincronos

5. Camada de Dados e Observabilidade
- Banco relacional transacional
- Cache e filas
- Logs, metricas, trilha de auditoria e alertas

## 6. Mapa de Componentes
- `Admin Web`: configuracao de evento, barracas, voluntarios e relatorios
- `Volunteer/POS Web`: operacao de venda em tempo real
- `API Core`: entrada unica para operacoes de negocio
- `Wallet Service`: ledger financeiro e saldo derivado
- `Payments Service`: compra de creditos e conciliacao
- `WhatsApp Gateway`: jornada do convidado e notificacoes
- `Reporting Worker`: agregacoes e consolidacao para relatorios
- `Data Layer`: persistencia transacional e estruturas de apoio

## 7. Diagrama Conceitual (alto nivel)
```mermaid
flowchart LR
  A[Administrador] --> AW[Admin Web]
  V[Voluntario] --> VW[Volunteer/POS Web]
  G[Convidado] --> WA[WhatsApp]

  AW --> API[API Core]
  VW --> API
  WA --> WG[WhatsApp Gateway]
  WG --> API

  API --> EV[Servico de Eventos e Operacao]
  API --> WL[Wallet Service]
  API --> PM[Payments Service]
  API --> RP[Reporting Worker]

  PM <--> PP[Provedor de Pagamento]
  WG <--> WP[Provedor WhatsApp]

  EV --> DB[(DB Relacional)]
  WL --> DB
  PM --> DB
  RP --> DB

  API --> Q[Fila/Eventos]
  Q --> RP
  API --> C[Cache]
```

## 8. Fluxos Conceituais Criticos
### 8.1 Cadastro de convidado via WhatsApp
1. Convidado envia mensagem inicial.
2. Gateway interpreta e envia para API.
3. Sistema cria/atualiza convidado, valida numero e abre carteira para evento ativo.
4. Convidado recebe confirmacao e menu.

### 8.2 Compra de creditos
1. Convidado escolhe valor no WhatsApp.
2. Sistema cria intencao de compra pendente.
3. Pagamento e confirmado por webhook.
4. Ledger registra credito idempotente.
5. Saldo atualizado e convidado notificado.

### 8.3 Consumo na barraca
1. Voluntario registra itens no POS.
2. Sistema valida status do evento e saldo.
3. Venda e itens sao gravados.
4. Ledger registra debito atomico.
5. Operacao retorna comprovante operacional.

## 9. Regras Estruturais da Arquitetura
- Multi-tenant obrigatorio com `tenant_id` em entidades de negocio.
- Nenhuma consulta de negocio sem escopo de tenant.
- Ledger (`WalletEntry`) e a fonte da verdade financeira.
- Debito bloqueado para carteira nao ativa.
- Proibido saldo negativo.
- Operacoes financeiras e webhooks com idempotencia obrigatoria.
- Consumo permitido apenas com evento em `EM_ANDAMENTO`.

## 10. Visao de Dados Conceitual
Nucleos principais:
- Organizacao: Tenant, User
- Evento: Event, Stall, Product, VolunteerAssignment
- Participacao: Guest, Wallet
- Financeiro: WalletEntry, CreditPurchase
- Operacao: Sale, SaleItem
- Governanca: AuditLog

Relacoes centrais:
- Tenant possui eventos, usuarios e convidados.
- Evento possui barracas e operacoes de venda.
- Convidado possui carteira por evento.
- Carteira gera entradas de credito/debito no ledger.
- Venda consome produtos e gera debito financeiro auditavel.

## 11. Qualidades Arquiteturais Esperadas
- Seguranca: autenticacao, autorizacao por perfil, validacao de webhook, trilha de auditoria
- Confiabilidade: transacoes atomicas, idempotencia, reconciliacao de pagamentos
- Escalabilidade: API e workers escalaveis horizontalmente, uso de fila para picos
- Observabilidade: logs estruturados, metricas de negocio e tecnicas, alertas operacionais
- Compliance: aderencia LGPD com minimizacao de dados e controle de ciclo de vida

## 12. Fronteiras e Responsabilidades
- Canais cuidam da experiencia do usuario.
- API Core coordena casos de uso e politicas transversais.
- Servicos de dominio aplicam regras de negocio.
- Integracoes externas cuidam de mensageria e pagamento.
- Camada de dados garante consistencia, rastreabilidade e historico.

## 13. Evolucao Recomendada
- Detalhar RBAC por perfil e contexto de evento.
- Definir politica de estorno, expiracao e contingencia offline.
- Formalizar contratos de integracao (WhatsApp e pagamento).
- Expandir modelo analitico para dashboards de performance por evento.
