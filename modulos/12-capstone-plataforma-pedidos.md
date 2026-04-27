# Modulo 12 - Capstone: plataforma de pedidos em alto volume

Tempo medio de leitura: 15 minutos

## Objetivos

- Consolidar todo o curso em um projeto realista
- Definir escopo, modulos e milestones
- Praticar design para alta carga com Rust
- Produzir um portfolio forte de back-end

## Visao do projeto

Construa uma plataforma de pedidos com estes componentes:

- API HTTP para criar e consultar pedidos
- persistencia em banco relacional
- cache de leitura
- publicacao de evento de pedido criado
- worker de faturamento
- worker de notificacao
- observabilidade basica fim a fim

## Requisitos funcionais

- criar pedido
- consultar pedido por ID
- impedir duplicidade por chave de idempotencia
- atualizar status de processamento
- registrar falhas de faturamento

## Requisitos nao funcionais

- timeout em dependencias
- logs estruturados com request id
- metricas por rota e worker
- retries controlados
- seguranca contra concorrencia indevida
- capacidade de degradacao parcial

## Estrutura sugerida

- `src/domain`
- `src/application`
- `src/http`
- `src/repository`
- `src/messaging`
- `src/worker`
- `src/observability`
- `tests`

## Fases de implementacao

### Fase 1 - Nucleo de dominio

- `Order`
- `OrderStatus`
- validacao de entrada
- erros de dominio

### Fase 2 - API HTTP

- `POST /orders`
- `GET /orders/:id`
- estado compartilhado
- mapeamento de erros

### Fase 3 - Persistencia e idempotencia

- salvar pedido
- indice por chave idempotente
- consulta por ID

### Fase 4 - Eventos e workers

- publicar evento `order.created`
- consumir em worker
- atualizar status

### Fase 5 - Observabilidade

- tracing por request
- metricas de latencia
- logs de falha por dependencia

### Fase 6 - Resiliencia

- timeout
- retries
- limite de concorrencia
- simulacao de dependencia lenta

## Decisoes tecnicas esperadas

### Ownership e dados

Evite structs gigantes clonadas entre camadas. Use ownership quando a camada passa a ser dona do dado, e referencias quando so precisa ler.

### Erros

Tenha erros de dominio, aplicacao e infraestrutura claramente separados.

### Async

Handlers HTTP e clients externos devem ser async. Trabalho CPU-bound mais pesado pode exigir `spawn_blocking` ou estrategia propria.

### Observabilidade

Nao deixe para o fim. Sem instrumentacao, voce nao vai saber se a arquitetura realmente aguenta.

## Criterios de qualidade

- `cargo fmt` limpo
- `clippy` sem avisos importantes
- testes cobrindo dominio e handlers criticos
- handlers finos
- acoplamento baixo entre dominio e infra
- sem `unwrap()` em caminhos de producao

## Checklist de entrega

1. API sobe localmente
2. Criacao de pedido valida payload e idempotencia
3. Consulta retorna status atualizado
4. Worker processa evento com retry
5. Logs e metricas basicas existem
6. Falha de dependencia nao derruba o processo

## Desafios extras

- rate limiting por cliente
- fila externa real
- cache com invalidação
- outbox pattern
- tracing distribuido
- benchmark com `wrk` ou `k6`

## Projeto final sugerido para portfolio

Escreva um `README` tecnico com:

- motivacao
- arquitetura
- tradeoffs
- como rodar
- como testar carga
- principais aprendizados de ownership e async

## Fechamento do curso

Se voce concluir este capstone com entendimento real dos tradeoffs, nao saira apenas "sabendo sintaxe Rust". Vai sair capaz de construir servicos back-end com disciplina de linguagem, runtime e arquitetura.
