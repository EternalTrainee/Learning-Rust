# Modulo 01 - Mentalidade Rust e setup

Tempo medio de leitura: 15 minutos

## Objetivos

- Entender o que faz Rust ser diferente
- Configurar ambiente e fluxo minimo de trabalho
- Aprender como pensar em seguranca de memoria sem garbage collector
- Criar o primeiro programa e ler mensagens do compilador

## O que Rust tenta resolver

Rust quer combinar tres coisas que normalmente entram em conflito:

- performance proxima de C e C++
- seguranca de memoria sem garbage collector
- modelo de concorrencia menos propenso a data races

Quem vem de Java, C# e Go costuma estranhar porque Rust exige mais precisao cedo. Quem vem de JavaScript e Python estranha ainda mais porque o compilador deixa de ser apenas um verificador sintatico e passa a ser uma ferramenta de design.

Rust nao foi feito para "escrever rapido sem pensar". Ele foi feito para reduzir custo operacional, classes inteiras de bugs e comportamento indefinido em sistemas criticos.

## Mudanca de mentalidade

Em linguagens com GC, a pergunta comum e: "quem referencia este valor?".

Em Rust, a pergunta central e: "quem possui este valor agora, por quanto tempo e com que tipo de acesso?".

Voce precisa pensar em tres conceitos ao mesmo tempo:

- ownership: quem e o dono do dado
- borrowing: quem pode usar sem assumir a posse
- mutabilidade controlada: quem pode alterar e em que momento

Isso parece burocracia no inicio, mas vira uma vantagem em servicos com alta carga. O compilador ajuda a impedir aliasing mutavel, usos apos liberacao e varias formas de compartilhamento inseguro.

## Instalacao

Com `rustup`, instale a toolchain estavel e componentes essenciais:

```bash
rustup default stable
rustup component add clippy rustfmt
cargo --version
rustc --version
```

Crie um projeto:

```bash
cargo new hello_rust
cd hello_rust
cargo run
```

## Estrutura minima de projeto

- `Cargo.toml`: manifesto do projeto
- `src/main.rs`: binario principal
- `src/lib.rs`: biblioteca reutilizavel, quando existir
- `target/`: artefatos de compilacao

Exemplo inicial:

```rust
fn main() {
    println!("Hello, Rust!");
}
```

## O papel do compilador

Em Rust, os erros do compilador ensinam a linguagem. Nao trate a mensagem como inimiga. Leia:

- o codigo do erro
- a linha principal
- as notas complementares
- a sugestao automatica, quando existir

Ferramentas uteis:

```bash
cargo check
cargo fmt
cargo clippy
rustc --explain E0382
```

`cargo check` e especialmente util no ciclo diario porque valida o codigo sem gerar o binario final.

## Variaveis, imutabilidade e sombra

Por padrao, Rust prefere imutabilidade:

```rust
fn main() {
    let port = 8080;
    let port = port + 1;
    println!("{port}");
}
```

Acima houve shadowing, nao mutacao. Isso e util quando voce quer transformar um valor em etapas mantendo um nome sem abrir mutabilidade desnecessaria.

Mutabilidade explicita:

```rust
fn main() {
    let mut requests = 0;
    requests += 1;
    println!("{requests}");
}
```

## Tipagem forte e inferencia

Rust infere muito, mas nao adivinha intencao ambigua. Em APIs de back-end isso e bom, porque contratos ficam visiveis.

```rust
let timeout_ms: u64 = 500;
let service_name = "gateway";
```

## Primeiro contato com ownership

Este codigo compila:

```rust
fn main() {
    let name = String::from("api");
    print_name(name);
}

fn print_name(value: String) {
    println!("{value}");
}
```

Este nao compila:

```rust
fn main() {
    let name = String::from("api");
    print_name(name);
    println!("{name}");
}
```

Por que? Porque `name` foi movido para `print_name`. A funcao recebeu ownership. Em muitas linguagens voce veria isso apenas como passagem de referencia para um objeto no heap. Em Rust, a posse faz parte do contrato.

## O que isso significa para back-end

Num servico real, ownership afeta:

- como voce passa estado entre camadas
- como compartilha conexoes e caches
- como modela payloads sem clones desnecessarios
- como evita lock em excesso

Entender isso cedo economiza sofrimento em async e concorrencia.

## Boas praticas desde o inicio

- use `cargo fmt` sempre
- rode `clippy` cedo
- prefira pequenas funcoes
- mantenha tipos expressivos
- nao use `clone()` apenas para "fazer compilar"

## Exercicios de fixacao

1. Crie um projeto `modulo1_lab` com um `main` que imprima nome do servico, porta e ambiente.
2. Troque variaveis com shadowing em vez de mutacao quando a transformacao for linear.
3. Gere um erro de ownership proposital e explique com suas palavras o motivo.
4. Rode `rustc --explain` para um erro gerado e anote o que aprendeu.

## Desafio tecnico

Monte um pequeno binario CLI que receba nome do servico e porta fixa no codigo, formate uma string de inicializacao e a imprima. Requisito: usar pelo menos uma funcao separada retornando `String`.

## Fechamento

Neste modulo, o ponto nao e dominar sintaxe. E trocar o modelo mental: em Rust, o compilador participa do design do sistema. Nos proximos modulos, ownership deixara de ser intuicao vaga e passara a ser uma ferramenta concreta.
