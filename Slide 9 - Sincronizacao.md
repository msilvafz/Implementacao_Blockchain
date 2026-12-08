# ⏱️ Sincronização em Sistemas Distribuídos

## 📚 Sumário
- [Conceitos iniciais](#1-conceitos-iniciais)
- [Relógios físicos](#2-relógios-físicos)
- [NTP](#3-ntp)
- [Berkeley](#4-berkeley)
- [Lamport](#5-lamport)
- [Ordenação total](#6-ordenação-total)
- [Revisão](#7-revisão)
- [Quiz](#8-quiz)

## 1. Conceitos iniciais

Sincronização é a coordenação entre processos para organizar operações e evitar inconsistências no uso de recursos compartilhados. Em sistemas distribuídos, cada computador possui seu próprio relógio e há atrasos na comunicação.

## 2. Relógios físicos

Temporizadores de quartzo utilizam oscilações de um cristal. Pequenas diferenças podem se acumular. Relógios atômicos são mais precisos. O GPS utiliza marcas temporais e considera atrasos de propagação.

Complemento: clock drift é a diferença de ritmo dos relógios; clock skew é a diferença entre suas indicações de horário.

## 3. NTP

🌐 Network Time Protocol: sincroniza relógios físicos usando servidores de tempo e estimativas de atraso.

| Marca | Significado | Exemplo da aula |
|---|---|---|
| T1 | Cliente envia | 07:25:32 |
| T2 | Servidor recebe | 07:25:34 |
| T3 | Servidor responde | 07:25:35 |
| T4 | Cliente recebe | 07:25:38 |

```mermaid
sequenceDiagram
 participant A as Cliente A
 participant B as Servidor B
 A->>B: T1 = 32s / T2 = 34s
 Note over B: Processamento: 1s
 B->>A: T3 = 35s / T4 = 38s
```

Atraso total de rede = (T4 - T1) - (T3 - T2) = 6 - 1 = 5s.

Atraso médio por sentido = 5/2 = **2,5s**.

Correção estimada do relógio do cliente = [(T2 - T1) + (T3 - T4)]/2 = (2 - 3)/2 = **-0,5s**, assumindo atrasos simétricos.

> ⚠️ O slide indica atraso de 1s no relógio do cliente, mas a diferença de 1s corresponde ao processamento do servidor. Pela fórmula padrão de offset do NTP, a correção é -0,5s. O atraso médio de 2,5s do slide está correto.

## 4. Berkeley

O servidor ativo consulta os relógios, calcula uma média e envia a correção individual. Não exige referência externa de hora universal.

| Máquina | Horário inicial | Ajuste | Final |
|---|---|---|---|
| Coordenador | 03:00 | +5 min | 03:05 |
| Máquina A | 02:50 | +15 min | 03:05 |
| Máquina B | 03:25 | -20 min | 03:05 |

Média dos desvios: (0 - 10 + 25)/3 = 5 minutos.

📌 Os relógios ficam alinhados entre si, mas não necessariamente com a hora real.

## 5. Lamport

Relógios lógicos ordenam eventos sem depender da hora física.

Relação acontece antes (`a → b`):
- Eventos no mesmo processo seguem sua ordem local.
- Envio de uma mensagem precede seu recebimento.
- Se a → b e b → c, então a → c (transitividade).
- Sem relação causal direta ou indireta, eventos são concorrentes.

Regra: se a → b, então C(a) < C(b). O inverso não é necessariamente verdadeiro.

A cada evento local ou envio, incrementa-se o contador. Ao receber uma mensagem com timestamp T:

`C = max(C_local, T_recebido) + 1`

Exemplo da aula: P3 envia com 60; P2 receberia com 56, mas ajusta para 61. Depois P2 envia com 69; P1 ajusta o recebimento para 70.

## 6. Ordenação total

Multicast com ordenação total garante que os receptores entreguem mensagens à aplicação na mesma ordem. No algoritmo apresentado:

1. Mensagens carregam timestamp lógico do remetente.
2. Cada processo mantém fila ordenada por timestamp.
3. Ao receber, envia ACK (confirmação) em multicast.
4. Entrega a primeira mensagem da fila após as confirmações de todos os processos.
5. Em empate, menor ID do processo tem prioridade.

| Servidor | Fila inicial após troca de mensagens | Após entregar M1 |
|---|---|---|
| S1 | M1(4), M2(6) | M2(6) |
| S2 | M1(4), M2(6) | M2(6) |
| S3 | M1(4), M2(6) | M2(6) |

```mermaid
flowchart LR
 A[M1: timestamp 4] --> B[M2: timestamp 6]
```

M1 é entregue antes de M2, mesmo que as mensagens cheguem em ordens diferentes. M2 aguarda suas confirmações. O esquema da aula pressupõe comunicação confiável e pode bloquear se um participante não responder.

## 7. Revisão

| Conceito | Para lembrar |
|---|---|
| NTP | Sincronizar com referência de tempo |
| Berkeley | Média dos relógios do grupo |
| Lamport | Ordem causal, não hora real |
| Multicast | Envio a um grupo |
| ACK | Confirmação de recebimento |
| Ordenação total | Mesma ordem de entrega |
| Consenso | Acordo sobre uma decisão |

## 8. Quiz

<details><summary>1. Por que sincronizar sistemas distribuídos é difícil?</summary>

Cada máquina possui seu próprio relógio e as mensagens sofrem atrasos variáveis.
</details>

<details><summary>2. Qual algoritmo calcula a média dos relógios?</summary>

Berkeley.
</details>

<details><summary>3. Relógio local = 8, timestamp recebido = 12. Qual o novo valor?</summary>

max(8,12)+1 = 13.
</details>

<details><summary>4. Qual mensagem tem prioridade: M1(4) ou M2(6)?</summary>

M1(4), desde que as condições de entrega sejam satisfeitas.
</details>

<details><summary>5. Se dois timestamps forem iguais, qual o desempate?</summary>

Menor ID do processo remetente, conforme o algoritmo da aula.
</details>

<details><summary>6. C(a) menor que C(b) garante causalidade?</summary>

Não. A implicação garantida é de causalidade para ordem lógica, não o inverso.
</details>

<details><summary>7. Qual o atraso médio no exemplo NTP?</summary>

(6 - 1)/2 = 2,5 segundos.
</details>

<details><summary>8. Berkeley garante hora universal correta?</summary>

Não. Garante alinhamento aproximado interno, sem referência externa obrigatória.
</details>
