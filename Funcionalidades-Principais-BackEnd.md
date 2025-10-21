# Funcionalidades Principais do Back-end

**Repositório:** [SwapClass-Microservices](https://github.com/RicardoZanandrea/SwapClass-Microservices)

O back-end é composto por diversos microserviços, cada um com funcionalidades específicas, expostas via APIs REST para consumo pelo front-end.

---

## 🔹 auth-service (Autenticação e Usuários)

- Registro de novos usuários  
- Login de usuários com autenticação JWT  
- Atualização de informações de perfil  
- Validação de credenciais e gerenciamento de sessões

---

## 🔹 product-service (Produtos)

- Cadastro de novos produtos disponíveis para troca  
- Edição e remoção de produtos existentes  
- Listagem de produtos por usuário, categoria ou status  
- Consulta de detalhes do produto (nome, descrição, valor, fotos, status)  

---

## 🔹 order-service (Pedidos e Trocas)

- Criação de pedidos de troca entre usuários  
- Atualização do status do pedido (pendente, aceito, concluído, cancelado)  
- Listagem de histórico de pedidos por usuário  
- Integração com product-service para verificar disponibilidade do item

---

## 🔹 greeting-service (Mensagens de Saudação)

- Exposição de mensagens de saudação personalizadas  
- Possível teste de comunicação entre microserviços

---

## 🔹 currency-service (Conversão de Moedas)

- Conversão de valores entre diferentes moedas  
- Consulta de taxas de câmbio atuais (integração com APIs externas)

---

## 🔹 discovery-service (Eureka Server)

- Registro automático de todos os microserviços  
- Descoberta dinâmica de serviços disponíveis  
- Facilita comunicação entre microserviços sem necessidade de URLs fixas

---

## 🔹 gateway-service (API Gateway)

- Ponto único de entrada para todas as requisições externas  
- Roteamento das requisições para o microserviço correto  
- Autenticação e autorização centralizadas (se configurado)  

---

## 🔹 config-service (Configuração Centralizada)

- Centraliza arquivos de configuração para todos os microserviços  
- Permite atualização de propriedades sem reiniciar os serviços  
- Facilita consistência e manutenção das configurações

---

## Observações Finais

- Cada microserviço possui **responsabilidade única**, seguindo o padrão de arquitetura de microserviços.  
- As funcionalidades do back-end são **expostas via APIs REST** e consumidas pelo front-end.  
- A integração entre serviços é facilitada pelo **Eureka Server** (discovery-service) e pelo **API Gateway** (gateway-service).

---

[Voltar para Estrutura do Projeto](./Estrutura-do-Projeto)
