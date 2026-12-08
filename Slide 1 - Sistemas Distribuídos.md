# 🌐 Sistemas Distribuídos

## 📑 Sumário

- [1. Evolução histórica](#1-evolução-histórica)
- [2. O que é um sistema distribuído?](#2-o-que-é-um-sistema-distribuído)
- [3. Características fundamentais](#3-características-fundamentais)
- [4. Exemplos de sistemas distribuídos](#4-exemplos-de-sistemas-distribuídos)
- [5. Relação com Blockchain](#5-relação-com-blockchain)
- [6. Revisão rápida](#6-revisão-rápida)

## 1. Evolução histórica

A computação evoluiu de grandes máquinas centralizadas para ambientes com diversos dispositivos conectados e capazes de cooperar.

| Etapa | Característica principal |
|---|---|
| 🖥️ Mainframes | Processamento concentrado em um computador central. |
| 💻 Computadores pessoais | Computação disseminada em postos de trabalho. |
| ⚙️ Processadores multicore | Vários núcleos em um processador, permitindo processamento paralelo. |
| 🌐 Evolução das redes | Comunicação e compartilhamento de recursos entre computadores. |
| ☁️ Infraestrutura | Clusters, datacenters e cloud computing. |
| 📱 Internet das Coisas (IoT) | Objetos e dispositivos conectados que trocam dados. |

**Diferenças importantes:**

- **Cluster:** conjunto de computadores que cooperam para executar tarefas.
- **Datacenter:** infraestrutura física que abriga servidores e equipamentos de rede.
- **Cloud computing:** disponibilização de recursos computacionais sob demanda pela rede.

> [!WARNING]
> Um processador multicore permite processamento paralelo, mas não constitui, por si só, um sistema distribuído.

<details>
<summary>❓ Qual a principal diferença entre um mainframe e um cluster?</summary>
<br>
O mainframe concentra o processamento em uma máquina central; o cluster utiliza vários computadores que cooperam.
</details>

## 2. O que é um sistema distribuído?

Um **sistema distribuído** é um conjunto de computadores independentes, interligados por uma rede, que se comunicam e coordenam suas ações por meio da **troca de mensagens**, apresentando-se ao usuário como um sistema único e coerente.

```mermaid
flowchart LR
    U[Usuário] --> A[Computador A]
    A <-->|Mensagens| B[Computador B]
    B <-->|Mensagens| C[Computador C]
    C <-->|Mensagens| A
```

💡 **Exemplo:** ao realizar uma pesquisa no Google, o usuário utiliza uma única interface, embora vários computadores possam participar do processamento da consulta.

<details>
<summary>❓ Como os computadores de um sistema distribuído coordenam suas ações?</summary>
<br>
Por meio da troca de mensagens através da rede.
</details>

## 3. Características fundamentais

⭐ **Prioridade para a prova:** as três características destacadas nos slides são concorrência, inexistência de relógio global e falhas independentes.

| Característica | O que significa? | Exemplo |
|---|---|---|
| 🔄 Concorrência | Diversos processos podem progredir em períodos sobrepostos. | Dois jogadores tentam comprar o mesmo item. |
| ⏱️ Inexistência de relógio global | Não existe um relógio único perfeitamente compartilhado por todos os computadores. | Servidores registram horários ligeiramente diferentes. |
| ⚠️ Falhas independentes | Um componente pode falhar enquanto outros continuam funcionando. | Um servidor fica indisponível, mas outros continuam ativos. |

> [!IMPORTANT]
> A falha de um computador não implica necessariamente a falha de todos. Entretanto, pode comprometer serviços que dependem dele.

A concorrência exige coordenação; a ausência de relógio global dificulta a ordenação de eventos; e as falhas independentes exigem mecanismos para lidar com indisponibilidades.

<details>
<summary>❓ A inexistência de relógio global significa que os computadores não possuem relógios?</summary>
<br>
Não. Cada computador pode possuir seu relógio local, mas não há garantia de sincronização perfeita entre todos.
</details>

<details>
<summary>❓ Se um servidor falhar, todo o sistema obrigatoriamente para?</summary>
<br>
Não. Os componentes podem falhar de forma independente. A continuidade do serviço depende da arquitetura e dos mecanismos de tolerância a falhas.
</details>

## 4. Exemplos de sistemas distribuídos

| Exemplo | Aplicação |
|---|---|
| 🔎 Pesquisa na Web (Google) | Indexação de páginas e processamento de pesquisas em larga escala. |
| 🎮 Jogos MMO (como World of Warcraft) | Atendimento de muitos jogadores simultâneos, com respostas rápidas e eventos em tempo real. |
| 💰 Negócios financeiros | Acesso em tempo real a diversas fontes de informações. |

💡 Em um MMO, vários jogadores realizam ações simultaneamente. O sistema precisa coordenar essas ações para manter o estado do jogo coerente.

<details>
<summary>❓ Por que jogos MMO utilizam sistemas distribuídos?</summary>
<br>
Para atender muitos jogadores simultaneamente, distribuir a carga de trabalho e coordenar eventos com respostas rápidas.
</details>

## 5. Relação com Blockchain

*Complemento didático: esta relação não é desenvolvida nos slides da Aula 00.*

Uma rede blockchain utiliza computadores chamados **nós**, que trocam informações e seguem regras para chegar a um acordo sobre os registros aceitos pela rede.

```mermaid
flowchart TD
    A[Nó A] <--> B[Nó B]
    B <--> C[Nó C]
    C <--> A
```

> [!WARNING]
> Distribuição e descentralização não são sinônimos. Distribuição diz respeito à presença de componentes em diferentes computadores; descentralização diz respeito à distribuição do controle. Nem todo sistema distribuído é uma blockchain ou possui controle descentralizado.

<details>
<summary>❓ Todo sistema distribuído é uma blockchain?</summary>
<br>
Não. Blockchain é uma aplicação de sistemas distribuídos, mas existem diversas outras aplicações, como buscadores e jogos online.
</details>

## 6. Revisão rápida

<details>
<summary>📝 Questão 1 — Quais são as três características fundamentais dos sistemas distribuídos?</summary>
<br>
Concorrência, inexistência de relógio global e falhas independentes.
</details>

<details>
<summary>📝 Questão 2 — Verdadeiro ou falso: um sistema distribuído possui um relógio global perfeitamente sincronizado.</summary>
<br>
<strong>Falso.</strong> A inexistência de relógio global é uma de suas características fundamentais.
</details>

<details>
<summary>📝 Questão 3 — Como um sistema pode ser composto por vários computadores e parecer único para o usuário?</summary>
<br>
Os computadores cooperam e coordenam suas ações por mensagens, apresentando um serviço único e coerente ao usuário.
</details>

