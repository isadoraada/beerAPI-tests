# API REST de Gerenciamento de Estoques de Cerveja

Projeto de testes unitários desenvolvido para validar uma API REST de gerenciamento de estoques de cerveja.

## 📋 Sobre o Projeto

Este projeto implementa uma API REST completa para gerenciamento de estoques de cerveja, incluindo operações CRUD e controle de quantidades em estoque. O foco principal está no desenvolvimento de testes unitários utilizando as melhores práticas e frameworks do ecossistema Java.

## 🚀 Tecnologias Utilizadas

* Java 14+
* Spring Boot
* Maven
* JUnit 5
* Mockito
* Hamcrest
* H2 Database
* Lombok
* MapStruct
* Swagger

## ✨ Funcionalidades Implementadas

* ✅ Criação de novas cervejas
* ✅ Listagem de cervejas cadastradas
* ✅ Busca de cerveja por nome
* ✅ Exclusão de cervejas
* ✅ Incremento de quantidade em estoque
* ✅ Decremento de quantidade em estoque (implementado por mim)
* ✅ Validação de estoque máximo e mínimo
* ✅ Testes unitários completos para todas as funcionalidades

## 🧪 Testes Desenvolvidos

O projeto conta com uma suíte completa de testes unitários cobrindo:

* Testes de Controller (BeerControllerTest)
* Testes de Service (BeerServiceTest)
* Validações de exceções personalizadas
* Testes de integração com MockMvc
* Cobertura de casos de sucesso e erro

## 🔧 Como Executar o Projeto

### Executar a aplicação:

```shell
mvn spring-boot:run
```

### Executar os testes:

```shell
mvn clean test
```

### Acessar a aplicação:

Após iniciar o projeto, acesse:

```
http://localhost:8080/api/v1/beers
```

### Documentação Swagger:

```
http://localhost:8080/swagger-ui.html
```

## 📦 Pré-requisitos

* Java 14 ou superior
* Maven 3.6.3 ou superior
* IDE (IntelliJ IDEA, Eclipse, VS Code)
* Git
