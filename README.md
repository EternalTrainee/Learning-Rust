# Curso Completo de Rust para Back-end

Este material foi desenhado para levar uma pessoa do zero em Rust até um nivel em que consiga construir servicos back-end robustos, concorrentes e preparados para alto volume. O foco e pragmatico: aprender a linguagem, entender o modelo mental, aplicar em APIs, filas, acesso a banco, observabilidade e arquitetura distribuida.

## Publico-alvo

- Dev junior ou pleno inicial vindo de Java, C#, JavaScript, Python, Go ou PHP
- Pessoa que ja programa, mas nunca trabalhou seriamente com ownership, borrowing e lifetimes
- Pessoa que quer usar Rust em sistemas de baixa latencia, alta confiabilidade e grande throughput

## Como estudar

- Ritmo sugerido: 1 modulo por dia ou 3 modulos por semana
- Tempo medio por modulo: 15 minutos de leitura + 30 a 60 minutos de exercicios
- Nao pule os exercicios de ownership, erros e concorrencia
- Escreva codigo para tudo; Rust nao entra bem apenas por leitura

## Estrutura do curso

1. [Modulo 01 - Mentalidade Rust e setup](./modulos/01-mentalidade-e-setup.md)
2. [Modulo 02 - Ownership, borrowing e slices](./modulos/02-ownership-borrowing-slices.md)
3. [Modulo 03 - Tipos, structs, enums e padroes](./modulos/03-tipos-structs-enums-padroes.md)
4. [Modulo 04 - Collections, Strings e iteradores](./modulos/04-collections-strings-iteradores.md)
5. [Modulo 05 - Errors, Result, Option e propagacao](./modulos/05-errors-result-option.md)
6. [Modulo 06 - Generics, traits e design de API](./modulos/06-generics-traits-design-api.md)
7. [Modulo 07 - Modulos, crates, testes e tooling](./modulos/07-modulos-crates-testes-tooling.md)
8. [Modulo 08 - Concorrencia, threads, canais e sync](./modulos/08-concorrencia-threads-canais-sync.md)
9. [Modulo 09 - Async Rust, Tokio e I/O escalavel](./modulos/09-async-rust-tokio-io.md)
10. [Modulo 10 - Web back-end com Axum, banco e observabilidade](./modulos/10-web-backend-axum-banco-observabilidade.md)
11. [Modulo 11 - Arquitetura de servicos e sistemas distribuidos](./modulos/11-arquitetura-servicos-distribuidos.md)
12. [Modulo 12 - Capstone: plataforma de pedidos em alto volume](./modulos/12-capstone-plataforma-pedidos.md)

## Competencias esperadas ao final

- Entender ownership sem depender de tentativa e erro cega
- Modelar dominio com enums, structs e traits
- Tratar erros de forma explicita e observavel
- Escrever codigo concorrente e async seguro
- Criar APIs HTTP com estado compartilhado e acesso a banco
- Estruturar servicos com filas, retries, idempotencia e backpressure
- Projetar sistemas que degradam de forma controlada sob carga

## Ambiente sugerido

- `rustup`
- toolchain `stable`
- `cargo`
- `clippy`
- `rustfmt`
- `cargo-watch`
- Docker para banco, Redis e filas em laboratorio local

## Ordem sugerida para pratica

- Modulos 1 a 5: fundamentos da linguagem
- Modulos 6 a 9: engenharia Rust para servicos
- Modulos 10 a 12: stack de back-end e arquitetura distribuida

## Projetos sugeridos ao longo do curso

- Parser de logs e agregador de metricas
- API de tarefas com persistencia
- Worker async consumindo fila
- Gateway simples com rate limit e tracing
- Capstone de pedidos com cache, fila e observabilidade

## Material extra

- [Trilha de estudos de 8 semanas](./extras/trilha-8-semanas.md)
- [Checklist de prontidao para back-end em Rust](./extras/checklist-prontidao.md)
