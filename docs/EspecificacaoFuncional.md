Abaixo está um **detalhamento funcional do projeto**, focado apenas em **requisitos e comportamento do sistema**, sem entrar em tecnologia ou implementação.

---

# Especificação do Sistema

## SaaS de Gerenciamento de Eventos para Igrejas

## 1. Visão Geral

O sistema será uma plataforma **SaaS (Software as a Service)** destinada a igrejas para **organizar, gerenciar e controlar eventos de arrecadação de fundos**.

Esses eventos normalmente envolvem a **venda de comidas, bebidas e serviços**, operados por **voluntários**, e consumidos pelos **convidados do evento**.

O sistema permitirá:

* Planejar eventos
* Gerenciar voluntários
* Controlar barracas
* Administrar vendas
* Utilizar uma **carteira virtual baseada em créditos**
* Interagir com convidados por **WhatsApp**

O objetivo principal é **organizar melhor os eventos e reduzir o uso de dinheiro físico**, além de **facilitar o controle financeiro**.

---

# 2. Perfis de Usuário

O sistema terá diferentes tipos de usuários.

## 2.1 Administrador

Responsável por organizar e gerenciar os eventos.

Principais responsabilidades:

* Criar e configurar eventos
* Definir barracas e atividades
* Gerenciar voluntários
* Monitorar arrecadação
* Acompanhar vendas
* Consultar relatórios

---

## 2.2 Voluntários

São os membros da igreja que trabalham durante o evento.

Exemplos de funções:

* Operar barracas de comida
* Controlar venda de produtos
* Registrar consumo dos convidados

Voluntários estarão associados a **barracas ou atividades específicas**.

---

## 2.3 Convidados

São os participantes do evento.

Eles poderão:

* Criar uma carteira virtual
* Comprar créditos antecipadamente
* Utilizar créditos durante o evento
* Consultar saldo e histórico

Toda interação será realizada **exclusivamente via WhatsApp**.

---

# 3. Gestão de Eventos

O administrador poderá criar e gerenciar eventos.

## 3.1 Cadastro de Evento

Cada evento deverá possuir:

* Nome do evento
* Data
* Horário de início e término
* Local
* Tema (opcional)
* Descrição

Exemplos:

* Almoço beneficente
* Festival de música
* Festa com barracas

---

## 3.2 Status do Evento

Eventos poderão possuir estados como:

* Planejamento
* Aberto para compra de créditos
* Em andamento
* Encerrado

---

# 4. Gestão de Barracas

Cada evento pode ter **várias barracas ou pontos de venda**.

Exemplos:

* Barraca de churrasco
* Barraca de doces
* Barraca de bebidas
* Barraca de jogos
* Barraca de artesanato

## 4.1 Cadastro de Barraca

Cada barraca deverá possuir:

* Nome
* Descrição
* Tipo (comida, bebida, serviço, entretenimento)
* Responsáveis
* Voluntários designados

---

## 4.2 Produtos ou Serviços

Cada barraca poderá oferecer:

* Comidas
* Bebidas
* Serviços
* Produtos

Exemplos:

* Pastel
* Refrigerante
* Churrasco
* Bingo
* Brincadeiras

Cada item terá:

* Nome
* Preço em créditos
* Descrição (opcional)

---

# 5. Gestão de Voluntários

O sistema deverá permitir cadastrar e organizar voluntários.

## 5.1 Cadastro de Voluntário

Informações:

* Nome
* Telefone
* Função
* Disponibilidade
* Barraca associada

---

## 5.2 Organização de Trabalho

O administrador poderá:

* Definir quais voluntários trabalham em cada barraca
* Organizar escalas
* Identificar responsáveis por área

---

# 6. Carteira Virtual

O sistema possuirá uma **carteira virtual para os convidados**.

Essa carteira será usada para **comprar créditos que serão consumidos durante o evento**.

Toda interação será feita **via WhatsApp**.

---

# 7. Cadastro de Convidados

O convidado poderá criar sua carteira virtual informando:

* Nome
* Número de celular

Após o cadastro:

* O sistema enviará uma **mensagem de confirmação via WhatsApp**
* O usuário deverá confirmar o número

Após confirmação, o convidado poderá acessar sua carteira.

---

# 8. Menu de Interação via WhatsApp

O convidado poderá acessar um menu com opções como:

* Comprar créditos
* Consultar saldo
* Ver histórico de consumo
* Consultar informações do evento

---

# 9. Compra de Créditos

O convidado poderá adicionar saldo à carteira virtual.

Fluxo:

1. Usuário escolhe comprar créditos
2. Seleciona o valor
3. Realiza pagamento
4. Créditos são adicionados à carteira

O sistema deverá registrar:

* valor comprado
* data
* evento relacionado

---

# 10. Consumo Durante o Evento

Durante o evento, as barracas registrarão as vendas.

Fluxo:

1. Convidado escolhe o produto
2. Voluntário registra a venda
3. O valor é debitado da carteira virtual
4. O sistema registra a transação

---

# 11. Histórico de Consumo

O convidado poderá consultar:

* compras de créditos
* consumo em barracas
* saldo atual

O histórico deve incluir:

* data
* barraca
* item consumido
* valor debitado

---

# 12. Monitoramento Financeiro

O administrador poderá acompanhar a arrecadação.

Informações disponíveis:

* total de créditos vendidos
* total consumido
* saldo restante em carteiras
* arrecadação por barraca
* arrecadação por item

---

# 13. Relatórios

O sistema deverá gerar relatórios como:

## Relatórios Financeiros

* total arrecadado no evento
* vendas por barraca
* vendas por produto
* créditos vendidos

---

## Relatórios Operacionais

* voluntários por barraca
* consumo por horário
* itens mais vendidos

---

# 14. Benefícios do Sistema

O sistema trará diversas vantagens para a organização do evento:

### Melhor controle financeiro

Evita perdas de dinheiro e facilita auditoria.

### Redução de dinheiro físico

Pagamentos feitos com créditos.

### Melhor organização

Eventos mais estruturados.

### Facilidade para convidados

Tudo gerenciado pelo WhatsApp.

### Transparência

Histórico completo de transações.

---

# 15. Escalabilidade (Modelo SaaS)

A plataforma deverá permitir que **múltiplas igrejas utilizem o sistema simultaneamente**, cada uma com:

* seus eventos
* seus voluntários
* seus convidados
* suas arrecadações

Cada igreja terá um **ambiente isolado dentro do sistema**.

---

Se quiser, no próximo passo posso também criar:

* **Arquitetura funcional do sistema**
* **Modelo de dados (entidades)**
* **Fluxos completos de uso**
* **Estrutura do SaaS (multi-tenant)**
* **Fluxo detalhado do WhatsApp**
* **MVP do projeto**

Isso ajuda muito se você pretende **transformar isso em um produto real.**
