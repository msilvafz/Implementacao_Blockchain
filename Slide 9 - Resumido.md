# ⏱️ Slide 9 — Sincronização

## 1. 📌 Conceitos fundamentais

Sincronização coordena processos para evitar inconsistências. Em sistemas distribuídos, cada computador possui seu relógio e mensagens podem sofrer atrasos.

| Conceito | Significado |
|---|---|
| Relógio físico | Horário real. |
| Relógio lógico | Ordem dos eventos. |
| Clock drift | Diferença no ritmo dos relógios. |
| Clock skew | Diferença nos horários indicados. |

## 2. 🌐 NTP

Sincroniza relógios físicos usando servidores de tempo e estimativas de atraso.

| Marca | Significado | Exemplo |
|---|---|---|
| T1 | Cliente envia | 07:25:32 |
| T2 | Servidor recebe | 07:25:34 |
| T3 | Servidor responde | 07:25:35 |
| T4 | Cliente recebe | 07:25:38 |

**Atraso médio por sentido:**

`d = [(T4 - T1) - (T3 - T2)] / 2 = 
(6 - 1)/2 = 2,5s`

**Correção estimada do relógio:**

`θ = [(T2 - T1) + (T3 - T4)] / 2 = 
(2 - 3)/2 = -0,5s`

> [!WARNING]
> O slide indica correção de -1s; pela fórmula padrão do NTP, assumindo atrasos simétricos, é -0,5s.

## 3. 🧮 Berkeley

Consulta os relógios, calcula a média e envia ajustes individuais.

| Máquina | Horário | Ajuste |
|---|---|---|
| Coordenador | 03:00 | +5 min |
| A | 02:50 | +15 min |
| B | 03:25 | -20 min |

`Média = Soma dos Desvios / Quantidade de Máquinas` 

Sempre usando o horário do coordenador como referência

Média dos desvios: `(0 - 10 + 25)/3 = 5 min`.

Todos são ajustados para **03:05**.

⚠️ Sincroniza internamente, mas não garante a hora universal correta.

## 4. 🕒 Lamport

Relógios lógicos ordenam eventos sem depender da hora real.

- Eventos no mesmo processo seguem sua ordem local.
- Envio precede recebimento.
- Se A → B e B → C, então A → C.
- Sem relação causal, os eventos são concorrentes.

Incrementa-se o contador a cada evento local ou envio. Ao receber uma mensagem:

`C = max(C_local, C_mensagem) + 1`

Exemplo: `max(56, 60) + 1 = 61`.

⚠️ Se A acontece antes de B, C(A) é menor que C(B). O inverso não é necessariamente verdadeiro.

## 5. 📩 Ordenação total

Todos os processos entregam mensagens à aplicação na mesma ordem.

- **Multicast:** envio a um grupo.
- **Timestamp:** marca temporal lógica.
- **ACK:** confirmação de recebimento.

No algoritmo da aula, a mensagem deve estar no início da fila ordenada e receber ACK de todos os processos antes da entrega.

Exemplo: M1(4) antes de M2(6). Em empate, menor ID do processo remetente. O algoritmo pode bloquear se um participante não responder.

## 6. ⭐ Comparação

| Algoritmo | Objetivo |
|---|---|
| NTP | Sincronizar com referência de tempo. |
| Berkeley | Sincronizar pela média. |
| Lamport | Ordenar logicamente eventos. |
| Ordenação total | Mesma ordem de entrega. |

## 7. 🎯 Revisão rápida

<details>
<summary>Qual a diferença entre NTP e Berkeley?</summary>

NTP utiliza servidores de tempo; Berkeley calcula a média dos relógios do grupo.
</details>

<details>
<summary>Relógio local = 8 e timestamp recebido = 12. Qual o novo valor?</summary>

max(8,12) + 1 = 13.
</details>

<details>
<summary>Timestamp menor garante causalidade?</summary>

Não. A causalidade implica ordem lógica, mas o inverso não é garantido.
</details>

<details>
<summary>Qual mensagem tem prioridade: M1(4) ou M2(6)?</summary>

M1(4), respeitando as condições de entrega.
</details>

<details>
<summary>Quando uma mensagem pode ser entregue no algoritmo da aula?</summary>

Quando está no início da fila e possui todos os ACKs.
</details>

<details>
<summary>Como desempatar timestamps iguais?</summary>

Pelo menor ID do processo remetente.
</details>
