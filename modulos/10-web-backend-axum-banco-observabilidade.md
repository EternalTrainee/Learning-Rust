# Modulo 10 - Web back-end com Axum, banco e observabilidade

Tempo medio de leitura: 15 minutos

## Objetivos

- Entender a stack web comum em Rust
- Criar APIs com Axum
- Integrar banco, serializacao e validacao
- Instrumentar logs, metricas e tracing

## Stack recomendada para back-end moderno

- Axum para HTTP
- Tokio como runtime
- Serde para serializacao
- SQLx ou Diesel para banco
- Tracing para logs estruturados
- Prometheus/OpenTelemetry para metricas e traces

## Handler simples com Axum

```rust
use axum::{routing::get, Router};

async fn health() -> &'static str {
    "ok"
}

#[tokio::main]
async fn main() {
    let app = Router::new().route("/health", get(health));
    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

## Estado compartilhado

Servicos reais precisam compartilhar config, pool de banco e clientes externos. Em Axum, isso costuma entrar via `State<T>`.

Ponto importante: esse estado deve ser barato de clonar, normalmente com `Arc`.

## DTOs e Serde

Exemplo:

```rust
use serde::{Deserialize, Serialize};

#[derive(Deserialize)]
struct CreateOrderRequest {
    customer_id: u64,
    amount_cents: u64,
}

#[derive(Serialize)]
struct CreateOrderResponse {
    order_id: u64,
}
```

## Validacao

Nem todo dado valido em JSON e valido no dominio. Separe:

- parse/deserialize
- validacao semantica
- mapeamento para entidade interna

## Banco de dados

Com SQLx, o caminho comum e:

- criar pool na inicializacao
- injetar no estado do app
- usar queries tipadas
- tratar erros de infra separadamente

Cuidados:

- timeout de query
- pool size coerente
- transacoes curtas
- indices adequados

## Observabilidade

Em alto volume, codigo "correto" sem observabilidade continua sendo cego.

Minimos obrigatorios:

- request id ou trace id
- logs estruturados
- metricas por status, latencia e dependencia
- tracing entre servicos

`tracing` e uma das pecas centrais em Rust:

```rust
use tracing::{error, info};

info!("server started");
error!(reason = "db timeout", "request failed");
```

## Mapeamento de erro HTTP

Crie um tipo central de erro da aplicacao e implemente conversao para resposta HTTP. Isso evita handlers cheios de `match` repetido e melhora consistencia.

## Middleware e concerns transversais

Padroes comuns:

- autenticacao
- rate limit
- timeout
- logging
- tracing
- CORS

Mantenha o handler focado na regra da rota.

## Exercicios de fixacao

1. Crie uma API `GET /health` e `POST /orders`.
2. Modele DTO de entrada e resposta com Serde.
3. Adicione validacao para valor minimo do pedido.
4. Instrumente o handler com logs estruturados.

## Desafio tecnico

Construa uma API de pedidos com:

- criacao de pedido
- consulta por ID
- erro `404` para nao encontrado
- pool de banco ou repositorio em memoria
- logs estruturados
- medicao simples de latencia por rota

Pense como servico de producao, nao apenas como CRUD.

## Fechamento

Este modulo marca a transicao da linguagem para a plataforma. Daqui em diante, Rust deixa de ser exercicio isolado e vira stack completa de servicos.
