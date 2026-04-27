# Checklist de prontidao para back-end em Rust

## Fundamentos

- Explico ownership com minhas palavras
- Sei quando usar `String`, `&str`, `Vec<T>` e slices
- Entendo `Option` e `Result` sem depender de `unwrap`

## Modelagem

- Sei usar `struct`, `enum` e `match` para dominio
- Evito estados invalidos representaveis
- Crio erros de dominio claros

## Engenharia

- Organizo projeto em modulos coerentes
- Escrevo testes unitarios e de integracao
- Uso `cargo fmt`, `clippy` e `cargo test`

## Concurrency e async

- Sei diferenciar threads e async
- Sei usar `Arc`, `Mutex`, canais e `Semaphore`
- Entendo por que `Send` e `Sync` importam

## Back-end

- Consigo construir handlers HTTP async
- Sei compartilhar estado sem gambiarra
- Sei mapear erros para respostas HTTP
- Sei instrumentar logs e metricas basicas

## Sistemas distribuidos

- Penso em timeout, retry, idempotencia e backpressure
- Consigo desenhar um worker consumindo eventos
- Sei reconhecer gargalos provaveis alem do codigo

## Nivel de saida esperado

Se a maioria dos itens acima estiver consistente na pratica, voce ja consegue atuar em projetos back-end reais em Rust com supervisao razoavel e autonomia crescente.
