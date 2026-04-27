# Modulo 05 - Errors, Result, Option e propagacao

Tempo medio de leitura: 15 minutos

## Objetivos

- Entender a filosofia de erro em Rust
- Usar `Option<T>` e `Result<T, E>` corretamente
- Propagar falhas com `?`
- Diferenciar erro recuperavel de panic

## A ideia principal

Rust nao empurra falhas para excecoes invisiveis por padrao. O tipo de retorno carrega a possibilidade de ausencia ou erro. Isso torna o contrato explicito.

## `Option<T>`

Representa presenca ou ausencia:

```rust
fn find_port(name: &str) -> Option<u16> {
    match name {
        "api" => Some(8080),
        _ => None,
    }
}
```

Use quando a ausencia for esperada e nao necessariamente excepcional.

## `Result<T, E>`

Representa sucesso ou falha:

```rust
fn parse_port(input: &str) -> Result<u16, std::num::ParseIntError> {
    input.parse::<u16>()
}
```

`T` e o valor de sucesso. `E` e o erro.

## `match` e `?`

Forma explicita:

```rust
fn load_port(raw: &str) -> Result<u16, std::num::ParseIntError> {
    match raw.parse::<u16>() {
        Ok(port) => Ok(port),
        Err(err) => Err(err),
    }
}
```

Forma idiomatica:

```rust
fn load_port(raw: &str) -> Result<u16, std::num::ParseIntError> {
    let port = raw.parse::<u16>()?;
    Ok(port)
}
```

O operador `?` propaga o erro cedo para o chamador.

## Quando usar `panic!`

Quase nunca em regras de negocio ou borda de I/O. `panic!` e aceitavel quando:

- um invariante interno impossivel foi quebrado
- codigo de teste quer falhar imediatamente
- prototipos locais ainda sem tratamento adequado

Em servicos, `panic` em request handler costuma ser ruim. Prefira resposta controlada, log e metricas.

## Convertendo e enriquecendo erros

Em aplicacoes reais, voce vai mapear erros de baixo nivel para erros de dominio:

```rust
#[derive(Debug)]
enum AppError {
    InvalidPort,
}

fn parse_config(raw: &str) -> Result<u16, AppError> {
    raw.parse::<u16>().map_err(|_| AppError::InvalidPort)
}
```

## `Option` e `Result` juntos

Exemplo comum: header opcional, mas invalido se presente e mal formatado.

- ausente: `None`
- presente e valido: `Some(valor)`
- presente e invalido: `Err`

Esse tipo de fronteira aparece bastante em APIs.

## Metodos uteis

- `map`
- `and_then`
- `ok_or`
- `ok_or_else`
- `unwrap_or`
- `unwrap_or_else`

Exemplo:

```rust
fn required_env(value: Option<String>) -> Result<String, &'static str> {
    value.ok_or("missing env")
}
```

## Contexto para back-end

Bom tratamento de erro precisa responder a quatro perguntas:

- o cliente pode corrigir?
- vale retry?
- precisa logar em nivel de erro?
- qual metrica e tracing acompanhar?

Nem todo erro e `500`. Muitas falhas sao `400`, `404`, `409`, `429` ou `503`.

## Bibliotecas comuns

Depois que dominar a base, vale estudar:

- `thiserror` para tipos de erro proprios
- `anyhow` para aplicacoes e CLIs

Para bibliotecas, prefira erros tipados. Para binarios internos, `anyhow` pode acelerar.

## Exercicios de fixacao

1. Escreva uma funcao que recebe `Option<&str>` e retorna `Result<u16, String>` para uma porta obrigatoria.
2. Crie um enum de erro para validacao de usuario com pelo menos 3 variantes.
3. Reescreva um fluxo com `match` usando `?`.
4. Separe casos de `404` e `500` em uma funcao de busca simulada.

## Desafio tecnico

Implemente um carregador de configuracao com:

- `host`
- `port`
- `workers`

Cada campo vem como `Option<String>`. Regras:

- `host` e obrigatorio e nao pode ser vazio
- `port` e obrigatorio e deve ser valido
- `workers` e opcional, default `4`

Retorne um tipo estruturado e erros de validacao claros.

## Fechamento

Em Rust, erro e parte do fluxo normal. Isso ajuda muito em back-end porque sistemas distribuidos falham o tempo todo: rede, disco, timeout, formato, concorrencia, dependencia externa. Seu codigo precisa aceitar esse fato explicitamente.
