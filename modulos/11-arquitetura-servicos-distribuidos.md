# Modulo 11 - Arquitetura de servicos e sistemas distribuidos

Tempo medio de leitura: 15 minutos

## Objetivos

- Traduzir fundamentos de Rust para sistemas distribuidos
- Entender throughput, latencia, resiliencia e consistencia
- Estudar padroes de alto volume
- Preparar o terreno para o capstone

## O problema real nao e so linguagem

Para construir sistemas distribuidos de alto volume, dominar Rust e necessario, mas insuficiente. Voce precisa pensar em:

- limites de concorrencia
- protecao de dependencias
- observabilidade
- idempotencia
- filas e processamento assincrono
- degradacao controlada

## Sincrono vs assincrono

Nem toda operacao precisa ser resposta imediata ao cliente.

Fluxo sincrono:

- mais simples
- menor atraso cognitivo
- acopla latencia a dependencias

Fluxo assincrono:

- absorve picos melhor
- desacopla componentes
- exige idempotencia, retries e monitoramento

## Padroes fundamentais

### Idempotencia

Se o cliente repetir a mesma requisicao, o efeito deve ser previsivel. Isso e essencial com retries e instabilidade de rede.

### Backpressure

Quando a demanda supera a capacidade, o sistema precisa responder com limites:

- filas limitadas
- semaforos
- `429`
- shedding

### Timeouts

Toda chamada externa precisa de timeout. Sem isso, um servico lento vira congestionamento geral.

### Retries com criterio

Retry sem politica multiplica trafego em momentos de falha. Use:

- retry apenas em erros transitórios
- jitter
- limite maximo
- circuit breaker quando necessario

## Banco e volume

Nem todo gargalo sera na CPU. Em APIs comuns, gargalos frequentes:

- pool de conexao pequeno
- query sem indice
- lock em linha quente
- serializacao excessiva
- dependencia externa lenta

Rust nao salva uma arquitetura ruim. Ele reduz desperdicio e bugs, mas nao apaga filas mal desenhadas ou schema ruim.

## Caching

Use cache para:

- reduzir latencia
- proteger dependencias
- amortecer hotspots

Mas saiba o custo:

- staleness
- invalidação
- complexidade operacional

## Filas e workers

Bom uso:

- tarefas demoradas
- integracoes externas
- reprocessamento
- fan-out controlado

Requisitos minimos:

- payload versionado
- retries observaveis
- dead-letter strategy
- idempotencia do consumidor

## Observabilidade distribuida

Monitore:

- throughput
- taxa de erro
- latencia p50/p95/p99
- profundidade de fila
- timeout por dependencia
- saturacao de CPU, memoria e conexoes

Sem isso, "alto volume" vira adivinhacao.

## Rust como vantagem operacional

Pontos fortes para esse tipo de sistema:

- footprint previsivel
- latencia estavel
- alta densidade por instancia
- seguranca de memoria
- boa base para I/O intensivo

## Exercicios de fixacao

1. Descreva um fluxo que deve ser assincrono em vez de sincrono e justifique.
2. Modele uma chave de idempotencia para criacao de pedido.
3. Defina uma politica simples de timeout e retry para um servico externo.
4. Liste 5 metricas essenciais para uma API de pagamento.

## Desafio tecnico

Desenhe a arquitetura de um sistema de pedidos com:

- API HTTP
- banco principal
- cache
- fila para faturamento
- worker de notificacao

Entregaveis:

- componentes
- fluxo de dados
- principais falhas
- estrategia de resiliencia

## Fechamento

Rust te ajuda a construir servicos eficientes. Arquitetura te ajuda a construir servicos sobreviviveis. Em producao, sobrevivencia importa tanto quanto throughput.
