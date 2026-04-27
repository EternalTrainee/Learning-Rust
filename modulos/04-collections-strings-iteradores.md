# Modulo 04 - Collections, Strings e iteradores

Tempo medio de leitura: 15 minutos

## Objetivos

- Usar `Vec`, `HashMap` e `String` com eficiencia
- Entender diferenca entre `String` e `&str`
- Trabalhar com iteradores de forma idiomatica
- Escrever transformacoes de dados para pipelines de back-end

## `Vec<T>`

`Vec<T>` e a colecao sequencial mais comum:

```rust
let mut queue = Vec::new();
queue.push("job-a");
queue.push("job-b");
```

Em back-end ela aparece em:

- lotes de mensagens
- listas de DTOs
- resultados de queries
- pipelines de transformacao

## `String` vs `&str`

- `String`: dono de texto alocado
- `&str`: referencia para um trecho de texto

Regra pratica:

- receba `&str` quando so precisa ler
- retorne `String` quando criar ou transformar texto
- armazene `String` quando a estrutura precisa possuir o dado

## `HashMap<K, V>`

Excelente para headers, contadores e caches locais:

```rust
use std::collections::HashMap;

let mut counts = HashMap::new();
counts.insert("200", 15);
counts.insert("500", 2);
```

Padrao util com `entry`:

```rust
let status = "200";
*counts.entry(status).or_insert(0) += 1;
```

## Iteradores

Em Rust, iteradores sao centrais. Nao pense neles como "acessorio funcional". Eles sao o meio idiomatico de expressar pipelines de dados.

Exemplo:

```rust
let routes = vec!["/health", "/orders", "/orders"];

let order_routes: Vec<&str> = routes
    .into_iter()
    .filter(|route| route.starts_with("/orders"))
    .collect();
```

## `iter`, `iter_mut` e `into_iter`

- `iter()`: produz referencias imutaveis
- `iter_mut()`: produz referencias mutaveis
- `into_iter()`: consome a colecao

Essa diferenca importa por causa de ownership.

## `map`, `filter`, `fold`

Transformando payloads:

```rust
let ids = vec!["1", "2", "x"];

let parsed: Vec<u64> = ids
    .into_iter()
    .filter_map(|id| id.parse::<u64>().ok())
    .collect();
```

Agregando:

```rust
let total = vec![10, 20, 30]
    .into_iter()
    .fold(0, |acc, value| acc + value);
```

## Performance e alocacao

Boas praticas:

- use `with_capacity` quando conhece o tamanho aproximado
- evite concatenacoes ingênuas em loops quentes
- prefira iteradores e referencias sobre copiar estruturas inteiras

```rust
let mut logs = Vec::with_capacity(1000);
```

## Strings e UTF-8

`String` em Rust e UTF-8. Isso traz vantagens para interoperabilidade, mas exige cuidado:

- indice numerico direto em string nao e permitido
- tamanho em bytes pode diferir de numero de caracteres
- cortes invalidos quebram em runtime se mal feitos

Para APIs JSON e HTTP isso costuma ser aceitavel, mas e importante saber.

## Quando usar loops explicitos

Iteradores sao bons, mas loops `for` continuam idiomaticos quando:

- o codigo fica mais claro
- ha logica com efeitos colaterais
- voce quer tratamento de erro passo a passo

Nao force estilo funcional se reduzir legibilidade.

## Exercicios de fixacao

1. Conte quantas vezes cada rota aparece em uma lista usando `HashMap`.
2. Receba `Vec<String>` e gere outro vetor apenas com entradas nao vazias e em minusculas.
3. Some tempos de resposta usando `fold`.
4. Reescreva um loop de filtro usando iteradores, depois compare a legibilidade.

## Desafio tecnico

Receba uma lista de logs no formato `"METHOD PATH STATUS"`, por exemplo `"GET /orders 200"`. Gere:

- total por rota
- total por status
- lista so das rotas com erro `>= 500`

Use `HashMap`, iteradores e parsing defensivo.

## Fechamento

Grande parte do trabalho em back-end e mover, filtrar, agregar e validar dados. Se voce ficar confortavel com `Vec`, `HashMap`, `String` e iteradores, ganha muita fluidez.
