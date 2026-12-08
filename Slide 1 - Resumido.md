# 🌐 Slide 1 — Sistemas Distribuídos

## 📌 O que é um sistema distribuído?

Conjunto de computadores independentes, conectados por uma rede, que se comunicam por **troca de mensagens** e funcionam como um único sistema para o usuário.

**Exemplos:** Google, jogos online (WoW) e sistemas financeiros.

## ⭐ Características fundamentais

| Característica | Significado |
|---|---|
| Concorrência | Vários processos executam atividades em períodos sobrepostos. |
| Inexistência de relógio global | Cada computador possui seu próprio relógio, sem sincronização perfeita. |
| Falhas independentes | Um computador pode falhar sem necessariamente parar todo o sistema. |

> [!IMPORTANT]
> Essas três características são prioridade para a prova.

## 🖥️ Evolução da computação

Mainframes → Computadores pessoais → Multicore → Redes → Cloud Computing → IoT.

| Conceito | Definição |
|---|---|
| Mainframe | Processamento centralizado. |
| Cluster | Computadores que cooperam entre si. |
| Datacenter | Infraestrutura física de servidores. |
| Cloud Computing | Recursos computacionais sob demanda pela rede. |
| IoT | Dispositivos conectados que trocam dados. |

> [!WARNING]
> Um processador multicore, sozinho, não constitui um sistema distribuído.

## 🔗 Relação com Blockchain

A blockchain utiliza nós distribuídos que trocam informações e buscam consenso sobre os registros da rede.

- **Distribuição:** componentes em diferentes computadores.
- **Descentralização:** controle distribuído entre participantes.

Nem todo sistema distribuído é descentralizado ou utiliza blockchain.

*Complemento didático do resumo original.*

## 🎯 Revisão rápida

<details>
<summary>1. Quais são as três características fundamentais?</summary>

Concorrência, inexistência de relógio global e falhas independentes.
</details>

<details>
<summary>2. Como os computadores coordenam suas ações?</summary>

Por meio da troca de mensagens pela rede.
</details>

<details>
<summary>3. Se um servidor falhar, todo o sistema para?</summary>

Não necessariamente, pois as falhas podem ser independentes.
</details>

<details>
<summary>4. Qual a diferença entre mainframe e cluster?</summary>

Mainframe centraliza o processamento; cluster utiliza vários computadores cooperando.
</details>
