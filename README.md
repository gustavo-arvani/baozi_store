# Baozi Store - API REST

API REST em Java + Spring Boot + Spring Data JPA para controle de clientes, produtos e pedidos da Baozi Store.

## Requisitos
- Java 17+
- Maven 3.8+ (ou use a IDE: IntelliJ / Eclipse / VS Code)

## Como executar (banco H2 - padrao)
```
mvn spring-boot:run
```
API em `http://localhost:8080` | Console do banco: `http://localhost:8080/h2-console`
(JDBC URL: `jdbc:h2:file:./data/baozidb`, usuario `sa`, senha vazia)

## Como executar com MySQL
1. `CREATE DATABASE baozidb;`
2. Ajuste usuario/senha em `src/main/resources/application-mysql.properties`
3. `mvn spring-boot:run -Dspring-boot.run.profiles=mysql`

## Endpoints
| Metodo | Rota | Descricao |
|---|---|---|
| POST | /clientes | Criar cliente |
| GET | /clientes | Listar clientes |
| GET | /clientes/{id} | Consultar cliente |
| DELETE | /clientes/{id} | Apagar cliente |
| POST | /produtos | Criar produto |
| GET | /produtos | Listar produtos |
| GET | /produtos/{id} | Consultar produto |
| DELETE | /produtos/{id} | Apagar produto |
| POST | /pedidos | Criar pedido |
| GET | /pedidos | Listar pedidos |
| GET | /pedidos/{id} | Consultar pedido |
| DELETE | /pedidos/{id} | Apagar pedido |

## Exemplos de JSON
POST /clientes
```json
{ "nome": "SeuNome123456", "clienteDesde": "2026-12-09" }
```
POST /produtos
```json
{ "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }
```
POST /pedidos
```json
{ "clienteId": 1, "produtoId": 1, "quantidade": 5 }
```
