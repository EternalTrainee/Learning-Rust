# Modulo 08 - Concorrencia, threads, canais e sync

Tempo medio de leitura: 15 minutos

## Objetivos

- Entender concorrencia segura em Rust
- Usar `thread::spawn`, canais e estado compartilhado
- Introduzir `Arc`, `Mutex` e `RwLock`
- Relacionar isso com throughput e seguranca de dados

## Concorrencia em Rust

Rust tenta mover erros de concorrencia para compilacao sempre que possivel. Data races seguras simplesmente nao compilaram quando o modelo de ownership e respeitado.

## Threads

```rust
use std::thread;

fn main() {
    let handle = thread::spawn(|| {
        println!("worker executando");
    });

    handle.join().unwrap();
}
```

O closure enviado para a thread normalmente precisa possuir o que usa. Por isso `move` aparece com frequencia:

```rust
let name = String::from("worker-1");
let handle = thread::spawn(move || {
    println!("{name}");
});
```

## Canais

Para comunicacao entre threads, prefira passagem de mensagem:

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();

thread::spawn(move || {
    tx.send(String::from("job done")).unwrap();
});

let message = rx.recv().unwrap();
println!("{message}");
```

Esse modelo lembra actors ou filas internas e reduz compartilhamento mutavel.

## `Arc<T>`

`Arc` e ownership compartilhado atomico entre threads.

```rust
use std::sync::Arc;

let config = Arc::new(String::from("shared"));
```

So `Arc` nao permite mutacao concorrente. Ele compartilha leitura.

## `Mutex<T>`

Para mutacao segura com exclusao mutua:

```rust
use std::sync::{Arc, Mutex};

let counter = Arc::new(Mutex::new(0));
```

Cada thread clona o `Arc`, adquire o lock, altera o valor e libera ao sair do escopo.

## `RwLock<T>`

Bom quando ha muitas leituras e poucas escritas:

- varios leitores simultaneos
- um escritor exclusivo

Ainda assim, lock e recurso caro. Meça antes de espalhar.

## `Send` e `Sync`

Conceitos importantes:

- `Send`: valor pode ser movido para outra thread
- `Sync`: referencias a esse valor podem ser compartilhadas entre threads

Muitos erros em async e concorrencia citam esses traits.

## Boas praticas de desempenho

- prefira mensagem sobre estado mutavel compartilhado
- reduza tamanho da secao critica
- nao faca I/O com lock segurado
- use canais para desacoplar produtores e consumidores
- meca contenção e latencia p95/p99

## Aplicacao em back-end

Padroes frequentes:

- pool de workers
- agregacao de metricas
- fan-out de tarefas
- pipelines CPU-bound
- controle de estado local de cache ou circuit breaker

## Exercicios de fixacao

1. Crie 3 threads que enviam mensagens para um canal.
2. Implemente um contador compartilhado com `Arc<Mutex<u64>>`.
3. Reescreva um exemplo com estado compartilhado para usar passagem de mensagem.
4. Explique quando `RwLock` pode ser melhor que `Mutex`.

## Desafio tecnico

Implemente um mini worker pool:

- recebe jobs `String` por canal
- 4 workers processam em paralelo
- cada worker registra quantos jobs executou
- ao final, o processo imprime totais por worker

Objetivo: praticar `thread`, `Arc`, `Mutex` e canais.

## Fechamento

Concorrencia em Rust exige rigor, mas entrega uma base muito forte para servicos que processam muito trabalho simultaneo sem cair em caos de sincronizacao.
