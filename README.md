# AlgaShop

Repositório principal do AlgaShop, um e-commerce em microsserviços. Ele reúne os
microsserviços e a documentação como submódulos Git.

## Estrutura

| Caminho                  | Repositório                                                                  | Descrição                                           |
|--------------------------|------------------------------------------------------------------------------|-----------------------------------------------------|
| `microservices/ordering` | [algashop-ordering](https://github.com/andrericardodev/algashop-ordering)   | Pedidos, carrinho de compras e clientes             |
| `docs`                   | [algashop-docs](https://github.com/andrericardodev/algashop-docs)           | Documentação do projeto                             |

## Stack

- Java 21
- Spring Boot 4
- Gradle
- JUnit 5, AssertJ e JaCoCo

## Como começar

Clone o repositório com os submódulos:

```bash
git clone --recurse-submodules git@github.com:andrericardodev/algashop-meta.git
```

Se já tiver clonado sem os submódulos:

```bash
git submodule update --init --recursive
```

## Rodando o Ordering

```bash
cd microservices/ordering
./gradlew check      # todos os testes (unitários e de integração)
./gradlew test       # só testes unitários + relatório de cobertura (build/reports/jacoco)
./gradlew bootRun    # sobe a aplicação
```
