# Modulo 06 - Generics, traits e design de API

Tempo medio de leitura: 15 minutos

## Objetivos

- Entender generics e `trait bounds`
- Modelar comportamento compartilhado com traits
- Criar APIs reutilizaveis e expressivas
- Aplicar abstracao sem perder clareza

## Generics

Generics permitem escrever codigo para varios tipos:

```rust
fn first<T>(items: &[T]) -> Option<&T> {
    items.first()
}
```

Em back-end, isso aparece em utilitarios, wrappers, validadores e componentes internos.

## Traits

Traits descrevem comportamento:

```rust
trait HealthCheck {
    fn is_healthy(&self) -> bool;
}
```

Implementacao:

```rust
struct Database;

impl HealthCheck for Database {
    fn is_healthy(&self) -> bool {
        true
    }
}
```

## `trait bounds`

Voce pode restringir generics:

```rust
fn log_debug<T: std::fmt::Debug>(value: T) {
    println!("{value:?}");
}
```

## Traits como contratos de arquitetura

Em um servico, traits ajudam a desacoplar:

- repositorios
- gateways HTTP
- filas
- provedores de cache
- adaptadores de observabilidade

Exemplo:

```rust
trait UserRepository {
    fn find_by_id(&self, id: u64) -> Result<Option<User>, RepoError>;
}
```

Isso facilita testes e separacao entre dominio e infraestrutura.

## `impl Trait`

Forma enxuta:

```rust
fn check(dep: &impl HealthCheck) -> bool {
    dep.is_healthy()
}
```

Para casos simples, melhora a legibilidade.

## Generics vs trait objects

Dois caminhos comuns:

- dispatch estatico: `T: Trait`
- dispatch dinamico: `dyn Trait`

Use generics quando:

- performance importa
- o tipo concreto pode ser conhecido em compilacao

Use `dyn Trait` quando:

- precisa heterogeneidade em tempo de execucao
- quer armazenar componentes diferentes sob a mesma interface

## Traits comuns do ecossistema

- `Debug`
- `Clone`
- `Default`
- `From` e `Into`
- `Iterator`
- `Send` e `Sync`

`Send` e `Sync` serao cruciais em async e concorrencia.

## Design de API idiomatica

Boas praticas:

- receba referencias quando puder
- use tipos especificos em vez de `String` para tudo
- retorne erros tipados
- mantenha ownership claro
- exponha o minimo necessario

## Exemplo de conversao com `From`

```rust
struct Email(String);

impl From<&str> for Email {
    fn from(value: &str) -> Self {
        Self(value.to_owned())
    }
}
```

## Exercicios de fixacao

1. Crie um trait `Cache` com metodos `get` e `set`.
2. Implemente esse trait para um cache em memoria simplificado.
3. Escreva uma funcao generica que imprime qualquer valor `Debug`.
4. Modele um `Repository` com erro tipado.

## Desafio tecnico

Desenhe uma camada de notificacao com trait:

- `send(&self, message: &str) -> Result<(), NotifyError>`

Implemente duas versoes:

- `EmailNotifier`
- `WebhookNotifier`

Depois escreva uma funcao que recebe uma lista de notificadores e tenta enviar uma mensagem para todos, registrando quais falharam.

## Fechamento

Traits e generics sao a ponte entre codigo idiomatico e arquitetura reutilizavel. Quando bem usados, tornam o servico testavel, modular e claro sem cair em abstração artificial.
