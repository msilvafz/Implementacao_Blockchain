# 🤝 Slide 8 — Consenso

## 1. Consenso

Processo pelo qual nós distribuídos chegam a uma decisão comum, contribuindo para consistência, confiabilidade e disponibilidade.

## 2. ⚔️ Generais Bizantinos e BFT

Problema de alcançar um acordo quando participantes podem enviar informações falsas ou contraditórias.

**BFT (Byzantine Fault Tolerance):** capacidade de tolerar comportamentos arbitrários ou maliciosos dentro dos limites do protocolo.

No modelo clássico sem assinaturas autenticando mensagens: **n ≥ 3f + 1**, sendo n o total de nós e f as falhas bizantinas toleradas.

| Nós | Falhas toleradas |
|---:|---:|
| 4 | 1 |
| 7 | 2 |
| 10 | 3 |
| 13 | 4 |

⚠️ Mais de 2/3 precisam ser honestos nesse modelo.

## 3. 📩 Paxos

Protocolo de Leslie Lamport que escolhe um valor por instância, utilizando uma maioria de Acceptors: **Q = piso(n/2) + 1**.

| Papel | Função |
|---|---|
| Proposer | Propõe um valor. |
| Acceptor | Promete e aceita propostas. |
| Learner | Aprende o valor escolhido. |

```mermaid
sequenceDiagram
    participant P as Proposer
    participant A as Acceptors
    participant L as Learner
    P->>A: PREPARE 5
    A-->>P: PROMISE 5
    P->>A: ACCEPT-REQUEST 5, cat
    A-->>L: ACCEPT 5, cat
    Note over L: Maioria aceita cat
```

| Etapa | Função |
|---|---|
| PREPARE | Envia ID único e ordenável. |
| PROMISE | Bloqueia IDs inferiores e informa proposta previamente aceita, se houver. |
| ACCEPT-REQUEST | Após maioria de promessas, solicita aceitação do valor. |
| ACCEPT | Aceita se não houver promessa de ID superior. |

**Regras essenciais:**
- Maioria de aceites escolhe o valor.
- Promise 5 bloqueia ID 4, mas não ID 6.
- Se houver valores previamente aceitos nas respostas do quórum, utilizar o associado ao maior ID aceito informado.
- Um valor já escolhido não muda na mesma instância.
- Paxos clássico tolera falhas de parada, não bizantinas.

**Exponential Backoff:** aumenta o intervalo entre tentativas para reduzir conflitos entre propostas concorrentes.

## 4. ⛏️ Proof of Work (PoW)

Mineradores competem usando poder computacional para encontrar um hash que satisfaça o alvo de dificuldade. Exemplo: **Bitcoin**.

```mermaid
flowchart TD
    A[Transações pendentes] --> B[Mineradores montam bloco]
    B --> C[Testam nonce e calculam hash]
    C --> D{Hash válido?}
    D -->|Não| C
    D -->|Sim| E[Nós verificam o bloco]
```

| Conceito | Significado |
|---|---|
| Mempool | Transações pendentes. |
| Nonce | Número variado nas tentativas de mineração. |
| Hash | Resumo criptográfico dos dados. |
| Ataque de 51% | Controle majoritário do poder de mineração. |

Desvantagens: alto consumo energético e limitações de escalabilidade.

⚠️ Ataque de 51% pode facilitar gasto duplo e reorganizações, mas não permite falsificar assinaturas ou descobrir chaves privadas.

## 5. 🪙 Proof of Stake (PoS)

Validadores comprometem moedas como garantia econômica. Exemplo: **Ethereum**.

| Conceito | Significado |
|---|---|
| Stake | Moedas comprometidas como garantia. |
| Validador | Propõe ou valida blocos. |
| Attestations | Votos assinados dos validadores. |
| Slashing | Penalidade por determinadas violações. |

Vantagem: menor consumo energético que PoW. Risco: concentração de participação.

⚠️ Maior stake efetivo pode aumentar a chance de seleção, mas não a garante. O limite de 51% não é universal em PoS.

## 6. 📊 Comparação

| Critério | Paxos | BFT clássico | PoW | PoS |
|---|---|---|---|---|
| Base | Maioria | Quórum e mensagens | Processamento | Stake e votos |
| Participantes | Proposer, Acceptor, Learner | Nós | Mineradores e nós | Validadores e nós |
| Mineração | Não | Não necessária | Sim | Não |
| Exemplo | Logs distribuídos | PBFT | Bitcoin | Ethereum |

BFT é uma propriedade/família de protocolos e pode coexistir com PoS.

## 7. 🎯 Revisão rápida

<details>
<summary>❓ Quantos nós são necessários para tolerar duas falhas bizantinas?</summary>

7, pois 3 × 2 + 1 = 7.

</details>

<details>
<summary>❓ Quais são os papéis do Paxos?</summary>

Proposer, Acceptor e Learner.

</details>

<details>
<summary>❓ Promise 5 bloqueia ID 6?</summary>

Não. Bloqueia IDs inferiores a 5.

</details>

<details>
<summary>❓ Qual valor propor quando há propostas aceitas nas promises?</summary>

O associado ao maior ID aceito informado pelo quórum.

</details>

<details>
<summary>❓ Qual a diferença entre PoW e PoS?</summary>

PoW usa trabalho computacional; PoS utiliza stake e votos.

</details>

<details>
<summary>❓ O que é slashing?</summary>

Penalidade por determinadas violações de um validador.

</details>

