# Modulo 02 - Ownership, borrowing e slices

Tempo medio de leitura: 15 minutos

## Objetivos

- Dominar o conceito central de Rust
- Entender move, copy, borrow imutavel e mutavel
- Aprender slices e referencias como contratos de acesso
- Evitar `clone()` como muleta

## Ownership em uma frase

Cada valor em Rust tem um dono. Quando o dono sai de escopo, o valor e limpo automaticamente.

Regras basicas:

- cada valor tem um owner
- so pode haver um owner por vez
- quando o owner sai de escopo, o valor e dropado

## Stack, heap e por que isso importa

Tipos como `i32`, `bool` e `char` geralmente vivem na stack e implementam `Copy`. Tipos como `String`, `Vec<T>` e `HashMap<K, V>` possuem dados no heap e movem ownership por padrao.

```rust
fn main() {
    let x = 10;
    let y = x;
    println!("{x} {y}");
}
```

`x` continua valido porque `i32` implementa `Copy`.

```rust
fn main() {
    let a = String::from("orders");
    let b = a;
    println!("{b}");
}
```

Aqui `a` foi movido para `b`.

## Borrowing imutavel

Se voce so precisa ler, pegue emprestado:

```rust
fn main() {
    let service = String::from("billing");
    print_service(&service);
    println!("{service}");
}

fn print_service(name: &String) {
    println!("{name}");
}
```

Melhor ainda:

```rust
fn print_service(name: &str) {
    println!("{name}");
}
```

`&str` e um contrato mais flexivel que aceita string literal e fatias de `String`.

## Borrowing mutavel

Para alterar um valor sem tomar ownership:

```rust
fn main() {
    let mut payload = String::from("request");
    append_trace(&mut payload);
    println!("{payload}");
}

fn append_trace(value: &mut String) {
    value.push_str("-trace");
}
```

Regra crucial:

- multiplas referencias imutaveis sao permitidas
- apenas uma referencia mutavel e permitida por vez
- voce nao mistura referencia mutavel com referencias imutaveis ativas ao mesmo tempo

Isso evita data races e inconsistencias de aliasing.

## O compilador protege invariantes

Considere:

```rust
let mut data = String::from("abc");
let r1 = &data;
let r2 = &mut data;
println!("{r1} {r2}");
```

Nao compila porque `r1` ainda esta em uso quando `r2` tenta obter acesso exclusivo. O compilador impede ler e escrever o mesmo dado por alias diferentes simultaneamente.

## Slices

Slice e uma visao sobre uma parte de uma colecao. Nao transfere ownership.

```rust
fn main() {
    let route = String::from("/orders/42");
    let prefix = &route[0..7];
    println!("{prefix}");
}
```

Em `String`, slices devem respeitar limites UTF-8 validos. Isso importa ao lidar com texto de usuarios.

Slices de arrays:

```rust
let ports = [8080, 8081, 8082];
let active = &ports[0..2];
```

## Lifetimes na pratica conceitual

No inicio, pense assim: uma referencia nunca pode viver mais que o dado ao qual aponta.

Problema classico:

```rust
fn broken() -> &str {
    let text = String::from("temp");
    &text
}
```

Isto nao compila porque a referencia apontaria para memoria ja liberada ao fim da funcao.

Por enquanto, a intuicao correta e:

- retorne ownership quando o dado for criado ali
- retorne referencias apenas quando a origem estiver fora e viver o suficiente

## Padroes uteis para quem vem de OOP

Em OOP classico, e comum pendurar estado mutavel em objetos globais ou instancias muito compartilhadas. Em Rust, isso costuma piorar o design. Prefira:

- dados imutaveis por padrao
- transformacoes puras quando possivel
- mutabilidade localizada
- interfaces por referencia imutavel na maior parte do codigo

## Evitando clones acidentais

`clone()` nao e proibido. O problema e usar sem criterio:

- para contornar ownership que voce nao entendeu
- em loops de alta frequencia
- em payloads grandes de rede
- antes de acessos a banco ou fila

Sempre pergunte:

- preciso mesmo de outra copia?
- posso passar `&T`?
- posso mover o valor e nao usa-lo depois?
- faz sentido usar `Arc<T>` em compartilhamento controlado?

## Exemplo de API mais idiomatica

Menos idiomatico:

```rust
fn normalize(input: &String) -> String
```

Mais idiomatico:

```rust
fn normalize(input: &str) -> String
```

Voce recebe qualquer fonte de texto e retorna um novo valor processado.

## Exercicios de fixacao

1. Escreva uma funcao `is_health_route(route: &str) -> bool`.
2. Escreva uma funcao `add_prefix(value: &mut String, prefix: &str)`.
3. Crie um exemplo que falha por conflito entre emprestimo imutavel e mutavel, depois reescreva para compilar.
4. Receba uma `String`, extraia um slice com o path base e imprima sem mover o valor original.

## Desafio tecnico

Implemente um normalizador de cabecalhos HTTP simplificados:

- recebe `Vec<String>` com chaves como `" Content-Type "`
- remove espacos laterais
- converte para minusculas
- retorna `Vec<String>`

Restricao: minimize clones e use referencias onde fizer sentido.

## Fechamento

Ownership nao e um detalhe da linguagem. E o eixo em torno do qual performance, seguranca e concorrencia giram. Se este modulo ficar claro, os proximos temas deixam de parecer magia.
