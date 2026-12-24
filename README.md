# Sistema de Livraria

Projeto de estudo em Java: um programa de terminal para cadastrar livros e registrar empréstimos. Os dados ficam apenas em memória e são perdidos ao encerrar o programa.

## Tecnologias

- Java (JDK 8 ou superior), sem dependências externas

## Funcionalidades

- Adicionar livro, com nome e data de nascimento do autor
- Listar livros, indicando se estão disponíveis ou não
- Realizar empréstimo de um livro pelo título

## Como executar

Na raiz do projeto, compile:

```bash
javac -encoding UTF-8 -d out src/*.java
```

E execute:

```bash
java -cp out Main
```
