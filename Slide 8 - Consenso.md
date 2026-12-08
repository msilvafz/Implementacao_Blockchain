# 🤝 Consenso

## 📑 Sumário

- [Consenso](#consenso)
- [Generais Bizantinos e BFT](#generais-bizantinos-e-bft)
- [Paxos](#paxos)
- [Proof of Work](#proof-of-work)
- [Proof of Stake](#proof-of-stake)
- [Comparação](#comparação)
- [Revisão](#revisão)

## Consenso

Consenso é a coordenação de processos distribuídos para chegar a uma decisão comum. Contribui para consistência, confiabilidade e disponibilidade, embora tenha custos de comunicação e possa limitar o desempenho.

## Generais Bizantinos e BFT

Generais separados precisam concordar entre atacar ou recuar. Mensagens podem atrasar, se perder ou ser contraditórias devido a traidores. Na analogia, generais são nós e a estratégia é o valor decidido.

**BFT (Byzantine Fault Tolerance)** é a capacidade de tolerar comportamento arbitrário ou malicioso dentro dos limites do protocolo. No modelo clássico sem assinaturas autenticando mensagens, n ≥ 3f + 1, onde n é o número de nós e f o máximo de falhas bizantinas toleradas. Mais de 2/3 devem ser honestos.

| Nós | Falhas toleradas |
|---:|---:|
| 3 | 0 |
| 4 | 1 |
| 7 | 2 |
| 10 | 3 |

No modelo vetorial apresentado na aula, os nós honestos devem concordar sobre o vetor de valores, preservando os valores enviados pelos honestos. Para participantes desonestos, não há garantia de que o valor corresponda à intenção real deles.

<details>
<summary>❓ Por que três nós não toleram um traidor nesse modelo?</summary>

Porque 3 × 1 + 1 = 4 nós são necessários.
</details>

## Paxos

Protocolo de Leslie Lamport, com variantes como Multi-Paxos e Fast-Paxos. O Paxos básico escolhe um valor por instância e tolera falhas de parada, não falhas bizantinas.

| Papel | Função |
|---|---|
| Proposer | Propõe um valor |
| Acceptor | Promete e aceita conforme as regras |
| Learner | Aprende o valor escolhido |

Um nó pode acumular papéis. Acceptors persistem promessas e valores aceitos. Maioria = piso(n/2) + 1, considerando n acceptors.

```mermaid
sequenceDiagram
 participant P as Proposer
 participant A as Acceptors
 participant L as Learners
 P->>A: PREPARE 5
 A-->>P: PROMISE 5
 P->>A: ACCEPT-REQUEST 5, cat
 A-->>P: ACCEPT 5, cat
 A-->>L: ACCEPT 5, cat
 Note over A,L: Maioria aceita cat
```

1. PREPARE: envia ID único e ordenável.
2. PROMISE: promete ignorar propostas inferiores e informa a última proposta aceita, se houver.
3. ACCEPT-REQUEST: após maioria de promessas, solicita aceitação. Se recebeu valores aceitos anteriormente, usa o associado ao maior ID aceito informado; caso contrário escolhe seu valor.
4. ACCEPT: aceita se não prometeu ID maior. Uma maioria de aceites escolhe o valor.

| Situação | Resultado |
|---|---|
| Promise 5, chega ID 4 | Ignora |
| Promise 5, chega ID 6 | Pode prometer 6 |
| cat já escolhido, chega dog com ID 6 | Deve preservar cat na mesma instância |

> [!WARNING]
> Alguns diagramas invertem o sinal de comparação e ilustram a troca incorreta de cat por dog. A promessa bloqueia IDs menores, e o valor escolhido não muda na mesma instância. Timestamp sozinho não garante unicidade de IDs; pode-se combinar contador e identificador do nó.

**Exponential Backoff:** aumenta progressivamente o intervalo entre novas tentativas (ex.: 1, 2, 4, 8 segundos, com aleatoriedade), reduzindo competição entre proposers. Não garante progresso em qualquer condição.

**Exemplo bancário:** Log #1: R$ 100; Log #2: +R$ 50 = R$ 150; Log #3: -R$ 50 = R$ 100. O consenso permite concordar sobre cada posição do log replicado.

<details>
<summary>❓ Promise 5 bloqueia ID 6?</summary>

Não. Bloqueia IDs inferiores a 5.
</details>
<details>
<summary>❓ Qual valor deve ser proposto se as promises informarem valores aceitos anteriormente?</summary>

O valor associado ao maior ID aceito informado nas respostas do quórum.
</details>

## Proof of Work

**PoW (Prova de Trabalho):** mineradores competem usando poder computacional para encontrar um hash que satisfaça o alvo de dificuldade. Exemplo: Bitcoin.

```mermaid
flowchart TD
 A[Transações na mempool] --> B[Minerador monta bloco]
 B --> C[Testa nonce e calcula hash]
 C --> D{Hash satisfaz alvo?}
 D -- Não --> C
 D -- Sim --> E[Propaga bloco]
 E --> F[Nós verificam regras e prova]
 F --> G[Bloco válido pode integrar cadeia]
```

**Mempool:** conjunto local de transações pendentes. **Nonce:** número variado nas tentativas de hash. **Recompensa:** no Bitcoin, subsídio de bloco e taxas, se o bloco permanecer na cadeia aceita.

Segurança: custo de energia e processamento. Desvantagens destacadas na aula: alto consumo energético e baixa escalabilidade. A capacidade também depende do desenho da rede.

**Ataque de 51%:** controlar a maioria do poder de mineração facilita reorganizações, censura e gasto duplo de fundos próprios. Não permite falsificar assinaturas ou gastar moedas alheias. Ataques probabilísticos também podem ocorrer abaixo de 50%.

<details>
<summary>❓ Encontrar um hash válido basta para aceitar qualquer bloco?</summary>

Não. Os nós verificam também todas as demais regras e transações.
</details>

## Proof of Stake

**PoS (Prova de Participação):** validadores bloqueiam moedas como garantia (stake). A seleção do proponente é pseudoaleatória e, em modelos como Ethereum, ponderada pelo stake efetivo.

```mermaid
flowchart TD
 A[Transações pendentes] --> C[Seleção de proponente]
 B[Validadores com stake] --> C
 C --> D[Proponente cria e divulga bloco]
 D --> E[Validadores verificam e atestam]
 E --> F[Regras de consenso escolhem cadeia e finalizam]
 F --> G[Recompensas conforme protocolo]
```

- **Stake:** moedas comprometidas como garantia.
- **Attestations:** votos assinados sobre a cadeia e checkpoints, conforme o protocolo.
- **Slashing:** penalidade por infrações específicas, com perda de parte do stake e possível expulsão.
- Recompensas incentivam participação correta; no Ethereum o proponente pode receber gorjetas de transação, enquanto a taxa base é queimada.
- Vantagem: menor gasto energético; maior escalabilidade é uma possibilidade de projeto, não garantia automática.

> [!NOTE]
> Os slides simplificam a aprovação e os limiares de ataque. No Ethereum, cerca de 1/3 do stake pode impedir a finalidade; a finalidade exige pelo menos 2/3 do stake efetivo. O limiar de 51% não é universal para PoS. PBFT usa um modelo clássico de quórum de nós, não necessariamente stake.

<details>
<summary>❓ O que diferencia stake de slashing?</summary>

Stake é a garantia bloqueada; slashing é uma penalidade aplicada por determinadas violações.
</details>

## Comparação

| Critério | Paxos | BFT clássico | PoW | PoS |
|---|---|---|---|---|
| Base | Maioria de acceptors | Quórum e mensagens | Trabalho computacional | Stake e votos |
| Participantes | Proposer, Acceptor, Learner | Nós/réplicas | Mineradores e nós | Validadores e nós |
| Falhas | Parada | Bizantinas | Depende do poder de hash e protocolo | Depende do stake e protocolo |
| Exemplo | Logs replicados | PBFT | Bitcoin | Ethereum |

BFT é uma propriedade/família de protocolos, não uma alternativa necessariamente excludente a PoS.

## Revisão

<details>
<summary>1. Qual o objetivo do consenso?</summary>
Chegar a uma decisão comum entre processos distribuídos.
</details>
<details>
<summary>2. Quantos nós são necessários para tolerar dois bizantinos no modelo clássico?</summary>
Sete (3 × 2 + 1).
</details>
<details>
<summary>3. Quais os três papéis do Paxos?</summary>
Proposer, Acceptor e Learner.
</details>
<details>
<summary>4. Qual a maioria entre cinco acceptors?</summary>
Três.
</details>
<details>
<summary>5. Para que serve a mempool?</summary>
Manter transações pendentes de inclusão em blocos.
</details>
<details>
<summary>6. Qual a principal diferença entre PoW e PoS?</summary>
PoW usa trabalho computacional; PoS usa garantia econômica e regras de seleção/votação.
</details>
<details>
<summary>7. O que é slashing?</summary>
Penalidade por infrações específicas de um validador.
</details>
