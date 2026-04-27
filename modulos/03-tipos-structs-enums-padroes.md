# Modulo 03 - Tipos, structs, enums e padroes

Tempo medio de leitura: 15 minutos

## Objetivos

- Modelar dominio com tipos expressivos
- Usar `struct`, `enum` e `match`
- Evitar estados invalidos representaveis
- Pensar em modelagem para APIs e servicos

## Tipos como ferramenta de design

Em Rust, tipos nao servem apenas para o compilador. Eles documentam intencao. Em back-end, tipos bons reduzem bugs de serializacao, regras de negocio e transicoes invalidas de estado.

## Structs

Uma `struct` agrupa dados nomeados:

```rust
struct User {
    id: u64,
    email: String,
    active: bool,
}
```

Construcao:

```rust
let user = User {
    id: 1,
    email: String::from("ana@example.com"),
    active: true,
};
```

## Metodos e blocos `impl`

```rust
struct RequestStats {
    total: u64,
    errors: u64,
}

impl RequestStats {
    fn error_rate(&self) -> f64 {
        if self.total == 0 {
            0.0
        } else {
            self.errors as f64 / self.total as f64
        }
    }
}
```

Use `&self` para leitura, `&mut self` para alteracao e `self` quando a instancia deve ser consumida.

## Enums sao poderosos

Quem vem de Java ou C# tende a subestimar `enum`. Em Rust, enums podem carregar dados:

```rust
enum JobStatus {
    Pending,
    Running { worker_id: String },
    Failed { reason: String, retryable: bool },
    Completed,
}
```

Isso permite representar estados de forma segura e expressiva.

## `match` e exaustividade

```rust
fn can_retry(status: &JobStatus) -> bool {
    match status {
        JobStatus::Failed { retryable, .. } => *retryable,
        _ => false,
    }
}
```

O compilador exige cobertura exaustiva. Em fluxos de negocio, isso reduz o risco de esquecer um caso.

## `if let` e `while let`

Quando voce so precisa tratar um caso:

```rust
if let JobStatus::Running { worker_id } = status {
    println!("{worker_id}");
}
```

## Modelando estados invalidos

Evite structs permissivas demais:

```rust
struct Payment {
    approved_at: Option<String>,
    refused_at: Option<String>,
    reason: Option<String>,
}
```

Esse modelo deixa espaco para inconsistencias. Melhor:

```rust
enum PaymentStatus {
    Pending,
    Approved { approved_at: String },
    Refused { refused_at: String, reason: String },
}
```

Estados invalidos ficam mais dificeis de representar.

## Pattern matching em APIs

Quando uma rota pode responder de formas distintas, enums ajudam antes mesmo da serializacao:

```rust
enum CreateOrderResult {
    Created { id: u64 },
    ValidationError { message: String },
    Conflict,
}
```

Depois voce mapeia isso para status HTTP.

## `derive` util

Rust permite gerar implementacoes comuns:

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
struct ServiceConfig {
    name: String,
    port: u16,
}
```

Use `Clone` apenas quando fizer sentido real. `Debug` e extremamente util.

## Newtypes

Para evitar confusao entre valores primitivos semanticamente distintos:

```rust
struct UserId(u64);
struct OrderId(u64);
```

Isso impede trocas acidentais entre identificadores diferentes.

## Exercicios de fixacao

1. Modele um `ApiResponseTime` com campos necessarios e um metodo que classifica a latencia.
2. Crie um enum `CacheResult` com variantes para hit, miss e erro.
3. Refaça uma modelagem baseada em varios `Option<T>` para um enum com estados explicitos.
4. Use `match` para transformar um status de dominio em codigo HTTP numerico.

## Desafio tecnico

Modele um fluxo de processamento de pagamento:

- `Pending`
- `Authorized`
- `Captured`
- `Failed`
- `Refunded`

Cada estado deve carregar apenas os dados relevantes. Depois escreva funcoes que validem duas transicoes permitidas e rejeitem as demais.

## Fechamento

Back-end robusto depende de modelagem correta. Em Rust, tipos bons fazem parte da arquitetura, nao apenas da sintaxe.
