# Modulo 07 - Modulos, crates, testes e tooling

Tempo medio de leitura: 15 minutos

## Objetivos

- Organizar codigo em modulos e crates
- Entender separacao entre binario e biblioteca
- Criar testes unitarios e de integracao
- Usar o tooling padrao de qualidade

## Organizacao de projeto

Uma base comum:

- `src/main.rs`: inicializacao do processo
- `src/lib.rs`: API interna do projeto
- `src/domain/`
- `src/application/`
- `src/infra/`
- `tests/`: testes de integracao

Rust nao obriga arquitetura, mas incentiva limites claros.

## Modulos

Em `src/lib.rs`:

```rust
pub mod domain;
pub mod application;
pub mod infra;
```

Em `src/domain/mod.rs`:

```rust
pub mod order;
```

Use `pub` com criterio. Encapsulamento ajuda muito.

## Binario fino, biblioteca forte

Para back-end, uma estrategia boa e deixar `main.rs` pequeno:

- carregar config
- montar dependencias
- subir servidor
- delegar a logica a modulos de biblioteca

Isso melhora testes e reaproveitamento.

## Testes unitarios

Dentro do mesmo arquivo:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn computes_error_rate() {
        let stats = RequestStats { total: 10, errors: 2 };
        assert_eq!(stats.error_rate(), 0.2);
    }
}
```

## Testes de integracao

Em `tests/`:

```rust
use my_app::domain::order::OrderStatus;

#[test]
fn status_starts_as_pending() {
    let status = OrderStatus::Pending;
    assert!(matches!(status, OrderStatus::Pending));
}
```

## Ferramentas essenciais

```bash
cargo test
cargo fmt
cargo clippy --all-targets --all-features
cargo doc --open
```

Ferramentas adicionais uteis:

- `cargo watch -x test`
- `cargo nextest`
- `cargo deny`
- `cargo audit`

## O que testar em back-end

- regras de negocio
- parse e validacao
- mapeamento de erros
- serializacao
- handlers HTTP mais criticos
- fluxos async com timeouts e retries

## Estrategia de testes

Piramide pragmatica:

- muitos unitarios rapidos
- alguns integracao focados
- poucos end-to-end realmente representativos

Em Rust, testes unitarios tendem a ser agradaveis quando o dominio esta bem isolado.

## Documentacao do codigo

Use comentarios doc quando o modulo expuser API reutilizavel:

```rust
/// Normaliza um header HTTP removendo espacos e aplicando lowercase ASCII.
fn normalize_header(input: &str) -> String {
    input.trim().to_ascii_lowercase()
}
```

## Exercicios de fixacao

1. Estruture um projeto em `domain`, `application` e `infra`.
2. Escreva 3 testes unitarios para validacao de payload.
3. Crie um teste de integracao para um fluxo de criacao de pedido.
4. Rode `clippy` e corrija pelo menos um aviso relevante.

## Desafio tecnico

Monte uma pequena biblioteca com:

- modelagem de `Order`
- validacao de entrada
- repositorio fake em memoria
- testes unitarios e um teste de integracao

Meta: deixar `main.rs` com no maximo 20 linhas de logica real.

## Fechamento

Projetos Rust escalaveis dependem menos de "framework magic" e mais de estrutura clara, testes e ferramentas consistentes. Esse habito vira diferencial em producao.
