# 🔗 Introdução à Blockchain

## 📑 Sumário
- [Blockchain e criptomoeda](#1-blockchain-e-criptomoeda)
- [Livro-razão](#2-livro-razão)
- [Mineração](#3-mineração)
- [Estrutura dos blocos](#4-estrutura-dos-blocos)
- [Carteiras e chaves](#5-carteiras-e-chaves)
- [Smart contracts](#6-smart-contracts)
- [Revisão final](#7-revisão-final)

## 1. Blockchain e criptomoeda

**Blockchain** é uma tecnologia de registro em blocos encadeados criptograficamente, mantidos em uma rede. **Criptomoeda** é um ativo digital que utiliza criptografia, como o bitcoin (BTC).

| Blockchain | Criptomoeda |
|---|---|
| Tecnologia de registro | Ativo digital |
| Aplicações financeiras e não financeiras | Transferência de valor, entre outros usos |
| Ex.: rede Bitcoin | Ex.: BTC |

Bitcoin foi apresentado por alguém ou um grupo sob o pseudônimo **Satoshi Nakamoto**.

> [!IMPORTANT]
> Bitcoin e blockchain não são sinônimos. Bitcoin também é o nome da rede que utiliza essa tecnologia.

<details>
<summary>❓ Blockchain precisa ter uma criptomoeda própria?</summary>

Não. Existem blockchains destinadas a registros não financeiros, sem moeda própria.
</details>

## 2. Livro-razão

O **livro-razão (ledger)** registra as transações: origem, destino e valor. No modelo tradicional dos slides, uma financeira intermedeia a transferência, podendo envolver taxas e tempo de processamento. Uma blockchain pode permitir transferências sem essa instituição central, mas também pode ter taxas e demoras.

### 💡 Exemplo dos slides

```mermaid
flowchart LR
    A[A: 100 inicialmente] -->|50| B[B]
    B -->|30| C[C]
    C -->|10| D[D]
```

| Registro | Valor |
|---|---:|
| Crédito inicial de A | 100 |
| A → B | 50 |
| B → C | 30 |
| C → D | 10 |
| **Saldos finais A / B / C / D** | **50 / 20 / 20 / 10** |

Os nós que mantêm o livro-razão armazenam cópias dos registros. O desafio é manter essas cópias consistentes, mesmo com atrasos e falhas de comunicação, como vimos na Aula 01.

<details>
<summary>❓ Qual o saldo final de B? Por que distribuir o livro-razão?</summary>

B recebe 50 e envia 30: saldo de 20. Distribuir os registros reduz a dependência de uma única máquina e permite verificação por diferentes nós.
</details>

## 3. Mineração

Os slides apresentam mineradores concorrendo para validar transações e encontrar um código que permita acrescentar registros à cadeia.

**Complemento técnico:** em Proof of Work (PoW), mineradores selecionam transações, montam um bloco candidato e procuram um hash que satisfaça o alvo do protocolo. Os nós validadores verificam independentemente o bloco proposto. Esse processo contribui para a segurança e a consistência da rede.

> [!NOTE]
> Nem toda blockchain usa mineração. Outros mecanismos de consenso existem. O código procurado não é uma senha secreta.

<details>
<summary>❓ Qual o papel dos mineradores?</summary>

Propor blocos válidos por meio da prova de trabalho, contribuindo para a segurança e consistência dos registros.
</details>

## 4. Estrutura dos blocos

O slide 10 apresenta três blocos ligados pelo hash anterior. Um **hash** é um resumo de tamanho fixo produzido por uma função a partir dos dados de entrada. É uma espécie de impressão digital dos dados.

```mermaid
flowchart LR
    A[Bloco 1: conteúdo / H0] -->|H0| B[Bloco 2: conteúdo + H0 / H1]
    B -->|H1| C[Bloco 3: conteúdo + H1 / H2]
```

- **Conteúdo:** registros ou transações.
- **Hash anterior:** referência criptográfica ao bloco precedente.
- **Hash próprio:** identificador criptográfico do bloco (calculado a partir do cabeçalho em Bitcoin).
- **Bloco gênese:** primeiro bloco da cadeia.

Se o conteúdo for alterado, o hash normalmente muda, invalidando a referência no bloco seguinte. Para resistir à reescrita do histórico, a blockchain combina encadeamento, validação e consenso. Hash não é criptografia reversível.

🧪 [Demonstração interativa indicada pela professora](https://andersbrownworth.com/blockchain)

<details>
<summary>❓ O que acontece se alterarmos um bloco antigo?</summary>

Seu hash normalmente muda e a referência armazenada no próximo bloco deixa de corresponder. Isso torna a adulteração detectável; as regras de consenso dificultam a aceitação de um histórico reescrito.
</details>

## 5. Carteiras e chaves

A carteira utiliza **criptografia assimétrica**, com um par de chaves relacionadas.

| Chave pública | Chave privada |
|---|---|
| Pode ser compartilhada | Deve ser mantida em segredo |
| Verifica assinaturas | Gera assinaturas digitais |
| Pode ajudar a derivar endereços | Autoriza operações associadas à chave |

**Complemento:** a carteira gerencia chaves; os ativos são representados nos registros da blockchain. Endereço e chave pública não são necessariamente iguais.

<details>
<summary>❓ Qual chave é usada para assinar uma transação?</summary>

A privada. A pública permite verificar a assinatura sem revelar a chave privada.
</details>

## 6. Smart contracts

São programas que executam regras predefinidas quando acionados e satisfeitas as condições, dispensando intervenção manual na execução dessas regras.

### 💡 Exemplo: assinatura de curso (slide 14)

O aluno deposita o valor anual; o contrato libera uma mensalidade ao vendedor quando a entrega mensal dos vídeos é confirmada.

```mermaid
flowchart TD
    A[Depósito anual] --> B[Smart contract]
    B --> C{Entrega mensal confirmada?}
    C -->|Sim| D[Libera mensalidade]
    C -->|Não| E[Mantém valor bloqueado]
```

**Complemento técnico:** a entrega fora da blockchain precisa de um mecanismo confiável de confirmação, e o contrato precisa ser acionado. A automação não garante que o código esteja livre de erros.

Outras aplicações citadas: diplomas digitais da UFPB, empréstimos do BNDES e rastreamento de alimentos.

<details>
<summary>❓ Um smart contract consegue saber sozinho se um vídeo foi entregue?</summary>

Não necessariamente. Se o evento ocorre fora da blockchain, precisa receber uma informação confiável sobre ele.
</details>

## 7. Revisão final

| Conceito | Lembre-se |
|---|---|
| Ledger | Histórico das transações |
| Nó | Participante da rede |
| Mineração | Proposição de blocos por PoW |
| Hash | Resumo criptográfico dos dados |
| Chave privada | Assinar transações |
| Chave pública | Verificar assinaturas |
| Smart contract | Executar regras programadas |

<details>
<summary>🧠 Todo sistema distribuído é uma blockchain? Todo nó é minerador?</summary>

Não para ambas. Blockchain é uma aplicação de sistemas distribuídos; existem nós que verificam ou armazenam registros sem minerar.
</details>

<details>
<summary>🧠 Hash e assinatura digital são a mesma coisa?</summary>

Não. Hash resume dados; assinatura digital permite verificar a autorização e integridade de uma mensagem usando chaves criptográficas.
</details>

