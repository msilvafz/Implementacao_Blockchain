# 🔗 Slide 3 — Introdução à Blockchain

## 1. Blockchain × Criptomoeda

| Blockchain | Criptomoeda |
|---|---|
| Tecnologia de registro em blocos encadeados. | Ativo digital que utiliza criptografia. |
| Aplicações financeiras ou não. | Transferência de valores, entre outros usos. |

**Bitcoin (BTC):** criptomoeda apresentada sob o pseudônimo Satoshi Nakamoto.

> [!IMPORTANT]
> Bitcoin e blockchain não são sinônimos. Nem toda blockchain possui criptomoeda própria.

## 2. 📒 Livro-razão (Ledger)

Registro das transações: origem, destino e valor. Cópias são distribuídas entre os nós da rede, reduzindo a dependência de uma autoridade central.

**Desafio:** manter as cópias consistentes.

## 3. ⛏️ Mineração

No Proof of Work (PoW), mineradores competem utilizando poder computacional para encontrar um hash válido e propor um bloco. Outros nós verificam o bloco.

**Objetivo:** contribuir para a segurança e consistência dos registros. Nem toda blockchain utiliza mineração.

## 4. 🧱 Estrutura da Blockchain

```mermaid
flowchart LR
 A[Bloco 1: conteúdo / H0] --> B[Bloco 2: conteúdo + H0 / H1]
 B --> C[Bloco 3: conteúdo + H1 / H2]
```

- **Hash:** impressão digital criptográfica dos dados.
- **Hash anterior:** conecta um bloco ao precedente.
- **Hash próprio:** identificador criptográfico do bloco.
- **Bloco gênese:** primeiro bloco da cadeia.

Alterar o conteúdo normalmente altera o hash, comprometendo a ligação com o bloco seguinte e tornando a adulteração detectável.

## 5. 🔑 Carteiras e chaves

Utilizam criptografia assimétrica.

| Chave pública | Chave privada |
|---|---|
| Pode ser compartilhada. | Deve permanecer em segredo. |
| Verifica assinaturas. | Assina e autoriza transações. |

A carteira gerencia chaves, não armazena diretamente as criptomoedas.

## 6. 📜 Smart Contracts

Programas que executam regras predefinidas quando acionados e suas condições são satisfeitas.

**Exemplo:** aluno deposita o valor anual de um curso; a cada entrega mensal confirmada, o contrato libera uma parcela ao vendedor.

**Aplicações:** diplomas digitais, empréstimos e rastreamento de alimentos.

## 7. 🎯 Revisão rápida

<details>
<summary>Blockchain e Bitcoin são a mesma coisa?</summary>

Não. Blockchain é a tecnologia; BTC é uma criptomoeda.
</details>

<details>
<summary>O que acontece ao alterar um bloco?</summary>

Seu hash normalmente muda e a ligação com o próximo bloco fica inconsistente.
</details>

<details>
<summary>Qual chave assina uma transação?</summary>

A privada. A pública verifica a assinatura.
</details>

<details>
<summary>Todo nó é minerador?</summary>

Não. Existem nós que verificam ou armazenam registros sem minerar.
</details>

<details>
<summary>Um smart contract verifica sozinho eventos externos?</summary>

Não necessariamente. Precisa receber informações confiáveis sobre eventos externos.
</details>
