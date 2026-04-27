# Modulo 09 - Async Rust, Tokio e I/O escalavel

Tempo medio de leitura: 15 minutos

## Objetivos

- Entender quando usar async
- Compreender `Future`, `await` e runtime
- Usar Tokio para workloads I/O-bound
- Evitar erros comuns de async em servicos de alta carga

## Async nao e "mais rapido" por definicao

Async e especialmente bom para:

- rede
- banco
- filas
- disco
- chamadas externas

Para CPU-bound pesado, threads dedicadas ou pools especificos podem ser melhores.

## `async fn`

```rust
async fn fetch_user() -> Result<String, String> {
    Ok(String::from("ana"))
}
```

Uma `async fn` retorna uma `Future`. Ela nao executa tudo imediatamente; o runtime a dirige.

## `await`

```rust
async fn run() -> Result<(), String> {
    let user = fetch_user().await?;
    println!("{user}");
    Ok(())
}
```

## Tokio

Tokio e o runtime async dominante no ecossistema Rust para back-end:

- scheduler de tasks
- timers
- TCP, UDP
- canais async
- integracao com ecossistema HTTP

Exemplo minimo:

```rust
#[tokio::main]
async fn main() {
    println!("runtime iniciado");
}
```

## Tasks

```rust
let handle = tokio::spawn(async move {
    42
});

let value = handle.await.unwrap();
```

`tokio::spawn` exige que a task seja segura para rodar desacoplada, o que frequentemente implica `Send + 'static`.

## `join!` e concorrencia cooperativa

Quando quer aguardar varias futures:

```rust
let (a, b) = tokio::join!(task_a(), task_b());
```

Isso nao cria threads automaticamente; coordena futures no runtime.

## Erros comuns

- segurar `Mutex` por tempo demais em async
- usar APIs bloqueantes dentro de task async
- fazer CPU-bound pesado na thread do runtime
- clonar estado demais
- ignorar cancelamento e timeout

## `tokio::sync`

Tokio fornece primitives proprias:

- `Mutex`
- `RwLock`
- `mpsc`
- `oneshot`
- `Semaphore`

`Semaphore` e muito util para limitar concorrencia contra dependencias externas.

## Timeout, retry e backpressure

Em servicos reais, async so vale a pena quando acompanhado de disciplina:

- timeout em chamadas externas
- retries com criterio
- limites de concorrencia
- filas limitadas
- shedding de carga quando necessario

## Aplicacao em APIs

Web frameworks modernos em Rust, como Axum, usam async. Entao entender `Send`, ownership e estado compartilhado e obrigatorio para handlers eficientes.

## Exercicios de fixacao

1. Crie duas funcoes async simuladas e aguarde ambas com `join!`.
2. Use `tokio::spawn` para processar tarefas em background.
3. Limite concorrencia de 100 jobs para 10 simultaneos com `Semaphore`.
4. Simule timeout em uma operacao lenta.

## Desafio tecnico

Escreva um agregador async que:

- recebe uma lista de IDs
- busca dados simulados para cada ID
- limita 20 requisicoes simultaneas
- coleta sucessos e falhas separadamente
- aplica timeout por item

Meta: praticar escalabilidade I/O-bound com controle.

## Fechamento

Async Rust e o ponto em que ownership, traits e tratamento de erro se encontram. Quando bem feito, voce ganha throughput alto com previsibilidade. Quando mal feito, cria contenção escondida e latencia ruim.
