# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Contexto

AlgaShop é o projeto do curso Especialista Microsserviços da AlgaWorks, construído aos poucos conforme as aulas: partes incompletas são esperadas.

Os repositórios de referência são os `ems-algashop-*` em https://github.com/algaworks (ex.: `ems-algashop-ordering`). Eles podem estar à frente deste projeto.

## Estrutura

A raiz só agrega submódulos Git (`microservices/*` e `docs`), cada um com repositório próprio. Uma mudança em um serviço exige commit e push no submódulo e depois um commit na raiz atualizando o ponteiro (`Bump ordering submodule`). Mensagens de commit em inglês, no imperativo.

## Comandos

Executar em `microservices/ordering`:

```bash
./gradlew test                                  # só testes unitários, não roda as classes *IT
./gradlew integrationTest                       # só as classes *IT
./gradlew check                                 # os dois
./gradlew test --tests '*OrderTest'             # uma classe
./gradlew integrationTest --tests '*OrdersIT'   # uma classe *IT
./gradlew bootRun                               # usa H2 em arquivo (~/ordering.mv.db)
```

## Arquitetura do Ordering

DDD, com o domínio (`domain.model`) sem dependência de Spring ou JPA.

- Agregados mudam de estado só por métodos de negócio. Objetos novos vêm de `draft`/`startShopping`/`brandNew()`; `existing()` reconstitui os já persistidos.
- Violações de regra de negócio lançam subclasses de `DomainException`; valores inválidos, `NullPointerException` ou `IllegalArgumentException`. As mensagens ficam em `ErrorMessages`.
- Repositórios são interfaces do domínio (`Orders`), implementadas em `infrastructure.persistence` por um `*PersistenceProvider`, que converte com assembler (domínio → JPA) e disassembler (JPA → domínio). `add` insere ou atualiza, com merge na entidade existente para preservar a auditoria.
- Testes criam objetos com as classes `*TestDataBuilder`. Os `*IT` usam `@DataJpaTest` e precisam de `@Import` do provider e de `JpaAuditingConfig`.
